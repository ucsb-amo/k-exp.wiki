# Starting up the experiment

What to launch when you sit down at **kong** (the main lab control PC, `192.168.1.76`). **Start the Server Dashboard and the LiveOD server on kong, in that order. Any experiment that saves data fails without LiveOD.**

Everything is launched from these two programs. There is no `artiq_master`, `artiq_dashboard` or tray launcher any more.

## 1. Environment (first time on a PC only)
Kong is already set up. On another PC the machine-level variables come from [PC setup](PC-Setup); a script that errors at once with a strange path has one of them missing or wrong.

<details>
<summary><b>Reference: environment variables</b></summary>

| Variable | What it is |
|---|---|
| `%code%` | Root of the `uv` workspace (the folder holding `k-exp`, `wax`, `k-amo`, ...) |
| `%kpy%` | Command that activates the project's `uv` virtual environment (scripts `call %kpy%` first) |
| `%db%` | The ARTIQ device database, `kexp/util/db/device_db.py` |
| `%data%` | The data directory (BananaStand), read by `waxa` to know where to save; see [Changing the data directory](Changing-data-directory) |

</details>

## 2. Server Dashboard (on kong)
- [ ] Open the **Server Dashboard**: Start Menu shortcut **Dashboard**, or `server_dashboard.bat` in `kexp/_bat/`, or from a `kpy` terminal:
  ```cmd
  python -m kexp.util.dashboard.server_dashboard_app
  ```
  The `.bat` starts it with `pythonw` (no console window); what the servers print goes to the dashboard's **Log** panel (and **Open log folder** in its menu bar).
- [ ] Wait for the window title **kexp Server Dashboard - kong**. The status bar (bottom right) reads **N running, M idle**; with the normal kong setup that is **15 running, 2 idle** (the two idle ones are the PCO and Andor camera servers, which are not started on kong).
- [ ] Open the **Running Servers** panel and check that every server except those two shows a green dot and **running**.
  - ⚠️ It must run on kong: the serial devices (lasers, interlock, magnetometer, picomotor) are all plugged into kong.

![Server Dashboard on kong with every server panel docked: Monitor (queue), Device Control, Precilaser, HMR Magnetometer, TPI, Bristol, Raman intensity](images/startup-server-dashboard.png)

On kong the dashboard auto-starts 15 servers and embeds each one's GUI as a panel (tabs along the bottom of each dock area).

<details>
<summary><b>Reference: the 17 servers (15 start on kong, 2 stay idle)</b></summary>

| Server | Controls |
|---|---|
| ALS Laser | ALS laser (serial) |
| Precilaser | Precilaser (serial) |
| Interlock | Interlock (serial) |
| HMR Magnetometer | Magnetometer (serial) |
| PDXC Picomotor | Picomotor controller (serial) |
| Bristol Wavemeter | Bristol wavemeter |
| Basler server · Camera Viewer | Basler cameras |
| Keysight Supplies | Keysight power supplies |
| Raman FP lock | The Raman laser's Fabry-Perot lock (serial; owns its COM port) |
| Raman intensity | Raman beam intensity PID (serial; owns its COM port) |
| TPI Signal Generators | TPI RF signal generators |
| Power Meters | Thorlabs PM100 power meters plugged into this PC |
| Coil temp → Zabbix, Magnetometer → Zabbix | Headless; push the coil temperature and magnetic field to Zabbix (lab monitoring). One copy per lab: a second dashboard shows it as EXTERNAL |
| Monitor | Real-time device control between shots, and the **run queue**. Headless; its panel shows "Live control ready" and the queue ([Run queue](Run-queue-(kq)-and-the-monitor-server)) |
| PCO camera server, Andor camera server | Headless, **idle** on kong: start them from the **Servers** menu only when you need them |

</details>

Also embedded (client-only): **Remote Control**, **Ethernet Relay**, **Device Control** (see [Real-time device control](Real-Time-Device-Control-(Monitor))).

The **Running Servers** panel lists every server the dashboard supervises, running or idle: **■** stops one, **↻** restarts it, **▶** starts an idle one.

