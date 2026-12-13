# SLM spot finder: the run gate

The **SLM spot finder** (`k-exp/kexp/calibrations/SLM_spot_finder/`, launcher `spot_finder.bat`) steps the SLM (spatial light modulator) phase-mask pattern over a grid and takes one Andor (EMCCD camera) frame per position, to find where the spot lands. **Since 2026-09-26 it writes nothing to the SLM while a run is going, or while it cannot tell whether a run is going.**

> 📷 **Screenshot needed:** the spot finder main window with the right-hand sidebar visible top to bottom: run-gate banner (red, shown while writes are blocked), Connections pills (camera, slm, stage), Camera Control, Camera Params, SLM Mode, Pattern Center, Spot Size, Scan, and the SLM preview. Take it once with the gate banner showing.
> Save as `images/slm-spot-finder-main.png` and replace this box with `![SLM spot finder main window](images/slm-spot-finder-main.png)`.

## 1. Using it

- [ ] Start it with `spot_finder.bat` (shortcut in `k-exp/kexp/_bat`) on the PC with the camera. At the top of the sidebar check the **Connections** pills: the camera, **slm** and **stage** (grey = not connected, purple = connecting, green = connected, blue = acquiring, red = failed; hover for the detail; click to connect or re-check).
- [ ] **Camera Control:** **Start Video**, **Open Shutter**. **Camera Params:** set **Exposure (s)** and **EM Gain**, click **Apply Camera Params**.
- [ ] **SLM Mode:** **Spot** or **Grating**. **Pattern Center:** **Center X / Y**, **Apply Center** (**Reset to Default** goes back). **Spot Size:** **Radius (px)**.
- [ ] **Scan:** set **Range ±R (px)**, **Step (px)**, **SLM settle (ms)** (the wait after each SLM move before the frame) and **Preview mode**, then **Scan**. **Stop** ends it. One frame is taken at each grid position.
- [ ] In the scan preview, **left-click a tile** to move the spot there; **right-click** copies the centre. A red X over a tile means that position has no frame (it is not a dark frame).
- [ ] **Return now** sends the pattern back to where the scan started. It is never done automatically.
- **APD Stage** box: **Move In (APD)** sends the light to the APD and blocks the Andor; **Move Out (Andor)** clears the Andor. The position shown is the last one commanded, not a sensor reading; **force** drives the full throw even if it already says that position. Nothing moves it automatically; **Scan** asks first if the stage was last sent in.

## 2. What the run gate shows

- **Banner `run <id> in progress -- SLM writes blocked during runs`** or **`liveOD unreachable (...) -- SLM writes blocked until liveOD answers`**: the gate is closed. Setters, scan moves, **Return now** (a button only) and clicking a scan tile are all refused until it opens.
- **A scan stops** (position in flight left blank, no further SLM write) if a run takes the camera, another program changes its settings, or liveOD restarts or shuts down.
- **"SLM state unknown -- run <id> may have written it":** the run's kernel may have changed the pattern. Click **Re-send**; nothing is re-sent automatically.
- **Launch options:** `spot_finder.bat` uses liveOD's Andor camera stream if it finds one; `--stream` insists on liveOD, `--direct` always opens the camera itself (fails with `DeviceBusy` while liveOD holds it).

**The gate fails closed:** writes are allowed only if the latest liveOD poll succeeded, said no run is in progress, and is under 2 s old. No answer means "don't know", never "no run".

## If something's wrong

- **"SLM writes blocked":** a run is going or liveOD is not answering. Wait, or start liveOD.
- **"SLM state unknown":** click **Re-send**.
- **Scan stopped with "camera taken over by another program":** liveOD took the Andor for a run or stream; restart the scan after it lets go.
- **`DeviceBusy` naming a pid:** another process (usually liveOD) holds the Andor. Release it there or use `--stream`.
- **"Triggered frames unavailable":** release the Andor in liveOD and connect it in the spot finder.
- **"ARTIQ core taken by another program":** another run took the core; the triggered scan stopped.
- **Gap in the gate:** runs with `suppress_live_od=True` (Monitor, `experiments/tools/turn_on_*`, APD PID experiments) are invisible to it. Most pass `setup_slm=False`, not all.

<details>
<summary><b>Reference: why the gate exists and how it decides</b></summary>

## Why

An experiment writes the SLM from its own kernel (`Base.setup_slm`, right after the camera is ready). APD and Basler runs take no camera lock the spot finder could notice. Before the gate, the spot finder could move the pattern mid-run: a scan kept stepping after a failed frame (up to 3 in a row), "return to start" fired by itself when the preview closed, and about nine GUI controls wrote the SLM directly.

## How the gate decides

