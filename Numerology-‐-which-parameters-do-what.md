# Numerology — which parameters do what

We have ~200 parameters in `ExptParams` (`kexp/config/expt_params.py`) controlling timings, beam powers, detunings, fields, etc. To scan something, you mostly just need to know the *name* of the param that controls the part of the sequence you want to vary.

The ground truth is always the source. Two ways to find a param:

1. **F12 into the stage.** Put your cursor on a cooling/imaging method in your experiment (`self.gm(...)`, `self.mot(...)`, `self.abs_image()`) and hit F12 ("go to definition"). Read which `self.p.*` it uses. Those are exactly the knobs for that stage.
2. **Read `expt_params.py`.** It's grouped by experiment stage with comment headers (`#MOT`, `#D2 CMOT`, `#GM`, `# mag trap`, `# ODT`, `#1064 tweezer`, …).

This page is the shortcut: once you learn the naming pattern, you can usually *guess* the param name without looking.

## Decode a parameter name

Param names are built from pieces, in roughly this order: **`<quantity>_<beam>_<stage>`**.

**Quantity** (the prefix — see [Unit conventions](https://github.com/ucsb-amo/k-exp/wiki/Unit-conventions-and-parameter-naming) for units):

| Prefix | Quantity | Unit |
|---|---|---|
| `t_` | time / duration | seconds |
| `detune_` | detuning | linewidths (Γ) |
| `frequency_`, `f_` | absolute frequency | Hz |
| `amp_` | DDS amplitude | 0–1 |
| `pfrac_` | power fraction (photodiode setpoint as fraction) | 0–1 |
| `v_` | voltage (DAC / shim / setpoint) | volts |
| `i_` | current (coils) | amperes |
| `n_` | integer count (e.g. ramp steps) | — |

**Beam** (which light):

| Token | Beam |
|---|---|
| `d1` / `d2` | D1 line / D2 line |
| `c` / `r` | cooling / repump |
| `h` / `v` | horizontal / vertical (2D MOT) |
| `push` | push beam |
| `imaging` | imaging beam |

**Stage** (where in the sequence):

| Token | Stage |
|---|---|
| `2dmot` | 2D MOT |
| `mot` | 3D MOT |
| `d2cmot` / `d1cmot` | D2 / D1 compressed MOT |
| `gm` | gray molasses |
| `magtrap` | magnetic trap |
| `op` | optical pumping |
| `lightsheet` | ODT / light sheet |
| `tweezer` | tweezers |

So `detune_d2_c_mot` reads as "detuning, D2 cooling beam, in the 3D MOT stage" (in Γ). `amp_d2h_r_2dmot` is "amplitude, D2 horizontal repump, in the 2D MOT". `i_magtrap_ramp_end` is "current, mag-trap ramp endpoint" (amps).

## By stage (representative knobs)

Each stage has a **timing** knob (`t_...`), and beam knobs (`detune_/amp_/pfrac_`) per beam. A few of the most-scanned:

- **2D MOT** — `t_2D_mot_load_delay`; `detune_d2{h,v}_{c,r}_2dmot`, `amp_d2{h,v}_{c,r}_2dmot`; `amp_push`, `detune_push`.
- **3D MOT** — `t_mot_load`, `i_mot`; `detune_d2_{c,r}_mot`, `amp_d2_{c,r}_mot`; `detune_d1_{c,r}_mot`.
- **Compressed MOT (D2 then D1)** — `i_cmot`; `detune_d2_{c,r}_d2cmot`, `amp_d2_{c,r}_d2cmot`; the D1 CMOT does a detuning sweep: `detune_d1_c_sweep_d1cmot_start`/`_end`, `n_d1cmot_detuning_sweep_steps`.
- **Gray molasses** — `detune_d1_{c,r}_gm`, `pfrac_d1_{c,r}_gm`; the ramp: `pfrac_{c,r}_gmramp_end`, `n_gmramp_steps`.
- **Magnetic trap** — `i_magtrap_init`, `i_magtrap_ramp_end`, `t_magtrap_ramp`; shim voltages `v_{x,y,z}shim_current[_magtrap]`.
- **Optical pumping** — the `op` params.
- **ODT / light sheet** — `amp_lightsheet`, `frequency_ao_lightsheet`, `v_pd_lightsheet*`.
- **Tweezers** — the `*_tweezer*` params (positions, paint amplitudes, powers, move steps).
- **Imaging** — `frequency_detuned_imaging` (absolute Hz!), `amp_imaging`, `t_tof`, `imaging_state`.

> Reminder: `detune_*` is in linewidths (Γ), but `frequency_detuned_*` is an absolute frequency in **Hz**. Same idea, different unit, confusingly similar names.

## To scan one

Set it as an xvar in `prepare()`:

```python
self.xvar('detune_d2_c_mot', np.linspace(-20., -5., 8))   # scan MOT cooling detuning, in Γ
self.xvar('t_tof',           np.linspace(0.1, 2.0, 10)*1.e-3)  # time-of-flight, seconds
```

(See [Scan loop and parameter scanning](https://github.com/ucsb-amo/k-exp/wiki/Scan-loop-and-parameter-scanning).)
