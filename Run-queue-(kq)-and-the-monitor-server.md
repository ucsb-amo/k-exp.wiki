# Run queue (kq) and the monitor server

Since 2026-10-09 the K machine has a **run queue**. It lives inside the **monitor server**, the
same process the Server Dashboard already runs to own the device-state file (see
[Real-time device control (Monitor)](Real-Time-Device-Control-(Monitor))). You hand it experiment
files; it runs them one at a time with `artiq_run`, on kong, as soon as the machine is free.

**`ar` is now the queue.** Since 2026-10-09 20:54:47 the `ar` shortcut runs `kq run`, the queue's
client: `ar my_expt.py` queues the file, waits for its turn, prints the run's output as before
(`Run ID: N` included) and exits with the run's exit code. The old direct path is still there as
**`ar_direct`** (`artiq_run --device-db %db%`).

> Status: phase 1 is live and was tested on hardware on 2026-10-09, 20:25-20:37 (details in
> [What was verified](#what-was-verified)). Phase 2 and some phase 1b items are **not built**; see
> [Not yet](#not-yet).

Contents: [Why](#why) - [Using it](#using-it) - [How it works](#how-it-works) -
[What changed for existing workflows](#what-changed-for-existing-workflows) -
[Troubleshooting](#troubleshooting) - [Not yet](#not-yet) - [Code map](#code-map)

---

## Why

Before the queue, every launcher (a person's `ar`, the agents' `run_lock.py`, the monitor server's
TOF loop, notebooks and ExptBuilders) decided for itself whether the machine was free, and a run
belonged to the terminal that started it. That gave three recurring problems:

- **Idle machine.** A chain of runs waited on whoever was supposed to launch the next one (an agent
  stuck on a permission prompt, a closed notebook). The queue launches the next job itself.
- **Several authorities.** Each launcher read liveOD in its own way. Now there is one gate (the
  shared classifier, `run_gate.classify`) and one process that launches (the monitor server).
- **Killed runs.** Killing the terminal, notebook or agent that started a run killed the run.
  A queued job is started *detached* by the server, so nothing on the submitting side can kill it,
  and the queue never kills anything on its own: cancelling a running job goes through liveOD's
  Abort. The one exception is a person's **force kill** (see [Cancel](#cancel)).

One process per chain: the monitor server is the only thing that launches queued runs, it runs
them strictly one at a time, and it keeps its records on kong's local disk.

---

## Using it

### Submitting

```
ar my_expt.py                       # = kq run my_expt.py: queue it, follow it, exit with its code
kq run my_expt.py                   # the same, by name
kq run my_expt.py n=3 -- -c MyExpt  # experiment arguments as artiq_run takes them
kq submit my_expt.py                # queue only, do not follow (= kq run --detach)
kq run my_expt.py --label tof_scan  # a short name for listings and the log file name
```

`kq run` first prints one line, `[kq] job <id> queued (position k; <why it waits>)`, then the
job's output exactly as the experiment writes it, then exits with the job's result (see
[Exit codes](#exit-codes)). Words after the file (`key=value`) and everything after `--` go to the
experiment; words starting with `-` must go after `--`, except negative numbers.

The queue refuses an argument or path that contains any of `& | < > ^ % " !` (for example
`x=50%`, which `artiq_run` itself accepts), and one that ends in a backslash. Such a run has to go
through `ar_direct`.

Options of `run` / `submit` / `insert`:

| Option | Meaning |
|---|---|
| `--label L` | a short name (default: the file's stem) |
| `--at HH:MM` or `--at EPOCH` | not before this time (local `HH:MM` is the next such time, so a time already past today means tomorrow) |
| `--depends-on ID [ID ...]` | only after these jobs have **saved**; if one ends failed / cancelled / skipped, this job is skipped |
| `--repeat N` | N runs of the file, one job each, in a chain (named `repeat-<first id>` unless `--chain` is given) |
| `--chain NAME` | jobs of a chain stop together: when one fails or is skipped, the chain's other queued jobs are cancelled |
| `--no-stop-on-failure` | a failed job does not cancel the rest of its chain |
| `--priority N` | only a placement hint within the owner's block (higher first); it never reorders the queue later |
| `--at-end` | put a person's job at the end instead of ahead of the queued agent jobs |
| `--no-write-back` | veto the experiment's calibration write-back (the job runs with `WAXX_CAL_NO_WRITE_BACK=1`; see [Calibration write-back](Calibration-write-back-(waxx.calibration))) |
| `--allow-drift` | run even if the file changed after submit (otherwise such a job is skipped at launch) |
| `--cwd DIR` | working folder on kong (default: the file's folder) |
| `--agent` | an agent's job (same as `WAXX_OWNER=agent` in the environment) |
| `--detach` | (`run`, `insert`) submit only, do not follow |

Examples:

```
kq submit calib_rabi.py --label rabi
kq submit hf_bec_scan.py --depends-on 41            # only once job 41 has saved
kq submit tof_check.py --at 23:30                   # not before 23:30
kq submit ramsey.py --repeat 5 --chain ramsey_night # five runs; one failure stops the rest
```

### The order, positions, insert and move

The queue has an explicit order. The next job to launch is the *eligible* job nearest the front.
Due times, dependencies, pauses and the hold only *gate* a job; they never reorder the queue.

- A new job goes to the end, except that **a person's job is placed ahead of every queued agent
  job** (unless `--at-end`). An agent can never place a job ahead of a queued person's job (its
  position is moved to just after the last one, and the reply says so).
- Positions count from 1 (the front), as `kq list` shows them.
- `kq insert <file.py> --at-index N | --before ID | --after ID` submits at a position.
  `--before` / `--after` are **positions only**; a dependency is `--depends-on`.
- `kq move <id> --to N | --before ID | --after ID` moves a queued job. Launching or running jobs
  never move. An agent may move only agent jobs.
- `kq edit <id> ...` changes a queued job: `--argv`, `--label`, `--depends-on` /
  `--depends-on-none`, `--chain`, `--stop-on-failure` / `--no-stop-on-failure`, `--no-write-back` /
  `--write-back-default`, `--at` / `--no-at`, `--allow-drift` / `--no-allow-drift`, and
  `--pause` / `--unpause` (pauses that one job only).

### Looking at it

```
kq list                 # the jobs (queued, in the slot, the last 10 ended) and the queue's state
kq list --all           # every job the server keeps
kq show 42              # one job: why it waits, its record, its last output lines
kq tail 42 -f           # its log so far; -f follows it to the end
kq status               # the queue's state only (exit 0 free, 5 busy)
```

`kq list` shows each job's position, submitter, experiment class (read from the file with `ast`,
never imported), an estimate marked `est.` (the median duration of the last saved runs of the same
file, or liveOD's shot count for the running job: an estimate, not a promise) and why it waits.
A `*` after the label marks a queued job whose file changed since submit.

**`kq status` is not machine occupancy.** It reports the queue only (a job in the slot, or a
person's hold). It never asks liveOD, the run fence or the run loops, so a direct `artiq_run` run
or a run loop does not show in it. For "is the machine free?" use the Server Dashboard (liveOD and
the monitor panel) or, for agents, the run-experiment skill's `occupancy.py`, which asks liveOD,
the fence, the loops, the hold and the queue together (`run_gate.assess`).

### Owners: person and agent

Every job and every request that changes something carries an **owner**: `person` or `agent`.
kq acts for a person unless the environment says `WAXX_OWNER=agent` (or `--agent` is given).
Claude sessions get `WAXX_OWNER=agent` from the workspace `.claude/settings.json`. An agent's jobs
show `WAXX_AGENT_LABEL` as their submitter when it is set; a person's show `user@host`.

What an agent may not do: cancel, move or edit a person's job; release a person's hold; resume
(or replace) a person's pause. The server refuses these and kq prints the refusal.

The one exception (2026-11-17): **a person directly tells an agent to release the hold.** The
agent then runs `kq release --instructed-by <who> --hold-since <start>`, where `<start>` is the
hold's start as `kq status` shows it (`HH:MM:SS`, or `MM-DD HH:MM` for a hold from an earlier
day). The server releases only a hold with that start and journals `instructed_by` on the
`run_queue_release` record. The permission covers that one hold: once it is released, no later
hold has the same start, so the instruction cannot be reused. A server older than this change
ignores the two fields and still refuses.

### Cancel

```
kq cancel 42            # asks first when the job is running
kq cancel 42 --yes
```

- **A queued job** is cancelled at once. Nothing else is touched.
- **A running job is never killed.** The queue sends liveOD's **Abort** (a `RESET` naming that
  job's run id, source `queue`), but only if liveOD's run in progress is that job's run. The run
  stops at its next shot and **liveOD discards its data file**, exactly as for the Abort button.
  The job stays `running` until its process ends, then ends `cancelled` (or `saved`, if it saved
  before the Abort reached it). There is no "stop but keep the data" yet (see [Not yet](#not-yet)).
- Ctrl-C in `kq run`: while the job is queued it cancels it (and any later jobs of the same
  submission still queued). While it runs, kq asks once on a terminal "abort the run? it discards
  its data file [y/N]"; anything but `y`, or no terminal, leaves the run going and prints how to
  follow or cancel it. A second Ctrl-C while following an abort just leaves.

**Force kill** (`kq kill <id>`, or the panel's right-click **Force kill**; a person only, the server
refuses an agent) is for when liveOD's Abort cannot reach the run: liveOD or the terminal closed,
or the queue is out of step. It kills the job's process tree, checking each pid against its
recorded creation time. **No cleanup runs**: coils, AOMs and shutters stay as the run left them
until the next run or the monitor sets them. liveOD is told `RUN_EXITED`, so the run's file is
kept as it was (not saved, not deleted), and a pending Abort is never sent after it.

### Pause, hold, release

```
kq pause [--all] [--reason R]   # stop launching agent jobs (--all: every job); the running one is not touched
kq resume [--all]
kq hold [reason]                # a person's hold: agents' jobs wait; lapses by the lab's rule
kq hold --never [reason]        # ... never lapses by itself (hands-on work)
kq hold --for 2h | --until 21:00   # ... lapses at that time
kq hold                         # on a hold that is on: counts as activity (and with an option
                                # above, changes how it lapses)
kq release                      # lift it
kq release --instructed-by jp --hold-since 14:03:11   # an agent, told by a person to (above)
```

The **person hold** means "a person has the machine". While it is on:

- agent jobs in the queue wait (a person's own queued jobs still go);
- the monitor server's run loops (the TOF loop), yielding or holding, end after their run in
  progress and do not start;
- the agents' occupancy check reports the machine busy (`held`).

A request releases it, and an agent may not release a person's hold unless a person told it to
release that one (see above). Since 2026-11-16 a hold also
**lapses by itself** under a rule set in advance, so a forgotten hold does not block the machine
all night (see [When a hold lapses](#when-a-hold-lapses)). The server logs a reminder every 30
min while it is on. It is kept in `person_hold.json` next to the queue's files, with its last
activity, so a server restart does not drop it; if that file cannot be read, the server starts
**held**, never lapses, and a person must release it.

#### When a hold lapses

Each hold has an *expiry*: the lab's rule (the default), **never** (`kq hold --never`, or "Never
lapses" in the Hold dialogs: hands-on work), or a set time (`--for` / `--until`). The lab's rule is
`kexp/config/person_hold.py` (`HOLD_POLICY`, read when the monitor server starts):

- a hold set by a **Reset in liveOD** lapses an hour after the last person activity, at any hour;
- **any** hold lapses in quiet hours (19:00-07:00 and all weekend) once an hour has passed with no
  person activity; a hold idle since the afternoon lapses at 19:00.

Person activity, as the monitor server sees it: a hold request while the hold is on, a person's
Reset in liveOD, a person's queue or loop request, a Device Control change, a composite op or
scene, the trust / fence buttons, a run announcing itself (a request marked `owner: agent`, and the
monitor experiment's own traffic, never count; one without an owner counts as a person's). While a
person's queued job is in the slot or eligible to launch, the hold does not lapse at all. A set
time is not moved by activity, but it waits for a person's job too.

Every hold line (`kq status`, the Monitor panel, liveOD's badge, the Sequences tab) ends with how
it ends: "-- lapses at 21:30 unless a person is active", "-- lapses at 21:30", or "-- never lapses
by itself". A lapse is logged (`PERSON HOLD LAPSED`) and journaled (`run_queue_hold_lapsed`, with
the rule, the last activity and what it was); a change of expiry is journaled as
`run_queue_hold_changed`. No agent decides a lapse, and an agent releases a hold only when a person told it to release that one.

The server sees only software activity: someone working on the optics table without touching the
software looks idle. For that, put the hold on with **never**.

Ways it goes on: `kq hold`, the **Hold...** button in the Monitor panel, and **a person's Reset in
liveOD** (see [Person hold rules](#person-hold-rules)).

### Where the logs live

Everything is on **kong's local disk**, in the queue folder of the account that runs the Server
Dashboard: `~/.waxx/run_queue` by default (`WAXX_RUN_QUEUE_DIR` moves it).

| File | What |
|---|---|
| `queue.json` | every job not yet ended plus the last 500 ended ones (atomically replaced on every change) |
| `journal.jsonl` | one line per transition, append only (every job, forever) |
| `logs/<id>_<label>.out` | the job's stdout and stderr, as the experiment printed them, after two header lines (`-- run queue ...` and `$ <command>`) |
| `person_hold.json` | the hold |

The same transitions also go to the monitor server's ops journal (`LOG_DIR/ops_journal/`, kinds
`run_queue_*`). `kq tail <id>` and the panel's **Show log** read a job's log over the network from
any PC.

### The monitor panel in the Server Dashboard

The dashboard runs the monitor server headless; its panel (the `monitor` entry) is one page,
usable over the network from any PC:

- **State bar** (on top) - one sentence: *Live control ready / starting / off*, or *paused* with
  the run that has the machine. A normal run is blue, never red. **Start live control** shows only
  while it is off and no run is known; **Start liveOD** only while liveOD can be started; the
  warning that the device tabs may not match the hardware only when no run has the machine (the
  run's end state settles it). **Loops** opens the loop cards (Start / Stop; the only GUI with
  them) with the active or waiting loop named beside it; **⋯** has Start / Restart live control
  and warm start; the arrow opens the details and the last ops-journal records.
- **Queue table** - the queue's state (idle / running / launching / waiting / paused / held), the
  alarm banner, the person hold with Hold / Release, Pause / Resume for agent jobs and for all
  jobs, and one row per job (place, id, state, owner / submitter, label, class with `[cal]` when it
  declares calibrations, file, run id, priority, due, after / chain, estimate, a source-changed
  warning, why it waits, when and by whom). A filter dropdown picks **All**, **Last N** (the
  default, N = 15: the last N ended jobs plus every pending one) or **Pending**. An ended run that
  had no file (`save_data=False`, the job's `no_file`) is shown gray unless it failed.
- **Per-job right-click menu** - log, source, run again, edit, move, remove, abort, force kill.
  **Run again** / **Run next** queue at once, without a question. With several rows selected, run
  again / next, move to top / bottom, remove and copy act on all of them.
- While a person hold or a pause is on, the button that ends it is amber, the HELD banner's colour
  (`theme.HELD`).

The queue is driven from this panel or with `kq`; the Device Control GUI does not show it. The
table's default columns are #, state, file (the name; red when it changed since submit), label,
run and est.; the header's right-click menu shows others (filepath is the full path), saves the
layout as this PC's default (**Save as default columns**), and holds Follow new jobs and Refresh
list. The counts other than queued are in the tooltip beside the filter.

### Exit codes

| Code | Meaning |
|---|---|
| 0 | the job saved (`run`, `tail -f`); the request was done; `status`: queue free |
| 1 | the job failed without an exit code of its own (including exit 0 while liveOD did not save) |
| N | the job failed with the experiment's own exit code N |
| 2 | bad command line |
| 3 | the job was cancelled or skipped |
| 4 | no run queue is beaconing (no monitor server, or one without a queue) |
| 5 | `status` only: queue busy (a job in the slot, or a person's hold) |
| 6 | the queue refused the request, or the monitor server did not answer |
| 130 | interrupted (Ctrl-C) |

An experiment's own exit code is passed through, so 3-6 could in principle also be one; `kq show
<id>` tells. kq never falls back to a direct run: with no queue it exits 4 and says to use
`artiq_run --device-db %db% <file>` or start the Server Dashboard.

---

## How it works

### The slot and the jobs

A job is one run of one file: its absolute path on kong and the file's SHA-256 at submit, extra
`artiq_run` arguments, working folder, label, owner, priority, optional due time, the jobs it
depends on, an optional chain, and the submitter's write-back veto. States:

```
queued -> launching -> running -> ending -> saved | failed
queued -> cancelled | skipped          (never launched)
running -> cancelled                   (liveOD's Abort, then its process ended)
```

There is **one slot**. A queued job is *eligible* when its due time has passed, every dependency
has saved, it is not paused (by itself, by "all", or - for an agent's job - by "agent"), and - for
an agent's job - no person's hold is on. The server's watch thread calls the queue every 0.5 s;
the queue polls liveOD at most every 2 s, and afresh before a launch, an Abort and reading an
outcome.

### The gate

The next job launches only when the previous job's process has exited and the machine is free:

1. the server is not restarting and its `queue.json` can be saved;
2. nothing of the server's own holds the machine (a state reset, the monitor starting);
3. no run loop is active (see [Loops](#run-loops-yields-or-holds));
4. liveOD and the run fence, read by the shared classifier `run_gate.classify`, say free.

The classifier's states:

| State | Meaning | Waivable by the queue |
|---|---|---|
| `free` | no run in progress, no Abort pending, no fence | - |
| `live` | liveOD is saving, or a run is in progress and alive by its timing (a shot within max(120 s, 5 shot periods), or no shot yet within 600 s of INIT_RUN), or a run announced itself to the monitor server | no |
| `reset_pending` | an Abort is pending in liveOD | only if the run's process is known dead **and** the run has no data (0 shots, 0 frames, 0 pushed arrays) |
| `dead_client` | a run is in progress, no Abort, and its process is known dead (or liveOD heard it exit) | yes: the next INIT_RUN supersedes it; its file is closed with what it has, not deleted |
| `wedged` | a run is in progress, nothing has happened for longer than the limits, and its process is alive or cannot be checked | no: a person must look |
| `unknown` | POLL failed or the fence could not be read | no |
| `held` | a person's hold (reported by `assess` / occupancy, not by `classify`) | no |

"Known dead" needs the run's `client_pid`, its `client_host` equal to this machine, and Windows
saying the process has ended (or the pid now belongs to another process: creation times differ).
A run from another PC is never "known dead". A waived run is logged and journaled
(`run_queue_waived`).

An eligible job waiting more than 10 min with nothing running, while the gate is *blocked*
(anything but a legitimately busy machine), raises an **alarm**: one WARNING and journal record per
10 min, `alarm` in the status and a banner in the Queue tab, cleared by the next launch.

### Launch, launcher tags and liveOD's fields

At launch the file's SHA-256 is computed again. A file changed since submit is **skipped**
("source changed since submit") unless the job allows drift. The job is saved as `launching`
*before* its process starts, so a server that dies in between never launches it twice.

The command is the monitor server's direct command, `%kpy% & artiq_run --device-db "%db%" <file>
<argv>` (`monitor_manager.ar_command`; it no longer uses `ar`, or the monitor would queue behind
itself). The job's environment adds:

| Variable | Value | Used by |
|---|---|---|
| `WAXX_LAUNCHER` | `kq` | the experiment sends it to liveOD at INIT_RUN (`launcher`); a queue-launched run does not restart the monitor at its end |
| `WAXX_QUEUE_JOB` | `<id>:<token>` | sent at INIT_RUN (`queue_job`), so the queue knows which liveOD run is its job's |
| `WAXX_OWNER` | the job's owner | |
| `WAXX_CAL_NO_WRITE_BACK` | `1` when the submitter vetoed write-back | the calibration emit |
| `PYTHONUNBUFFERED`, `PYTHONIOENCODING` | `1`, `utf-8` | the log is written as printed, in UTF-8 |

With any `WAXX_LAUNCHER` set, an experiment always prints `Run ID: N` (whatever `WAX_VERBOSITY`),
so launchers can read it from the output. The launchers liveOD knows are `run_lock`, `run_loop` and
`kq` (`run_gate.KNOWN_LAUNCHERS`).

Since 2026-10-09 every experiment sends at INIT_RUN, and liveOD's `POLL` reports, the run's client:
`client_pid`, `client_host`, `client_started` (the process creation time), `launcher` and
`queue_job`. The queue matches its job to liveOD's run by `queue_job`; the `Run ID:` line in the
log is the fallback. See [LiveOD](LiveOD---Camera-acquisition-and-previewer) for the other new POLL
fields.

### Detached launch and re-adoption

The Server Dashboard stops and restarts its servers with a process-tree kill. So that a job
outlives the monitor server, the server starts a short-lived *launcher* process
(`python -m waxx.util.device_state.detached`), which starts `cmd /c <command>` with its output
appended to the job's log, in a new process group with no window, prints the pid and exits once the
server holds a handle to the process. The job's parent is then gone and it is outside the server's
tree. Nothing in this path ever terminates a process.

At a server restart the queue reads `queue.json` back:

- a `running` job whose process is still alive (same pid **and** same creation time) is adopted and
  followed as before;
- a `running` job whose process is gone is judged from liveOD's record (saved, or failed "server
  restarted; process gone");
- a job left `launching` is never launched again; it is looked for in liveOD for up to 300 s, then
  ended failed.

(This is the code's design. A job surviving a dashboard restart of the monitor server was not part
of the 2026-10-09 hardware test.)

A finished job is judged as the run loop judges its runs: exit code 0 **and** liveOD's outcome
"saved" means saved; anything else is failed, with the reason. If a job's process exits while
liveOD still has its run open, the queue tells liveOD the run exited (RUN_EXITED on the process's
behalf; liveOD refuses that for a run with data while an Abort is pending).

### Person hold rules

- A **person's Reset in liveOD** (the window's Reset / Abort button, or a remote RESET with source
  `person` or no source) sets the hold. liveOD counts every Abort by source (POLL `reset_counts`,
  `reset_count`, `last_reset`), so the server sees even a quick Reset that liveOD cleared again
  between two polls. With the current liveOD this applies **whatever run the Reset was for**,
  including an agent's queued run.
- The one exception: a person presses Reset while **the person's own queued job** is launching and
  has no run id yet. That is taken as that job's cancel (the queue sends liveOD's Abort once the run
  has an id), and no hold is set.
- The queue's own Abort (source `queue`, a `kq cancel`) and an agent's (source `agent`,
  `reset_liveod.py --own-run`) never set it. Neither does liveOD's own abort of a run whose data
  file is unusable (source `liveod`).
- A hold set by a Reset is a person's hold: only a person releases it (`kq release`, the Release
  button, or an agent a person told to release it), or it lapses an hour after the last person activity (see
  [When a hold lapses](#when-a-hold-lapses)). Another Reset while it is on counts as activity.
- An older liveOD without the counts is watched by the level of `reset_requested`; that fallback
  exempts runs the queue launched for an agent. It misses a Reset cleared between two polls.

### Run loops: yields or holds

The monitor server's run loops (the BEC TOF loop, the file-picker "Experiment loop") record who
started them -- `person`, `agent` or `queue` -- and, since 2026-10-20, a **category**:

| Category | An agent's queued job | An agent's `run_loop` stop request |
|---|---|---|
| `yields` (default) | stops the loop after its run in progress; the queue starts it again when it has run out | accepted |
| `holds` | waits behind the loop for as long as it runs (no alarm: legitimate use) | refused, unless an agent started the loop |

A **person's** queued job stops either kind, as before; a person's stop request (or one with no
`owner`) is always accepted.

**Default: a `run_loop` start that names no category yields -- whoever sends it, a person's start
included.** This is the user's decision (2026-10-20): the TOF loop is the lab's idle filler, and
agents are to be able to stop a TOF loop a person started unless that person chose `holds`. It is
the one change for old callers: before 2026-10-20 a start without `"owner": "agent"` was a person's
loop and always held. Agent- and queue-started loops behave as before.

- Start request: `{"type": "run_loop", "action": "start", "loop": "auto_tof", "owner": "person" |
  "agent", "category": "yields" | "holds"}` (`owner` absent: `person`; `category` absent:
  `yields`; anything else is refused). The Monitor panel's loop card has a
  **yields to agents / holds** toggle left of ⚙, set to *yields* at
  every launch of the GUI; it is sent with the next Start, and the confirm names it. While the loop
  runs the toggle shows the loop's own category and is locked: to change it, stop and start again.
- Stop request: `{"type": "run_loop", "action": "stop", "loop": ..., "owner": "person" | "agent"}`.
  An agent's stop of a holding loop run for a person is refused with "... holds ...: an agent may
  not stop it" and journalled `run_loop_stop_refused`. Agents send `"owner": "agent"` (the skill's
  `loop_ctl.py` does); the server cannot tell an agent that sends no owner from a person.
- When a job is eligible and a loop is active, the queue asks the loop to stop gracefully (its run
  in progress finishes and saves; no monitor start), remembers it with its category and owner, and
  runs its jobs.
- When no job is eligible or running any more, with no hold and nothing paused, the queue starts
  the loop it stopped again: owner `queue`, the **same category**, and `on_behalf_of` = the owner it
  had (a person's holding loop that a person's job stopped comes back holding, for that person). A
  loop that latched off, or that someone else stopped in the meantime, is not started again.
- A loop's Start is refused while a job is in the slot or eligible now (jobs due later, held or
  paused leave it alone).
- Shown: `status_json.run_loops.<key>` and the `run_loop` broadcast carry `category`,
  `category_source` (`request` / `default`), `on_behalf_of` and `categories` (the server knows
  categories); the name beside the Monitor panel's Loops reads e.g. `BEC TOF loop running`, or
  `BEC TOF loop waiting for the queue` while the queue has it stopped, with the category and
  owner in its tooltip. Ops journal: `run_loop_start`
  (`category`, `category_source`), `run_loop_stop` (`owner`, `category`), `run_loop_stop_refused`,
  `run_queue_loop_stop` (`category`, `job_owner`, `loop_owner`), `run_queue_loop_resume`
  (`category`, `on_behalf_of`).

### Monitor restart on drain

A queue-launched run does not restart the monitor at its end (`WAXX_LAUNCHER=kq`; the experiment
prints a one-line note), because the next job follows at once. When the queue has launched jobs and
has none left to run (and no loop to restart), it asks the server to start the monitor. A monitor
restart that someone asks for while a job is in the slot or about to launch is deferred until the
queue runs out; a *blocked* gate (liveOD unreachable, a wedged run) never defers it.

### Restarting the monitor server

The dashboard's Restart / Stop on `monitor` (they ask first) is a process-tree kill: the
registry gives the monitor server no shutdown request, so whatever the server is doing is cut off.
`restart_on_crash` is off for it, so a server that dies on its own stays down until someone
presses Start. A job already running is detached and is not in that tree. The clean way is the
server's own request:

```python
from waxx.util.comms_server.comm_client import MonitorClient
MonitorClient().request({"type": "server", "action": "restart",
                         "by": "me@kong", "owner": "person"}, attempts=1)
```

- It is refused in the server's first 12 s, while a queue job is in its slot, while a loop has a run
  in progress, and while the monitor experiment is starting. An active loop between runs is stopped
  first (the request is refused if it does not stop in time).
- Accepted: no job launches any more, the loops end, held connections (the AWG agent) are released,
  the journal records `server_restart_requested`, the reply goes out, and the process exits with
  code **3**. From then until it exits, requests that would start work are refused with
  `server is restarting`; reads (list, show, tail, status) are still answered.
- The dashboard's supervisor starts a server that exits with code 3 again (after 0.5 s), whatever
  its crash policy, provided it ran at least 10 s; more than 3 requested restarts within 5 min
  marks it FAILED. Run without the supervisor (the GUI launcher, a terminal), exit 3 is just an
  exit.
- `"action": "shutdown"` does the same and exits 0 (not restarted).

There is no `kq` command for this yet. (The restart request was landed before the 2026-10-09
hardware test; that test restarted the whole Server Dashboard instead.)

---

## What changed for existing workflows

- **`ar <file>.py` queues.** It returns only when the job has waited its turn and ended. The job's
  stdout and stderr are merged into one stream; `Run ID: N` lines still parse; kq adds `[kq] ...`
  lines and the log's two header lines. The job's stdin is empty, so an experiment that calls
  `input()` cannot run through the queue.
- **`ar_direct <file>.py`** (and `artiq_run --device-db %db% <file>.py`) is the direct path,
  outside the queue, as `ar` was before. Nothing gates a direct run: check the Queue tab or
  `kq list` first. A direct run started while a queue job runs takes over liveOD the way any second
  run does (see "Run identity" on the [LiveOD](LiveOD---Camera-acquisition-and-previewer) page).
  To undo the flip: rename `ar.lnk` away and copy `ar_direct.lnk` to `ar.lnk`
  (`k-exp/kexp/_bat/shortcuts/README.md`).
- **`ar` is a `.lnk`, not a `.bat`**, because after a Ctrl-C cmd's "Terminate batch job (Y/N)?"
  loses kq's exit code. `kq.bat` and `ar_queue.bat` exist as terminal conveniences with that caveat.
  `kq.exe` comes from `uv sync` (waxx's console script); another PC needs `git pull` and `uv sync`
  before its `ar` works (not checked on other PCs).
- **The file that runs is kong's copy.** kq makes a relative path absolute on your PC, hashes your
  copy and sends the hash; the queue refuses the job if kong's copy at that path differs ("your copy
  differs from kong's"), and refuses a file kq could not read from another PC.
- **Roots.** The file must lie under `%code%` or `C:\lab\skynet_log` as seen on kong
  (`WAXX_RUN_QUEUE_ROOTS`, `os.pathsep`-separated, overrides). A builder that writes its file to
  `%TEMP%` is refused (exit 6).
- **ExptBuilders and other `%kpy% & ar ...` callers** (M-LOOP interfaces, Rydberg and tweezer-balance
  builders, notebooks; more than 20 places) now go through the queue: a person's job unless the
  environment has `WAXX_OWNER=agent`, run in the file's folder on kong (or `--cwd`), and killing the
  caller no longer ends the run (`kq cancel <id>` does, by liveOD's Abort). The shared builder file
  `kexp/experiments/ml_expt.py` is hashed at submit and at launch: a job whose file changed in
  between is skipped (exit 3). That does not protect against a write in the second or two between
  the launch hash and `artiq_run` reading the file, and files imported from beside it are not hashed
  at all. Give each builder a private file under `%code%` (or `C:\lab\skynet_log`) and do not
  rewrite it while its job is queued or running.
- **The agents' `run_lock.py` stays direct.** Since the flip it rewrites a command word `ar` (any
  case, at the start or after `&` / `&&`) to the full `.venv\Scripts\artiq_run.exe --device-db
  "%db%"` path and prints a note; its CLI, output and exit codes are unchanged. Other shapes (`call
  ar`, `|| ar`, `(ar ...)`, `"ar"`, `ar.bat`) are not rewritten, go through the queue, and get a
  warning.
- **The agents' lab guard** asks for approval on `kq run|submit|insert <file>.py`, as it does for
  `ar` and `artiq_run`.
- **The monitor server's own launches** (the monitor experiment, the run loops, MOT Observe, the
  queue's jobs) use `artiq_run` directly.

---

## Troubleshooting

**My (an agent's) job just waits, and the reason says a loop "holds".** By design: an agent's job
never stops a holding loop. A person stops it (the Monitor panel's Loops), or starts it
again as *yields*. Since 2026-10-20 a loop started with no category yields, so this happens only
when someone chose `holds`. (Before 2026-10-20 the reason read "was started by a person": every
loop started without `"owner": "agent"` held; on 2026-10-09 loops started by `loop_ctl.py` / TOF
drivers carried no owner and held for that reason.)

**`server is restarting` (exit 6).** The monitor server accepted a restart request and is about to
exit. Wait until the dashboard shows it running again (it is restarted 0.5 s after it exits, unless
it was up less than 10 s), then submit again. Reads keep working meanwhile.

**Agent jobs wait with "held: Reset in liveOD at HH:MM:SS".** Someone pressed Reset in liveOD and
the server put on a person's hold. Only a person can lift it: `kq release` (as a person) or
Release in the Monitor panel. An agent may not on its own, but a person can tell an agent to
release it (`--instructed-by`, `--hold-since`; see above). Left alone, it lapses an hour after
the last person activity (the hold line says when); see [When a hold lapses](#when-a-hold-lapses).

**"your copy differs from kong's" / "could not be read to check that it matches" (exit 6).** You
submitted from another PC and your file at that path is not byte-identical to kong's, or kq could
not read it. Sync the file (git pull on kong, or copy it), or submit on kong.

**"... is outside the folders the queue runs files from" (exit 6).** The file is not under
`%code%` or `C:\lab\skynet_log` on kong. Move it there, or set `WAXX_RUN_QUEUE_ROOTS` in the
monitor server's environment (that needs a server restart). From another PC, a path under that
PC's own `%code%` is mapped to the same place under kong's `%code%` (since 2026-10-22; kq sends
`client_code_root`), so `C:\Users\<you>\code\k-exp\...` runs kong's copy of the same file; the
two copies must still match byte for byte.

**"no such file on kong: ... put it in the workspace on both PCs" (exit 6).** You submitted from
another PC and kong has no file at that path (after the `%code%` mapping above). Commit and pull
it on kong, or copy it there and submit kong's path.

**"no run queue is beaconing" (exit 4).** No monitor server answers (Server Dashboard down, or the
monitor server stopped or crashed). Start it from the dashboard, or use `ar_direct` for a direct
run.

**"source changed since submit" (skipped, exit 3).** The file was edited between submit and
launch. Submit again, or use `--allow-drift` if that is what you mean.

**ALARM in the Queue tab.** An eligible job has waited more than 10 min with nothing running and the
gate blocked. The banner says why (liveOD unreachable, a `wedged` run, an Abort pending on a run
with data, ...). A person has to look; the queue does not waive those.

**Kong loses the lab network a few seconds after the monitor server starts.** It is not the monitor
server. Kong's servers together send too many broadcasts and the lab switch pauses kong's network
port; the monitor server is only the last one started. See
[Demons: Kong drops off the lab network when all its servers are running](Demons#kong-drops-off-the-lab-network-when-all-its-servers-are-running).

**`kq status` says free but the machine is busy.** `kq status` is the queue only. Look at liveOD
and the monitor panel (or `occupancy.py`).

---

## Not yet

Not built as of 2026-10-09:

- **Phase 1b follow-ups:** stop a running job but keep its data (`kq cancel --keep`: stop at the
  shot boundary, saved as stopped early); the estimated start ignores a job's due time; the psutil
  dependency.
- **Phase 2:** splitting `prepare()` so the next run can compile while one runs (`precompile`, with
  the wait-for-go at the socket to the core), and liveOD `RESERVE` / `START` of run ids ahead of the
  start. Today a job's whole `prepare()` (liveOD INIT_RUN, the run fence, camera setup) happens only
  after it is launched.
- A `kq` command for the server restart request.
- (From the plan, also not built: filler jobs instead of the special-cased TOF loop; the monitor,
  MOT Observe and the SLM TTL pulser as internal jobs on the same slot.)

---

## What was verified

On hardware, 2026-10-09 20:25-20:37 (Server Dashboard restarted first; the monitor server runs
the queue):

- `kq run` -> run **85637** saved 15/15 shots; `Run ID` streamed through the queue's tail; liveOD
  POLL showed `launcher=kq` and the job's `queue_job`; the monitor was restarted by the drain.
- Run **85640** was submitted while the TOF loop was active: the queue stopped the loop after its
  run, ran the job (saved 15/15), and started the loop again.
- `kq status`, `hold`, `release`, `show`, `submit --at` and `cancel` were exercised.
- The `ar` shortcut was switched to `kq.exe run` at 20:54:47; the old shortcut is `ar_direct.lnk`.

Not part of that test: a job surviving a monitor-server restart (re-adoption), `kq cancel` of a
*running* job, the `server` restart request, submissions from another PC.

---

## Code map

| Piece | File |
|---|---|
| The queue (jobs, scheduling, launch, records) | `wax/waxx-src/waxx/util/device_state/run_queue.py` |
| `kq` command line (reference and exit codes in its docstring) | `wax/waxx-src/waxx/util/device_state/kq.py` |
| Client (discovery, requests, follow) | `wax/waxx-src/waxx/util/device_state/run_queue_client.py` |
| Person hold | `wax/waxx-src/waxx/util/device_state/person_hold.py` |
| Shared gate classifier | `wax/waxx-src/waxx/util/device_state/run_gate.py` |
| Detached launch, re-adoption | `wax/waxx-src/waxx/util/device_state/detached.py` |
| Server wiring, `run_queue` and `server` requests | `wax/waxx-src/waxx/util/guis/monitor_server_gui.py` |
| Dashboard panel (Queue / State / Monitor) | `wax/waxx-src/waxx/util/guis/monitor_panel.py`, `run_queue_panel.py`, `monitor_state_panel.py` |
| Exit code 3 = restart requested | `wax/waxx-src/waxx/util/dashboard/exit_codes.py`, `server_supervisor.py` |
| Shortcuts and the flip | `k-exp/kexp/_bat/shortcuts/README.md` |
