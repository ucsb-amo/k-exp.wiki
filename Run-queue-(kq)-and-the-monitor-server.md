# Run queue (kq) and the monitor server

Experiments go through a **run queue** inside the **monitor server** (see [Real-time device control (Monitor)](Real-Time-Device-Control-(Monitor))). It runs files **one at a time** with `artiq_run` on kong (the lab control PC). **`ar my_expt.py` is `kq run my_expt.py`**: it queues the file, waits its turn, prints the output (`Run ID: N` included) and exits with the run's exit code. The old direct path is `ar_direct` (nothing gates it).

Terms: **liveOD** is the camera and data-saving server ([LiveOD](LiveOD---Camera-acquisition-and-previewer)); **person / agent** is who owns a job (a person at a PC, or an AI agent session); the **slot** is the one place a running job sits.

**Never kill a running job to stop it: use `kq cancel`, which sends liveOD's Abort (and the data file is discarded).**

## Everyday commands
```
ar my_expt.py                       # queue it, follow it, exit with its code
kq submit my_expt.py                # queue only, don't follow
kq run my_expt.py n=3 -- -c MyExpt  # experiment arguments (words starting with - go after --)
kq run my_expt.py --label tof_scan  # short name for listings and the log
kq submit hf_bec_scan.py --depends-on 41   # only once job 41 has saved
kq submit tof_check.py --at 23:30          # not before 23:30
kq list                             # queued jobs, the one running, last 10 ended
kq show 42                          # one job: why it waits, its record, last output
kq tail 42 -f                       # its log, following
kq cancel 42                        # queued: at once. Running: liveOD Abort (asks first)
kq hold [--never | --for 2h | --until 21:00]   # "a person has the machine": agent jobs wait
kq release                          # lift the hold
```

