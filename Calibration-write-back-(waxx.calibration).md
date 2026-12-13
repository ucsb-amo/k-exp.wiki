# Calibration write-back (waxx.calibration)

A calibration experiment can declare which parameter it measures and how to analyse it. After the run is saved, the framework analyses it, checks the result, logs it in a ledger, and writes the new value into the parameter file. **A flagged result is never written back, by anyone. Every write-back can be undone with `kcal revert`.**

- Write-backs follow the lab convention (old line commented out, new line tagged with run id and date) and stay uncommitted in git, like hand edits. See [Calibrations](Calibrations).
- Mechanism: `waxx.calibration`. kexp supplies the policy table, the analyses and paths (`kexp/config/calibration.py`).

## 1. Declare it in the experiment
In `prepare()`, before `finish_prepare`:

```python
self.xvar('t_raman_pulse', np.linspace(0., 20.e-6, 21))
self.calibrates('t_raman_pi_pulse', analysis='rabi_pi_time')   # write_back=True by default
self.finish_prepare(shuffle=True)
```

`self.calibrates(key, analysis, *, write_back=True, allow_no_unc=False, opts=None)`:
- `key`: an attribute of the run's params, not a method, not an xvar, not declared twice.
- `analysis`: a registry function; `rabi_pi_time` is `kexp.analysis.calibrations.rabi_pi_time.calibrate`.
- `write_back=False`: record and print only (the `[cal]` line gives the `kcal apply` command).
- `allow_no_unc=True`: accept a result with no uncertainty.
- Mistakes fail the run in `prepare()`, before it gets a run id.

## 2. What happens after the run
After liveOD has saved a **complete** run, the framework analyses it (60 s to load, 30 s per analysis; slower = *deferred*, with an offline `kcal emit` command printed), checks it, writes the ledger, and prints one line:

```
[cal] t_raman_pi_pulse = 6.612e-06 +/- 2.1e-08 s (#85600, 63 shots, 0 excluded; was 6.6403e-06, -0.43 %)
[cal] applied: ...\kexp\config\expt_params.py:312 (kcal revert t_raman_pi_pulse undoes it)
[cal]   - self.t_raman_pi_pulse = 6.6403e-06 #85412, 2026-10-07
[cal]   + self.t_raman_pi_pulse = 6.6120e-06 #85600, 2026-10-09
```

or `[cal] not applied: flagged -- ...` / `vetoed by WAXX_CAL_NO_WRITE_BACK; to apply: kcal apply t_raman_pi_pulse --run 85600`.

- It writes only if the experiment declared `write_back`, nothing is flagged, and the submitter did not veto.
- A calibration can never turn a saved run into an error: failures are printed and the run goes on.
- Not analysed (one `[cal] not run (...)` line says why): `save_data` off, not saved through liveOD, save incomplete, fewer shots than declared, or the key was scanned.

**Veto (submitters can veto, never force):** `kq run|submit ... --no-write-back`, `run_lock.py --no-write-back` (agents), or `WAXX_CAL_NO_WRITE_BACK=1` in the run's environment. Test runs pass the veto (the `/test-experiment` skill does). A vetoed result is still analysed and recorded.

## 3. kcal commands
`kcal` comes from `uv sync` (`%code%\.venv\Scripts\kcal.exe`; also `python -m waxx.calibration`). It needs `--config kexp.config.calibration:CALIBRATION_CONFIG` or env `WAXX_CALIBRATION_CONFIG` set to that.

```
kcal show <key> [-n N]                          ledger history + the file's history lines
kcal emit <key> --run <id> --analysis NAME [--opts JSON] [--budget S]
                                                analyse a saved run offline (never written back by itself)
kcal check <key> --run <id> [--allow-no-unc]    the flags only, nothing written
kcal apply <key> --run <id> [--dry-run] [--note TEXT] [--allow-no-unc] [--force]
kcal revert <key> [--dry-run]                   re-activate the previous commented value (tagged #reverted <date>)
kcal analyses                                   list the registry
```

- ⚠️ **Agents:** never run `kcal apply` on a flagged result, or on a run that is not your own agent-launched calibration, without the user's approval for that run id.
- `kcal apply` refuses a flagged result and a record older than a newer emit/apply in the ledger (unless `--force`, journaled).
- `kcal emit` is how to analyse a run whose in-run analysis was deferred or failed.

