# Calibrations

How to re-measure the numbers the experiment depends on. Each section says what the number is,
what to check before you start, what to run, how to tell it worked, and where the number goes.

**When you write a number in,** comment out the old line instead of deleting it (a few old values
show how much things drift) and tag the new one with its run id and the date:

```python
# self.t_raman_pi_pulse = 9.600e-06 #96086, 2026-11-21
self.t_raman_pi_pulse = 9.947e-06 #96378, 2026-11-21
```

Some calibration experiments write their number in for you. See
[Calibration write-back](Calibration-write-back-(waxx.calibration)).

**Contents**
1. [Before any calibration](#before-any-calibration)
2. [Light shift per APD signal](#light-shift-per-apd-signal)
3. [Light shift (Ramsey)](#light-shift-ramsey) *(rough notes)*
4. [Raman π time](#raman-π-time) *(rough notes)*
5. [Raman resonance](#raman-resonance) *(rough notes)*
6. [APD voltage for spin up and spin down](#apd-voltage-for-spin-up-and-spin-down) *(rough notes)*
7. [Imaging beat lock: feed-forward and jump time](#imaging-beat-lock-feed-forward-and-jump-time)
8. [Other calibrations](#other-calibrations)

---

## Before any calibration

A calibration taken while the machine is off is worse than none. Check:

- [ ] **The BEC is normal.** Atom number and TOF look like the last good day.
- [ ] **The Raman lock is locked and steady.** Look at `frequency_detuned_raman` over the last 20
      shots: no jump bigger than 35 MHz, and a spread (SD) under 30 MHz.
- [ ] **The imaging beat lock is locked.**
- [ ] **Do them in order.** After a Raman relock, redo the [π time](#raman-π-time) and the
      [Raman resonance](#raman-resonance) first. The light-shift and APD calibrations use π and π/2
      pulses, so they need both to be current. If they are stale, you get lower contrast and a
      phase offset that looks like a light shift.

---

## Light shift per APD signal

**What it is.** The imaging light shifts the atoms' frequency (the light shift). The imaging servo
keeps that shift steady by reading the imaging light on the APD. This number converts what the APD
sees (signal rate, in V/s) into light shift (Hz).

**Sets:** `slope_imaging_lightshift_per_v_per_t` (Hz per V/s) in `k-exp/kexp/config/expt_params.py`.

**Takes:** about 30 minutes: an APD run with no atoms, a Ramsey run on the BEC, then the APD run again.

### Check first
- [ ] **The π time and Raman resonance in `expt_params.py` are today's** (`t_raman_pi_pulse`,
      `frequency_raman_transition`, measured after any relock). The light-shift run reads them from
      there. The analysis prints both at the top and says `DIFFERENT` if they don't match the run.
- [ ] Everything in [Before any calibration](#before-any-calibration).
- [ ] **The APD is plugged in.** In the dark it reads about −0.1 V. **−10.24 V means it is unplugged.**
- [ ] **The imaging fiber is coupled** into the PID photodiode (the power at amp 0.2 looks normal).
- [ ] **The Andor is on and cold.** The Ramsey run images on it.

### Steps
The files are in `k-exp/kexp/experiments/calibration/lightshift_apd/`.

1. **APD run.** Run `apd_v_per_t_vs_amp.py`. About 4 minutes, no atoms. The APD stage moves in by
   itself. Note the run id as **A**.
2. **Light-shift run.** Run `lightshift_vs_amp.py`. About 20 minutes on the BEC. Run id **L**.
3. **APD run again**, right after. Run `apd_v_per_t_vs_amp.py`. Run id **B**.

   Submit 2 and 3 together so no other run gets in between:
   ```
   kq submit <light-shift file>                   -> job id J
   kq submit <apd file> --depends-on J
   ```
4. **Analyse.** `python -m kexp.analysis.calibrations.lightshift_apd.cal A L B --out <your folder>`
5. **Write it in.** In `expt_params.py`, comment out the old
   `slope_imaging_lightshift_per_v_per_t` line, add the new one tagged with run **L** and the date,
   and update the run ids in the comment above it.
6. **Check it loaded:**
   `python -c "from kexp.config.expt_params import ExptParams; print(ExptParams().slope_imaging_lightshift_per_v_per_t)"`

### Did it work?
- The **CHECK FIRST** block at the top of the output has no `DIFFERENT`.
- Every fringe fit says `ok True`.
- The APD reading changed by no more than a few % between run A and run B. Much more: redo it.
- The **intercept** is within 2 error bars of zero.
- Your number is the line `slope through origin: S = ... +/- ...`.

<details>
<summary>What the files do</summary>

| Step | File | Shots |
|---|---|---|
| 1, 3 | `apd_v_per_t_vs_amp.py`: amps 0.1 / 0.2 / 0.4 × windows 50 / 100 / 150 µs × 40 | 360 |
| 2 | `lightshift_vs_amp.py`: amps 0.1 / 0.2 / 0.4 × 21 phases × light on/off × 2 | 252 |
| (test) | `lightshift_multipulse.py`: 30 µs gap with no light, 1 × 5 µs, 1 × 20 µs or 8 × 2.5 µs | 504 |

The analysis is in `kexp/analysis/calibrations/lightshift_apd/` (for now; `kexp.analysis` is due a
clean-up). `cal` gives the slope from the three runs, `read_apd` reads one APD run on its own, and
`multipulse` is the multi-pulse version being tested.

**Don't use these older files; they are broken:**
- `kexp/experiments/JP/imaging_apd_v_per_t_vs_amp.py` calls `measure_integrated_v(..., reset=True)`,
  which no longer exists, and leaves the APD stage wherever the last run put it.
- `feedback/calibrations/check_lightshift.py` scans only one imaging amp, and its light on/off
  reference is commented out.
</details>

<details>
<summary>How the analysis gets the number</summary>

- **APD runs:** the light-minus-dark signal per second for each amp and window, a straight line
  against amp for each window, then the 100 µs line read off at each light-shift amp. Runs A and B
  are averaged, and half their difference is added to the error for drift.
- **Light-shift run:** one light shift per amp, measured against the light-off fringe from the same
  run (`waxa.analysis.lightshift.ramsey_phase.ramsey_light_shift`).
- **Slope:** light shift against APD rate, a weighted straight line through zero with errors on both
  axes. A second fit with a free intercept checks that it really goes through zero.
- The APD rate is **not** proportional to the amp setting (the light reaches zero at amp ≈ 0.03), so
  the calibration is against the measured APD rate, not the amp.
</details>

<details>
<summary>Past values and open questions</summary>

| Date | Value (Hz per V/s) | Runs | Notes |
|---|---|---|---|
| 2026-08-20 | 2.993 | APD 75914, Ramsey 75913 | |
| 2026-11-23 | 1.898 ± 0.235 (12 %) | 96788 / 96789 / 96790 | 0.63 ± 0.08 of the August value; cause unknown |

The 2026-11-23 runs (96789, and 96795 onward) used copies of the files with the π time and
resonance typed in, kept in `C:\lab\skynet_log\outputs\2026-11-23_imaging_ls_servo\runs\`.

- The light pulse is only 5 µs, so each light shift has a large error (±5–8 kHz).
- Nothing corrects for the light's turn-on and turn-off. A 300 ns offset would bias a 5 µs pulse
  by 6 %, but a 100 µs APD window by only 0.3 %.
- **Being tested (2026-11-23):** `lightshift_multipulse.py` puts 20 µs of light in a 30 µs gap, as
  one pulse or as 8 pulses of 2.5 µs. It should give errors about 4× smaller and measure the
  turn-on offset. This page will be updated with the result.
- **Next time:** pick the servo's integration window for a **2 V** target (it is 1 V now), then
  re-check the servo threshold. At amp 0.2 that window is about 157 µs, over the current 150 µs
  limit (`t_apd_imaging_check_max`).
</details>

---

## Light shift (Ramsey)

*(rough notes, not yet a full procedure)*

**What it is.** The light shift from one imaging pulse (one amp, one pulse length), measured
directly on the atoms as a phase jump in a Ramsey fringe.

**Sets:** `frequency_lightshift` (Hz) in
`kexp/experiments/HF_experiments/feedback/expt_params_feedback.py`.

**Run:** `HF_experiments/feedback/calibrations/check_lightshift.py`: a Ramsey sequence with a 5 µs
imaging pulse in the gap, scanning the second pulse's phase from 0 to 2.5π (21 points).

**First,** turn on the light on/off reference by un-commenting `self.xvar('with_imaging', [0, 1])`.
Without it the analysis has to assume where the light-off fringe is, and any error there shifts
every result.

**Analyse:**
```python
from waxa import atomdata
from waxa.analysis.lightshift.ramsey_phase import ramsey_light_shift
ad = atomdata(RUN, roi_id='auto', lite=False)
ls = ramsey_light_shift(ad)
print(ls.config_line())   # the line to paste in
```

<details>
<summary>Notes</summary>

- The answer is only known up to multiples of 1/(pulse length): 200 kHz for a 5 µs pulse.
- Last value: 21.77 ± 2.2 kHz at amp 0.2, 5 µs (run 96380, 2026-11-21).
- Still to write: how long it takes, and when to redo it.
</details>

---

## Raman π time

*(rough notes, not yet a full procedure)*

**What it is.** How long a Raman pulse takes to flip every atom from one spin state to the other.

**Sets:** `t_raman_pi_pulse` in `k-exp/kexp/config/expt_params.py`.

**Run:** `HF_experiments/feedback/calibrations/check_rabi_frequency.py`: scans the Raman pulse
length from 0 to 34 µs and images on the Andor. (`check_rabi_frequency_apd.py` reads the APD instead.)

**Always write the new value in, together with the Raman resonance measured with it.** A π time
that only lives in a run file leaves every other experiment on the old one.

**Analyse:** the experiment can write the number in by itself if its `prepare()` has
`self.calibrates('t_raman_pi_pulse', analysis='rabi_pi_time', write_back=True)`. By hand,
`waxa.plotting.rabi_oscillation(ad)` returns `(t_pi, popt)`.

<details>
<summary>Notes</summary>

- The π time is 1/(2f), where f is the fitted Rabi frequency.
- The Rabi rate has been changing from run to run, cause unknown. Redo it after a relock and before
  the light-shift or APD calibrations.
- Recent runs use the 45 ms painting ramp-off and a 400 ms hold. Use the same settings as the
  experiment the number is for.
- Last value: 9.247 ± 0.091 µs (runs 96755 + 96756, 2026-11-23, after the Raman relock).
- Still to write: the settings for the 400 ms hold version.
</details>

---

## Raman resonance

*(rough notes, not yet a full procedure)*

**What it is.** The Raman frequency that exactly matches the atoms' spin transition, found with
Ramsey fringes.

**Sets:** `frequency_raman_transition` in `k-exp/kexp/config/expt_params.py`.

**Run:** `HF_experiments/feedback/calibrations/check_transition_frequency.py`: Raman frequency
±2 kHz (9 points) at five Ramsey gaps from 10 to 500 µs.

**Analyse:** there is no shared analysis function yet.

<details>
<summary>Notes</summary>

- The fringe repeats every 1/(gap): 2 kHz at 500 µs. The short gaps tell you which fringe is the
  right one; the long gap gives the precision.
- The centres found at different gaps have disagreed by about 150 Hz. Report that spread, not just
  the fit error.
- Write down the Raman lock frequency next to the value.
- Last value: 119.4636494 MHz ± 118 Hz (runs 96757 + 96758, 2026-11-23, 400 ms hold).
</details>

---

## APD voltage for spin up and spin down

*(rough notes, not yet a full procedure)*

**What it is.** What the APD reads when every atom is spin up, and when every atom is spin down.
The feedback uses these two levels to turn an APD reading into a spin fraction.

**Sets:** `v_apd_all_up` and `v_apd_all_down` in
`kexp/experiments/HF_experiments/feedback/expt_params_feedback.py`.

**Run:** `HF_experiments/feedback/calibrations/apd_voltage_vs_state_2.py`: Raman pulse from 0 to π
(7 points), 5 APD reads per shot, APD stage in. Lately we run a short version: 0, π/2 and π, 10
repeats each.

**Analyse:**
```
python -m kexp.analysis.apd_state_mapping RUN [RUN ...] --out <your folder>
```
It prints the block to paste in: `v_apd_all_up`, `v_apd_all_down`,
`feedback_measurement_midpoint_fraction`, `n_photons_per_shot`, `std_n_photons_per_shot`.
`--skip-first-pulse` leaves out read 1; `--no-scope` skips the photodiode scope trace.

<details>
<summary>Notes</summary>

- The APD stage must be in, and while it is in, the Andor can't see the atoms.
- The first read is worse than the rest. Report results for each read separately.
- The gap between the up and down levels drifts between calibrations, cause unknown. Redo it when
  the levels move by more than 5 mV.
- The SLM phase-dot mask must be written every shot. When it was written only at the start, the
  gap fell from 32 to 14 mV within minutes.
- Last values: −0.13976 / −0.18541 V (run 96298, 2026-11-21).
</details>

---

## Imaging beat lock: feed-forward and jump time

**What it is.** When the imaging detuning changes, the beat lock has to pull the laser to the new
frequency. Sending the laser a voltage kick at the same moment (the feed-forward) gets it there
much faster. This calibration measures:

- **the feed-forward map**: which voltage the laser needs for each beat frequency (Part A);
- **the jump time**: how long after a change the atoms actually see the new detuning (Part C).

Both go in `k-exp/kexp/calibrations/beatlock.py`:

| Number | Written by |
|---|---|
| `beatlock_ff_v_per_hz`, `beatlock_ff_v0`, `beatlock_ff_cal_run_id` (the map: a straight line, volts vs beat frequency) | Part A, by itself |
| `beatlock_settle_t0`, `beatlock_settle_s_per_hz`, `beatlock_settle_cal_runs` (the jump time) | Part C, with one command |

Every change of imaging detuning uses them (see [Using it](#using-it-in-a-sequence) below).

**Takes:** Part A 3 min, no atoms. Part B 2 min, no atoms, optional. Part C 25 min, HF BEC.

**When to redo:**
- **Part A** after anything that changes how the imaging laser tunes: its current or temperature, a
  mode hop, the D2-135 gains, or its N or gain sign.
- **Part C** after Part A, or if HF images taken right after a detuning change look weak.

### Check first
- [ ] Everything in [Before any calibration](#before-any-calibration).
- [ ] **The beat lock is engaged:** the D2-135 LASER STATE switch is on LOCK. If the servo reading
      sits **flat at −10.24 V**, the lock is off or at its limit (run 96783 was taken like that).
- [ ] **The cables are in:**
  - D2-135 **SERVO OUT** → Sampler **ch 5** (`sampler.img_beatlock_servo`)
  - Zotino **DAC ch 13** (`dac.img_beatlock_feed_forward`) → D2-135 **FEED FORWARD INPUT**
- [ ] **`expt_params.py` matches the D2-135 front panel:**
  - `beatlock_sign = -1` is the GAIN SIGN switch. `BEATLOCK_FF_SIGN` in `beatlock.py` must be the same.
  - `N_offset_lock_reference_multiplier = 8` is the N setting.
  - `frequency_minimum_offset_beatlock = 250.e6`.
- [ ] **The imaging AOM defaults haven't changed** in `k-exp/kexp/config/dds_id.py`: `imaging`
      350 MHz, `imaging_x_switch` 100 MHz. Part C uses them to turn detunings into beat frequencies.
- [ ] **For Part C:** `frequency_detuned_hf_f1m1` is **today's** HF resonance (the atoms are imaged
      there), the HF BEC works, and the Andor is on and cold.

### Steps
The files are in `k-exp/kexp/experiments/calibration/`.

**Part A: the feed-forward map** (no atoms, about 3 min)
1. Run `beatlock_feed_forward_map.py`. It steps the beat frequency from 0.25 to 3.2 GHz and back,
   three times, and reads the servo with the feed-forward at 0, +0.25 and −0.25 V at each step.
2. The analysis runs by itself at the end and prints `[beatlock ff cal] run …`. It worked if:
   - it says `0 excluded`. If it says `servo read at or beyond the rail`, the lock wasn't engaged:
     fix that and run again;
   - `servo span` is about **3 V**, `residual rms` a few tens of mV, and the hysteresis rms ≲ 25 mV;
   - the last lines say `written to …beatlock.py` and show the new lines.
3. If it says `FLAGGED -- not written back`, nothing was changed; the printout says why.
4. To redo the analysis by hand (`%kpy%`, then `python`):
   ```python
   from kexp.analysis.beatlock_feed_forward import calibrate_run, plot_beatlock_ff_cal
   cal = calibrate_run(RUN_ID, write_back=True)    # write_back=False to only look
   plot_beatlock_ff_cal(cal)
   ```

**Part B: quick check of the kick's direction** (no atoms, about 2 min. Optional; do it after Part A
if a cable or the D2-135 was touched)
1. Run `beatlock_feed_forward_jump_test.py`.
2. Plot it:
   ```python
   from waxa import atomdata
   from kexp.analysis.beatlock_feed_forward import jump_response, plot_jump_response
   plot_jump_response(jump_response(atomdata(RUN_ID, roi_id=None, lite=False, ignore_images=True)))
   ```
3. With **"feed-forward from map"**, the servo reading should jump within about 20 µs, **in the same
   direction the "held at 0" curve ends up going**. If it jumps the other way, the kick has the wrong
   sign: flip `BEATLOCK_FF_POLARITY` in `beatlock.py` (comment out the old line, tag the new one) and
   run Part B again. Run 96787 shows the wrong sign, 96791 the right one.

**Part C: the jump time, measured on atoms** (HF BEC, about 25 min)
1. Run `beatlock_feed_forward_atom_jump.py`. It jumps the imaging detuning onto the f1m1 line from
   100, 500 and 1450 MHz to the red, then images the BEC after 14 delays from 5 µs to 1 ms. Each jump
   is done with the feed-forward kick and without it. 336 shots.
2. Analyse (`%kpy%`, then `python`):
   ```python
   from kexp.analysis.beatlock_settle import calibrate_runs, plot_settle
   cal = calibrate_runs([RUN_ID], write_back=True)   # write_back=False to only look
   plot_settle(cal)
   ```
   To combine it with an earlier run: `calibrate_runs([OLD_ID, RUN_ID], write_back=True)`.
3. It worked if:
   - every `mode 1` line has a `t_on` time, not `never stays on within the grid`, and not
     `at the first delay` except for the 100 MHz jump;
   - the fit line reads `t0 = … us, k = … us/GHz` (last time: 18 µs + 213 µs per GHz);
   - it says `written to …beatlock.py` and shows the new lines;
   - in the plot's left panel, every jump rises from 0 to 1.
4. If it says `FLAGGED -- not written back`, nothing was changed; read why. `never stays on` means
   the jump took longer than 1 ms, the longest delay.

**Check it loaded:**
```
python -c "import kexp.calibrations.beatlock as b; print(b.beatlock_ff_cal_run_id, b.beatlock_feed_forward_v(1.7e9), b.beatlock_settle_cal_runs, b.beatlock_settle_time(1.e9))"
```
You should see the new run ids, about −0.6 V of feed-forward at 1.7 GHz (map from run 96784), and a
jump time in seconds (about 2.3e-4 for a 1 GHz jump).

### Using it in a sequence
```python
self.imaging.step_detuning(det)                    # change the detuning and wait the jump time
self.imaging.step_detuning(det, margin=50.e-6)     # ... plus 50 us to be safe
t = self.set_imaging_detuning(det)                 # change it without waiting; returns the jump time (s)
t = self.imaging.settle_time_to(det)               # only the jump time, changes nothing (for planning ahead)
```
The jump time is worked out from the **last detuning set in this kernel**. Before the first change
in a kernel it assumes the worst case, the full 3 GHz. It can't see a change made some other way
(for example a reset of all DDS to their defaults).

<details>
<summary>Background and the 2026-11-23 numbers</summary>

- The D2-135 adds the FEED FORWARD INPUT to its servo output, so the laser gets the kick straight
  away. Once settled, the lock cancels the kick, so the servo reading doesn't show it (run 96784).
- **Sign:** our kick reaches the laser inverted. A +1 V step moved the servo reading by −1.00 V
  (run 96787), so `BEATLOCK_FF_POLARITY = -1`. With the right sign, the laser drive reaches its new
  level within about 15 µs (run 96791), but the lock keeps ringing for another 0.3–0.6 ms. So the
  manual's "under 100 µs" isn't reached for GHz jumps.
- **Map (run 96784):** about 1.0 V of servo reading per GHz of beat frequency, from −0.94 to
  +2.09 V over 0.25–3.2 GHz. The D2-135 is only specified to 1.92 GHz at N = 8 with an external
  reference, but the lock held over the whole range.
- **The map is a straight line** (since 2026-11-23; it was a cubic). The curve in run 96784 is
  measurable, but a line is off by at most 43 mV over 0.25–3.2 GHz and 17 mV over 0.5–1.9 GHz,
  less than the servo's own up/down difference (23 mV), and worth at most ~10 µs of jump time.
- **Jump times on atoms** (the first delay at which the image is on resonance; runs 96794, 96797):

  | Jump | With kick | Without kick |
  |---|---|---|
  | 100 MHz | ≤ 10 µs | 50 µs |
  | 500 MHz | 150 µs | 300 µs |
  | 951.5 MHz | 250 µs | 500 µs |
  | 1450 MHz | 300 µs | 750 µs |

  The fit is 18 µs + 213 µs per GHz. At 0.5–1 GHz it comes out up to 30 µs short, which is why
  there is the optional `margin`.
- With these AOM frequencies, the biggest jump that lands on the f1m1 line is about 1.5 GHz. The
  line sits at a beat frequency of 1.70 GHz, inside the 0.25–3.2 GHz range.
- The atom analysis subtracts the mean OD of a ring around the cloud as background. Because OD is
  clipped at 0, using the ring's median, or a plain box sum, leaves a positive floor (about 0.55 of
  the signal in run 96792).
</details>

---

## Other calibrations

These still need write-ups. Add a section when you write one.

| Calibration | Run | Sets |
|---|---|---|
| HF imaging resonance / midpoint detuning | `calibration/calibrate_hf_imaging.py`, `feedback/calibrations/midpoint_detuning_optimize.py` | imaging detunings |
| Tweezer PID2 vs PID1 | `calibration/tweezer_pid2_vs_pid1.py` | `kexp/calibrations/tweezer.py` |
| Coil current to magnetic field | `calibration/measure_i_transducer_per_i_supply.py`; Raman lines | `kexp/calibrations/magnets.py` |
| Camera magnification | `calibration/basler_magnification.py` | camera pixel size at the atoms |
| SLM spot positions | `kexp/calibrations/SLM_spot_finder/` | SLM spot calibration |
| Raman lock check / relock | wavemeter, `relock_fp_multi.py` | the lock point *(a check, not a stored number)* |