![Running Servers panel: each supervised server with its running or idle state](images/dashboard-running-servers-panel.png)

- To recycle one server (e.g. to free a COM port), use its **Start / Stop / Restart** buttons in the dashboard. Don't launch GUIs from their own `.bat` files.
- Servers announce themselves by UDP broadcast every ~0.5 s ([Network and Firewall Setup](Network-and-Firewall-Setup)), so other PCs find them automatically. You never type IP addresses.
- **⧉** in a panel header pops it into its own window (own taskbar button, can go on another monitor). **⧉** again, or closing the window, docks it back.

## 3. LiveOD server (on kong)
- [ ] Open **LiveOD**: Start Menu shortcut **LiveOD Server**, or `live_od.bat` in `kexp/_bat/`, or:
  ```cmd
  python -m kexp.util.live_od.gui.main_window
  ```
- [ ] Wait for the window **LiveOD Server** to open. It is ready for the next run when the top-left pill is grey **Idle** and the run label beside it reads **Next run: N** (N is the next run ID).
  - **Next run: (unavailable)** means it cannot read the run-ID counter on the data drive: check `B:` before you submit anything.
  - The pill turns green **Running** while a run is taking shots, then **Saving**, **Saved**. Other pills: **Camera…** (waiting for the camera), **Aborting** / **Aborted**, **Stalled** (no shot for several shot periods), **Error**.
  - ⚠️ With `save_data=True` and a camera set up, no LiveOD running means the experiment raises a `RuntimeError` at startup: usually `[LiveOD] Could not connect to LiveOD server` (from `Base.__init__`), else `No liveOD server connection found`.

> 📷 **Screenshot needed:** LiveOD Server window just after it starts, idle: grey **Idle** pill, **Next run: N** label, camera button, empty progress bar, with the Log panel visible.
> Save as `images/startup-liveod-ready.png` and replace this box with `![LiveOD Server window, idle and ready](images/startup-liveod-ready.png)`.

LiveOD manages the cameras, talks to running experiments over the network, and saves the images. Any PC on the lab network can open a read-only viewer: the **Viewer (LiveOD)** shortcut, `live_od_viewer.bat`, or `python -m kexp.util.live_od.gui.remote_viewer_window`. See [LiveOD](LiveOD---Camera-acquisition-and-previewer).

## 4. Run an experiment
Submit from **any** PC on the lab network ([Quick-Start](Quick-Start---anatomy-of-an-experiment)).

```cmd
ar my_expt.py          :: queued (= kq run): waits its turn, prints the output, exits with the run's code
kq list                :: what is queued and running
ar_direct my_expt.py   :: direct, outside the queue (= artiq_run --device-db %db% my_expt.py); nothing gates it
```

- The monitor server runs the job on kong from **kong's copy** of the file. It must match yours and lie under `%code%` or `C:\lab\skynet_log`.

## Handy extras
- `fix_run_id.bat`: nudges the run-ID counter forward if a crashed or aborted run left it stuck.
- `data_browser.bat`: browse saved runs.
- `mot_observe.bat`: queues `mot_observe.py` with `ar`: an experiment that resets every DDS and turns the MOT (and the inner coil) on. It takes the core. The **Run MOT Observe** button in Device Control runs the same file.

![Data Browser: run list with date filters and searches, run summary, xvars and data containers](images/data-browser-window.png)

## If something's wrong
- **Script errors at once with a wrong-looking path:** an environment variable in step 1 is missing or wrong.
- **`RuntimeError` "Could not connect to LiveOD server" or "No liveOD server connection found":** LiveOD is not running (step 3).
- **LiveOD shows `Next run: (unavailable)`:** it cannot read the run-ID counter; check that the data drive `B:` is mapped.
- **Run ID counter stuck after a crash:** run `fix_run_id.bat`.
- **A server shows idle or red in Running Servers:** use its **▶** / **↻** button; if it fails again, read the **Log** panel.
- **Servers time out and kong drops off the network:** see [Demons](Demons#kong-drops-off-the-lab-network-when-all-its-servers-are-running).
