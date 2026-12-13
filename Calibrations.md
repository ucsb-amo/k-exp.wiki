# Calibrations

How to re-measure the numbers the experiment depends on, in run order. **Do the checklist below first: a calibration taken while the machine is off is worse than none. After a Raman relock, go 1 -> 2 -> rest.**

- Terms: **Raman** = the two-photon laser transition between the qubit states |1,-1> and |1,0> (the pair feedback and Ramsey use); **Ramsey** = two π/2 pulses with a gap between them (measures a frequency or phase); **Rabi** = scan the pulse length (measures the pulse time); **π pulse** = the pulse that flips the atom fully; **APD** = avalanche photodiode (fast light detector); **HF** = high field (about 520 G).
- Experiment paths are relative to `k-exp/kexp/experiments/`.
- Numbers go in `k-exp/kexp/config/expt_params.py`; feedback numbers in `HF_experiments/feedback/expt_params_feedback.py`.
- Writing a number in: comment out the old line, tag the new one with run id and date. Some experiments do it for you ([write-back](Calibration-write-back-(waxx.calibration))).

```python
# self.t_raman_pi_pulse = 9.600e-06 #96086, 2026-11-21
self.t_raman_pi_pulse = 9.947e-06 #96378, 2026-11-21
```

## Before any calibration
- [ ] **The BEC is normal:** atom number and TOF look like the last good day.
- [ ] **The Raman lock is steady:** over the last 20 shots `frequency_detuned_raman` has no jump over 35 MHz and an SD under 30 MHz.
- [ ] **The imaging beat lock is locked.**
- [ ] ⚠️ Later steps use π and π/2 pulses; stale ones drop the contrast and fake a light-shift phase offset.

## 1. Raman resonance (Ramsey) -> `frequency_raman_transition`
- [ ] Run `HF_experiments/feedback/calibrations/check_transition_frequency.py`
- [ ] Fit the fringes (no shared analysis function yet); note the Raman lock frequency with the value
- [ ] ⚠️ Centres from different gaps have disagreed by about 150 Hz: report that spread

<details>
<summary><b>Details: resonance</b></summary>

- Scan: Raman frequency ±2 kHz (9 points) at five Ramsey gaps from 10 to 500 µs.
- The fringe repeats every 1/gap (2 kHz at 500 µs). Short gaps tell you which fringe is right; the long gap sets the precision.
</details>

## 2. Raman π time (Rabi) -> `t_raman_pi_pulse`
- [ ] Run `HF_experiments/feedback/calibrations/check_rabi_frequency.py` (reads the Andor camera; `check_rabi_frequency_apd.py` reads the APD)
- [ ] Analyse by hand: `t_pi, popt = waxa.plotting.rabi_oscillation(ad, rf_frequency_hz)` fits and plots it (`rf_frequency_hz` only goes in the plot title; for the APD file also pass `populations_array`). (`self.calibrates('t_raman_pi_pulse', analysis='rabi_pi_time', write_back=True)` in `prepare()` would write it in itself, but neither `check_rabi_frequency` file declares it yet: see [write-back](Calibration-write-back-(waxx.calibration)).)
- [ ] ⚠️ **Always write it in**, with the resonance measured alongside; otherwise every other experiment stays on the old one
- [ ] Redo after every relock (the Rabi rate changes run to run, cause unknown)

<details>
<summary><b>Details: π time</b></summary>

- Scan: pulse length 0-14 µs in 1 µs steps (the APD file: 0-50 µs, 20 points).
- t_π = 1/(2f), f = fitted Rabi frequency.
- Use the same painting ramp-off and hold as the experiment the number is for.
</details>

## 3. Light shift (Ramsey) -> `frequency_lightshift` (Hz, feedback params)
- [ ] **First un-comment `self.xvar('with_imaging', [0, 1])`** in `HF_experiments/feedback/calibrations/check_lightshift.py`, so the run measures its own light-off fringe
- [ ] Run it, then:

```python
from waxa import atomdata
from waxa.analysis.lightshift.ramsey_phase import ramsey_light_shift
ls = ramsey_light_shift(atomdata(RUN, roi_id='auto', lite=False))
print(ls.config_line())   # the line to paste in
```

<details>
<summary><b>Details: light shift</b></summary>

- Scan: 5 µs imaging pulse in the Ramsey gap, second-pulse phase 0-2.5π (21 points).
- Without the light-off fringe the analysis has to assume where it is, and any error there shifts every result.
- The answer is only known modulo 1/(pulse length): 200 kHz for a 5 µs pulse.
</details>