`RunGate` polls liveOD (`POLL` → `run_in_progress`) every 0.5 s on its own thread. `run_in_progress` goes True at INIT_RUN (in `finish_prepare`, before the kernel compiles) and False at END_RUN / ABORT_RUN.

**It fails closed.** SLM writes are allowed only while the latest POLL succeeded, said no run is in progress, and is younger than 2 s (timed from when it was *sent*). Blocked: no reply yet, failed poll, reply without `run_in_progress`, reply too old. A slow liveOD (e.g. an END_RUN save on a slow drive) must read as "don't know", never "no run".

When blocked, a banner says why:
- `run <id> in progress -- SLM writes blocked during runs`
- `liveOD unreachable (...) -- SLM writes blocked until liveOD answers`

</details>

<details>
<summary><b>Reference: what is blocked and what is not</b></summary>

## What is blocked

| Action | Behaviour |
|---|---|
| Every SLM setter (`SLMController.set_center`, `set_mode`, spot size, grating, angle, ...) | Asks the gate *before* changing anything. Refused: emits `blocked(reason)`, state unchanged (the preview does not show a pattern that was never sent). The sender thread asks once more before connecting to the SLM server. |
| Link probes (does the SLM server answer?) | Send no pattern; always allowed. |
| A scan | Asks before every SLM move. If a run takes the camera mid-frame (`Preempted`) the scan stops at once; the position in flight is left blank and the SLM is not written again. Other camera failures mark a missing frame (red X) and the scan goes on, up to 3 in a row. |
| **Return now** | Button only (no longer automatic when the preview closes). Refused while the gate is closed. |
| Clicking a scan tile to move the pattern there | Refused while the gate is closed. |

- **After a run** (or after liveOD was unreachable and came back) the spot finder no longer knows what is on the SLM; the run's kernel may have written it. The state line says "SLM state unknown -- run <id> may have written it" and offers **Re-send**. Nothing is re-sent automatically; the next command (Re-send or any setter) clears the mark.

</details>

<details>
<summary><b>Reference: what the gate does not cover</b></summary>

## What the gate does not cover

