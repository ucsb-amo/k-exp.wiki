# Numerology — which parameters do what

`ExptParams` (`kexp/config/expt_params.py`) holds several hundred parameters (timings, beam powers, detunings, fields). **To scan something you only need the name of the parameter that controls that part of the sequence.**

## 1. Finding a parameter

- [ ] **F12 into the stage:** put the cursor on `self.gm(...)`, `self.mot(...)`, `self.abs_image()` etc. and press F12. The `self.p.*` names it reads are its knobs.
- [ ] **Read `expt_params.py`:** it is grouped by stage with comment headers (`#MOT`, `#D2 CMOT`, `#GM`, `# mag trap`, `# ODT`, `#1064 tweezer`, ...).

## 2. Decoding a name

Names are built as **`<quantity>_<beam>_<stage>`**. Example: `detune_d2_c_mot` = detuning, D2 cooling beam, 3D MOT stage (in Γ).

**Quantity** (units: [Unit conventions](Unit-conventions-and-parameter-naming))

| Prefix | Quantity | Unit |
|---|---|---|
| `t_` | time / duration | seconds |
| `detune_` | detuning | linewidths (Γ) |
| `frequency_`, `f_` | absolute frequency | Hz |
| `amp_` | DDS amplitude | 0-1 |
| `pfrac_` | power fraction: fraction of the beam's maximum power (calibration turns it into the photodiode/VVA voltage `v_pd_*`) | 0-1 |
| `fraction_` | any other fraction | 0-1 |
| `v_` | voltage (DAC, shim, setpoint) | volts |
| `i_` | current (coils) | amperes |
| `n_` | integer count (e.g. ramp steps) | none |

**Beam**

| Token | Beam |
|---|---|
| `d1` / `d2` | D1 / D2 line |
| `c` / `r` | cooling / repump |
| `h` / `v` | horizontal / vertical (2D MOT) |
| `push` | push beam |
| `imaging` | imaging beam |

**Stage**

| Token | Stage |
|---|---|
| `2dmot` / `mot` | 2D MOT / 3D MOT (magneto-optical trap) |
| `d2cmot` / `d1cmot` | D2 / D1 compressed MOT |
| `gm` | gray molasses |
| `magtrap` | magnetic trap |
| `op` | optical pumping |
| `lightsheet` | ODT / light sheet |
| `tweezer` | tweezers |

More examples: `amp_d2h_r_2dmot` = amplitude, D2 horizontal repump, 2D MOT. `i_magtrap_ramp_end` = coil current at the end of the mag-trap ramp (A).

## 3. Most-scanned knobs by stage

Each stage has a timing knob (`t_...`) plus `detune_/amp_/pfrac_` per beam.

| Stage | Parameters |
|---|---|
| 2D MOT | `t_2D_mot_load_delay`; `detune_d2{h,v}_{c,r}_2dmot`, `amp_d2{h,v}_{c,r}_2dmot`; `amp_push`, `detune_push` |
| 3D MOT | `t_mot_load`, `i_mot`; `detune_d2_{c,r}_mot`, `amp_d2_{c,r}_mot`; `detune_d1_{c,r}_mot` |
| Compressed MOT (D2, then D1) | `i_cmot`; `detune_d2_{c,r}_d2cmot`, `amp_d2_{c,r}_d2cmot`; D1 detuning sweep: `detune_d1_c_sweep_d1cmot_start` / `_end`, `n_d1cmot_detuning_sweep_steps` |
| Gray molasses | `detune_d1_{c,r}_gm`, `pfrac_d1_{c,r}_gm`; ramp: `pfrac_{c,r}_gmramp_end`, `n_gmramp_steps` |
| Magnetic trap | `i_magtrap_init`, `i_magtrap_ramp_end`, `t_magtrap_ramp`; shims `v_{x,y,z}shim_current[_magtrap]` |
| Optical pumping (pumps atoms into one spin state) | the `*_op` parameters, e.g. `t_optical_pumping`, `detune_optical_pumping_op`, `amp_optical_pumping_op` |
| ODT / light sheet (optical dipole trap) | `t_lightsheet_load`, `t_lightsheet_rampup`, `t_lightsheet_hold`, `v_pd_lightsheet*` (beam power set points), `*_lightsheet_rampdown*` (evaporation ramps) |
| Tweezers | the `*_tweezer*` parameters (positions, paint amplitudes, powers, move steps) |
| Imaging | `frequency_detuned_imaging`, `t_imaging_pulse`, `t_tof`, `imaging_state`. Imaging exposure and amplitude are camera settings in `kexp/config/camera_id.py`, not `ExptParams` |

⚠️ `detune_*` is in Γ but `frequency_detuned_*` is absolute Hz.

## 4. Scanning one

```python
self.xvar('detune_d2_c_mot', np.linspace(-20., -5., 8))        # in Γ
self.xvar('t_tof', np.linspace(0.1, 2.0, 10)*1.e-3)            # seconds
```

- ⚠️ **A key that is not in `ExptParams` is not an error.** `xvar` silently adds it as a new parameter, so a misspelled name scans nothing and the run looks normal. Check the exact spelling in `expt_params.py`.
- To change a default for every run (not just scan it), edit `expt_params.py`; [Unit conventions](Unit-conventions-and-parameter-naming) has the tagging rule for calibrated values.

See [Scan loop and parameter scanning](Scan-loop-and-parameter-scanning).