## If something's wrong
- **`not applied: flagged -- ...`:** the message names the flag; see the flags table below. Fix the cause and re-run, or look at the figure in the ledger.
- **Refused edit (no such line / "ambiguous" / not a plain literal / derived key):** the key must be one active `self.<key> = <number>` line in `__init__`. Fix the params file by hand.
- **`.kcal-backup` left beside the params file:** an earlier write failed, and further write-backs to that file are refused until it is dealt with. Check the params file against the backup first.
- **`file_changed`:** someone edited the params file during the run; the result is not applied over the edit.
- **Constants in `kexp/calibrations/*.py`** (slopes, intercepts, meshes) are never written back; they are compiled code.

<details>
<summary><b>Reference: the analysis contract and `emit_calibration`</b></summary>

An analysis is `calibrate(ad, key, **opts) -> CalResult` in `kexp.analysis.calibrations`.
- Only read `ad`; the one file it may write is its figure (the ledger's `<key>/<run_id>.png`).
- Report `n_used` and every shot left out (`excluded = {"count", "reason"}`).
- Take the uncertainty from the fit. With none, return `unc=None`, **never a made-up one**.
- On failure return `fit={"ok": False, "reason": ...}` or raise; both are recorded.
- Generic fitters stay in `waxa.fitting` / `waxa.analysis`.

A number the experiment computed itself goes through the same checks via `self.emit_calibration('my_key', value, unc, unit='s', n_used=40, method='...')` in `analyze()`, **after** `self.end(...)` (no write-back unless given `write_back`).

Pipeline inside `end()`: the run is loaded read-only, never lite (`atomdata(run_id, roi_id='auto', lite=False)` if images are needed, else `ignore_images=True`); each result is written to the ledger; the run's HDF5 file gets the root attribute **`calibration_emitted`** (a JSON list of records), only on a file marked `run_complete`, append only.
</details>

<details>
<summary><b>Reference: ledger</b></summary>

Under **`%data%\calibrations\`** (kexp: `kexp.config.ip.PATHS[0]` + `calibrations`):

```
calibrations.jsonl           append only: every emit, apply and revert (the history)
<key>\<run_id>.json          that run's result for that key (apply state kept up to date)
<key>\<run_id>.png           the analysis's figure, if any
```

- Nothing is deleted or rewritten except a per-run JSON's apply state.
- ⚠️ The ledger and `calibration_emitted` are sanctioned writes on the data drive **through `waxx.calibration` only, never by hand**.
- A `CalResult` holds: key, value, unc, unit, run id, experiment file, `n_used`, `excluded`, method, fit summary, figure path, value in use and fractional change, flags, applied state, deferred, timestamp, analysis name, target params class, params the run's `prepare()` assigned itself (`overrides`), and the literal in the params file at emit time (`file_value`).
</details>

<details>
<summary><b>Reference: flags (never applied) and the policy file</b></summary>

A flagged result is recorded and printed but **never written back**: not by the emit, not by `kcal apply`, and there is no override.

| Flag | When |
|---|---|
| `analysis_failed` | the fit failed, the analysis raised, or it was deferred |
| `nonfinite` | the value or a given uncertainty is NaN or infinite |
| `no_unc` | no uncertainty (unless `allow_no_unc=True`) |
| `negative_unc` / `zero_unc` | uncertainty below zero / exactly zero ("an error bar was lost") |
| `rel_unc` | unc / abs(value) above the policy's `max_rel_unc` |
| `change` | abs(fractional change from the value in use) above `max_frac_change` |
| `below_min` / `above_max` | value outside the policy's `min` / `max` |
| `few_shots` | `n_used` below the policy's `min_shots` |
| `old_value_unavailable` | the value in the params file could not be read |
| `file_changed` | the params file says something other than what the run used (edited during the run, or the run set it itself); change is measured from the run's value |
| `run_incomplete` | (offline `kcal emit`) saved incomplete, or with `save_on_underflow` so completeness can't be confirmed |
| `key_scanned` | (offline `kcal emit`) the key was one of the run's xvars |

The first four rows apply to every key; the rest of the policy rows only to keys with a policy entry.

**Policy file:** `k-exp/kexp/calibrations/writeback_policy.py`, `POLICY = {key: {...}}` with optional fields `max_frac_change`, `min`, `max`, `min_shots`, `max_rel_unc`, `unit`. An unknown field is refused, so a typo can't switch a check off.
- ⚠️ A key with no entry has no hard checks. **As of 2026-10-09 the table is empty** (one commented example), so today only these stop a write-back: failed analysis, non-finite value, missing/zero/negative uncertainty, unreadable or changed params file, and the veto.
</details>

<details>
<summary><b>Reference: how many digits are written</b></summary>

User's decision 2026-10-09; `waxx/calibration/precision.py`.

1. **Round the value to the second significant digit of its uncertainty.**
2. **The existing line's significant figures are a floor:** digits may be added, never removed. Trailing zeros count (`150.0` = 4, `3.7785e-06` = 5, `250.e-6` = 3).
3. Never more digits than Python's shortest repr; if the repr is shorter than the floor, pad with exact zeros (`6.6e-06` on a `6.6403e-06` line becomes `6.6000e-06`).
4. **The format follows the existing literal:** scientific stays scientific (exponent style, padding, `e`/`E` kept), decimal stays decimal, int stays int.
   - Exception: where a decimal line would need padded zeros that read as precision, write normalised scientific at the same significant figures (12345.6 ± 300 on a `1500.` line becomes `1.235e4`, not `12350.`). Likewise a kept-exponent literal whose rounding place is above its exponent's last place (`1230.e-6`).
5. An int line takes only an integral value, written exactly; a non-integral value is refused.
6. No uncertainty: the full repr if `allow_no_unc`, else refused.

Rounding is half-to-even on the repr; nothing nudges a value. Example: `6.612e-06 +/- 2.1e-08`: the uncertainty's second digit is the 1e-9 place, so 4 significant figures; the line being replaced (`6.6403e-06`) has 5, so `6.6120e-06` is written.
</details>

<details>
<summary><b>Reference: the edit itself</b></summary>

The write-back edits the **one active** `self.<key> = <numeric literal>` line in `__init__` of the params class (searched through the MRO, most-derived first). The old line is commented out in place and the new one goes below, tagged `#<run_id>, <YYYY-MM-DD>`:

```python
# self.t_raman_pi_pulse = 6.6403e-06 #85412, 2026-10-07
self.t_raman_pi_pulse = 6.6120e-06 #85600, 2026-10-09
```

**Refused** (nothing written, reason printed): no such line, or more than one ("ambiguous"); not a plain single-line literal assignment; the key is assigned outside `__init__` in any class of the MRO (a derived key); class source unreadable; NaN; a failed analysis; a `<file>.kcal-backup` left from an earlier failure.

**Safety:** under `<file>.lock`; the file is read once and edited from those bytes; the original is copied to `<file>.kcal-backup`; new bytes go in by temp file + replace only if the file still holds the parsed bytes; encoding and newlines kept. Then modules are reloaded, params classes instantiated, `compute_derived()` run, and the attribute must equal the written literal exactly. On any failure the original bytes are restored.

**Never written back:** constants inside `kexp/calibrations/*.py`, derived keys (assigned in a `compute_*` method or anywhere outside `__init__`), scanned keys, anything flagged.
</details>

<details>
<summary><b>Reference: the rabi_pi_time analysis and why it is unweighted</b></summary>

`kexp/analysis/calibrations/rabi_pi_time.py` fits the Rabi flop of a 1-D pulse-length scan with `waxa.analysis.rabi.fit_rabi` and returns `pi / omega = 1 / (2 f_Rabi)`.

- It is the **rate** π time: the machine's models subtract the turn-on (`t_raman_pulse_offset`) themselves, so `t_raman_pi_pulse` must not include it. The commanded π time (dead time included) is kept in the record, never written.
- The uncertainty is the fit's covariance. With none finite, `unc` is None and the result is flagged. Shots with a non-finite pulse length or signal are left out and counted; nothing else is.
- Options: `signal` (attribute path on `ad`, default `atom_number`), `xvar`, `model` (default `auto`: decay envelope by AICc), `noise`.
- **`noise="unweighted"` is the default here.** waxa's `fit_rabi` keeps its own default (`noise="auto"`) for other callers.

Why: coverage study on synthetic flops with a known π time (`k-exp/tests/coverage_study_rabi_pi_time.py`, 2026-10-09, 300 seeds per case). An honest error bar has pull std ≈ 1, ~68 % of pulls within 1σ, ~95 % within 2σ.
- **`auto` understates the error** in 5 of 6 cases with repeats (pull std 1.20-1.42, 49-60 % within 1σ). It is calibrated only for 10 repeats of additive noise (1.06); with no repeats it equals the unweighted fit.
- **`pooled` and `unweighted`** are calibrated in every case (pull std 0.87-1.04). `pooled` fails outright without repeats, so `unweighted` is the default.
- Bias is small: abs(bias) ≤ 0.16 % for pooled/unweighted (rms 0.24-1.6 %); `auto` reaches −0.204 % (rms up to 1.9 %).
- The study is synthetic: it shows how honest the error bar is for these noise models, not the real machine's noise.
</details>

<details>
<summary><b>Reference: integrity rules, not yet built, code map</b></summary>

**Integrity**
- A flagged result is never applied, by anyone; no override.
- The ledger is append only; the run file's `calibration_emitted` is only appended to, only on a `run_complete` file.
- Incomplete, aborted or dead runs get no in-run result. Analysed later with `kcal emit`, an incomplete run is flagged `run_incomplete` and can't be applied.
- No uncertainty is made up; every excluded shot is counted with its reason.
- The run's own value is the baseline: if the params file was edited during the run (or the run set the key itself), the result is flagged `file_changed`.
- Every write-back is reversible (`kcal revert <key>`).

**Not built yet (as of 2026-10-09)**
- Refreshing a waiting run's params at its start ("refresh at GO") and the extra host-to-kernel params sync at the top of `init_kernel`.
- The experiment telling the queue at INIT_RUN which keys it calibrates (the queue instead reads the `calibrates(...)` calls from the source at submit, with `ast`).
- Policy thresholds (table empty until the lab sets them).

**Who declares one today (checked 2026-12-12)**
- Only the in-situ line-loss scans in `HF_experiments/feedback/calibrations/` (`insitu_line_loss_L1.py` has `DECLARE_CALIBRATIONS = True`; `_L0`, `_L0_BENCH`, `_C1_TOPUP` have it `False`). They declare `frequency_detuned_hf_f1m1` and `frequency_detuned_hf_f2m2` with analysis `imaging_line_tof` and **`write_back=False`**: the result goes to the ledger only and is applied by hand with `kcal apply`.
- **No experiment writes a number into the params file by itself.** `rabi_pi_time` is registered and tested (`k-exp/tests/test_calibration_rabi_pi_time.py`) but no experiment declares it yet: the `t_raman_pulse` example in section 1 is what you would add.
- The queue already reads each job's `self.calibrates('<key>', ...)` keys from its source at submit (`kq` shows "calibrates (declared in the file)").

**Code map**

| Piece | File |
|---|---|
| Package overview and usage | `wax/waxx-src/waxx/calibration/__init__.py` |
| CalResult and flag rules | `wax/waxx-src/waxx/calibration/record.py` |
| End-of-run pipeline | `wax/waxx-src/waxx/calibration/emit.py` |
| Digits and format | `wax/waxx-src/waxx/calibration/precision.py` |
| Find / apply / revert | `wax/waxx-src/waxx/calibration/writeback.py` |
| Ledger | `wax/waxx-src/waxx/calibration/ledger.py` |
| Policy loader | `wax/waxx-src/waxx/calibration/policy.py` |
| `kcal` | `wax/waxx-src/waxx/calibration/cli.py` |
| `Expt.calibrates` / `emit_calibration` | `wax/waxx-src/waxx/base/expt.py` |
| K machine config | `k-exp/kexp/config/calibration.py` |
| Policy table | `k-exp/kexp/calibrations/writeback_policy.py` |
| Analyses | `k-exp/kexp/analysis/calibrations/` |
</details>