- A person's job goes ahead of queued agent jobs. Agents can't cancel, move or edit a person's job, or release a person's hold.
- The file that runs is **kong's copy**; it must match yours and lie under `%code%` or `C:\lab\skynet_log`.
- ⚠️ Arguments or paths containing `& | < > ^ % " !` or ending in a backslash are refused; use `ar_direct`.
- ⚠️ An experiment that calls `input()` can't run through the queue (stdin is empty).
- ⚠️ **`kq status` is not machine occupancy.** It reports the queue only (a job in the slot, or a person's hold), not liveOD, the run fence or loops. For "is the machine free?" use the Server Dashboard (liveOD + monitor panel) or, for agents, `occupancy.py`.
- ⚠️ A Reset in liveOD by a person puts on a **person hold**, so agent jobs wait. It lapses by itself ([rules](#when-a-hold-lapses)); use `kq hold --never` for hands-on work at the table.

## The monitor panel (Server Dashboard)
The `monitor` panel shows the queue state, the Hold/Pause buttons and one row per job. You can drive the queue from it or with `kq`; it works from any PC.

![Monitor panel: Live control ready bar, Loops, Start liveOD, Abort, Hold/Pause and the job table](images/kq-monitor-panel.png)

- Top bar: **Live control ready** (the monitor experiment; the arrow opens details and the ops journal), **Loops**, **Start liveOD** (only while no liveOD runs), **Abort** (liveOD's Abort for the run in progress).
- Toolbar: the filter (**All**, **Last** N, **Pending**), **Hold...** (puts on the person hold; reads **Release hold** while one is on), **Pause** (menu: agent jobs or all jobs).
- Row colours: green saved, red failed, blue the job in the slot, gray a run with no file (`save_data=False`).
- Right-click a row: **Show log**, **Open source** / **View source**, **Run again** / **Run again next**, **Edit...**, **Move**, **Remove from queue...**, **Abort run (discards its data)...**, **Force kill (no cleanup)...**, **Copy** (a `kq` command, the path, the run id).

> 📷 **Screenshot needed:** Monitor panel with the right-click menu open on a queued job row (Show log, Open source, Run again, Edit..., Move, Remove from queue..., Copy) and a second one on the running job (Abort run, Force kill).
> Save as `images/kq-job-context-menu.png` and replace this box with `![Right-click menu on a queue row](images/kq-job-context-menu.png)`.

## If something's wrong
- **An agent's job waits, reason says a loop "holds".** By design. A person stops it (Monitor panel > Loops) or restarts it as *yields*. Since 2026-10-20 this only happens if someone chose `holds`.
- **`server is restarting` (exit 6).** Wait until the dashboard shows the monitor running again, then resubmit.
- **Agent jobs wait with "held: Reset in liveOD at HH:MM:SS".** A person's hold. `kq release` or Release in the panel; an agent only if told (`--instructed-by`, `--hold-since`). Otherwise it lapses ([above](#when-a-hold-lapses)).
- **"no run queue is beaconing" (exit 4).** Monitor server or Server Dashboard is down. Start it, or use `ar_direct`.
- **"source changed since submit" (skipped, exit 3).** Resubmit, or `--allow-drift`.
- **`kq status` says free but the machine is busy.** It shows the queue only; check liveOD and the monitor panel (or `occupancy.py`).
- More cases (file mismatch, wrong folder, alarm, network loss): open "Reference: more troubleshooting" at the bottom.

Exit codes: 0 saved/ok, 1 failed, N the experiment's own code, 2 bad command line, 3 cancelled or skipped, 4 no queue beaconing, 5 `status` busy, 6 refused or no answer, 130 Ctrl-C. Full table below.

<details>
<summary><b>Reference: all kq options and examples</b></summary>

`kq run` prints `[kq] job <id> queued (position k; <why it waits>)`, then the job's output, then exits with the job's result ([exit codes](#exit-codes)).

- Words after the file (`key=value`) and everything after `--` go to the experiment. Words starting with `-` must go after `--`, except negative numbers.
- ⚠️ The queue refuses an argument or path containing `& | < > ^ % " !` (e.g. `x=50%`) or ending in a backslash. Use `ar_direct` for those.

Options of `run` / `submit` / `insert`:

| Option | Meaning |
|---|---|
| `--label L` | short name (default: the file's stem) |
| `--at HH:MM` or `--at EPOCH` | not before this time (a `HH:MM` already past today means tomorrow) |
| `--depends-on ID [ID ...]` | only after these jobs have **saved**; if one fails / is cancelled / skipped, this job is skipped |
| `--repeat N` | N runs of the file, one job each, in a chain (named `repeat-<first id>` unless `--chain` given) |
| `--chain NAME` | chain jobs stop together: when one fails or is skipped, the chain's other queued jobs are cancelled |
| `--no-stop-on-failure` | a failed job does not cancel the rest of its chain |
| `--priority N` | placement hint within the owner's block (higher first); never reorders later |
| `--at-end` | put a person's job at the end instead of ahead of queued agent jobs |
| `--no-write-back` | veto the experiment's [calibration write-back](Calibration-write-back-(waxx.calibration)) (job runs with `WAXX_CAL_NO_WRITE_BACK=1`) |
| `--allow-drift` | run even if the file changed after submit (otherwise skipped at launch) |
| `--cold` | never warm-start this job (see below) |
| `--cwd DIR` | working folder on kong (default: the file's folder) |
| `--agent` | an agent's job (same as `WAXX_OWNER=agent`) |
| `--detach` | (`run`, `insert`) submit only |

**Warm start** (on by default; **Monitor panel > ⋯ > Prepare the next run early (warm start)**, or `kq warm on|off`): while a job runs, the queue already starts the next job's process (importing and compiling) so the next run begins sooner. A job that declares calibrations, or one submitted with `--cold`, is never warmed.

```
kq submit calib_rabi.py --label rabi
kq submit hf_bec_scan.py --depends-on 41            # only once job 41 has saved
kq submit tof_check.py --at 23:30                   # not before 23:30
kq submit ramsey.py --repeat 5 --chain ramsey_night # five runs; one failure stops the rest
```

</details>

<details>
<summary><b>Reference: order, insert, move, edit, list</b></summary>

### Order, insert and move
The queue has an explicit order; the next job launched is the *eligible* job nearest the front. Due times, dependencies, pauses and the hold only *gate* a job; they never reorder.

- A new job goes to the end, except **a person's job goes ahead of every queued agent job** (unless `--at-end`). An agent can't place a job ahead of a queued person's job (it is moved to just after the last one, and the reply says so).
- Positions count from 1 (the front), as `kq list` shows.
- `kq insert <file.py> --at-index N | --before ID | --after ID`: submit at a position. `--before`/`--after` are positions only; a dependency is `--depends-on`.
- `kq move <id> --to N | --before ID | --after ID`: move a queued job. Launching or running jobs never move. An agent may move only agent jobs.
- `kq edit <id> ...` changes a queued job: `--argv`, `--label`, `--depends-on` / `--depends-on-none`, `--chain`, `--stop-on-failure` / `--no-stop-on-failure`, `--no-write-back` / `--write-back-default`, `--at` / `--no-at`, `--allow-drift` / `--no-allow-drift`, `--pause` / `--unpause` (that one job only).

### Looking at it
```
kq list                 # queued jobs, the one in the slot, the last 10 ended, and the queue's state
kq list --all           # every job the server keeps
kq show 42              # one job: why it waits, its record, last output lines
kq tail 42 -f           # its log so far; -f follows to the end
kq status               # queue state only (exit 0 free, 5 busy)
```

`kq list` shows position, submitter, experiment class (read from the file with `ast`, never imported), an `est.` (median duration of the last saved runs of the same file, or liveOD's shot count for the running job; an estimate) and why it waits. A `*` after the label means the file changed since submit.

</details>

<details>
<summary><b>Reference: owners, cancel and force kill</b></summary>

### Owners: person and agent
Every job and every state-changing request has an **owner**, `person` or `agent`. kq acts for a person unless `WAXX_OWNER=agent` is set (or `--agent`); Claude sessions get it from the workspace `.claude/settings.json`. An agent's jobs show `WAXX_AGENT_LABEL` as submitter; a person's show `user@host`.

**An agent may not:** cancel, move or edit a person's job; release a person's hold; resume or replace a person's pause. The server refuses.

**One exception (2026-11-17):** a person directly tells an agent to release the hold. The agent runs `kq release --instructed-by <who> --hold-since <start>`, where `<start>` is the hold's start as `kq status` shows it (`HH:MM:SS`, or `MM-DD HH:MM` for an earlier day).
- The server releases only a hold with that start and journals `instructed_by` on `run_queue_release`. A later hold has a different start, so the instruction can't be reused.
- A server older than this change ignores the two fields and still refuses.

### Cancel
```
kq cancel 42            # asks first when the job is running
kq cancel 42 --yes
```

- **A queued job** is cancelled at once.
- **A running job is never killed.** The queue sends liveOD's **Abort** (a `RESET` naming that job's run id, source `queue`), only if liveOD's run in progress is that job's. The run stops at its next shot and **liveOD discards its data file**, same as the Abort button. The job stays `running` until its process ends, then ends `cancelled` (or `saved`, if it saved before the Abort arrived). No "stop but keep data" yet.
- **Ctrl-C in `kq run`:** while queued, cancels the job (and later jobs of the same submission still queued). While running, asks once "abort the run? it discards its data file [y/N]"; anything but `y` (or no terminal) leaves the run going and prints how to follow or cancel it. A second Ctrl-C while following an abort just leaves.

**Force kill** (`kq kill <id>`, or the panel's right-click **Force kill**; people only) is for when liveOD's Abort can't reach the run (liveOD or the terminal closed, or the queue is out of step).
- It kills the job's process tree, checking each pid against its recorded creation time.
- ⚠️ **No cleanup runs:** coils, AOMs and shutters stay as the run left them until the next run or the monitor sets them.
- liveOD is told `RUN_EXITED`, so the run's file is kept as is (not saved, not deleted), and no pending Abort is sent after it.

</details>

<details>
<summary><b>Reference: pause, hold, release</b></summary>

### Pause, hold, release
```
kq pause [--all] [--reason R]   # stop launching agent jobs (--all: every job); running one untouched
kq resume [--all]
kq hold [reason]                # person's hold: agent jobs wait; lapses by the lab's rule
kq hold --never [reason]        # never lapses by itself (hands-on work)
kq hold --for 2h | --until 21:00    # lapses at that time
kq hold                         # on a hold already on: counts as activity (with an option, changes how it lapses)
kq release                      # lift it
kq release --instructed-by jp --hold-since 14:03:11   # an agent, told by a person to
```

The **person hold** means "a person has the machine". While on:
- agent jobs in the queue wait (a person's own queued jobs still go);
- the monitor server's run loops (TOF loop) end after their run in progress and don't start;
- the agents' occupancy check reports the machine busy (`held`).

It is stored in `person_hold.json` with its last activity, so a restart doesn't drop it. If that file can't be read, the server starts **held**, never lapses, and a person must release it. The server logs a reminder every 30 min. It goes on via `kq hold`, the **Hold...** button in the monitor panel, or **a person's Reset in liveOD** ([rules](#person-hold-rules)).

#### When a hold lapses
Since 2026-11-16 a hold lapses by itself, so a forgotten one doesn't block the machine all night. Each hold has an expiry: the lab's rule (default), **never** (`kq hold --never`, or "Never lapses" in the Hold dialogs), or a set time (`--for` / `--until`).

The lab rule is `kexp/config/person_hold.py` (`HOLD_POLICY`, read at monitor server start):
- A hold set by a **Reset in liveOD** lapses an hour after the last person activity, at any hour.
- **Any** hold lapses in quiet hours (19:00-07:00 and all weekend) once an hour passes with no person activity. A hold idle since the afternoon lapses at 19:00.

**Person activity** (as the server sees it): a hold request while on, a person's Reset in liveOD, a person's queue or loop request, a Device Control change, a composite op or scene, the trust/fence buttons, a run announcing itself. Requests marked `owner: agent` and the monitor experiment's own traffic never count; one with no owner counts as a person's.

- While a person's queued job is in the slot or eligible, the hold doesn't lapse at all. A set time isn't moved by activity but also waits for a person's job.
- ⚠️ The server sees only software activity: someone working at the optics table looks idle. For that, use **never**.
- Every hold line (`kq status`, monitor panel, liveOD badge, Loops cards) ends with how it ends: "-- lapses at 21:30 unless a person is active", "-- lapses at 21:30", or "-- never lapses by itself".
- A lapse is logged (`PERSON HOLD LAPSED`) and journaled (`run_queue_hold_lapsed`: rule, last activity); an expiry change is `run_queue_hold_changed`. No agent decides a lapse.

</details>

<details>
<summary><b>Reference: logs and exit codes</b></summary>

### Where the logs live
On **kong's local disk**, in the queue folder of the account running the Server Dashboard: `~/.waxx/run_queue` (`WAXX_RUN_QUEUE_DIR` moves it).

| File | What |
|---|---|
| `queue.json` | every unended job plus the last 500 ended (atomically replaced on each change) |
| `journal.jsonl` | one line per transition, append only, forever |
| `logs/<id>_<label>.out` | the job's stdout+stderr after two header lines (`-- run queue ...`, `$ <command>`) |
| `person_hold.json` | the hold |

The same transitions go to the monitor server's ops journal (`LOG_DIR/ops_journal/`, kinds `run_queue_*`). `kq tail <id>` and the panel's **Show log** read a log over the network from any PC.

### Exit codes
| Code | Meaning |
|---|---|
| 0 | job saved (`run`, `tail -f`); request done; `status`: queue free |
| 1 | job failed without its own exit code (including exit 0 while liveOD did not save) |
| N | job failed with the experiment's own exit code N |
| 2 | bad command line |
| 3 | job cancelled or skipped |
| 4 | no run queue is beaconing (no monitor server, or one without a queue) |
| 5 | `status` only: queue busy (job in the slot, or a person's hold) |
| 6 | queue refused the request, or monitor server didn't answer |
| 130 | interrupted (Ctrl-C) |

The experiment's own code is passed through, so 3-6 could also be one: `kq show <id>` tells. kq never falls back to a direct run: with no queue it exits 4 and says to use `artiq_run --device-db %db% <file>` or start the Server Dashboard.

</details>

<details>
<summary><b>Reference: monitor panel in detail</b></summary>

- **State bar** (top): one sentence: *Live control ready / starting / off*, or *paused* with the run that has the machine. A normal run is blue, never red.
  - **Start live control** shows only while it is off and no run is known; **Start liveOD** only while liveOD can be started.
  - **Loops** opens the loop cards (Start/Stop; the only GUI with them), with the active or waiting loop named beside it.
  - **⋯** has Start/Restart live control and warm start; the arrow opens details and recent ops-journal records.
- **Queue table:** queue state (idle / running / launching / waiting / paused / held), the alarm banner, the person hold with Hold/Release, Pause/Resume for agent jobs and for all jobs, and one row per job.
  - Row columns available: place, id, state, owner/submitter, label, class (`[cal]` if it declares calibrations), file, run id, priority, due, after/chain, estimate, source-changed warning, why it waits, when and by whom.
  - Default columns: #, state, file (red if changed since submit), label, run, est. The header's right-click menu shows others (filepath is the full path), saves the layout (**Save as default columns**, per PC), and holds **Follow new jobs** and **Refresh list**.
  - Filter dropdown: **All**, **Last N** (default N = 15: last N ended plus every pending), or **Pending**. Counts other than queued are in the tooltip beside it.
  - A run with no file (`save_data=False`, the job's `no_file`) is gray unless it failed.
- **Per-job right-click menu:** log, source, run again, edit, move, remove, abort, force kill.
  - **Run again / Run next** queue at once, without a question.
  - With several rows selected, run again/next, move to top/bottom, remove and copy act on all.
- While a hold or pause is on, the button that ends it is amber (`theme.HELD`).

</details>

<details>
<summary><b>Reference: how it works (gate, launch, person hold rules, loops, restart)</b></summary>

### How it works
Only needed for debugging. Code is in the [code map](#code-map).

### The slot, the gate, the alarm
A job is one run of one file (path on kong, SHA-256 at submit, args, folder, label, owner, priority, due time, dependencies, chain, write-back veto).

```
queued -> launching -> running -> ending -> saved | failed
queued -> cancelled | skipped          (never launched)
running -> cancelled                   (liveOD's Abort, then its process ended)
```

There is **one slot**. A queued job is *eligible* when its due time has passed, its dependencies have saved, it isn't paused, and (agent jobs) no person's hold is on. The server checks every 0.5 s; the queue polls liveOD at most every 2 s, and afresh before a launch or Abort.

The next job launches only when the previous process has exited and: the server isn't restarting, nothing of the server's own holds the machine, no run loop is active ([Loops](#run-loops-yields-or-holds)), and liveOD plus the run fence say free (`run_gate.classify`):

| State | Meaning | Queue may waive? |
|---|---|---|
| `free` | no run, no Abort pending, no fence | - |
| `live` | liveOD saving, or a run alive by timing (a shot within max(120 s, 5 shot periods), or none yet within 600 s of INIT_RUN), or a run announced itself | no |
| `reset_pending` | an Abort is pending in liveOD | only if the run's process is known dead **and** it has no data |
| `dead_client` | run in progress, no Abort, process known dead | yes: next INIT_RUN supersedes it; its file is closed, not deleted |
| `wedged` | run in progress, nothing happening beyond the limits, process alive or unknown | no: a person must look |
| `unknown` | POLL failed or fence unreadable | no |
| `held` | a person's hold (from `assess`/occupancy) | no |

- "Known dead" needs the run's `client_pid`, `client_host` = this machine, and Windows saying the process ended. A run from another PC is never known dead. A waived run is journaled `run_queue_waived`.
- **Alarm:** an eligible job waiting over 10 min with nothing running and a *blocked* gate raises a WARNING + journal record every 10 min and a red banner in the Monitor panel, cleared by the next launch.

### Launch
- The SHA-256 is recomputed at launch. A changed file is **skipped** ("source changed since submit") unless drift is allowed.
- The job is saved as `launching` *before* its process starts, so a dying server never launches it twice.
- Command: `%kpy% & artiq_run --device-db "%db%" <file> <argv>` (`monitor_manager.ar_command`).
- The job's environment adds `WAXX_LAUNCHER=kq`, `WAXX_QUEUE_JOB=<id>:<token>` (liveOD matches its run to the job by it; the log's `Run ID:` line is the fallback), `WAXX_OWNER`, `WAXX_CAL_NO_WRITE_BACK=1` if vetoed, and `PYTHONUNBUFFERED`/`PYTHONIOENCODING=utf-8`.
- With any `WAXX_LAUNCHER` an experiment always prints `Run ID: N`, and a queue-launched run doesn't restart the monitor at its end. Known launchers: `run_lock`, `run_loop`, `kq`.
- Every experiment reports its client (`client_pid`, `client_host`, `client_started`, `launcher`, `queue_job`) at INIT_RUN; liveOD's `POLL` returns them ([LiveOD](LiveOD---Camera-acquisition-and-previewer)).

**Detached launch:** jobs outlive the monitor server because a short-lived launcher (`python -m waxx.util.device_state.detached`) starts `cmd /c <command>` outside the server's process tree. At a server restart the queue re-reads `queue.json`: a live `running` job (same pid and creation time) is adopted; a dead one is judged from liveOD's record; a `launching` job is never relaunched (looked for in liveOD for 300 s, then failed). This design was not part of the 2026-10-09 hardware test.

A job is *saved* only if exit code is 0 **and** liveOD's outcome is "saved". If the process exits while liveOD still has the run open, the queue sends `RUN_EXITED`.

### Person hold rules
- A **person's Reset in liveOD** (Reset/Abort button, or remote RESET with source `person` or none) sets the hold, **whatever run it was for**, including an agent's queued run. liveOD counts Aborts by source (POLL `reset_counts`, `reset_count`, `last_reset`), so a Reset cleared between polls is still seen.
- **Exception:** Reset pressed while **their own queued job** is launching with no run id yet is taken as that job's cancel; no hold.
- **Never set a hold:** the queue's Abort (source `queue`), an agent's (`agent`, `reset_liveod.py --own-run`), liveOD's own abort of an unusable file (`liveod`).
- Only a person releases it (`kq release`, Release button, or an agent a person told to), or it lapses ([above](#when-a-hold-lapses)). Another Reset while on counts as activity.
- An older liveOD without the counts is watched by `reset_requested`; that misses a Reset cleared between polls.

### Run loops: yields or holds
The monitor server's run loops (BEC TOF loop, file-picker "Experiment loop") record who started them (`person`, `agent`, `queue`) and, since 2026-10-20, a **category**:

| Category | An agent's queued job | An agent's `run_loop` stop |
|---|---|---|
| `yields` (default) | stops the loop after its run; the queue restarts it afterwards | accepted |
| `holds` | waits behind the loop as long as it runs (no alarm) | refused, unless an agent started it |

A person's queued job or stop request always works.

**Default (user's decision 2026-10-20): a start naming no category yields, a person's included.** The TOF loop is the lab's idle filler. (Before 2026-10-20 a start without `"owner": "agent"` always held.)

- Start: `{"type": "run_loop", "action": "start", "loop": "auto_tof", "owner": "person"|"agent", "category": "yields"|"holds"}` (absent `owner` = person, absent `category` = yields).
- Stop: `{"type": "run_loop", "action": "stop", "loop": ..., "owner": ...}`. A refused agent stop is journaled `run_loop_stop_refused`. Agents must send `"owner": "agent"` (the skill's `loop_ctl.py` does); the server can't tell an agent with no owner from a person.
- The Monitor panel's loop card has a **yields to agents / holds** toggle left of ⚙, reset to *yields* at each GUI launch and locked while the loop runs (stop and start again to change).
- With an eligible job and an active loop, the queue stops the loop gracefully (run finishes and saves), runs its jobs, then restarts it (owner `queue`, same category, `on_behalf_of` the former owner). A loop that someone else stopped meanwhile is not restarted. A loop's Start is refused while a job is in the slot or eligible now.
- The panel reads e.g. `BEC TOF loop running` or `BEC TOF loop waiting for the queue`. Journal kinds: `run_loop_start`, `run_loop_stop`, `run_loop_stop_refused`, `run_queue_loop_stop`, `run_queue_loop_resume`.

### Restarting the monitor server
The dashboard's Restart/Stop on `monitor` is a process-tree kill (running jobs are detached and survive). `restart_on_crash` is off, so a crashed server stays down until someone presses Start. The clean way:

```python
from waxx.util.comms_server.comm_client import MonitorClient
MonitorClient().request({"type": "server", "action": "restart",
                         "by": "me@kong", "owner": "person"}, attempts=1)
```

- **Refused** in the server's first 12 s, while a job is in the slot, while a loop has a run in progress, or while the monitor experiment is starting.
- **Accepted:** launching stops, loops end, `server_restart_requested` is journaled, the process exits with code **3**, and work requests get `server is restarting` (reads still work). The dashboard supervisor restarts an exit-3 server after 0.5 s if it ran 10 s or more; over 3 requested restarts in 5 min marks it FAILED.
- `"action": "shutdown"` exits 0 (not restarted). There is no `kq` command for this yet.
- After the queue drains, it asks the server to start the monitor (a restart request while a job is in the slot is deferred until then).

</details>

<details>
<summary><b>Reference: what changed for existing workflows</b></summary>

## What changed for existing workflows
- **`ar <file>.py` queues** and returns when the job has ended. stdout/stderr merge; `Run ID: N` still parses; kq adds `[kq] ...` lines.
- **`ar_direct <file>.py`** (= `artiq_run --device-db %db% <file>.py`) is the direct path.
  - ⚠️ Nothing gates it. Check `kq list` first; a direct run during a queue job takes over liveOD like any second run.
  - To undo the flip: rename `ar.lnk` away, copy `ar_direct.lnk` to `ar.lnk` (`k-exp/kexp/_bat/shortcuts/README.md`).
- **`ar` is a `.lnk`, not a `.bat`** (after Ctrl-C, cmd's "Terminate batch job?" loses the exit code). `kq.bat` and `ar_queue.bat` (in `kexp/_bat/shortcuts/`) exist as terminal conveniences with that caveat. `kq.exe` comes from `uv sync`; another PC needs `git pull` and `uv sync` first (not checked on other PCs).
- **Kong's copy runs.** kq hashes your copy; the queue refuses the job if kong's copy at that path differs. Roots: `%code%` or `C:\lab\skynet_log` (`WAXX_RUN_QUEUE_ROOTS` overrides); a builder writing to `%TEMP%` is refused (exit 6).
- **ExptBuilders and other `%kpy% & ar ...` callers** (M-LOOP, Rydberg and tweezer-balance builders, notebooks; 20+ places) now queue: a person's job unless `WAXX_OWNER=agent`, run in the file's folder (or `--cwd`). Killing the caller no longer ends the run (`kq cancel <id>` does).
  - ⚠️ `kexp/experiments/ml_expt.py` is hashed at submit and launch; a changed file is skipped (exit 3). Imports from beside it aren't hashed. Give each builder a private file under `%code%` and don't rewrite it while queued or running.
- **Agents' `run_lock.py` stays direct:** it rewrites a command word `ar` (at the start or after `&`/`&&`) to the full `.venv\Scripts\artiq_run.exe --device-db "%db%"` path. Other shapes (`call ar`, `|| ar`, `(ar ...)`, `"ar"`, `ar.bat`) aren't rewritten, go through the queue, and warn.
- **Agents' lab guard** asks approval on `kq run|submit|insert <file>.py`, as for `ar`.
- **The monitor server's own launches** (monitor experiment, loops, MOT Observe, queue jobs) use `artiq_run` directly.

</details>

<details>
<summary><b>Reference: more troubleshooting</b></summary>

- **"your copy differs from kong's" / "could not be read..." (exit 6).** Your file differs from kong's or is unreadable. git pull on kong or copy it, or submit on kong.
- **"... outside the folders the queue runs files from" (exit 6).** Move the file under `%code%` or `C:\lab\skynet_log`, or set `WAXX_RUN_QUEUE_ROOTS` in the monitor server's environment (needs a restart). Since 2026-10-22 a path under another PC's own `%code%` maps to kong's `%code%` (kq sends `client_code_root`); the copies must still match byte for byte.
- **"no such file on kong: ... put it in the workspace on both PCs" (exit 6).** Commit and pull it on kong, or copy it there and submit kong's path.
- **ALARM banner in the Monitor panel.** An eligible job has waited over 10 min with nothing running and the gate blocked (liveOD unreachable, `wedged` run, Abort pending on a run with data). A person must look (the banner says which; start with liveOD's window).
- **Kong loses the lab network seconds after the monitor server starts.** Not the monitor server: [Demons](Demons#kong-drops-off-the-lab-network-when-all-its-servers-are-running).

</details>

<details>
<summary><b>Reference: why a queue, not yet built, what was verified, code map</b></summary>

**Why a queue:** the machine used to sit idle when whoever launched the next run was stuck; every launcher judged "is the machine free?" its own way; and killing the terminal, notebook or agent that started a run killed the run. Now one process launches, one shared gate (`run_gate.classify`) decides, and a queued job is started *detached*, so nothing on the submitting side can kill it. The queue never kills anything itself; cancelling a running job goes through liveOD's Abort (the one exception is a person's [force kill](#cancel)).

## Not yet (as of 2026-10-09)
- `kq cancel --keep` (stop a running job but keep its data); the estimated start ignores a job's due time; the psutil dependency.
- **Phase 2:** compile the next run's `prepare()` while one runs (`precompile`), and liveOD `RESERVE`/`START` of run ids ahead of the start. Today `prepare()` (INIT_RUN, run fence, camera setup) happens only after launch.
- A `kq` command for the server restart request.
- From the plan: filler jobs instead of the special-cased TOF loop; monitor, MOT Observe and the SLM TTL pulser as internal jobs.

## What was verified
Hardware test 2026-10-09 20:25-20:37 (Server Dashboard restarted first):
- `kq run` -> run **85637** saved 15/15 shots; `Run ID` streamed; liveOD showed `launcher=kq` and `queue_job`; the drain restarted the monitor.
- Run **85640**, submitted during the TOF loop: loop stopped after its run, job saved 15/15, loop restarted.
- `kq status`, `hold`, `release`, `show`, `submit --at`, `cancel` exercised. `ar` switched to `kq.exe run` at 20:54:47.
- **Not tested:** surviving a monitor-server restart, `kq cancel` of a *running* job, the `server` restart request, submission from another PC.

## Code map
| Piece | File |
|---|---|
| Queue (jobs, scheduling, launch, records) | `wax/waxx-src/waxx/util/device_state/run_queue.py` |
| `kq` command line (reference and exit codes in its docstring) | `wax/waxx-src/waxx/util/device_state/kq.py` |
| Client (discovery, requests, follow) | `wax/waxx-src/waxx/util/device_state/run_queue_client.py` |
| Person hold | `wax/waxx-src/waxx/util/device_state/person_hold.py` |
| Shared gate classifier | `wax/waxx-src/waxx/util/device_state/run_gate.py` |
| Detached launch, re-adoption | `wax/waxx-src/waxx/util/device_state/detached.py` |
| Server wiring, `run_queue` and `server` requests | `wax/waxx-src/waxx/util/guis/monitor_server_gui.py` |
| Dashboard panel (state bar on top, queue below) | `wax/waxx-src/waxx/util/guis/monitor_panel.py`, `run_queue_panel.py`, `monitor_state_panel.py` |
| Exit code 3 = restart requested | `wax/waxx-src/waxx/util/dashboard/exit_codes.py`, `server_supervisor.py` |
| Shortcuts and the flip | `k-exp/kexp/_bat/shortcuts/README.md` |

</details>
