# Calibrations

How to re-measure the numbers the experiment depends on, most important first.

**Writing a number in:** comment out the old line, don't delete it, and tag the new one with its run
id and the date. Some experiments do this for you; see
[Calibration write-back](Calibration-write-back-(waxx.calibration)).

```python
# self.t_raman_pi_pulse = 9.600e-06 #96086, 2026-11-21
self.t_raman_pi_pulse = 9.947e-06 #96378, 2026-11-21
```

Experiment paths below are relative to `k-exp/kexp/experiments/`. Unless a section says otherwise,
the numbers go in `k-exp/kexp/config/expt_params.py`, and the feedback numbers go in
`HF_experiments/feedback/expt_params_feedback.py`.

1. [Raman resonance (Ramsey)](#1-raman-resonance-ramsey)
2. [Raman π time (Rabi)](#2-raman-π-time-rabi)
3. [Light shift (Ramsey)](#3-light-shift-ramsey)
4. [Light shift per APD signal](#4-light-shift-per-apd-signal)
5. [APD levels for spin up and spin down](#5-apd-levels-for-spin-up-and-spin-down)
6. [Imaging beat lock](#6-imaging-beat-lock)
7. [Other calibrations](#other-calibrations)

---

## Before any calibration

A calibration taken while the machine is off is worse than none.

- [ ] **The BEC is normal.** Atom number and TOF look like the last good day.
- [ ] **The Raman lock is steady.** Over the last 20 shots, `frequency_detuned_raman` has no jump
      bigger than 35 MHz and an SD under 30 MHz.
- [ ] **The imaging beat lock is locked.**
- [ ] **Go in order after a Raman relock:** first the resonance (1), then the π time (2), then the rest.
      Everything after them uses π and π/2 pulses. If those are stale, the contrast drops and you get
      a phase offset that looks like a light shift.

---

## 1. Raman resonance (Ramsey)

The Raman frequency that matches the atoms' spin transition.

**Sets:** `frequency_raman_transition`.
**Run:** `HF_experiments/feedback/calibrations/check_transition_frequency.py`: Raman frequency
±2 kHz (9 points) at five Ramsey gaps from 10 to 500 µs.
**Analyse:** no shared analysis function yet.

- The fringe repeats every 1/gap (2 kHz at 500 µs). The short gaps tell you which fringe is the right
  one, and the long gap sets the precision.
- The centres from different gaps have disagreed by about 150 Hz. Report that spread, not only the
  fit error.
- Note the Raman lock frequency next to the value.

---

## 2. Raman π time (Rabi)

How long a Raman pulse takes to flip every atom.

**Sets:** `t_raman_pi_pulse`.
**Run:** `HF_experiments/feedback/calibrations/check_rabi_frequency.py`: pulse length 0–34 µs,
imaged on the Andor (`check_rabi_frequency_apd.py` reads the APD instead).
**Analyse:** add `self.calibrates('t_raman_pi_pulse', analysis='rabi_pi_time', write_back=True)` to
`prepare()` and it writes the number in itself. By hand: `waxa.plotting.rabi_oscillation(ad)` returns
`(t_pi, popt)`.

- **Always write it in**, together with the resonance measured alongside it. A π time that only
  lives in a run file leaves every other experiment on the old one.
- t_π = 1/(2f), where f is the fitted Rabi frequency.
- The Rabi rate changes from run to run (cause unknown). Redo it after every relock.
- Use the same painting ramp-off and hold as the experiment the number is for.

---

## 3. Light shift (Ramsey)

The light shift from one imaging pulse at one amp and pulse length, measured on the atoms as the
phase jump of a Ramsey fringe.

**Sets:** `frequency_lightshift` (Hz, feedback params).
**Run:** `HF_experiments/feedback/calibrations/check_lightshift.py`: a 5 µs imaging pulse in the
Ramsey gap, second-pulse phase 0–2.5π (21 points). **First un-comment
`self.xvar('with_imaging', [0, 1])`** so the run measures its own light-off fringe. Without it, the
analysis has to assume where that fringe is, and any error there shifts every result.

```python
from waxa import atomdata
from waxa.analysis.lightshift.ramsey_phase import ramsey_light_shift
ls = ramsey_light_shift(atomdata(RUN, roi_id='auto', lite=False))
print(ls.config_line())   # the line to paste in
```

The answer is only known modulo 1/(pulse length): 200 kHz for a 5 µs pulse.

---

## 4. Light shift per APD signal

The imaging servo holds the light shift steady by reading the imaging light on the APD. This number
converts the APD signal rate (V/s) into a light shift (Hz).

**Sets:** `slope_imaging_lightshift_per_v_per_t` (Hz per V/s), and for dispersive runs
`factor_imaging_lightshift_dispersive_spot` ([below](#dispersive-phase-spot-factor)).
**Takes:** about 30 min: APD run (no atoms), Ramsey run (BEC), APD run again.
**Files:** `calibration/lightshift_apd/`; analysis in `kexp.analysis.calibrations.lightshift_apd`.

### Check first
- [ ] The resonance and π time in `expt_params.py` are today's. The run reads them from there, and
      the analysis prints `DIFFERENT` if they don't match.
- [ ] **The APD is plugged in:** about −0.1 V in the dark. **−10.24 V means unplugged.**
- [ ] The imaging fiber is coupled into the PID photodiode (normal power at amp 0.2).
- [ ] The Andor is on and cold.
- [ ] **The SLM is flat.** The APD runs don't set the SLM, so they measure with whatever the
      previous run left on it. The slope is defined for a flat SLM.

### Steps
1. `apd_v_per_t_vs_amp.py`: about 4 min, no atoms. The APD stage moves in by itself. Run id **A**.
2. `lightshift_vs_amp.py`: about 20 min on the BEC. Run id **L**.
3. `apd_v_per_t_vs_amp.py` again: run id **B**. Submit 2 and 3 together so nothing gets in between:
   ```
   kq submit <light-shift file>          -> job id J
   kq submit <apd file> --depends-on J
   ```
4. `python -m kexp.analysis.calibrations.lightshift_apd.cal A L B --out <your folder>`
5. Write the slope in, tagged with run **L**.

**Good result:** no `DIFFERENT`, every fringe fit `ok True`, the APD reading moved by no more than a
few % between A and B (much more: redo), and the free intercept is within 2σ of zero. The number is
the line `slope through origin: S = ... +/- ...`.

<details>
<summary>How the number is made, and known limits</summary>

- **APD runs** (amps 0.1 / 0.2 / 0.4 × windows 50 / 100 / 150 µs): light-minus-dark rate, a line
  against amp per window, read off at 100 µs. A and B are averaged; half their difference goes into
  the error as drift.
- **Ramsey run** (the same amps, 21 phases, light on/off): one light shift per amp, from
  `waxa.analysis.lightshift.ramsey_phase.ramsey_light_shift`.
- **Slope:** light shift against APD rate, a weighted line through zero with errors on both axes. A
  free-intercept fit checks the zero.
- The fit uses the measured APD rate, not the amp setting, because the rate is not proportional to amp:
  the light reaches zero at amp ≈ 0.03.
- A 5 µs pulse gives ±5–8 kHz per point. Nothing corrects for the light's turn-on and turn-off: a
  300 ns offset is 6 % of a 5 µs pulse but 0.3 % of a 100 µs APD window.
- `lightshift_multipulse.py` (20 µs of light in a 30 µs gap, as 1 × 20 µs or 8 × 2.5 µs) halves the
  error but does not resolve the turn-on offset: at amp 0.4, 20 µs of light leaves almost no fringe.
  The next version should give about the same light dose at every amp.
- **Broken, don't use:** `JP/imaging_apd_v_per_t_vs_amp.py` (calls a removed
  `measure_integrated_v(..., reset=True)` and leaves the APD stage wherever it was).
</details>

### Dispersive phase spot factor

Dispersive runs (APD readout, `FeedbackExpt`) put a phase spot on the SLM in front of the APD
(`dimension_slm_mask`, `phase_slm_mask`), which changes the APD signal for the same light at the
atoms. `factor_imaging_lightshift_dispersive_spot` multiplies the slope in every light-shift ↔ APD
conversion (servo target, integration window, read-back).

- `Base` applies it by imaging type, as `setup_slm` picks the mask: `DISPERSIVE` gets the factor,
  everything else 1 (`imaging.lightshift_slope_factor`). A dispersive run that leaves the SLM flat
  still gets the factor, which is wrong for that run.
- **Measure it** with the check below and the factor set to 1: factor = light shift on the atoms /
  the servo's read-back. Redo it when the spot's size, phase or position changes, or after a new
  slope.
- The spot alone cuts the no-atom APD signal to about 0.88, which explains a factor of about 1.14.
  **The rest of the measured factor is not explained yet.** The full measured factor is the one in use.
- The MOT background on the APD cancels: the servo subtracts a dark read taken a few ms earlier.

### Check: light shift at a servo target

`calibration/lightshift_apd/lightshift_ramsey_apd_servo.py`, about 12 min on the BEC, dispersive
setup. The servo sets the imaging power for `F_LS_TARGET` before the atoms are made. After a 300 ms
hold comes a Ramsey sequence with a 5 µs imaging pulse and 21 phases, then 5 APD reads at the HF
midpoint. Keep `MEASURE_REFERENCE = True`. Borrowing the no-light phase from an earlier run is only
right if the resonance hasn't moved, and 1 kHz of resonance error reads as about 3 kHz of light shift.

```
python -m kexp.analysis.calibrations.lightshift_apd.ramsey_apd RUN [--ref-run REF] --out <folder>
```

**Good result:** every fit `fit ok True`, 0 servo shots above threshold, `measured/target` = 1 within
its error (otherwise the factor or the slope is off). Read 1 is the number, and it goes in
`frequency_lightshift` (feedback params). Say in the tag if the no-light phase was borrowed.

---

## 5. APD levels for spin up and spin down

What the APD reads with every atom up and with every atom down. Feedback uses these levels to turn
an APD reading into a spin fraction.

**Sets:** `v_apd_all_up`, `v_apd_all_down` (feedback params).
**Run:** `HF_experiments/feedback/calibrations/apd_voltage_vs_state_2.py`, APD stage in, 5 reads per
shot. The short version is 0, π/2 and π with 10 repeats each.
**Analyse:** `python -m kexp.analysis.apd_state_mapping RUN [RUN ...] --out <folder>` prints the block
to paste in (levels, `feedback_measurement_midpoint_fraction`, `n_photons_per_shot`,
`std_n_photons_per_shot`). `--skip-first-pulse` drops read 1, and `--no-scope` skips the PD trace.

- With the stage in, the Andor can't see the atoms.
- Read 1 is worse than the others. Report each read separately.
- The up/down gap drifts (cause unknown). Redo it when the levels move by more than 5 mV.
- The SLM mask must be written every shot. Written once at the start, the gap collapses within
  minutes.

---

## 6. Imaging beat lock

A detuning change makes the beat lock pull the laser to a new frequency. A voltage kick sent at the
same moment (the feed-forward) gets it there much faster. Two numbers, both in
`k-exp/kexp/calibrations/beatlock.py`:

| Part | Measures | Sets | Takes |
|---|---|---|---|
| A | feed-forward map: laser voltage vs beat frequency (a line) | `beatlock_ff_v_per_hz`, `beatlock_ff_v0`, `beatlock_ff_cal_run_id`, by itself | 3 min, no atoms |
| B | (optional) the kick's sign | `BEATLOCK_FF_POLARITY`, by hand | 2 min, no atoms |
| C | jump time: when the atoms see the new detuning | `beatlock_settle_t0`, `beatlock_settle_s_per_hz`, `beatlock_settle_cal_runs` | 25 min, HF BEC |

**Redo A** after anything that changes how the laser tunes (its current or temperature, a mode hop,
the D2-135 gains, N or gain sign), **B** after a cable or the D2-135 was touched, and **C** after A or
when HF images right after a detuning change look weak. Files are in `calibration/`.

### Check first
- [ ] D2-135 LASER STATE on LOCK. A servo reading **flat at −10.24 V** means the lock is off or railed.
- [ ] Cables: D2-135 SERVO OUT → Sampler ch 5 (`sampler.img_beatlock_servo`); Zotino DAC ch 13
      (`dac.img_beatlock_feed_forward`) → D2-135 FEED FORWARD INPUT.
- [ ] `expt_params.py` matches the front panel: `beatlock_sign = -1` (GAIN SIGN, and the same as
      `BEATLOCK_FF_SIGN` in `beatlock.py`), `N_offset_lock_reference_multiplier = 8`,
      `frequency_minimum_offset_beatlock = 250.e6`.
- [ ] Imaging AOM defaults unchanged in `config/dds_id.py` (`imaging` 350 MHz, `imaging_x_switch`
      100 MHz). Part C uses them to turn detunings into beat frequencies.
- [ ] For C: `frequency_detuned_hf_f1m1` is today's HF resonance, and the Andor is on and cold.

### Part A: map
Run `beatlock_feed_forward_map.py` (0.25 → 3.2 GHz and back, three times, feed-forward 0 / ±0.25 V).
The analysis runs at the end and prints `[beatlock ff cal] run …`. **Good result:** `0 excluded`
(`servo read at or beyond the rail` means the lock wasn't engaged), `servo span` about 3 V,
`residual rms` a few tens of mV, hysteresis rms ≲ 25 mV, and `written to …beatlock.py`.
`FLAGGED -- not written back` changes nothing and says why. By hand:

```python
from kexp.analysis.beatlock_feed_forward import calibrate_run, plot_beatlock_ff_cal
plot_beatlock_ff_cal(calibrate_run(RUN_ID, write_back=True))   # False to only look
```

### Part B: kick sign
Run `beatlock_feed_forward_jump_test.py`, then:

```python
from waxa import atomdata
from kexp.analysis.beatlock_feed_forward import jump_response, plot_jump_response
plot_jump_response(jump_response(atomdata(RUN_ID, roi_id=None, lite=False, ignore_images=True)))
```

With "feed-forward from map", the servo reading should jump within about 20 µs, in the direction
the "held at 0" curve ends up going. If it jumps the other way, flip `BEATLOCK_FF_POLARITY` and
repeat. Examples: 96787 has the wrong sign, 96791 the right one.

### Part C: jump time on atoms
Run `beatlock_feed_forward_atom_jump.py`: jumps onto the f1m1 line from 100, 500 and 1450 MHz red,
imaged at 14 delays from 5 µs to 1 ms, with and without the kick (336 shots).

```python
from kexp.analysis.beatlock_settle import calibrate_runs, plot_settle
plot_settle(calibrate_runs([RUN_ID], write_back=True))   # add earlier run ids to combine
```

**Good result:** every `mode 1` line has a `t_on` (not `never stays on within the grid`, which means
longer than 1 ms; and not `at the first delay` except for 100 MHz), a fit line `t0 = … us, k = … us/GHz`,
`written to …beatlock.py`, and every jump in the plot's left panel rising from 0 to 1. The fit can
come out up to 30 µs short at 0.5–1 GHz, which is what `margin` is for.

**Check it loaded:**
```
python -c "import kexp.calibrations.beatlock as b; print(b.beatlock_ff_cal_run_id, b.beatlock_feed_forward_v(1.7e9), b.beatlock_settle_cal_runs, b.beatlock_settle_time(1.e9))"
```
Expect the new run ids, about −0.6 V at 1.7 GHz, and about 2e-4 s for a 1 GHz jump.

### Using it
```python
self.imaging.step_detuning(det)                  # change the detuning and wait the jump time
self.imaging.step_detuning(det, margin=50.e-6)   # ... plus 50 us
self.set_imaging_detuning(det)                   # change it without waiting
t = self.imaging.settle_time_to(det)             # jump time only, changes nothing
```
The jump time counts from the last detuning set in this kernel; before the first change it assumes
the full 3 GHz. It can't see changes made another way (e.g. a reset of all DDS to defaults).

<details>
<summary>Background</summary>

- The D2-135 adds FEED FORWARD INPUT to its servo output. Once settled, the lock cancels the kick,
  so the servo reading doesn't show it.
- The kick reaches the laser inverted (`BEATLOCK_FF_POLARITY = -1`). The drive reaches its new level
  in about 15 µs, but the lock rings for another 0.3–0.6 ms, so the manual's "under 100 µs" isn't
  reached for GHz jumps.
- The map is about 1 V per GHz. A straight line is off from the measured curve by ≤ 43 mV over the
  full range, less than the servo's own up/down difference, and worth ≤ ~10 µs of jump time.
- The D2-135 is specified only to 1.92 GHz at N = 8, but the lock holds over 0.25–3.2 GHz. The f1m1
  line sits at about 1.70 GHz of beat frequency, so the biggest jump onto it is about 1.5 GHz.
- The atom analysis subtracts the **mean** OD of a ring around the cloud. OD is clipped at 0, so a
  median or a plain box sum leaves a positive floor.
</details>

---

## Other calibrations

Not written up yet. Add a section when you write one.

| Calibration | Run | Sets |
|---|---|---|
| HF imaging resonance / midpoint detuning | `calibration/calibrate_hf_imaging.py`, `HF_experiments/feedback/calibrations/midpoint_detuning_optimize.py` | imaging detunings |
| Tweezer PID2 vs PID1 | `calibration/tweezer_pid2_vs_pid1.py` | `kexp/calibrations/tweezer.py` |
| Coil current → field | `calibration/measure_i_transducer_per_i_supply.py`; Raman lines | `kexp/calibrations/magnets.py` |
| Camera magnification | `calibration/basler_magnification.py` | pixel size at the atoms |
| SLM spot positions | `kexp/calibrations/SLM_spot_finder/` | SLM spot calibration |
| Raman lock check / relock | wavemeter, `relock_fp_multi.py` | the lock point (a check, not a stored number) |
