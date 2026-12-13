# Unit Conventions and Parameter Naming

**Every parameter is in SI base units, with no exceptions** (seconds, hertz, volts, amperes, meters, watts). The prefix of a parameter name tells you its quantity.

```python
delay(100)         # WRONG: 100 seconds, not 100 us
delay(100.e-6)     # right

self.dds.imaging.set_dds(frequency=110)      # WRONG: 110 Hz
self.dds.imaging.set_dds(frequency=110.e6)   # right: 110 MHz
```

## 1. Name prefixes

| Prefix | Quantity | Unit | Example |
|---|---|---|---|
| `t_` | Time | seconds | `t_tof = 20.e-3` |
| `frequency_`, `f_` | Absolute frequency | Hz | `frequency_detuned_imaging = 24.e6` |
| `detune_` | Detuning | linewidths (Γ), not Hz | `detune_d2_c_mot = -15.` |
| `v_` | Voltage (DAC output, photodiode set point) | volts | `v_pd_tweezer_1064 = 5.` |
| `i_` | Current | amperes | `i_magtrap_ramp_end = 100.` |
| `amp_` | DDS amplitude (the RF source boards) | fraction of full scale, 0-1 | `amp_d2h_c_2dmot = 0.188` |
| `pfrac_` | Power fraction: fraction of a beam's maximum power; calibration turns it into the VVA (power-control) voltage `v_pd_*` | 0-1 | `pfrac_d1_c_gm = 0.79` |
| `fraction_` | Any other fraction | 0-1 | `fraction_power_raman = 0.25` |
| `N_`, `n_` | Integer count | none | `N_repeats = 5`, `n_gmramp_steps = 100` |
| `idx_` | Array index (0-based); appears in analysis (`idx_pwa`), not in `ExptParams` | none | `idx_pwa = 0` |

- ⚠️ **`detune_*` is in Γ, but `frequency_detuned_*` (e.g. `frequency_detuned_imaging`) is an absolute frequency in Hz.** If it starts with `frequency_` it is Hz; if it starts with `detune_` it is Γ.
- Γ is the natural linewidth of the atomic transition: about 6 MHz (ordinary frequency, not angular) for K D1/D2, so `detune_ = -5.` is about -30 MHz.
- `pfrac_` is the same idea as `amp_` for beams whose power is set by the VVA/photodiode voltage rather than the DDS amplitude. `fraction_` is for any other 0-1 quantity.
- Negative detuning is red (below resonance). `detune_d2_c_mot = +2.` is blue-detuned and pushes atoms away.

## 2. Writing values

- Use explicit scientific notation: `100.e-6`, `80.e6`; not `0.0001` or `80000000`.
- Use floats for times (`t_step = 100.e-3`), not integer-looking values.
- Avoid ARTIQ's `us`, `MHz` helpers in `ExptParams`. They are fine inside kernel code (`delay(100 * us)`).
- Comment unusual values: `t_raman_pi = 12.7e-6   # 12.7 us pi pulse`.
- **Calibrated values in `ExptParams`:** comment out the old line (don't delete it) and tag the new one with run id and date, e.g. `self.t_raman_pi_pulse = 8.8237e-06 #76038, 2026-08-20`. The automatic write-back does the same: [Calibration write-back (waxx.calibration)](Calibration-write-back-(waxx.calibration)).
- **New `ExptParams` entries get an inline unit comment** (`self.t_pulse = 5.e-6  # us`); plot labels read it.

## 3. Pitfalls

- **Missing `e`:** `frequency = 100.06` is 100 Hz, not 100.06 MHz. Write `100.06e6`.
- **Amplitude is not power:** power goes as amplitude squared. `amp = 0.5` gives 25% power; `0.707` gives 50%.

## 4. Automatic plot labels

Analysis code (written by Jing-Wei; `waxa.units.detect_unit`) reads the `# unit` comment on the `ExptParams` line first, else the name prefix, picks an SI prefix from the magnitude, and labels the axis. Data stays in SI.

- Scanning `t_tof` from 1 to 20 ms plots as "t_tof (ms)" with values 1 to 20.
- Scanning `frequency_detuned_imaging` from -10e6 to 10e6 Hz plots as "(MHz)" with values -10 to 10.
- Prefixes used: μ, m, none, k, M, G.
