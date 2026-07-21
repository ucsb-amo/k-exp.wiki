# Starting up the experiment

This is the practical "I sat down at the machine, now what do I launch" runbook. It describes the pieces that need to be running and how they're started. Most of these are `.bat` files under `kexp/_bat/` (many also have Start Menu shortcuts and tray-launcher entries).

> There is also a lab Google Doc with machine-specific notes; this page documents the launch flow as it exists in the repo so it stays discoverable and current.

## The environment variables everything depends on

The launch scripts assume a few machine-level environment variables are set (these get configured during [PC setup](https://github.com/ucsb-amo/k-exp/wiki/PC-Setup)):

| Variable | What it is |
|---|---|
| `%code%` | The root of your `uv` workspace — the folder that contains `k-exp`, `wax`, `k-amo`, etc. |
| `%kpy%` | A command that activates the project's `uv` virtual environment (the scripts `call %kpy%` before doing anything). |
| `%db%` | Path to the ARTIQ `device_db.py` (`kexp/util/db/device_db.py`). |
| `%data%` | The data directory (BananaStand). Read by `waxa`'s `server_talk` to know where to save. See [Changing the data directory](https://github.com/ucsb-amo/k-exp/wiki/Changing-data-directory). |

If a script errors immediately with something like "'artiq_master' is not recognized" or a path that looks wrong, a missing/incorrect env var is the usual cause.

## 1. ARTIQ master + dashboard

This is the core control system — you need it to submit experiments at all.

Run **`start_artiq_dashboard.bat`** (`kexp/_bat/dashboard/`). It opens four windows:

- **`artiq_master`** — the ARTIQ scheduler. Launched as
  `artiq_master --device-db %db% --repository %code%\k-exp\kexp --experiment-subdir experiments`,
  so its experiment repository is `kexp/experiments/`.
- **`artiq_dashboard`** — the GUI where you submit experiments, set arguments, and watch the schedule.
- **moninj proxy** and **core-analyzer proxy** — support services for the dashboard's live device monitoring and the core analyzer.

(If you only need one piece, `start_artiq_master_only.bat` and `start_artiq_dashboard_only.bat` exist too.)

## 2. liveOD (camera GUI)

**Required for any experiment that saves data.** If `save_data=True` and no liveOD server is running, the experiment throws a `RuntimeError` at startup.

- **Server:** `live_od.bat` — run this on the machine physically connected to the cameras. It launches `kexp/util/live_od/gui/main_window.py`.
- **Remote viewer:** `live_od_viewer.bat` — a read-only display window you can open on any lab machine to watch the live OD.

See [LiveOD — Camera acquisition and previewer](https://github.com/ucsb-amo/k-exp/wiki/LiveOD---Camera-acquisition-and-previewer) for details.

## 3. Discovery servers (device servers + GUIs)

A bunch of hardware is exposed through small server processes that announce themselves on the lab network (a UDP beacon every ~0.5 s — see [Network and Firewall Setup](https://github.com/ucsb-amo/k-exp/wiki/Network-and-Firewall-Setup)). Experiments and GUIs find them automatically; you don't type IP addresses. Each has its own `.bat` in `kexp/_bat/`. The common ones:

| Server `.bat` | Controls |
|---|---|
| `precilaser_server.bat` | Precilaser (amplifier/seed) |
| `als_server.bat` | ALS laser |
| `magnetometer_server.bat` | Magnetometer |
| `basler_server.bat` | Basler camera server |
| `bristol_wavemeter_server.bat` | Bristol wavemeter |
| `dc205_server.bat`, `keysight_...`, `sr560_server.bat` | Various bench instruments |
| `monitor_server_gui.bat` | The Monitor (real-time device control between shots) |

There are matching `*_gui.bat` viewers (e.g. `precilaser_gui.bat`, `magnetometer_gui.bat`, `device_control_gui.bat`, `interlock_gui.bat`).

## The easy way: the tray launcher

Rather than starting each of the above by hand, most machines use a **tray launcher** that manages all these processes. The relevant scripts (with Start Menu shortcuts):

- **`_start_all_tray_launcher_scripts.bat`** — starts every registered service at once (it iterates over the `.bat` files in `%USERPROFILE%\.tray_launcher\scripts`).
- **`_restart_all_tray_launcher_scripts.bat`** — restart them all.
- **`_terminate_tray_launcher_scripts.bat`** — stop them all.

A normal cold start is roughly: **start the ARTIQ master+dashboard → start liveOD (on the camera machine) → start-all on the tray launcher for the device servers.** Then submit an experiment from the dashboard.

## Handy extras

- `fix_run_id.bat` — nudges the run-ID counter forward if a crashed/aborted run left it stuck.
- `data_browser.bat` — opens the data browser for poking at saved runs.
- `mot_observe.bat` — quick MOT-observe view.
