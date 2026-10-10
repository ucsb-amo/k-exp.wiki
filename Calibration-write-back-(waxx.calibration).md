# Calibration write-back (waxx.calibration)

Since 2026-10-09 a calibration experiment can say, in `prepare()`, which parameter it measures and
how to analyse it. After the run is saved, the framework analyses the run, checks the result,
records it in a ledger next to the data, and - only when nothing is wrong with it - writes the new
value into the parameter file, following the lab's convention (old line commented out, new line
tagged with the run id and date). Every write-back can be undone with `kcal revert`.

The mechanism lives in **waxx** (`waxx.calibration`); kexp supplies only content: the policy table,
the analysis functions and the paths (`kexp/config/calibration.py`).

> Status: landed on 2026-10-09 (wax main and k-exp main). As of that date no experiment under
> `kexp/experiments/` declares a calibration yet, and no hardware run using it is recorded in the
> sources this page was written from. The [run queue](Run-queue-(kq)-and-the-monitor-server)
> passes the submitter's veto (`--no-write-back`).

Contents: [Declaring](#declaring-a-calibration) - [What happens after the run](#what-happens-after-the-run) -
[Flags](#flags-never-applied) - [Policy](#the-policy-file) - [Precision](#how-many-digits-are-written) -
[The edit](#the-edit-and-kcal) - [Veto](#who-decides-declare-and-veto) -
[Never written back](#what-is-never-written-back) - [rabi_pi_time](#the-rabi_pi_time-analysis) -
[Integrity rules](#integrity-rules) - [Not yet](#not-yet)

---

## Declaring a calibration

In the experiment's `prepare()`, before `finish_prepare`:

```python
self.xvar('t_raman_pulse', np.linspace(0., 20.e-6, 21))
self.calibrates('t_raman_pi_pulse', analysis='rabi_pi_time')   # write_back=True by default
self.finish_prepare(shuffle=True)
```

`self.calibrates(key, analysis, *, write_back=True, allow_no_unc=False, opts=None)`:

- `key` must be an attribute of the run's params (`ExptParams` or a project's subclass), not a
  method, not one of the run's xvars, and not declared twice. These are checked in `prepare()`, and
  so is the analysis name: a mistake fails the run before it has a run id.
- `analysis` names a function in the machine's registry: `rabi_pi_time` is
  `kexp.analysis.calibrations.rabi_pi_time.calibrate`.
- `write_back=False` records and prints the result but never writes it (the `[cal]` line prints the
  `kcal apply` command instead).
- `allow_no_unc=True` accepts a result without an uncertainty (written with its full repr).
- `opts` go to the analysis.

A number the experiment computed itself can go through the same checks, ledger and (optionally)
write-back from `analyze()`, **after** `self.end(...)`:

```python
self.emit_calibration('my_key', value, unc, unit='s', n_used=40, method='...')  # write_back=False unless given
```

### The analysis contract

An analysis is `calibrate(ad, key, **opts) -> CalResult` in a module of the registry package
(kexp: `kexp.analysis.calibrations`). It only reads `ad`; the one file it may write is its figure
(the framework passes the ledger's `<key>/<run_id>.png`). It reports how many shots it used
(`n_used`) and every shot it left out (`excluded = {"count", "reason"}`). It takes its uncertainty
from the fit; with none it returns `unc=None` - **never a made-up one**. On failure it returns
`fit={"ok": False, "reason": ...}` or raises; both are recorded. Generic fitters stay in
`waxa.fitting` / `waxa.analysis`.

---

## What happens after the run

Inside `end()`, after liveOD has saved the run (`Expt._emit_calibrations`):

1. **Only a saved, complete run is analysed.** Not analysed (one `[cal] not run (...)` line says
   why): `save_data` off, no run id, not saved through liveOD, the save did not complete, liveOD
   saved it INCOMPLETE, or the run ended after fewer shots than declared. A key scanned in this run
   is not analysed either.
2. The run is loaded once, read-only and never lite (kexp: `atomdata(run_id, roi_id='auto',
   lite=False)` when an analysis needs the images, else with `ignore_images=True`), within a
   **60 s** load budget.
3. Each analysis runs within a **30 s** budget. One that takes longer is recorded as *deferred*
   (no value, flagged) and the terminal prints the offline command, e.g.
   `kcal emit t_raman_pi_pulse --run 85600 --analysis rabi_pi_time`.
4. The result is checked (flags below), **written to the ledger**, and printed as one line.
5. It is written back only if the experiment declared `write_back`, nothing flagged it, the
   submitter did not veto, and the ledger record was written.
6. The run's own HDF5 file gets the root attribute **`calibration_emitted`**: a JSON list of the
   records. Only that attribute is written, only to a file marked `run_complete`, and records are
   only appended.

A calibration can never turn a saved run into an error: every failure is printed and the run goes
on.

What the terminal prints (values for illustration, from the module docstring):

```
[cal] t_raman_pi_pulse = 6.612e-06 +/- 2.1e-08 s (#85600, 63 shots, 0 excluded; was 6.6403e-06, -0.43 %)
[cal] applied: ...\kexp\config\expt_params.py:312 (kcal revert t_raman_pi_pulse undoes it)
[cal]   - self.t_raman_pi_pulse = 6.6403e-06 #85412, 2026-10-07
[cal]   + self.t_raman_pi_pulse = 6.6120e-06 #85600, 2026-10-09
```

or, when it is not written back:

```
[cal] not applied: flagged -- change from the value in use +12.000% exceeds the policy limit +/-5.000%. A flagged result is never written back.
[cal] not applied: vetoed by WAXX_CAL_NO_WRITE_BACK; to apply: kcal apply t_raman_pi_pulse --run 85600
```

### The record and the ledger

Each result is a `CalResult`: key, value, unc, unit, run id, experiment file, `n_used`,
`excluded`, method, fit summary (`ok`, reason, warnings), figure path, the value in use and the
fractional change from it, flags, whether and where it was applied, deferred, timestamp, analysis
name, the params class it would be written to, the params the run's `prepare()` assigned itself
(`overrides`), and the literal in the params file at emit time (`file_value`).

The ledger is under the data root: **`%data%\calibrations\`** (kexp:
`kexp.config.ip.PATHS[0]` + `calibrations`).

```
%data%\calibrations\calibrations.jsonl       append only: every emit, apply and revert
%data%\calibrations\<key>\<run_id>.json      that run's result for that key (apply state kept up to date)
%data%\calibrations\<key>\<run_id>.png       the analysis's figure, when it made one
```

Nothing in the ledger is ever deleted or rewritten except a per-run JSON's apply state; the jsonl
is the history. The lab rules name the ledger and the `calibration_emitted` attribute as
sanctioned writes on the data drive, through `waxx.calibration` only - never by hand.

---

## Flags: never applied

A result with any flag is recorded and printed, and **never written back, by anyone** - not by the
emit, not by `kcal apply`, and there is no override flag.

| Flag | When |
|---|---|
| `analysis_failed` | the analysis says its fit failed, raised, or was deferred (did not finish in its budget) |
| `nonfinite` | the value, or a given uncertainty, is NaN or infinite |
| `no_unc` | no uncertainty (unless the experiment declared `allow_no_unc=True`) |
| `negative_unc` / `zero_unc` | an uncertainty below zero / exactly zero ("an error bar was lost") |
| `rel_unc` | unc / abs(value) above the policy's `max_rel_unc` |
| `change` | abs(fractional change from the value in use) above the policy's `max_frac_change` |
| `below_min` / `above_max` | the value outside the policy's `min` / `max` |
| `few_shots` | `n_used` below the policy's `min_shots` |
| `old_value_unavailable` | the value in the params file could not be read |
| `file_changed` | the params file now says something other than what the run used (edited during the run, or the run set it itself); the change is measured from the run's value |
| `run_incomplete` | (offline `kcal emit`) the run was saved incomplete, or with `save_on_underflow` so completeness cannot be confirmed |
| `key_scanned` | (offline `kcal emit`) the key was one of the run's xvars |

The first four rows apply to every key; the policy rows only to keys with a policy entry.

## The policy file

`k-exp/kexp/calibrations/writeback_policy.py`, `POLICY = {key: {...}}` with the optional fields
`max_frac_change`, `min`, `max`, `min_shots`, `max_rel_unc`, `unit`. A field the schema does not
know is refused, so a typo cannot switch a check off.

**A key with no entry has no hard checks** - only the rules that need no policy. Thresholds are a
lab decision; as of 2026-10-09 the table is **empty** (one example entry, commented out). So today
the only things that stop a write-back are a failed analysis, a non-finite value, a missing / zero
/ negative uncertainty, an unreadable or changed params file, and the veto.

---

## How many digits are written

The rule (the user's decision, 2026-10-09; `waxx/calibration/precision.py`):

1. **Round the value to the second significant digit of its uncertainty.**
2. **The existing line's literal significant figures are a floor**: the rule may only add digits,
   never remove them. Trailing zeros count: `150.0` is 4, `3.7785e-06` is 5, `250.e-6` is 3.
3. Never more digits than Python's shortest repr of the value; when the repr is shorter than the
   floor, the value is padded with (exact) zeros up to it (`6.6e-06` on a `6.6403e-06` line is
   written `6.6000e-06`).
4. **The format follows the existing literal**: scientific stays scientific (exponent sign style,
   padding and `e`/`E` kept), decimal stays decimal, an int stays an int - **except** where a decimal
   line would need padded zeros that read as precision: a decimal literal whose rounding place is
   above the units place is written in normalised scientific notation at the same significant
   figures (12345.6 +/- 300 on a `1500.` line becomes `1.235e4`, not `12350.`), and likewise a
   kept-exponent literal whose rounding place is above its exponent's last place (`1230.e-6`) is
   written normalised.
5. An int line takes only an integral value, written exactly; a non-integral value is refused.
6. No uncertainty: the full repr when `allow_no_unc`, else refused.

Rounding is half-to-even on the value's repr; nothing nudges a value.

Worked example (the docstring's): `6.612e-06 +/- 2.1e-08`. The uncertainty's second significant
digit is the 1e-9 place, so the value rounds to `6.612e-06` (4 significant figures). The line being
replaced, `6.6403e-06`, has 5, so 5 are written: `6.6120e-06`.

---

## The edit, and kcal

The write-back edits the **one active** `self.<key> = <numeric literal>` line inside `__init__`
of the params class (searched through the class's MRO, most-derived first):

- the old line is commented out in place (`# ` + the line, same indentation);
- the new line goes directly below, tagged `#<run_id>, <YYYY-MM-DD>`;

```python
# self.t_raman_pi_pulse = 6.6403e-06 #85412, 2026-10-07
self.t_raman_pi_pulse = 6.6120e-06 #85600, 2026-10-09
```

Refused (nothing written, the reason printed): no such line, more than one ("ambiguous"), a line
that is not a plain single-line assignment of a literal, any assignment of the key outside
`__init__` in any class of the MRO (a derived key), a class whose source cannot be read, NaN, a
failed analysis, or a `<file>.kcal-backup` left from an earlier failure.

How it is written: under `<file>.lock`; the file is read once and edited from those bytes; the
original is copied to `<file>.kcal-backup`; the new bytes go in by temp file + replace, only if the
file still holds the bytes that were parsed; encoding and newline style are kept. Then the modules
are reloaded, the params classes instantiated, `compute_derived()` run, and the attribute must equal
the written literal exactly. On any failure the original bytes are put back. **Write-backs stay
uncommitted in git**, like hand edits.

### kcal

`kcal` is installed by `uv sync` (`%code%\.venv\Scripts\kcal.exe`; also `python -m
waxx.calibration`). It needs the machine's config: `--config
kexp.config.calibration:CALIBRATION_CONFIG`, or the environment variable
`WAXX_CALIBRATION_CONFIG` set to that.

```
kcal show <key> [-n N]                                 ledger history + the file's history lines
kcal emit <key> --run <id> --analysis NAME [--opts JSON] [--budget S]
                                                       analyse a saved run offline -> ledger record (never written back by itself)
kcal check <key> --run <id> [--allow-no-unc]           the flags only, nothing written
kcal apply <key> --run <id> [--dry-run] [--note TEXT] [--allow-no-unc] [--force]
kcal revert <key> [--dry-run]                          re-activate the previous commented value (tagged #reverted <date>)
kcal analyses                                          the analyses in the registry
```

- `kcal apply` refuses a flagged result: the flags it was emitted with plus the flags it gets now
  (current policy, the value now in the file). `--allow-no-unc` does not clear a stored `no_unc`
  flag.
- It refuses a record when the ledger holds a newer emit or apply for the key, unless `--force`
  (journaled with who and when). Every refused apply is journaled.
- `kcal emit` is how to analyse a run whose in-run analysis was deferred or failed. It reads the run,
  never writes it, and its result is not written back by itself.

Lab rule for agents: never run `kcal apply` on a flagged result, or on a run that is not your own
agent-launched calibration, without the user's approval for that run id.

---

## Who decides: declare and veto

- The **experiment** declares the write-back (`write_back=True`, the default of `calibrates`).
- A **submitter may veto** it, never force it:
  - `kq run|submit ... --no-write-back` (the job runs with `WAXX_CAL_NO_WRITE_BACK=1`; the queue
    refuses `write_back: true` from a submitter);
  - `run_lock.py --no-write-back` (agents);
  - `WAXX_CAL_NO_WRITE_BACK=1` in the environment of any run.
- A test run passes the veto (the `/test-experiment` skill does).

A vetoed result is still analysed, recorded and printed, with the `kcal apply` command to apply it
later.

## What is never written back

- **Constants inside `kexp/calibrations/*.py`** (slopes, intercepts, meshes of the `@portable`
  conversion functions). They are compiled code; write-back targets must be `ExptParams` values.
- Derived keys (assigned in a `compute_*` method or anywhere outside `__init__`), scanned keys, and
  anything flagged.

---

## The rabi_pi_time analysis

`kexp/analysis/calibrations/rabi_pi_time.py`. From a 1-D pulse-length scan it fits the Rabi flop
with `waxa.analysis.rabi.fit_rabi` and returns `pi / omega = 1 / (2 f_Rabi)`, the **rate** pi time
(the K machine's models subtract the turn-on, `t_raman_pulse_offset`, themselves, so
`t_raman_pi_pulse` must not include it). The commanded pi time (dead time included) is kept in the
record for reference and never written. The uncertainty is the fit's, from the covariance; with no
finite uncertainty, `unc` is None and the result is flagged. Shots with a non-finite pulse length or
signal are left out and counted; nothing else is left out.

Options: `signal` (attribute path on `ad`, default `atom_number`), `xvar`, `model` (default `auto`:
decay envelope by AICc) and `noise`.

**Weighting: `noise="unweighted"` by default here.** waxa's `fit_rabi` keeps its own default
(`noise="auto"`, "sem" when there are repeats) for every other caller - that was not changed. The
choice is from a coverage study on synthetic flops with a known pi time
(`kexp/analysis/calibrations/coverage_study_rabi_pi_time.py`, seeds and cases in the file;
2026-10-09, 300 seeds per row). An honest error bar has pull std about 1, about 68 % of pulls
within 1 sigma and 95 % within 2:

```
case                     noise         n fail pull std  robust  |p|<1  |p|<2  bias %  rms %
-------------------------------------------------------------------------------------------
additive 30, 3 repeats   auto        300    0     1.29    1.34   0.55   0.90  -0.090  0.546
additive 30, 3 repeats   pooled      300    0     0.97    0.93   0.69   0.96  -0.055  0.435
additive 30, 3 repeats   unweighted  300    0     0.98    0.97   0.68   0.96  -0.056  0.431
additive 30, 1 repeat    auto        300    0     1.02    1.01   0.68   0.93  -0.063  0.770
additive 30, 1 repeat    pooled        0  300      nan     nan    nan    nan    +nan    nan
additive 30, 1 repeat    unweighted  300    0     1.02    1.01   0.68   0.93  -0.063  0.770
additive 30, 10 repeats  auto        300    0     1.06    0.97   0.69   0.94  -0.006  0.256
additive 30, 10 repeats  pooled      300    0     0.94    1.01   0.74   0.96  -0.015  0.236
additive 30, 10 repeats  unweighted  300    0     0.97    1.00   0.72   0.96  -0.015  0.236
mult 0.10, 3 repeats     auto        300    0     1.42    1.39   0.51   0.84  -0.031  0.938
mult 0.10, 3 repeats     pooled      300    0     0.99    1.02   0.68   0.96  +0.055  0.707
mult 0.10, 3 repeats     unweighted  300    0     0.97    0.96   0.71   0.96  -0.012  0.763
mult 0.10, 5 repeats     auto        300    0     1.20    1.15   0.60   0.92  -0.058  0.597
mult 0.10, 5 repeats     pooled      300    0     0.88    0.87   0.73   0.99  -0.046  0.475
mult 0.10, 5 repeats     unweighted  300    0     0.87    0.87   0.72   0.98  -0.050  0.526
mult 0.25, 3 repeats     auto        300    0     1.41    1.45   0.49   0.83  -0.204  1.888
mult 0.25, 3 repeats     pooled      300    0     0.94    0.93   0.72   0.96  -0.132  1.368
mult 0.25, 3 repeats     unweighted  300    0     0.91    0.93   0.72   0.97  -0.160  1.605
mult 0.25, 5 repeats     auto        300    0     1.28    1.34   0.56   0.87  -0.055  1.337
mult 0.25, 5 repeats     pooled      300    0     1.04    1.17   0.65   0.96  -0.019  1.167
mult 0.25, 5 repeats     unweighted  300    0     0.97    0.88   0.73   0.96  -0.045  1.343
```

Reading it:

- **`auto` understates the error in 5 of the 6 cases with repeats** (pull std 1.20-1.42, 49-60 %
  within 1 sigma). It is calibrated only for 10 repeats of additive noise (1.06); without repeats
  it is the unweighted fit.
- `pooled` and `unweighted` are calibrated in every case here (pull std 0.87-1.04; 0.87-0.88 at
  10 % multiplicative noise with 5 repeats is slightly conservative). `pooled` fails outright
  without repeats, so `unweighted` is the default: it works with and without repeats.
- Bias is small against the scatter: abs(bias) <= 0.16 % for pooled / unweighted (rms 0.24-1.6 %);
  `auto` reaches -0.204 % (rms up to 1.9 %).
- An earlier, unrecorded scratch run seemed to show one catastrophic `pooled` fit at 10 %
  multiplicative noise with 5 repeats. The recorded study does not reproduce it, so that claim is
  withdrawn and not counted as evidence.

The study is synthetic: it says how honest the error bar is for these noise models, not how the
real machine's noise looks.

---

## Integrity rules

- **A flagged result is never applied** - by the emit, by `kcal apply`, or by anyone. There is no
  override.
- **The ledger is append only.** Records are never edited or deleted (only a per-run JSON's apply
  state is updated); the run file's `calibration_emitted` attribute is only ever appended to, and
  only on a file marked `run_complete`.
- **Incomplete or dead runs are not calibrated.** The emit runs only inside the run's own `end()`
  after a complete save: a run liveOD saved INCOMPLETE, one that stopped short of its shots, one
  that was aborted, and one whose process died (it never reaches `end()`) produce no in-run result.
  Analysed later with `kcal emit`, an incomplete run is flagged `run_incomplete` and cannot be
  applied.
- **No uncertainty is made up.** Missing, zero or negative uncertainty is flagged.
- **Nothing is left out silently.** Every excluded shot is counted with its reason in the record
  and printed.
- **The run's own value is the baseline.** If the params file was edited during the run (or the run
  set the key itself), the result is flagged `file_changed`, not applied over the edit.
- **Every write-back is reversible** (`kcal revert <key>`) and stays uncommitted in git.

---

## Not yet

From `waxx/calibration/__init__.py` and the plan (phase 2), not built as of 2026-10-09:

- refreshing a waiting run's params at its start ("refresh at GO"), and the extra host-to-kernel
  params sync at the top of `init_kernel`;
- the experiment telling the queue at INIT_RUN which keys it calibrates (the queue reads
  `calibrates(...)` calls from the source with `ast` for its listing);
- policy thresholds (the table is empty by decision until the lab sets them).

## Code map

| Piece | File |
|---|---|
| Package overview and usage | `wax/waxx-src/waxx/calibration/__init__.py` |
| CalResult and the flag rules | `wax/waxx-src/waxx/calibration/record.py` |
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
