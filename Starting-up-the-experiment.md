# Starting up the experiment

This is the practical "I sat down at the machine, now what do I launch" runbook.
It describes the pieces that need to be running and how they're started on
**kong** (the main lab control PC, `192.168.1.76`).

> **Note:** We no longer use `artiq_master` / `artiq_dashboard`, and we no longer
> use the tray launcher. Everything is launched from the **Server Dashboard** and
> the **LiveOD Server**, both of which run on kong. All hardware-owning servers
> and their GUIs are managed through the Server Dashboard.

## The environment variables everything depends on

The launch scripts assume a few machine-level environment variables are set (these get configured during [PC setup](https://github.com/ucsb-amo/k-exp/wiki/PC-Setup)):

| Variable | What it is |
|---|---|
| `%code%` | The root of your `uv` workspace — the folder that contains `k-exp`, `wax`, `k-amo`, etc. |
| `%kpy%` | A command that activates the project's `uv` virtual environment (the scripts `call %kpy%` before doing anything). |
| `%db%` | Path to the ARTIQ `device_db.py` (`kexp/util/db/device_db.py`). |
| `%data%` | The data directory (BananaStand). Read by `waxa`'s `server_talk` to know where to save. See [Changing the data directory](https://github.com/ucsb-amo/k-exp/wiki/Changing-data-directory). |

If a script errors immediately with a path that looks wrong, a missing/incorrect env var is the usual cause.

## 1. Launch the Server Dashboard (on kong)

Open the **Server Dashboard** on kong — use the Start Menu shortcut, or run
`server_dashboard.bat` from `kexp/_bat/`, or from a `kpy` terminal:

```cmd
python -m kexp.util.dashboard.server_dashboard_app
```

The Server Dashboard is the single point of control for all hardware-owning
servers and their GUIs. When launched on kong it auto-starts every server that
owns a piece of hardware, and embeds each server's GUI as a panel inside the
dashboard window. The serial devices (lasers, interlock, magnetometer,
picomotor, etc.) are all connected to kong for now, so the dashboard must run
there.

Servers auto-started on kong:

| Server | What it controls |
|---|---|
| **ALS Laser** | ALS laser (serial) |
| **Precilaser** | Precilaser (serial) |
| **Interlock** | Interlock (serial) |
| **HMR Magnetometer** | Magnetometer (serial) |
| **PDXC Picomotor** | Picomotor controller (serial) |
| **Bristol Wavemeter** | Bristol wavemeter |
| **Basler Cameras** | Basler cameras |
| **Keysight Supplies** | Keysight power supplies |
| **Monitor** | Device-state monitor (real-time device control between shots) and, since 2026-10-09, the **run queue**; headless, its panel shows Queue / State / Monitor tabs (see [Run queue (kq)](Run-queue-(kq)-and-the-monitor-server)) |

The servers announce themselves on the lab network (a UDP beacon every ~0.5 s —
see [Network and Firewall Setup](https://github.com/ucsb-amo/k-exp/wiki/Network-and-Firewall-Setup)),
so experiments and GUIs on other machines find them automatically — you don't
type IP addresses.

The dashboard also embeds a few client-only panels for one-stop control:
**Remote Control**, **Ethernet Relay**, and **Device Control**.

> All GUIs are now managed through the Server Dashboard — there is no separate
> tray launcher, and you no longer start each GUI from its own `.bat` or
> shortcut. Use the per-panel Start / Stop / Restart buttons in the dashboard if
> you need to recycle an individual server (e.g. to free a COM port).

A panel is either docked in the dashboard or popped out: **⧉** in its header
moves it into a window of its own (own taskbar button, can sit on another
monitor); **⧉** again, or closing that window, puts it back.

**Taskbar.** Every GUI has its own taskbar button. The terminal windows behind
them (the dashboard's, titled "Dashboard", liveOD's and every other GUI's)
share one terminal button instead of sitting next to their GUIs. A new GUI
joins by calling `waxa.taskbar.group_console()` next to its
`SetCurrentProcessExplicitAppUserModelID`.

## 2. Launch the LiveOD Server (on kong)

**Required for any experiment that saves data.** If `save_data=True` and no
LiveOD server is running, the experiment throws a `RuntimeError` at startup.

Open the **LiveOD** server on kong — use the Start Menu shortcut, or run
`live_od.bat` from `kexp/_bat/`, or from a `kpy` terminal:

```cmd
python -m kexp.util.live_od.gui.main_window
```

The LiveOD Server manages the cameras, communicates with running experiments
over the lab network, and saves the image data to the data drive.

The output window should say **"Mother is watching..."** once the server is up
and ready for the next run.

Anyone on the lab network can open a read-only **remote viewer** to watch the
live OD without running the server themselves — use the **Viewer (LiveOD)**
shortcut, `live_od_viewer.bat`, or:

```cmd
python -m kexp.util.live_od.gui.remote_viewer_window
```

See [LiveOD — Camera acquisition and previewer](https://github.com/ucsb-amo/k-exp/wiki/LiveOD---Camera-acquisition-and-previewer)
for details.

## 3. Run experiments

With the Server Dashboard and LiveOD Server up on kong, experiments can be
submitted from **any** computer on the lab network — they discover the LiveOD
Server and the device servers automatically over the network. See
[Quick-Start — anatomy of an experiment](https://github.com/ucsb-amo/k-exp/wiki/Quick-Start---anatomy-of-an-experiment).

**`ar` submits to the run queue** (since 2026-10-09 20:54). `ar my_expt.py` is
`kq run my_expt.py`: it queues the file on the monitor server, waits for its
turn, prints the run's output and exits with the run's exit code. The run
itself is started by the monitor server, on kong, from kong's copy of the file
(which must match yours and lie under `%code%` or `C:\lab\skynet_log`). The old
direct path is **`ar_direct my_expt.py`** (= `artiq_run --device-db %db%
my_expt.py`), which nothing gates. See
[Run queue (kq) and the monitor server](Run-queue-(kq)-and-the-monitor-server).

```cmd
ar my_expt.py          :: queued (kq run)
kq list                :: what is queued and running
ar_direct my_expt.py   :: direct, outside the queue
```

## Handy extras

- `fix_run_id.bat` — nudges the run-ID counter forward if a crashed/aborted run left it stuck.
- `data_browser.bat` — opens the data browser for poking at saved runs.
- `mot_observe.bat` — quick MOT-observe view.
