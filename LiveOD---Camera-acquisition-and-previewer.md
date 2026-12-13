# LiveOD: Real-Time Imaging During Experiments

liveOD captures camera images during a scan and shows the optical density (OD), atom number and Gaussian fits shot by shot. **The liveOD server must be running on kong before you submit an experiment that saves data, or the run fails at startup** (unless the experiment sets `suppress_live_od=True`).

![liveOD window: log, status row with camera button, toolbar, the three raw frames and the OD image with its fit profiles](images/liveod-main-window.png)

- **Server:** the **LiveOD Server** window on kong. It controls the cameras, saves images to the data drive (BananaStand) and computes OD.
- **Viewer:** a display-only window on any lab PC; many at once.

## 1. Starting liveOD

- [ ] **Server** (on kong): the **LiveOD Server** Start Menu shortcut, or from a `kpy` terminal (the lab's Python environment shell):
  ```cmd
  python -m kexp.util.live_od.gui.main_window
  ```
  It is ready when the pill at the top left is grey **Idle** and the label beside it reads **Next run: N**. **Next run: (unavailable)** means the data drive `B:` is not reachable.
- [ ] **Viewer** (any lab PC): the **Viewer (LiveOD)** shortcut, or:
  ```cmd
  python -m kexp.util.live_od.gui.remote_viewer_window
  ```
  - It finds the server by broadcast and shows `tcp://<ip>:<port>` once connected; **Reconnect** retries.
  - ⚠️ Windows Firewall blocks the broadcast until the rule is added on both PCs: [Network and Firewall Setup](Network-and-Firewall-Setup).

## 2. The window, top to bottom

| Area | What is there |
|---|---|
| **Status row** | status pill, run ID, camera button (⚙ settings, 🎥 live view), shot progress, time per shot, ETA; **Run again next**, **HELD · Release**, **Abort** at the right |
| **Log** | last log line; the **Info** drop-down sets how much shows; **Copy** / **Clear** |
| **Raw frames** | *Atoms + light*, *Light only*, *Dark*; marked **SATURATED** when a frame clips |
| **OD image** | the big image: scan values (top left), **N**, **σ** (fit widths), **center** (top right), white profiles with orange Gaussian fits along the edges |

Everyday toolbar controls:

- **ROI:** a red rectangle on the OD image; atom number, profiles and fits use only what is inside it. Drag to move, corners to resize; right-click for Auto ROI (finds the atoms in the last N shots).
- **Auto** (beside the two number boxes): sets the OD colour scale from the shot on screen. The boxes hold its bottom and top.
- **◀ ▶ ❚❚:** step through the last 50 shots (keys **Left**, **Right**). **❚❚** (**Space**) holds the display while the run carries on and turns into an orange **Live** button: click it to go back to the live shot.
- **µm:** distances in µm at the atoms instead of camera pixels (greyed out until a run has supplied the pixel size).
- **Plot** (key **L**): live plot of atom number and fit results per shot. **Adjust (N)**: the run's `self.adjust(...)` params, to copy into the experiment (greyed out when there are none).
- **Diagnostics:** opens the [Diagnostic viewer](Diagnostic-images-and-auxiliary-camera-streams#watching-them-live-the-diagnostic-viewer) as its own window.
- **View** menu, **Markers**, keys **R** (reset zoom) and **P** (profiles): reference below. The readout shows **N** (atom number) once pixel size and cross section are known, until then **ΣOD** (summed OD).

The viewer window has the same layout; its camera button has no ⚙ or 🎥, and its **Abort** does nothing when no run is in progress.

## 3. Status row

![liveOD status row: status pill, save state, camera button, progress, timing and log](images/liveod-status-lights.png)

The coloured pill says where the run is. Next to it: the run ID (or **NOT SAVING** when `save_data=False`), the camera button, shot progress, time per shot and ETA.

| Pill | Meaning |
|---|---|
| Idle | no run |
| Running | shots coming in |
| Stalled | no shot for 3x the usual shot period (and at least 10 s) |
| Aborting / Aborted | Abort requested (takes up to one shot) / stopped |
| No reply | Abort requested and the experiment has not answered (process gone or hung) |
| Exited / Error | the experiment's process ended without ending the run / an error |

Other pills (Camera…, Old grab…, Saving, Saved, Done): reference below.

## 4. The Abort button

Use it when a run crashed, the status is stuck, a camera connection failed, or you want a clean stop. It turns red while a run is active.

- [ ] Click **Abort**: it stops the run now and deletes its data file. No confirmation. Ignored while the run is saving (the run is complete then).
- [ ] A person's Abort puts on the **person hold**: agents' queued runs wait until you click the amber **HELD · Release** (shown beside Abort only while the hold is on). The run queue's messages call this "Reset in liveOD" (the button's old name).
- [ ] Fix the problem and resubmit, or click **Run again next**: it queues the last run that came through the run queue again as the next job (greyed out until there is one; hover to see which file).

## 5. Experiment-side switches

Arguments to `Base.__init__`:

```python
Base.__init__(self, camera_select=cameras.xy_basler, imaging_type=img_types.ABSORPTION,
              save_data=True, setup_camera=True, suppress_live_od=False)
```

- `setup_camera=False`: camera never opened (status stops at "Camera…"). For runs without imaging.
- `save_data=False`: no HDF5 file, no run ID; the live display still works. The two are independent.
- `suppress_live_od=True`: never contacts liveOD and forces both above to `False`. For pure hardware runs or PCs that cannot reach the server.

## If something's wrong

- **Experiment errors at startup / viewer cannot connect:** start the server on kong *before* submitting; check the firewall rule on both PCs. No imaging needed: `suppress_live_od=True`.
- **Stuck on "Camera…":** check the USB matrix routing and camera power; **Abort**.
- **Hangs waiting for camera ready:** look in the liveOD log for "Could not apply the run's settings to camera ..." (a refused setting leaves no camera); **Abort** and resubmit.
- **No images shown:** the **ROI** may sit off the cloud (click **ROI** to switch it off, or right-click it for Auto ROI); click **Auto** by the OD scale boxes; read the log for errors. An orange **Live** button means the display is held on an old shot: click it.
- **`DeviceBusy` "... is held by pid N":** another process has the camera (spot finder, notebook, second liveOD). Close it there.
- **`RunFieldRefused` "AndorParams.<field> ... is refused":** set the trigger mode, frame transfer or sensor area back to the value in `kexp/config/camera_id.py`.
- **"liveOD is serving a newer run":** another experiment took over; nothing of this run went into the new file ([Run identity](#run-identity-the-run-token)).

<details>
<summary><b>Reference: toolbar (View menu, Markers, Plot and Adjust windows), all status pills</b></summary>

## Toolbar controls

| Control | What it does |
|---|---|
| **View** (menu) | **Lock views** (pan and zoom all images together), **Profiles**, **Markers on raw frames**, **Average last N shot(s)** (display only), **Auto ROI** with "last N" shots, **Clear images** (also clears the shot history) |
| **ROI** | With the rectangle off, atom number, profiles and fits use the visible part of the image. The rectangle is remembered per camera |
| **µm** | Switches axes, cursor, widths, centre and ROI between camera pixels and µm. The unit label at the image's bottom left does the same |
| **Markers** | Panel of pins on the image (add, label, resize, recolour, hide, delete). On the image: press **M**, double-click, or right-click > Add marker here; drag to move; right-click a marker to edit it; **Delete** over a marker removes it. Kept per camera by the server |
| two number boxes + **Auto** | Bottom and top of the OD colour scale (dragging the colour bar's ends works too); **Auto** sets them from the shot on screen. Remembered per camera |
| **Diagnostics** | Starts the Diagnostic viewer as its own process, so closing liveOD leaves it open. Which tool buttons exist is `LiveODConfig.tool_windows` in `kexp/config/live_od.py` |
| **⚙** | LiveOD settings: lowest and highest OD the colour scale can reach, **Dark mode** |

> 📷 **Screenshot needed:** the **View** menu open (Lock views, Profiles, Markers on raw frames, Average last N shots, Auto ROI, Clear images) next to the **Markers** panel with two markers listed (eye icon, label, colour, size).
> Save as `images/liveod-view-menu-and-markers-panel.png` and replace this box with `![liveOD View menu and Markers panel](images/liveod-view-menu-and-markers-panel.png)`.

The selector at the OD image's bottom right (**OD ▾**) puts another image in the big view: OD, PWA (atoms + light), PWOA (light only) or Dark. Right-click the image for the colormap.

![liveOD Live Scalar Plot window](images/liveod-live-scalar-plot-window.png)

**Plot window:** pick a **Metric** (atom number, atom number from the fit area x or y, fit σ x/y, fit amplitude x/y, fit centre x/y on the camera frame) and optionally a second one on the right-hand axis; **X axis** is the shot index or the scanned variable; **Last N** shots or **show all**; **Clear**. The fit centre is crop origin plus centre, so moving the ROI does not move it.

![liveOD Adjust Parameters window](images/liveod-adjust-parameters-window.png)

**Adjust window:** one row per `self.adjust(...)` param: checkbox, name (click it to copy `self.p.<name> = `), ⚙ (edit min / max / step), value box, unit drop-down (display only; stored values stay SI), ↺ (revert to the starting value). Changed rows are highlighted. Top bar: filter box; **.p** (on: copy `self.p.key = value`; off: `self.key = value`); **Copy** (the checked params as assignment lines, to paste into the experiment); **Check all / Uncheck all**; ↺ (revert every changed param).

## All status pills

| Pill | Meaning |
|---|---|
| Camera… | waiting for the camera to report ready |
| Old grab… | waiting for the previous run's grab loop to let go of the camera |
| Saving / Saved | writing the data file / done |
| Done | finished, nothing saved |

</details>

<details>
<summary><b>Reference: how a run works, Abort rules</b></summary>

## What happens in a run

1. The experiment tells liveOD a run is starting (`camera_params`, number of images). liveOD replies with the run id, data file and a **run token** (see [Run identity](#run-identity-the-run-token)).
2. liveOD opens the camera (or reuses it), applies **all** of the run's camera settings, and starts the acquisition.
3. Only when the driver reports acquisition running (the camera is **armed**) does liveOD say "camera ready". The experiment waits for this in `init_kernel()`.
   - Andor: after `StartAcquisition` and the camera saying "acquiring". Basler: after `StartGrabbingMax` and `IsGrabbing()`.
4. Each shot: the experiment sends a TTL trigger; liveOD captures, saves to the HDF5 file, computes OD, updates the display, and signals "shot done".
5. At the end the experiment sends the final parameters. liveOD acknowledges at once, saves and finalises the file on its own thread (the experiment polls for the result), then waits for the next run.

## Abort rules (the server message is called RESET)

Since 2026-10-09:
- **Every Abort is counted by source**: `person` (the button, default), `queue` (queue cancel), `agent` (`reset_liveod.py --own-run`), `liveod` (liveOD's own abort of an unusable file). `RESET` takes optional `source`, `run_id`, `run_token`.
  - A RESET naming a run that is not the current one is **refused**, so a late Abort never hits the next run.
- **A person's Reset sets the person hold** at the monitor server: agents' queued runs wait until a person releases it.
- **Reset on a run whose process is gone keeps the file** (closed incomplete, outcome "exited"). Likewise the next INIT_RUN keeps a dead client's run if it has data.
- **Reset during the save is ignored** (one WARNING and a notice): once END_RUN came, the run is complete.
- While a save runs, `RUN_EXITED` and `ABORT_RUN` are refused.

</details>

<details>
<summary><b>Reference: cameras, USB switch, device locks, borrowing a Basler</b></summary>

## Cameras

- **Andor EMCCD**: high sensitivity, absorption imaging.
- **Basler USB**: fast; xy imaging and 2D MOT monitoring.
- `camera_select` in `Base.__init__` picks the run's camera.

### USB matrix switch

A box routes each camera's USB to one PC. **Symptoms of a wrong route:** stuck at "Camera…", "Can't reach camera" in the output, no images.
- [ ] Open the switch's web interface (IP in the [private config doc](https://drive.google.com/open?id=1xOIJiGYJBVjtyat_tmTiF8vW1fJ6ouxt&usp=drive_fs)), route the camera to kong (the PC that runs liveOD), click **Abort**.

<a id="one-process-per-camera-device-locks"></a>

### One process per camera (device locks)

A camera is open in only one process at a time (since 2026-09-26): `AndorEMCCD` takes OS lock `andor_sdk2:0`, `BaslerUSB` takes `basler:<serial>`. A second process gets `DeviceBusy` naming the holder:

```
Andor SDK is held by pid 1234 (python.exe, liveOD) since 14:02
```

- Locks live in `%LOCALAPPDATA%\waxx\device_locks`; the OS drops them when the process dies. Nothing to clean up.

### Borrowing an idle Basler

A Basler is USB-exclusive. A camera **no run is using** can be released from liveOD and one frame grabbed through the beacon Basler server (`beacon-basler-server`, on kong). liveOD refuses to close the run's own camera and refuses every *open* during a run; closing an unused camera is allowed.

```bash
python -m waxx.util.live_od.camera_cli list                 # what liveOD holds, and the run's camera
python -m waxx.util.live_od.camera_cli release xy_basler    # close it in liveOD
python -m waxx.util.live_od.camera_cli grab xy_basler --release --reopen --save shot.png
python -m waxx.util.live_od.camera_cli open xy_basler       # hand it back
```

- `grab` refuses if liveOD holds the camera unless `--release`; `--reopen` gives it back after.
- It waits for a *fresh* frame: the next hardware trigger in trigger mode (10 s), the next exposure in free run (3 s). `--trigger-mode On|Off` sets the mode for the grab and restores it.
- A camera left closed is reopened by the next run that needs it.
- From Python, without liveOD: `from beacon.basler.frame_grabber import grab_frame; fr = grab_frame(cameras.xy_basler, timeout=10)` gives `fr.image, fr.timestamp, fr.exposure_us, fr.gain, fr.trigger_mode`. `beacon-basler-grab list|status|grab` is the command-line form.

</details>

<details>
<summary><b>Reference: camera settings in a run, Andor run fields, camera_overrides</b></summary>

## Camera settings in a run

`CameraNanny.update_params` re-applies **all** of the run's settings at the start of every run (since 2026-09-26), so nothing carries over from the last run.

| Camera | Applied every run |
|---|---|
| **Basler** | exposure, gain, then `configure_trigger(trigger_source)` (line as input, `TriggerSelector=FrameStart`, `TriggerMode=On`, `TriggerSource=<line>`) |
| **Andor** | EM gain, exposure, amplifier mode (`hs_speed` + `preamp` as one checked pair; refused if not offered), `vs_speed`, `vs_amp`, baseline clamp, then trigger mode, frame transfer off, image area (`sensor_roi`), continuous acquisition, shutter open |

- Andor trigger, frame transfer, image area and acquisition mode are read back; a mismatch is an error.
- If anything is refused, the run gets **no camera** and never becomes ready. The liveOD log says "Could not apply the run's settings to camera ...".
- A Basler grabs `OneByOne` (no dropped older frames); the Andor is read by hardware frame index. A frame the camera reports lost raises `FrameLostError`; frames that did arrive keep their slot and the run is saved incomplete.

### Andor run fields

Set in `kexp/config/camera_id.py`; recorded in `camera_params/`; `resolution` is derived from `sensor_roi`:

```python
trigger_mode="ext", frame_transfer=0, sensor_roi=(0, 512, 0, 512, 1, 1)
```

`sensor_roi` is `(hstart, hend, vstart, vend, hbin, vbin)`, 0-based, end-exclusive, unbinned pixels. **For now these are the only accepted values.** `AndorParams.prepare_for_run()` checks them in `Scanner.prepare_image_array` (before INIT_RUN), so a bad value raises `RunFieldRefused` (a `ValueError`) before a run id is used.

| Field | Accepted | Why |
|---|---|---|
| `trigger_mode` | `"ext"` | One frame per TTL edge. `ext_start` free-runs after the first edge; `ext_exp` exposes as long as the TTL is high (ours is 200 ns). |
| `frame_transfer` | `0` | With an external trigger, frame transfer makes "exposure" the time between triggers (Andor SDK2 manual p.55): the atoms frame would integrate seconds of MOT light and the recorded 10 µs would be false. |
| `sensor_roi` | full frame, bin 1 | A crop moves every analysis ROI; binning scales atom number by the bin factor. |

A refusal reads:

```
AndorParams.frame_transfer = 1 is refused: frame transfer is never used: with an external
trigger the exposure becomes the time between triggers ... (Andor SDK2 manual p.55)
```

`prepare_for_run()` also requires `hs_speed`, `vs_speed`, `vs_amp`, `preamp` to be integers and `baseline_clamp` 0 or 1. `APDParams.prepare_for_run()` does nothing.

### When the camera does not take a value exactly: `camera_overrides`

A Basler clamps exposure and gain to its model's range (WARNING); the Andor may report different exposure or EM gain. The driver reports each pair (`last_clamps()` returns `{field: (requested, applied)}`). liveOD then:

- logs `CAMERA OVERRIDE: run <id> on <camera>: <field> requested ... -> applied ... (clamped)`;
- adds it to the `WAIT_CAM_READY` reply (the experiment prints a `!!` banner) and to every `POLL` (`camera_overrides`);
- at `END_RUN`, writes root attribute **`camera_overrides`** (JSON) **only if something differs**:
  ```
  {"schema": 1, "camera_key": "<camera key>", "persist_since": null,
   "fields": {"<field>": {"requested": <value>, "applied": <value>, "origin": "clamped"}}}
  ```
- **`camera_params/` in the file stays exactly the request** (the kernel's timing used it).

`atomdata` prints `!! run <id>: camera settings differ from ad.camera_params ...` and exposes `ad.camera_overrides` (`{}` if none). `AtomdataVault` keeps the first run's `camera_params`, and warns on `vault.camera_param_disagreements` and `vault.camera_overrides_by_run`. Origins: `"clamped"`, and `"persist"` (see below).

</details>

<details>
<summary><b>Reference: camera host, Persist and live view</b></summary>

<a id="camera-host-persist-and-live-view"></a>

## Camera host, Persist and live view

**On since 2026-09-28** via `LiveODConfig.use_camera_host=True` in `kexp/config/live_od.py` (set `False` and restart liveOD to turn it off).

liveOD builds a camera host (`waxx.util.live_od.camera_host`): one worker thread per camera, the only code that calls that camera's driver. The Andor is opened at liveOD start (`camera_host_claim_on_start`); a Basler only when a run needs it. The host serves cameras on the network as `camera_server:<host>:liveod`, so the Camera Viewer and [SLM spot finder](SLM-spot-finder---run-gate) can watch them.

**A run on a host camera**
- INIT_RUN **locks** the run's camera: every settings change from any source (cog, viewer, spot finder) is refused until the run ends. Settings are checked before the run id is reserved (Andor rules above, plus the lab's constraint refusing the 0.3 µs / Normal vertical clock).
- A Basler held by the beacon Basler server is borrowed with RELINQUISH (closed, verified, reserved for liveOD; at most 3 s) and returned when liveOD shuts down. If refused, INIT_RUN fails naming the holder.
- The first WAIT_CAM_READY arms the camera: full run profile applied, external trigger, and it must stay quiet for a moment (a free-running camera is refused).
- END_RUN, ABORT_RUN or a superseding INIT_RUN releases the lock; RESET keeps it.

**The camera button**

![liveOD camera button with its settings (cog) and live-view (movie camera) icons](images/liveod-camera-button.png)

It has a ⚙ cog, a 🎥 movie camera and a drop-down for other cameras.

| Colour | State |
|---|---|
| grey | closed (not connected) |
| brown | held by another program, or lent to one |
| purple | connecting, or being taken from / given back to the beacon server |
| green | open, idle |
| teal | open, streaming live |
| blue | locked by a run (arming, acquiring, finishing) |
| red | error, faulted, not responding (a dark red "!" LED) |
| grey, red border | unknown (no host news for 5 s) |

Clicking the main button acts on its state: closed = **Connect**; held by another program = **Take from beacon…** (asks first); Andor open = **Close SDK…** (asks first); Basler open = **Give back to beacon**; error = **Retry**; a run holds it = nothing.

- During a run the run's camera button is disabled ("Run N uses andor — Abort to free it").
- Closing the Andor asks first ("Close SDK..."); a borrowed Basler offers "Give back to beacon".

> 📷 **Screenshot needed:** the camera ⚙ settings dialog for the Andor camera, Live tab selected, with the **Persist settings into runs** checkbox above the tab bar and the **Unlock EM gain above 100** checkbox.
> Save as `images/liveod-camera-settings-dialog.png` and replace this box with `![liveOD camera settings dialog](images/liveod-camera-settings-dialog.png)`.

**The ⚙ settings dialog** has Live and Advanced tabs (frame transfer never offered; EM gain above 100 needs "unlock") and a read-only Run tab (per field: asked / persisted / applied). A refused value snaps back with the reason.

**Persist settings into runs** (top of the ⚙ dialog). Normally runs apply their `camera_params` in full and your live settings are dropped. With Persist on, a run gets its `camera_params` **plus** persisted values for: Andor EM gain, HS speed, VS speed, VS amplitude, preamp, baseline clamp; Basler gain. Exposure and run-owned fields (trigger, frame transfer, sensor ROI, shutter) never persist.
- Turning it on asks for confirmation; it cannot change while a run holds the camera.
- ⚠️ While on, the camera button is **bright red with a white diagonal hatch** (an error is solid dark red with "!"). A hidden camera with Persist on turns the drop-down arrow red.
- Each run logs a WARNING per field (`gain 300 -> 30 (persisted)`) and the experiment prints a `!!` banner. The file records `camera_overrides` with `origin: "persist"` and `persist_since`.
- Persist resets to off after a liveOD restart or when unticked.

> 📷 **Screenshot needed:** the live view window with one camera dock streaming, showing the amber **LIVE — not recorded** banner and the **Stop live** button.
> Save as `images/liveod-live-view-window.png` and replace this box with `![liveOD live view window](images/liveod-live-view-window.png)`.

**The live view** (the camera button's 🎥) is a window with one dock per camera. Banners: amber **"LIVE — not recorded"**; teal **"RUN 80713 — recorded, view only"**; **"RUN (unsaved) — not recorded, view only"** for `save_data=False`. Max 10 frames/s (2 during a run). Opening a view starts the live stream; closing the last view stops it unless another program or a run holds the camera.

**Other programs** (Camera Viewer, spot finder, any PC) may change a camera's live settings and request its live stream (START_LIVE) while no run holds it; a run's lock refuses both. Neither opens a camera liveOD closed.
- Only programs on kong (the camera PC) may snap, rename or take (relinquish) a camera.
- Owner-only fields (Andor cooler, fan, temperature setpoint), persisted fields and the EM-gain unlock change only in liveOD's own settings.
- The Camera Viewer's **Save** / **Load** of a Basler's saved defaults (ROI box, gain, exposure, trigger mode; kept in `basler_server_defaults.json` by the beacon Basler server, and read by `camera_stream` grabs) works even while liveOD holds or has closed the camera, but is refused for the camera a run holds.

</details>

<details>
<summary><b>Reference: run identity (run token) and closing liveOD</b></summary>

## Run identity (the run token)

Each run gets a random **run token** in the INIT_RUN reply. `LiveODClient` sends it back on `WAIT_CAM_READY`, `SHOT_COMPLETE`, `END_RUN`, `ABORT_RUN`.

- A new INIT_RUN during a run takes liveOD over (aborted process that hangs, or a second launch). Messages from the superseded run carry the old token: the server **changes nothing**, logs a WARNING, replies `{"ok": False, "stale_run": True, ...}`, and the old experiment stops ("liveOD is serving a newer run; this run is stopped and nothing more of it is recorded").
- A message without a token (older code) is accepted as before.

## Closing liveOD

liveOD is started from a console (`_bat/live_od.bat`), not by the Server Dashboard. `LiveODWindow.shutdown()` now runs however it ends: window close or Qt quit (`aboutToQuit`), interpreter exit (`atexit`), or console close / Ctrl+C / Ctrl+Break / logoff / shutdown (`waxx.util.live_od.console_guard`, Windows gives ~5 s; clean-up is budgeted at 4 s).

Order: stop server and broadcaster; stop camera threads and let the writer close the file; close each camera safely (Andor: stop acquisition, close shutter, cooler kept on, SDK closed). Waits are bounded.

- ⚠️ A process killed outright (Task Manager, `taskkill`) is not covered.
- ⚠️ **Closing the window during a run asks first** (default No). Closing stops the camera and server, so the run is not saved complete.
- The window's camera button follows the same rule as remote `CAMERA_CONTROL` (`LiveODServer.camera_action_allowed`): during a run it refuses to close the run's camera and to open any camera.

</details>

<details>
<summary><b>Reference: data pushed during the run, incomplete runs, frame alignment</b></summary>

## Data pushed during the run

The run's file has **one writer** (since 2026-10-03): liveOD opens it at INIT_RUN (pre-allocating every DataVault container with its fill value) and keeps it to the end. Besides run-camera frames it takes what the experiment's host threads push:

- **auxiliary camera frames** and per-shot records ([diagnostic images](Diagnostic-images-and-auxiliary-camera-streams), any `camera_stream`);
- **scope traces** (voltages per shot, time axis once).

Each push is a `PUT_DATA` request (small pickled header with key, slot after unshuffling, shape, dtype, plus raw bytes). liveOD queues it and answers at once, so the kernel never waits.

- **END_RUN is small**: final parameters, the kernel's small containers, source texts. Big containers that were not pushed go in 48 MB slices just before it. The experiment polls `SAVE_STATUS` every 0.5 s and gives up after 600 s without a phase change.
- **`save_data=False` runs push too**: liveOD keeps the latest array per key (`GET_AUX_DATA`) and broadcasts `AUX_NOTICE` (key, slot, shape, dtype, no arrays) for each push, saving or not.
- **Fallbacks**: a refused or failed push travels in END_RUN instead. A new client against an old server (no `features` in the INIT_RUN reply) pushes nothing. A request above 1 GiB prints a warning. POLL reports `writer_queue` (items, bytes, peak; WARNING above 200 MB).
- Experiment-side entry points (any host thread): `Expt.push_shot_data([(container, value), ...])`, `Expt.push_raw(specs)`, `Expt.final_shot_index(idx)` (the slot after unshuffling), all in `waxx.base.expt`.

## Incomplete runs

If fewer frames arrive than `N_img` (a trigger the camera was not ready for, as in run 80704 on 2026-09-24; a timeout; a driver error; `FrameLostError`), the run is **kept and marked incomplete**, not deleted. Since 2026-09-26 it is also marked incomplete when all frames arrived but:

- an array pushed during the run did not reach the file (`PutReport`, one line per item);
- a frame did not reach the file (`WriteReport`: a write error, or a shape/dtype change mid-run);
- the frames' shape or dtype differ from the run's declared `images_shape` / `images_dtype`;
- the frames provably are not in their shots' slots ("FRAME ALIGNMENT SUSPECT", below).

In every case the frames that arrived stay in the file; `END_RUN` saves params as usual but leaves `run_complete=False` and writes `run_finalized=True`, `data_complete=False`, `incomplete_reason`, `images_expected`, `images_received`. Both the experiment terminal and the liveOD log print an error banner, and `atomdata` prints one on load.

- ⚠️ **Images of an incomplete run may not line up with the shots.** A trigger the camera never saw leaves no gap: every later frame lands one slot early. Nothing is repaired automatically.
- During a run liveOD warns `Camera is N frame(s) behind after shot k` when the camera is a whole shot short. It is only a warning (the kernel can legitimately run a shot ahead); the count at `END_RUN` decides the flag.

### Frame-alignment check

At `END_RUN` liveOD compares when each frame came off the camera queue with when each `SHOT_COMPLETE` arrived (`time.monotonic()`; `waxx.util.live_od.frame_alignment`):
- **Issue**: a frame in shot *s*'s slot arrived *before* shot *s* could have been triggered (before the previous `SHOT_COMPLETE`, or for shot 0 before camera-ready). This proves misalignment; the run is saved incomplete with `FRAME ALIGNMENT SUSPECT: ...`.
- **Note**: a frame that arrived late may be slow (h5py writes to the network drive can stall camera threads for seconds). Logged as WARNING, never a flag.
- A clean result does not prove alignment; an issue does. Skipped (and logged) when `N_img` does not divide into the number of shots.

</details>

<details>
<summary><b>Reference: asking the server what happened (GET_LOG, POLL, broadcast)</b></summary>

## Asking the server what happened to a run

The server keeps recent log records tagged by run, and an index of how each run ended (`saved`, `saved_incomplete`, `discarded`, `save_failed`, `nothing_written`, `in_progress`). Read-only, from any lab PC:

```python
from waxx.util.live_od.live_od_client import LiveODClient
c = LiveODClient()
c.list_runs()                 # [{seq, run_id, name, t_start, t_end, outcome, detail, ...}, ...]
c.get_log(80704)              # {"run": {...}, "records": [{t, levelname, msg, thread, ...}, ...]}
c.get_log(seq=12)             # an unsaved run (run id 0), by the server's counter
c.poll()                      # run state, shot and frame counts, how the last run ended
c._send_recv({"tag": "GET_AUX_DATA"})   # latest array pushed under each key
```

- Command-line form: `code\.claude\skills\run-experiment\scripts\run_log.py`.
- The buffer starts when the server starts; `~/.waxx/logs/live_od.log` on the server PC holds the longer record.

`POLL` fields (older clients ignore them; the run queue, run loops and agents' occupancy check read them):

| Field | Meaning |
|---|---|
| `client_pid`, `client_host`, `client_started` | the run's experiment process (pid, host, creation time in epoch s) |
| `launcher` | the run's `WAXX_LAUNCHER`: `kq`, `run_loop`, `run_lock`, or "" |
| `queue_job` | run queue's `<id>:<token>`, else "" |
| `save_in_progress` | an asynchronous END_RUN save is running (the run is still in progress) |
| `reset_count`, `reset_counts`, `last_reset` | Aborts total and by source; `last_reset` = `{at, count, run_id, source}` |
| `aux_items_received` | arrays pushed this run |
| `cameras`, `run_camera_key`, `camera_overrides`, `writer_queue` | see Cameras, Camera settings in a run, Data pushed during the run |

Broadcast (`live_od_broadcast`, ZMQ PUB): `OD_IMAGE`, `SHOT_SCALARS`, `SHOT_PROGRESS`, `RUN_STATE`, `RUN_DONE`, `CAMERA_STATE`, `MARKERS`, `LOG_MSG`, a `HELLO` heartbeat, and `AUX_NOTICE` (since 2026-10-05).

</details>

<details>
<summary><b>Reference: how it works (components)</b></summary>

## How it works

| Component | Role |
|---|---|
| `LiveODServer` | Inside the liveOD GUI; receives experiment messages, drives acquisition |
| `LiveODClient` | In the experiment process; finds liveOD and sends run/shot events |
| `CameraBaby` | Per-run thread: gets the camera, captures frames, reports ready once armed |
| `CameraNanny` | Opens cameras (one per key, kept open) and re-applies the run's settings each run |
| `ImageWriter` / `WriteReport` / `PutReport` | The run's one writer thread; counts what was and was not written for the completeness check |
| `RunFile` | The run's file as the server sees it: reserved, written, saved (on a thread) or discarded |
| `Analyzer` | Computes OD and updates the display |
| `LiveODViewer` | The GUI: OD image, projections, atom number, fits |
| `RemoteViewerWindow` | Standalone viewer, any machine |

Since 2026-10-20 both windows' amber **HELD · Release** button comes from `gui/hold_badge.py`, which polls the monitor server's `status_json`. The remote viewer's Abort sends POLL then RESET `{source: person, run_id}` and sends nothing when no run is in progress (that would count as a person's Reset and set the hold). Merging the two windows is planned, not built: `wax/waxx-src/waxx/util/live_od/UNIFY_PLAN.md`.

</details>
