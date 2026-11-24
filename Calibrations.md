# Calibrations

How to redo the numbers the experiment depends on. Each section says what to check first, which file
to run, which analysis to run, and where the number goes.

**Writing a number down, always:** comment out the old line (I like to keep a few old values for an easy check on how much things are moving), and tag the new one with its run id and date:

```python
# self.t_raman_pi_pulse = 9.600e-06 #96086, 2026-11-21
self.t_raman_pi_pulse = 9.947e-06 #96378, 2026-11-21
```

Some experiments write their result back automatically; see
[Calibration write-back](Calibration-write-back-(waxx.calibration)).

**Contents**
1. [Before any calibration](#before-any-calibration)
2. [Light shift ↔ integrated APD voltage](#light-shift--integrated-apd-voltage)
3. [Light shift (Ramsey phase jump)](#light-shift-ramsey-phase-jump) *(skeleton)*
4. [Rabi frequency / π time (absorption imaging)](#rabi-frequency--π-time-absorption-imaging) *(skeleton)*
5. [Raman resonance (Ramsey)](#raman-resonance-ramsey) *(skeleton)*
6. [APD voltage vs spin state](#apd-voltage-vs-spin-state) *(skeleton)*
7. [Imaging beat lock: feed-forward map and jump time](#imaging-beat-lock-feed-forward-map-and-jump-time)
8. [Other calibrations we use](#other-calibrations-we-use)

---

## Before any calibration

Check these first. A calibration taken on a bad machine is worse than none.

- [ ] **BEC loads normally**: atom number and TOF look like the last good day.
- [ ] **Raman lock is locked and steady**: per-shot `frequency_detuned_raman` should not jump. Over the
      last 20 shots, a step under 35 MHz and SD under 30 MHz.
- [ ] **Imaging beat lock is locked.**
- [ ] **Order:** after a Raman relock, redo the Rabi π time and the Raman resonance *before* anything
      that uses π/2 pulses (light shift, APD levels).

<details>
<summary>Why the order matters</summary>

The light-shift and APD-level calibrations use π/2 and π pulses whose length comes from the Rabi
calibration, and they sit on the Raman resonance. A stale π time or resonance shows up as lower
contrast and a phase offset that looks like a light shift.
</details>

---

## Light shift ↔ integrated APD voltage

**Sets:** `slope_imaging_lightshift_per_v_per_t` (Hz per V/s) in `k-exp/kexp/config/expt_params.py`.
The imaging light-shift servo (`BeatLockImagingPID.stabilize_lightshift`) uses it to turn a wanted
light shift into a target APD signal rate.

**Takes:** about 30 minutes: two short APD runs (no atoms) around one Ramsey run on the BEC.

### Check first
- [ ] **π time and Raman resonance are up to date in `k-exp/kexp/config/expt_params.py`**
      (`t_raman_pi_pulse`, `frequency_raman_transition`: today's, after any relock). The light-shift run
      reads them from there. If they are old, redo
      [Rabi](#rabi-frequency--π-time-absorption-imaging) and [Raman resonance](#raman-resonance-ramsey)
      and write them in first. The analysis prints both at the top of its output and flags a mismatch.
- [ ] Everything in [Before any calibration](#before-any-calibration).
- [ ] **APD plugged in:** a dark reading is around −0.1 V. **−10.24 V means unplugged.**
- [ ] **Imaging fiber coupled** into the PID photodiode (power at amp 0.2 looks normal).
- [ ] **Andor on and cold** (the Ramsey run images on the Andor).

### Steps
Files are in `k-exp/kexp/experiments/calibration/lightshift_apd/`.

1. **APD run, before.** Run `apd_v_per_t_vs_amp.py`. About 4 min, no atoms; the APD stage moves in by
   itself. Write down the run id (**A**).
2. **Light-shift run.** Run `lightshift_vs_amp.py`. About 20 min on the BEC. Run id **L**.
3. **APD run, after.** Run `apd_v_per_t_vs_amp.py` again, straight after. Run id **B**.

   Queue 2 and 3 so nothing lands between them:
   ```
   kq submit <light-shift file>                   -> job id J
   kq submit <apd file> --depends-on J
   ```
4. **Analysis.** `python -m kexp.analysis.calibrations.lightshift_apd.cal A L B --out <your folder>`. Check:
   - the **CHECK FIRST** block at the top: no `DIFFERENT` on the π time or resonance;
   - every fringe fit says `ok True`;
   - **before → after drift** is a few % at most (much more: redo);
   - the **intercept** is within 2 errors of zero;
   - the line `slope through origin: S = ... +/- ...` is your number.
5. **Write it.** In `k-exp/kexp/config/expt_params.py`: comment out the old
   `slope_imaging_lightshift_per_v_per_t` line, add the new one tagged with run **L** and the date,
   and update the run ids in the comments above it.
6. **Check it loaded:**
   `python -c "from kexp.config.expt_params import ExptParams; print(ExptParams().slope_imaging_lightshift_per_v_per_t)"`

<details>
<summary>Where the files are</summary>

**Experiment files** are in `kexp/experiments/calibration/lightshift_apd/`:

| Step | File |
|---|---|
| 1, 3 | `apd_v_per_t_vs_amp.py` (amps 0.1 / 0.2 / 0.4 × windows 50 / 100 / 150 µs × 40 = 360 shots) |
| 2 | `lightshift_vs_amp.py` (amps 0.1 / 0.2 / 0.4 × 21 phases × light on/off × 2 = 252 shots) |
| (test) | `lightshift_multipulse.py` (30 µs gap: no light, 1 × 5 µs, 1 × 20 µs, 8 × 2.5 µs; 504 shots) |

The light-shift files take the π time and the Raman resonance from ExptParams. The 2026-11-23 runs
(96789, 96795 on) used copies in the session folder `C:\lab\skynet_log\outputs\2026-11-23_imaging_ls_servo\runs\`
with those two values typed into the file.

**Analysis** is in the repo, in `kexp/analysis/calibrations/lightshift_apd/` (a temporary home:
`kexp.analysis` is due for a clean-up):

| Module | Does |
|---|---|
| `cal` | the slope from the three runs (step 4) |
| `read_apd` | the v/t table of one APD run on its own |
| `multipulse` | the multi-pulse light-shift version (being tested) |

The repo versions do **not** work as-is:
- `kexp/experiments/JP/imaging_apd_v_per_t_vs_amp.py` calls `measure_integrated_v(..., reset=True)`,
  which no longer exists, and leaves the APD stage wherever the last run put it.
- `feedback/calibrations/check_lightshift.py` scans one imaging amp and has the light on/off reference
  commented out.
</details>

<details>
<summary>What the analysis does</summary>

- **APD runs:** mean (light − dark)/t per amp and window, a straight line in amp per window, and the
  100 µs line evaluated at each light-shift amp. The before and after runs are averaged, with half
  their difference added as a drift error.
- **Light-shift run:** `waxa.analysis.lightshift.ramsey_phase.ramsey_light_shift`, one light shift per
  amp, measured against the light-off fringe from the same run.
- **Slope:** light shift vs APD rate, a weighted fit through zero with errors on both axes. A second
  fit with an intercept tests the zero.
- The APD rate is **not** proportional to the amp set point (zero light at amp ≈ 0.03), so the
  calibration is against the measured rate, not against amp.
</details>

<details>
<summary>History and open questions</summary>

| Date | Value (Hz per V/s) | Runs | Notes |
|---|---|---|---|
| 2026-08-20 | 2.993 | APD 75914, Ramsey 75913 | |
| 2026-11-23 | 1.898 ± 0.235 (12 %) | 96788 / 96789 / 96790 | ratio to the August value 0.63 ± 0.08; cause unknown |

- The light pulse is only 5 µs, so the light-shift errors are large (±5–8 kHz).
- A finite-pulse-length (edge) offset of the light is **not** corrected. A 300 ns offset would bias a
  5 µs pulse by 6 % and a 100 µs APD window by only 0.3 %.
- **Being tested (2026-11-23):** `lightshift_multipulse.py` puts 20 µs of light in a 30 µs gap,
  as 1 pulse or as 8 pulses of 2.5 µs, with `lightshift_apd.multipulse`. It should give about 4× smaller
  errors and measure the edge offset. This page will be updated with the result.
- **Next time:** choose the servo's integration window for a **2 V** target (now 1 V), then re-check
  the servo threshold. At amp 0.2 that is about 157 µs, above the current 150 µs limit
  (`t_apd_imaging_check_max`).
</details>

---

## Light shift (Ramsey phase jump)

*(skeleton)*

**Sets:** `frequency_lightshift` (Hz, at one imaging amp and pulse length) in
`kexp/experiments/HF_experiments/feedback/expt_params_feedback.py`.

**Run:** `HF_experiments/feedback/calibrations/check_lightshift.py`: Ramsey with a 5 µs imaging pulse
in the gap, second-pulse phase 0 → 2.5π (21 points).

**Analysis:**
```python
from waxa import atomdata
from waxa.analysis.lightshift.ramsey_phase import ramsey_light_shift
ad = atomdata(RUN, roi_id='auto', lite=False)
ls = ramsey_light_shift(ad)
print(ls.config_line())   # the line to paste
```

<details>
<summary>Notes</summary>

- Turn on the light on/off reference: un-comment `self.xvar('with_imaging', [0, 1])`. Without it the
  analysis assumes the light-off phase, and an error there shifts every result.
- The result repeats every 1/t_pulse (200 kHz for a 5 µs pulse).
- Last value: 21.77 ± 2.2 kHz at amp 0.2, 5 µs, run 96380 (2026-11-21).
- TODO: typical run time; when to redo.
</details>

---

## Rabi frequency / π time (absorption imaging)

*(skeleton)*

**Sets:** `t_raman_pi_pulse` in `k-exp/kexp/config/expt_params.py`.

**Run:** `HF_experiments/feedback/calibrations/check_rabi_frequency.py`: Raman pulse length
0 → 34 µs, imaged on the Andor.

**Write it back every time it is refit**, with the Raman resonance that goes with it. A π time kept only
inside a run file leaves everything else on the old value.

**Analysis:** `kexp.analysis.calibrations` analysis `rabi_pi_time`. It can write the number back by
itself: declare `self.calibrates('t_raman_pi_pulse', analysis='rabi_pi_time', write_back=True)` in
`prepare()`. By hand, `waxa.plotting.rabi_oscillation(ad)` returns `(t_pi, popt)`.

<details>
<summary>Notes</summary>

- The π time is 1/(2f), from the fitted Rabi frequency f.
- The Rabi rate has been unstable from run to run, cause unknown: redo after a relock and before the
  light-shift or APD calibrations.
- Recent runs use the 45 ms painting ramp-off and a 400 ms hold; keep these the same as in the
  experiment the number is for.
- Last value in the file: 9.247 ± 0.091 µs (runs 96755 + 96756, 2026-11-23, after the Raman relock).
- APD version: `check_rabi_frequency_apd.py`.
- TODO: settings for the hold-400 variant.
</details>

---

## Raman resonance (Ramsey)

*(skeleton)*

**Sets:** `frequency_raman_transition` in `k-exp/kexp/config/expt_params.py`.

**Run:** `HF_experiments/feedback/calibrations/check_transition_frequency.py`: Raman frequency ±2 kHz
(9 points) × Ramsey gap 10 → 500 µs (5 gaps).

**Analysis:** TODO: no shared analysis function yet.

<details>
<summary>Notes</summary>

- The fringe repeats every 1/t_ramsey (2 kHz at 500 µs). The short gaps pick the right fringe; the
  long gap sets the precision.
- The centres from different gaps have spread by about 150 Hz. Report that spread, not just the fit
  error.
- Write the Raman lock frequency next to the value.
- Last value in the file: 119.4636494 MHz ± 118 Hz (runs 96757 + 96758, 2026-11-23, 400 ms hold).
</details>

---

## APD voltage vs spin state

*(skeleton)*

**Sets:** `v_apd_all_up` and `v_apd_all_down` (the APD reading for all atoms in each state) in
`kexp/experiments/HF_experiments/feedback/expt_params_feedback.py`.

**Run:** `HF_experiments/feedback/calibrations/apd_voltage_vs_state_2.py`: Raman pulse 0 → π
(7 points), 5 APD reads per shot, APD stage in. Recent practice is a short 3-point version
(0, π/2, π; 10 repeats).

**Analysis:** `kexp.analysis.apd_state_mapping`. It prints the params block to paste
(`v_apd_all_up`, `v_apd_all_down`, `feedback_measurement_midpoint_fraction`, `n_photons_per_shot`,
`std_n_photons_per_shot`):
```
python -m kexp.analysis.apd_state_mapping RUN [RUN ...] --out <your folder>
```
Options: `--skip-first-pulse` drops read 1; `--no-scope` skips the photodiode scope trace.

<details>
<summary>Notes</summary>

- The APD stage must be in: the Andor cannot see atoms while it is.
- The first read is worse than the later ones; report results per read.
- The contrast (up − down) drifts between calibrations, cause unknown. Redo when the levels move by
  more than 5 mV.
- The SLM phase-dot mask is written every shot: with it written only at start, the contrast fell
  from 32 to 14 mV within minutes.
- Last values: −0.13976 / −0.18541 V (run 96298, 2026-11-21).
</details>

---

## Imaging beat lock: feed-forward map and jump time

**Sets** (all in `k-exp/kexp/calibrations/beatlock.py`):

| Numbers | What they are | Written by |
|---|---|---|
| `beatlock_ff_c0` … `beatlock_ff_c3`, `beatlock_ff_f_center`, `beatlock_ff_f_halfspan`, `beatlock_ff_cal_run_id` | the **feed-forward map**: the drive voltage the laser needs at each beat offset | Part A, automatically |
| `beatlock_settle_t0`, `beatlock_settle_s_per_hz`, `beatlock_settle_cal_runs` | the **jump time**: how long after a detuning change the atoms see the new detuning | Part C, one analysis command |

**Used by:** every imaging-detuning change. `set_imaging_detuning` writes the beat-ref DDS and the
feed-forward DAC together and returns the jump time. `self.imaging.step_detuning(det)` sets the
detuning and waits the jump time.

**Takes:** Part A 3 min (no atoms) · Part B 2 min (no atoms, optional) · Part C 25 min (HF BEC).

**Redo:**
- Part A after anything that changes how the imaging laser tunes: laser current or temperature,
  a mode hop, the D2-135 gains, N or the gain sign.
- Part C after Part A, or if HF images taken right after a detuning change look weak.

### Check first
- [ ] Everything in [Before any calibration](#before-any-calibration).
- [ ] **Beat lock engaged.** The D2-135 LASER STATE switch is on LOCK. A **flat −10.24 V** on the
      servo reading means the lock is off or railed (run 96783 was taken like that).
- [ ] **Cables:**
  - D2-135 **SERVO OUT** → Sampler **ch 5** (`sampler.img_beatlock_servo`);
  - Zotino **DAC ch 13** (`dac.img_beatlock_feed_forward`) → D2-135 **FEED FORWARD INPUT**.
- [ ] **ExptParams match the beat-lock box.** In `k-exp/kexp/config/expt_params.py`:
  - `beatlock_sign = -1`: the D2-135 GAIN SIGN. `BEATLOCK_FF_SIGN` in `beatlock.py` must equal it.
  - `N_offset_lock_reference_multiplier = 8`: the D2-135 front-panel N.
  - `frequency_minimum_offset_beatlock = 250.e6`.
- [ ] **For Part C only:**
  - `frequency_detuned_hf_f1m1` is **today's** HF resonance. It is the target the atoms are imaged on.
  - The HF BEC works.
  - The Andor is on and cold.
- [ ] **Imaging AO defaults unchanged** in `k-exp/kexp/config/dds_id.py`: `imaging` 350 MHz,
      `imaging_x_switch` 100 MHz. Part C turns detunings into beat offsets with them.

### Steps
Files are in `k-exp/kexp/experiments/calibration/`.

**Part A: feed-forward map (no atoms, ~3 min)**
1. **Run** `beatlock_feed_forward_map.py`. It steps the beat offset from 0.25 to 3.2 GHz and back,
   three times. At each step it reads the servo with the feed-forward at 0, +0.25 and −0.25 V.
2. **Read the printout.** The analysis runs by itself at the end and prints `[beatlock ff cal] run …`.
   Check:
   - `0 excluded`. Any `servo read at or beyond the rail` means the lock was not engaged: fix it and
     run again.
   - `servo span` about **3 V**, `residual rms` a few tens of mV, hysteresis rms ≲ 25 mV.
   - The last lines say `written to …beatlock.py` followed by the new lines.
3. **If it says `FLAGGED -- not written back`:** nothing was changed. The flags say why.
4. **Redo the analysis by hand** (`%kpy%`, then `python`):
   ```python
   from kexp.analysis.beatlock_feed_forward import calibrate_run, plot_beatlock_ff_cal
   cal = calibrate_run(RUN_ID, write_back=True)    # write_back=False: look only
   plot_beatlock_ff_cal(cal)
   ```

**Part B: quick jump check (no atoms, ~2 min, optional; after Part A if a cable or the D2-135 was touched)**
1. **Run** `beatlock_feed_forward_jump_test.py`.
2. **Plot:**
   ```python
   from waxa import atomdata
   from kexp.analysis.beatlock_feed_forward import jump_response, plot_jump_response
   plot_jump_response(jump_response(atomdata(RUN_ID, roi_id=None, lite=False, ignore_images=True)))
   ```
3. **Look:** with **"feed-forward from map"**, the servo reading must jump **in the same direction the
   "held at 0" curve ends up going**, within ~20 µs. If it jumps the **opposite** way, the
   feed-forward polarity is wrong. Flip `BEATLOCK_FF_POLARITY` in `beatlock.py` (comment out the old
   line, tag the new one) and run Part B again. Runs 96787 (wrong sign) and 96791 (right sign) show
   both cases.

**Part C: jump time with atoms (HF BEC, ~25 min)**
1. **Run** `beatlock_feed_forward_atom_jump.py`. It images the BEC on the f1m1 line after jumping
   the imaging detuning onto it from 100 / 500 / 1450 MHz to the red. Each step is done with the
   feed-forward from the map and with it at 0 V, at 14 delays from 5 µs to 1 ms. 336 shots.
2. **Analysis** (`%kpy%`, then `python`):
   ```python
   from kexp.analysis.beatlock_settle import calibrate_runs, plot_settle
   cal = calibrate_runs([RUN_ID], write_back=True)   # write_back=False: look only
   plot_settle(cal)
   ```
   To combine with an earlier run, pass both ids: `calibrate_runs([OLD_ID, RUN_ID], write_back=True)`.
3. **Read the printout.** Check:
   - every `mode 1` line has a `t_on` time. Not `never stays on within the grid`, and not
     `at the first delay` except for the 100 MHz step;
   - the fit line, `t0 = … us, k = … us/GHz`. Last time it was 18 µs + 213 µs/GHz;
   - `written to …beatlock.py` and the new lines.
4. **If it says `FLAGGED -- not written back`:** nothing was changed; read the flags.
   - `never stays on` means the delays were too short: the jump took longer than 1 ms.
   - Check the plot: the left panel shows every step rising from 0 to 1.

**Check it loaded:**
```
python -c "import kexp.calibrations.beatlock as b; print(b.beatlock_ff_cal_run_id, b.beatlock_feed_forward_v(1.7e9), b.beatlock_settle_cal_runs, b.beatlock_settle_time(1.e9))"
```
You should see the new run ids, a feed-forward of about −0.6 V at 1.7 GHz (map from 96784), and a
jump time in seconds (about 2.3e-4 for a 1 GHz step).

**Using it in a sequence:**
```python
self.set_imaging_detuning(det)                     # DDS + feed-forward together; returns the jump time (s)
t = self.set_imaging_detuning(det); delay(t)       # ... and wait it out
self.imaging.step_detuning(det)                    # the same in one call (waits from the start of the call)
self.imaging.step_detuning(det, margin=50.e-6)     # + 50 us safety
t = self.imaging.settle_time_to(det)               # jump time only, changes nothing (to schedule ahead)
```
The jump time is computed from the **last detuning set in this kernel** to the new one. Before the
first change in a kernel it assumes the full 3 GHz range. Something that sets the beat-ref DDS some
other way (a reset of all DDS to defaults) is not seen.

<details>
<summary>Background: why, and the 2026-11-23 numbers</summary>

- The D2-135 manual: the FEED FORWARD INPUT "gets summed in with the SERVO OUTPUT … designed to
  provide feed forward when jumping the offset frequency". SERVO OUT "monitors the output signal that
  is fed back to the laser". Steady state: the loop cancels any feed-forward, so the servo reading
  does not see it (run 96784).
- **Sign:** our feed-forward reaches the laser inverted. A +1 V step moved the servo reading −1.00 V
  (run 96787), hence `BEATLOCK_FF_POLARITY = -1`. With the right sign the drive jumps to the new
  level within ~15 µs (96791). The loop still swings for another ~0.3–0.6 ms, so the manual's
  "under 100 µs" is not reached for GHz steps.
- **Map (96784):** servo reading ≈ 0.99 V per GHz of beat offset, −0.94 to +2.09 V over 0.25–3.2 GHz.
  Our sweep went beyond the D2-135's spec of 1.92 GHz for N = 8 with an external reference; the lock
  held there.
- **Jump times with atoms** (first delay on resonance; 96794, 96797):

  | step | feed-forward map | feed-forward 0 V |
  |---|---|---|
  | 100 MHz | ≤ 10 µs | 50 µs |
  | 500 MHz | 150 µs | 300 µs |
  | 951.5 MHz | 250 µs | 500 µs |
  | 1450 MHz | 300 µs | 750 µs |

  Fit: 18 µs + 213 µs/GHz. It runs up to 30 µs short at 0.5–1 GHz, hence the optional `margin`.
- The largest step that lands on the f1m1 line with these AO frequencies is ~1.5 GHz. The line sits
  at a beat offset of 1.70 GHz in a 0.25–3.2 GHz range.
- The atom analysis subtracts a **ring mean** around the cloud. OD is clipped at 0, so a ring median
  or a plain box sum leaves a positive floor (~0.55 of the signal in run 96792).
</details>

---

## Other calibrations we use

These need sections too. Add them as they are written up.

| Calibration | Run | Sets |
|---|---|---|
| HF imaging resonance / midpoint detuning | `calibration/calibrate_hf_imaging.py`, `feedback/calibrations/midpoint_detuning_optimize.py` | imaging detunings |
| Tweezer PID2 vs PID1 | `calibration/tweezer_pid2_vs_pid1.py` | `kexp/calibrations/tweezer.py` |
| Coil current ↔ magnetic field | `calibration/measure_i_transducer_per_i_supply.py`; Raman lines | `kexp/calibrations/magnets.py` |
| Camera magnification | `calibration/basler_magnification.py` | camera pixel size at the atoms |
| SLM spot positions | `kexp/calibrations/SLM_spot_finder/` | SLM spot calibration |
| Raman lock check / relock | wavemeter, `relock_fp_multi.py` | lock point *(a check, not a stored number)* |