## 4. Light shift per APD signal -> `slope_imaging_lightshift_per_v_per_t`
The imaging servo reads the imaging light on the APD (avalanche photodiode). This converts the APD rate (V/s) to a light shift (Hz). Sets also `factor_imaging_lightshift_dispersive_spot` (below). About 30 min; files in `calibration/lightshift_apd/`.

- [ ] Resonance and π time in `expt_params.py` are today's (analysis prints `DIFFERENT` if not)
- [ ] **APD plugged in** (about −0.1 V dark; ⚠️ **−10.24 V = unplugged**); imaging fiber coupled into the PID photodiode; Andor on and cold
- [ ] **SLM flat** (the APD runs don't set it; the slope is defined for a flat SLM)
- [ ] `apd_v_per_t_vs_amp.py` (4 min, no atoms): run **A**
- [ ] `lightshift_vs_amp.py` (20 min, BEC): run **L**
- [ ] `apd_v_per_t_vs_amp.py` again: run **B**. Submit the last two together with the [run queue](Run-queue-(kq)-and-the-monitor-server) so B starts right after L:
  ```
  kq submit <light-shift file>          -> job id J
  kq submit <apd file> --depends-on J
  ```
- [ ] `python -m kexp.analysis.calibrations.lightshift_apd.cal A L B --out <your folder>`
- [ ] Write the slope in, tagged with run **L**
- **Good:** no `DIFFERENT`; every fringe fit `ok True`; APD moved by no more than a few % between A and B (much more: redo); free intercept within 2σ of zero. The number is the line `slope through origin: S = ... +/- ...`.

<details>
<summary><b>Details: how the number is made, limits, dispersive spot factor, servo check</b></summary>

**How it is made**
- **APD runs** (amps 0.1 / 0.2 / 0.4 × windows 50 / 100 / 150 µs): light-minus-dark rate, a line against amp per window, read off at 100 µs. A and B are averaged; half their difference goes into the error as drift.
- **Ramsey run** (same amps, 21 phases, light on/off): one light shift per amp, from `waxa.analysis.lightshift.ramsey_phase.ramsey_light_shift`.
- **Slope:** light shift against APD rate, weighted line through zero with errors on both axes; a free-intercept fit checks the zero.
- The fit uses the measured APD rate, not the amp setting: the rate isn't proportional to amp (light reaches zero at amp ≈ 0.03).

**Known limits**
- A 5 µs pulse gives ±5-8 kHz per point. Nothing corrects for the light's turn-on/off: a 300 ns offset is 6 % of a 5 µs pulse but 0.3 % of a 100 µs APD window.
- `lightshift_multipulse.py` (20 µs of light in a 30 µs gap, as 1 × 20 µs or 8 × 2.5 µs) halves the error but doesn't resolve the turn-on offset: at amp 0.4, 20 µs of light leaves almost no fringe. The next version should give about the same light dose at every amp.
- ⚠️ **Broken, don't use:** `JP/imaging_apd_v_per_t_vs_amp.py` (calls a removed `measure_integrated_v(..., reset=True)`, leaves the APD stage wherever it was).

### Dispersive phase spot factor
Dispersive runs (APD readout, `FeedbackExpt`) put a phase spot on the SLM in front of the APD (`dimension_slm_mask`, `phase_slm_mask`), changing the APD signal for the same light at the atoms. `factor_imaging_lightshift_dispersive_spot` multiplies the slope in every light-shift ↔ APD conversion (servo target, integration window, read-back).
- `Base` applies it by imaging type, as `setup_slm` picks the mask: `DISPERSIVE` gets the factor, everything else 1 (`imaging.lightshift_slope_factor`). ⚠️ A dispersive run that leaves the SLM flat still gets the factor, which is wrong for that run.
- **Measure it** with the check below and the factor set to 1: factor = light shift on the atoms / servo read-back. Redo when the spot's size, phase or position changes, or after a new slope.
- The spot alone cuts the no-atom APD signal to about 0.88, explaining a factor of about 1.14. **The rest of the measured factor is unexplained**; the full measured factor is the one in use.
- The MOT background on the APD cancels: the servo subtracts a dark read taken a few ms earlier.

### Check: light shift at a servo target
`calibration/lightshift_apd/lightshift_ramsey_apd_servo.py`, about 12 min on the BEC, dispersive setup.
- The servo sets the imaging power for `F_LS_TARGET` before the atoms are made. After a 300 ms hold: Ramsey with a 5 µs imaging pulse and 21 phases, then 5 APD reads at the HF midpoint.
- ⚠️ Keep `MEASURE_REFERENCE = True`. Borrowing the no-light phase from an earlier run is right only if the resonance hasn't moved: 1 kHz of resonance error reads as about 3 kHz of light shift.
- `python -m kexp.analysis.calibrations.lightshift_apd.ramsey_apd RUN [--ref-run REF] --out <folder>`
- **Good:** every fit `fit ok True`, 0 servo shots above threshold, `measured/target` = 1 within its error (otherwise factor or slope is off). Read 1 is the number and goes in `frequency_lightshift` (feedback params). Say in the tag if the no-light phase was borrowed.
</details>

## 5. APD levels for spin up / down -> `v_apd_all_up`, `v_apd_all_down` (feedback params)
What the APD reads with every atom up and every atom down; feedback turns a reading into a spin fraction with them.

- [ ] Run `HF_experiments/feedback/calibrations/apd_voltage_vs_state_2.py` (APD stage in, 5 reads per shot; short version: 0, π/2, π with 10 repeats each)
- [ ] `python -m kexp.analysis.apd_state_mapping RUN [RUN ...] --out <folder>` prints the block to paste in
- [ ] ⚠️ The SLM mask must be written every shot (written once, the gap collapses within minutes)
- [ ] Redo when the levels move by more than 5 mV (the up/down gap drifts, cause unknown)

<details>
<summary><b>Details: APD levels</b></summary>

- The printed block holds the levels, `feedback_measurement_midpoint_fraction`, `n_photons_per_shot`, `std_n_photons_per_shot`. `--skip-first-pulse` drops read 1; `--no-scope` skips the PD trace.
- With the stage in, the Andor can't see the atoms.
- Read 1 is worse than the others: report each read separately.
</details>

## 6. Imaging beat lock
When the detuning changes the beat lock pulls the laser to a new frequency; a voltage kick sent at the same moment (feed-forward) gets it there much faster. Two numbers, both in `k-exp/kexp/calibrations/beatlock.py`; files in `calibration/`. Using it in an experiment (`self.imaging.step_detuning(det)`): see the details below the checklist.

| Part | Measures | Sets | Takes | Redo after |
|---|---|---|---|---|
| A | feed-forward map: laser voltage vs beat frequency | `beatlock_ff_v_per_hz`, `beatlock_ff_v0`, `beatlock_ff_cal_run_id` (by itself) | 3 min, no atoms | anything that changes how the laser tunes (current, temperature, mode hop, D2-135 gains, N or gain sign) |
| B | (optional) the kick's sign | `BEATLOCK_FF_POLARITY` (by hand) | 2 min, no atoms | a cable or the D2-135 was touched |
| C | jump time: when the atoms see the new detuning | `beatlock_settle_t0`, `beatlock_settle_s_per_hz`, `beatlock_settle_cal_runs` | 25 min, HF BEC | after A, or when HF images right after a detuning change look weak |

> 📷 **Screenshot needed:** front panel of the D2-135 imaging beat-lock box with **LASER STATE** on LOCK, the **SERVO OUT** and **FEED FORWARD INPUT** connectors labelled and their cables attached (SERVO OUT to Sampler ch 5, FEED FORWARD INPUT from Zotino DAC ch 13).
> Save as `images/calibrations-beatlock-d2-135-front-panel.png` and replace this box with `![D2-135 beat-lock front panel, LASER STATE on LOCK, SERVO OUT and FEED FORWARD INPUT cabled](images/calibrations-beatlock-d2-135-front-panel.png)`.

- [ ] D2-135 LASER STATE on LOCK (⚠️ servo **flat at −10.24 V** = lock off or railed)
- [ ] Cables: D2-135 SERVO OUT → Sampler ch 5 (`sampler.img_beatlock_servo`); Zotino DAC ch 13 (`dac.img_beatlock_feed_forward`) → D2-135 FEED FORWARD INPUT
- [ ] `expt_params.py` matches the front panel: `beatlock_sign = -1` (= `BEATLOCK_FF_SIGN` in `beatlock.py`), `N_offset_lock_reference_multiplier = 8`, `frequency_minimum_offset_beatlock = 250.e6`
- [ ] Imaging AOM defaults unchanged in `config/dds_id.py` (`imaging` 350 MHz, `imaging_x_switch` 100 MHz); part C uses them
- [ ] For C: `frequency_detuned_hf_f1m1` is today's HF resonance; Andor on and cold
- [ ] **A:** run `beatlock_feed_forward_map.py`; good = `0 excluded`, `servo span` about 3 V, `residual rms` a few tens of mV, hysteresis rms ≲ 25 mV, `written to …beatlock.py`
- [ ] **B:** run `beatlock_feed_forward_jump_test.py`; with "feed-forward from map" the servo should jump within about 20 µs in the direction the "held at 0" curve ends up going; if opposite, flip `BEATLOCK_FF_POLARITY` and repeat
- [ ] **C:** run `beatlock_feed_forward_atom_jump.py`; good = every `mode 1` line has a `t_on`, a fit line `t0 = … us, k = … us/GHz`, `written to …beatlock.py`

<details>
<summary><b>Details: using it in an experiment, part A, B, C analysis, checks, background</b></summary>

## Using it in an experiment
```python
self.imaging.step_detuning(det)                  # change the detuning and wait the jump time
self.imaging.step_detuning(det, margin=50.e-6)   # ... plus 50 us
self.set_imaging_detuning(det)                   # change it without waiting
t = self.imaging.settle_time_to(det)             # jump time only, changes nothing
```
⚠️ The jump time counts from the last detuning set in this kernel (before the first change it assumes the full 3 GHz); it can't see changes made another way (e.g. a reset of all DDS (RF source boards) to defaults).

## Analysis and checks

**Part A.** `beatlock_feed_forward_map.py` scans 0.25 → 3.2 GHz and back, three times, feed-forward 0 / ±0.25 V. The analysis prints `[beatlock ff cal] run …`. `servo read at or beyond the rail` means the lock wasn't engaged. `FLAGGED -- not written back` changes nothing and says why. By hand:
```python
from kexp.analysis.beatlock_feed_forward import calibrate_run, plot_beatlock_ff_cal
plot_beatlock_ff_cal(calibrate_run(RUN_ID, write_back=True))   # False to only look
```

**Part B.** After the run:
```python
from waxa import atomdata
from kexp.analysis.beatlock_feed_forward import jump_response, plot_jump_response
plot_jump_response(jump_response(atomdata(RUN_ID, roi_id=None, lite=False, ignore_images=True)))
```
Examples: 96787 has the wrong sign, 96791 the right one.

**Part C.** Jumps onto the f1m1 line from 100, 500 and 1450 MHz red, imaged at 14 delays from 5 µs to 1 ms, with and without the kick (336 shots).
```python
from kexp.analysis.beatlock_settle import calibrate_runs, plot_settle
plot_settle(calibrate_runs([RUN_ID], write_back=True))   # add earlier run ids to combine
```
- Good also means: no `never stays on within the grid` (longer than 1 ms), no `at the first delay` except for 100 MHz, and every jump in the plot's left panel rising from 0 to 1.
- The fit can come out up to 30 µs short at 0.5-1 GHz; that is what `margin` is for.

**Check it loaded:**
```
python -c "import kexp.calibrations.beatlock as b; print(b.beatlock_ff_cal_run_id, b.beatlock_feed_forward_v(1.7e9), b.beatlock_settle_cal_runs, b.beatlock_settle_time(1.e9))"
```
Expect the new run ids, about −0.6 V at 1.7 GHz, and about 2e-4 s for a 1 GHz jump.

**Background**
- The D2-135 adds FEED FORWARD INPUT to its servo output. Once settled, the lock cancels the kick, so the servo reading doesn't show it.
- The kick reaches the laser inverted (`BEATLOCK_FF_POLARITY = -1`). The drive reaches its new level in about 15 µs, but the lock rings for another 0.3-0.6 ms, so the manual's "under 100 µs" isn't reached for GHz jumps.
- The map is about 1 V per GHz. A straight line is off from the measured curve by ≤ 43 mV over the full range, less than the servo's own up/down difference, worth ≤ ~10 µs of jump time.
- The D2-135 is specified only to 1.92 GHz at N = 8, but the lock holds over 0.25-3.2 GHz. The f1m1 line sits at about 1.70 GHz of beat frequency, so the biggest jump onto it is about 1.5 GHz.
- The atom analysis subtracts the **mean** OD of a ring around the cloud. OD is clipped at 0, so a median or a plain box sum leaves a positive floor.
</details>

## Other calibrations
Not written up yet. Add a section when you write one.

<details>
<summary><b>List: what exists and what it sets</b></summary>

| Calibration | Run | Sets |
|---|---|---|
| HF imaging resonance / midpoint detuning | `calibration/calibrate_hf_imaging.py`, `HF_experiments/feedback/calibrations/midpoint_detuning_optimize.py` | imaging detunings |
| Tweezer PID2 vs PID1 | `calibration/tweezer_pid2_vs_pid1.py` | `kexp/calibrations/tweezer.py` |
| Coil current → field | `calibration/measure_i_transducer_per_i_supply.py`; Raman lines | `kexp/calibrations/magnets.py` |
| Camera magnification | `calibration/basler_magnification.py` | pixel size at the atoms |
| SLM spot positions | `kexp/calibrations/SLM_spot_finder/` | SLM spot calibration |
| Raman lock check / relock | wavemeter, `relock_fp_multi.py` | the lock point (a check, not a stored number) |

</details>