- **A race bounded by the poll age.** A write checked just before an INIT_RUN is still sent. It lands before the run's own `setup_slm` (after kernel compilation) unless the SLM server is slower than that. Only a lock on the SLM server would close it; not built.
- **Runs that never talk to liveOD** (`suppress_live_od=True`: the Monitor, `experiments/tools/turn_on_*` scripts, APD PID experiments) are invisible to the gate. Most pass `setup_slm=False`, not all.
- **The camera.** If liveOD does not serve the Andor, the spot finder opens it itself (see below). Only a camera object handed to the window (tests), or a PC without beacon, uses `LocalAndorSource` (SDK opened directly); while that holds the Andor, liveOD cannot open it (`DeviceBusy`, see [LiveOD](LiveOD---Camera-acquisition-and-previewer#one-process-per-camera-device-locks)).

</details>

<details>
<summary><b>Reference: where the frames come from (liveOD stream, own Andor, takeover)</b></summary>

## Where the frames come from

### Through liveOD (`StreamSource`)

When liveOD's [camera host](LiveOD---Camera-acquisition-and-previewer#camera-host-persist-and-live-view) is on (`use_camera_host`), liveOD owns the Andor from startup and the spot finder takes frames from it.

**Which source:** `spot_finder.bat` looks (at most ~3 s, off the GUI thread) for an Andor served by liveOD. Found: `StreamSource`. Not found: it opens the Andor itself (`ServedAndorSource`, below) with a banner ("liveOD does not serve the Andor (camera host off) -- using the camera directly; release it in liveOD first ...").
- `spot_finder.bat --stream`: insist on liveOD (no camera opened if it is not served).
- `spot_finder.bat --direct`: always open the Andor itself. With the camera host on, liveOD holds the Andor, so this fails with `DeviceBusy` naming liveOD's process.

**Through liveOD:**
- **Video** asks for a live stream (START_LIVE) and gives it back when stopped; run frames are never shown as video. If liveOD refuses (a run holds the camera, camera closed), video stops and says why.
- **Settings:** the panel adopts liveOD's current settings on connect. Apply and the shutter go through liveOD (it reports what the camera applied, clamps included, and refuses changes during a run).
- **Scans** take each frame with a fresh acquisition started after the SLM move, and check nothing changed the camera's settings since the first frame. The scan stops (position in flight blank, **no further SLM write**) when a run takes the camera, another program changes the settings, liveOD restarts ("camera host restarted"), or liveOD shuts down.
- The write gate also closes while liveOD's camera host says a run holds the Andor, when its status is more than 2 s old, and after a preemption until a fresh status arrives.

### The Andor opened here, and liveOD taking it over (`ServedAndorSource`)

Added 2026-09-28 (`served_source.py`); **offline-tested only** (fake cameras: `k-exp/tests/test_spot_finder_scan.py`, `wax/waxx-src/tests/test_cam_host_takeover.py`), not yet on the hardware.

The Andor the spot finder opens goes through the same camera-server logic as liveOD's camera host (beacon `CameraServerCore`, policy "persistent", one `CameraWorker` driving `EMCCDBackend` with the lab's readout settings `AndorParams`). It is served as `camera_server:<host>:spot_finder`, under liveOD's own id for the Andor (`andor_emccd:andor`). Only programs on this PC may take or give back the camera; others may watch video but not change settings, snap, or start/stop the stream.

**When liveOD needs the Andor** (host start, live stream, or a run's INIT_RUN) it asks for it (RELINQUISH_CAMERA), as it does for a Basler from beacon:

1. The spot finder's server reserves the camera for liveOD. A snap in progress ends at once; the scan stops ("camera taken over by another program"), position in flight blank, no further SLM write.
2. The spot finder closes the camera (video stopped, shutter closed, cooler left on, SDK shut down, lock released) and checks the device is free before answering (waits up to 15 s; liveOD waits up to 20 s).
3. liveOD opens the Andor and carries on.
4. The spot finder follows to liveOD's camera host (`StreamSource`) and restarts its video there if it was running. With `--direct` it does not follow: it says liveOD took the Andor, and the **andor** pill (Connections row) opens it again once liveOD gives it back.

SLM writes stay blocked for 3 s after a takeover. liveOD keeps the reservation while it has the camera and gives it back (RETURN_CAMERA) when it closes it; the camera then stays closed in the spot finder until the **andor** pill opens it. The spot finder's server stops when its window closes.

</details>

<details>
<summary><b>Reference: frames triggered from ARTIQ</b></summary>

## Frames triggered from ARTIQ (`Trigger frames from ARTIQ`)

Added 2026-10-01; **offline-tested only** (`k-exp/tests/test_spot_finder_trigger.py`, `wax/waxx-src/tests/test_ttl_pulser.py`), not yet on the hardware.

A scan can take frames the way a run does: the Andor armed once for **external triggers**, and **one TTL edge per frame fired from ARTIQ** on the Andor's trigger line (`cameras.andor.trigger_ttl` → `ttl.andor`, channel 7, the run's 200 ns pulse), instead of one internally-triggered acquisition per position. Tick **Trigger frames from ARTIQ** in Camera Control; **Test trigger (one frame)** arms, fires one pulse, shows the frame and disarms.

> 📷 **Screenshot needed:** the Camera Control group box with **Trigger frames from ARTIQ** ticked, the **Test trigger (one frame)** button and the grey trigger status line below it.
> Save as `images/slm-spot-finder-camera-control.png` and replace this box with `![Camera Control with Trigger frames from ARTIQ](images/slm-spot-finder-camera-control.png)`.

**ARTIQ side:** `waxx.control.artiq.ttl_pulser.TTLPulser` (kexp: `SLM_spot_finder/artiq_trigger.make_andor_trigger`) precompiles ONE kernel (`core.reset(); delay(1 ms); ttl.pulse(200 ns); wait_until_mu(now)`) and runs it per frame.
- Connecting to the core ends the kernel running there (the **monitor**), so the pulser acts like a run towards the monitor server: it announces itself ("SLM spot finder (ARTIQ trigger)"; composite ops fenced, AWG released), device state reads **UNTRUSTED** while it holds the core, and at release it sends `run complete`. If the state was trusted at the start and did not move, it sends it back as its end state (`ttl.andor` at 0), so it is trusted again.
- ⚠️ It restarts the monitor **only when the machine is free** (no other announced run, liveOD's fresh POLL says no run, core answers). Otherwise the monitor stays down and it says so (a monitor starting while a run compiles would kill that run's kernel); that run's end restarts it, or the Device Control GUI does.

**Camera side** (`ServedAndorSource`, triggered mode): run profile (trigger `ext`, panel exposure and EM gain, lab readout settings, shutter open, `n_frames` = positions + 4), then per position: SLM move, settle, pulse, take the next frame whose camera counter (`hw_idx`) is the expected one.
- A frame published before the pulse is a **stray** (counted, never filed). A counter jump larger than the frames reported lost is a **gap** (that position gets no frame; nothing back-filled). A lost frame is a missing frame at its own position; nothing shifts.
- `end_scan` disarms, restores the live profile and releases the core. The terminal (`[trigger] ...`) reports pulses that gave a frame, strays, gaps, lost, and what the monitor did.

⚠️ **Only an Andor opened here can do this.** liveOD's camera host arms its Andor for runs only (its live profile refuses external triggers). With liveOD serving the Andor the box says "Triggered frames unavailable: ... release the Andor in liveOD and connect it here" and Scan refuses rather than silently snapping.

</details>
