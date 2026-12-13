# Scanner:  Experiment Loop and Variable Management

How to scan a parameter (an "xvar") in an experiment, and what the scan loop does between shots. **Always end `prepare()` with `finish_prepare()`, start `run()` with `init_kernel()`, and finish `analyze()` with `end()`.**

## 1. Scanning a parameter

Call `self.xvar(key, values)` in `prepare()`. `key` is the name of a parameter in `ExptParams` (see [Numerology](Numerology-‐-which-parameters-do-what)); `values` is a list or array in SI units.

```python
def prepare(self):
    Base.__init__(self, setup_camera=True, save_data=True)

    self.xvar('t_tof', np.linspace(1.e-3, 20.e-3, 5))
    self.xvar('i_magtrap_ramp_end', [100., 150., 200.])   # optional 2nd xvar
    self.p.N_repeats = 3                         # optional: shots per xvar value

    self.finish_prepare(shuffle=True)            # REQUIRED, last line
```

- [ ] `prepare()` ends with `self.finish_prepare()`
- [ ] `run()` starts with `self.init_kernel()` (hardware setup, camera handshake), then calls `self.scan()`
- [ ] `analyze()` calls `self.end(expt_filepath)` (see [Quick start](Quick-Start---anatomy-of-an-experiment))

- ⚠️ A `key` that is not in `ExptParams` is added silently as a new parameter, so a misspelled key scans nothing. A key may not contain spaces or any of `: , . - + ( ) @ # $ % ^ & * = ! [ ] ; / \ ~` (`ValueError`), and the same key cannot be scanned twice.

- Handy list builders on `self`: `self.logspace(start, end, n)`, `self.powspace(start, end, n, power=3)`. To change a parameter live between shots use `self.adjust('t_tof', min_val=20.e-6, max_val=20.e-3)` in `prepare()` (its rows are read-only when `save_data=True`); see the Adjust window in [LiveOD](LiveOD---Camera-acquisition-and-previewer).

Repeats: pass `finish_prepare(N_repeats=5)` or set `self.p.N_repeats = 5` first. The argument wins if both are given. 3 values x 3 repeats = 9 shots.

## 2. What `finish_prepare()` does

- Puts the first value of each xvar into its parameter, so type mismatches (e.g. integers in a float parameter) fail here instead of in `run()`.
- Applies repeats and builds the scan order (section 3).
- Computes `N_img`, the total number of images.
- Registers the run with the liveOD server, which assigns the run ID and creates the HDF5 file.
  - ⚠️ With `save_data=True`, `setup_camera=True` and no liveOD server running, this (or `Base.__init__`, earlier) raises a `RuntimeError`. Start the [liveOD](LiveOD---Camera-acquisition-and-previewer) GUI first.
- Generates the kernels that copy each parameter from the host to the hardware (section 6).

## 3. Scan order: `shuffle=`

| Option | Order | Use for |
|---|---|---|
| `True` (default) | Random order over the full grid of xvar combinations | Most scans. Decorrelates slow drifts from every xvar and their interactions |
| `False` | Nested loops in the order you called `xvar` (first = outer loop) | Hand-ordered lists where order matters (e.g. alternating `[1,0]*N` reference), adaptive/feedback experiments |
| `'axis'` | Legacy: each xvar's list shuffled on its own, then nested loops | Slow or thermally loaded outer axes (big coil currents, SLM masks) that should change only once per inner sweep |

- With `shuffle=True` and `N_repeats > 1`, the run is split into `N_repeats` blocks, each a full random pass. An aborted run still leaves complete blocks.
- ⚠️ With `shuffle=True`, every xvar changes on every shot. Use `False` or `'axis'` for slow outer axes.
- ⚠️ With `'axis'`, two xvars of equal length get the *same* permutation.
- The xvar lists stay sorted and the saved data has the same grid shape in every mode. The order the cells were actually taken in is saved as `run_info/shot_order` (undo with `atomdata.reshuffle()` / `unshuffle()`).

Nested order for `shuffle=False` with `i_magtrap_ramp_end = [100,150,200]` first and `t_tof = [5e-3,10e-3]` second: all `t_tof` values at 100 A, then all at 150 A, then 200 A. Saved grid shape is `(3, 2)`.

## 4. The loop

`scan()` repeats these steps once per shot:

| Step | Method | Notes |
|---|---|---|
| (once) | `pre_scan()` | The warm-up shots, `p.N_warmup_shots` (set with `Base(warmup_shots=N)`): full sequences with no camera, no shot data, no liveOD |
| 1 | `update_params_from_xvars()` | On the host: plug in the current xvar values, run `compute_derived()` and your `compute_new_derived()` |
| 2 | `write_host_params_to_kernel()` | Copy all parameters to the hardware |
| 3 | `init_scan_kernel()` | Per-shot setup; checks the data file still exists (abort detection) |
| 4 | **`scan_kernel()`** | **Your sequence.** `self.p.t_tof` etc. are single floats here |
| 5 | `cleanup_scan_kernel()` | Camera cleanup, timing checks, per-shot data write |
| 6 | `step_scan()` | Advance the indices; returns `False` when done |
| (once) | `post_scan()` | After the last shot |

The hooks `pre_scan`, `init_scan_kernel` and `cleanup_scan_kernel` are overridden in `Base`. ⚠️ Changing them changes every experiment; put per-experiment behavior in `scan_kernel`.

**If a shot fails:** an RTIO underflow or overflow (the sequence's timing ran out of slack, or too many events queued) in `scan_kernel` still runs `cleanup_scan_kernel`, then the run ends and the traceback is printed (with `run_info.save_on_underflow` the run ends normally and keeps the shots taken). Any other exception, or a liveOD Abort, runs `cleanup_abort_kernel` instead (coils off, high-power beams off, no data written) and ends the run. Details: the docstring at the top of `waxx/base/scanner.py`.

## 5. `end()`

After the kernel finishes, `end()`:
- puts the full xvar lists back into the parameters (during the run each holds only the current value), so `atomdata.params.t_tof` is the whole scanned array
- saves the final params, writes the experiment code to the data file
- tells the monitor server to restart the background experiment ([Real-Time Device Control](Real-Time-Device-Control-(Monitor))); `end(..., restart_monitor=False)` skips it, and a run launched by the run queue never restarts it ([Run queue](Run-queue-(kq)-and-the-monitor-server))
- emails the run-finished notification (`end(..., notify=False)` skips it)

<details>
<summary><b>Reference: 6. How it works (for debugging)</b></summary>

## 6. How it works (for debugging)

- **Why a separate list:** the ARTIQ compiler locks in each parameter's type (a float stays a float), so a list can't sit in a parameter. The list is stored separately and one value is plugged in per shot.
- **Why host-side math:** the kernel can't run `np.interp`, `scipy`, dictionaries or ordinary Python functions (only `@portable` ones). Derived parameters are computed on the host in `update_params_from_xvars()`, then transferred.
- **Assignment kernels:** `generate_assignment_kernels()` (in `finish_prepare`) loops over the `ExptParams` keys. For each float / int32 / int64 / array parameter it builds `self.params.<key> = value` with ARTIQ's `kernel_from_string()`. Kernels are grouped by type because an RPC's return type must be known at compile time. `write_host_params_to_kernel()` then fetches each value from the host by RPC and calls the matching kernel.

</details>
