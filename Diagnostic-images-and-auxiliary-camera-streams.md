# Diagnostic images and auxiliary camera streams

Every run that talks to [liveOD](LiveOD---Camera-acquisition-and-previewer) takes reference frames of the cooling sequence with the auxiliary Baslers, shot by shot, and saves them with the run. **To add or change an image, edit `diagnostic_frame` in `kexp/config/camera_id.py` and call `trigger()` where it is taken; nothing else.** The same machinery (`camera_stream`) takes per-shot frames from any camera that is not the run's acquisition camera.

## Config: `diagnostic_frame` in `camera_id.py`

`diagnostic_frame` (a `waxx.control.cameras.diagnostic_frame`) lists the named **images** taken every shot. Each names its camera entry directly:

```python
self.img_mot = self.image(cameras.mot_basler, t_offset=-150.e-3, t_stage='t_mot_load',
                          exposure_time=300.e-6, gain=3., roi=[1607, 632, 2541, 1711],
                          label='MOT fluorescence', show='image')
```

### Changing an image's settings

- [ ] Open its camera in the **Camera Viewer** (the **Basler server · Camera Viewer** panel in the Server Dashboard, or `_bat/camera_viewer.bat`); set ROI (drag the green box), exposure, gain.

![Basler Camera Viewer (mot_basler) with its toolbar](images/basler-camera-viewer-window.png)

> 📷 **Screenshot needed:** Camera Viewer with the right-click menu open on the **Save** button, showing "Copy assignment line".
> Save as `images/diagnostic-camera-viewer-save-menu.png` and replace this box with `![Camera Viewer right-click menu on Save: Copy assignment line](images/diagnostic-camera-viewer-save-menu.png)`.

- [ ] Right-click **Save** → **Copy assignment line**; paste over the entry's lines in `camera_id.py`.
  - With one frame key shown (the **Frames** drop-down on the viewer's bar, which appears for a camera streaming tagged frames; "Frames: all" is the default) you get that image's line. With all frames you get every image of that camera, all with the viewer's values: check any that ran at their own.
  - With one frame key shown, the viewer's ROI box is that image's ROI (each frame's crop comes with its tag, `TAG_FRAME` `roi` → `tag_roi`). The camera's own box, which **Save** stores, returns when **Frames** is back on all.
- [ ] Put the run id of the calibration in a comment next to the new values, like a calibration.
- **During a run** the Camera Viewer can change one image's gain for that run only: show that image alone in **Frames**, then **Override...** in the header (greyed out with all frames shown). Its exposure can be changed only up to the image's `max_exposure_time`; with none set, gain only.

## Taking them: `self.diag.img_<name>.trigger()`

`Base(diagnostic_images=True)` is the default. `self.diag` is a fresh copy of the frame bound to the run (`kexp.control.cameras.diagnostic_images`). The sequence takes each image where it belongs:

```python
self.tweezer.exponential_ramp(...)          # end of the tweezer ramp-up
self.diag.img_tweezer_load_x.trigger()
```

`trigger()` takes no arguments: it exposes the frame `t_offset` from the timeline cursor and leaves the cursor where it was, so no `if` or `delay` is needed. `self.diag.img_` autocompletes in the editor.

**Nothing is taken** with diagnostics off (`Base(diagnostic_images=False)`, as in `gm_tof.py` and some calibration scripts, or `suppress_live_od=True`), in warm-up shots (`Base(warmup_shots=N)`), for a camera that could not be used this run, or for an image outside its stage. A run that does not save still takes and pushes the frames.

- ⚠️ The 2D-MOT and MOT Baslers (a2A3840-45um) are **rolling-shutter**: a mid-sensor ROI exposes 15-40 ms *after* the trigger edge and reads out over ~16 ms. Trigger them 25-60 ms ahead, and the scene must hold still that long (a 3 ms GM phase shows as a band). The xy, z and x cameras are global-shutter ace classics.
- **A new image** = one `self.image(...)` line in `diagnostic_frame` + its `trigger()` call (a camera with no image yet needs a `cameras.*` entry with `trigger_ttl`). No ExptParams, no other file. Argument list and trigger points are in the references below.

## Watching them live: the Diagnostic viewer

> 📷 **Screenshot needed:** Diagnostic viewer during a run: the MOT, GM and 2D-MOT fluorescence frames side by side, the top bar (Run, connection, reference label, window spinner, Reference menu) and the Diagnostic values table expanded, with a reference loaded.
> Save as `images/diagnostic-viewer-main.png` and replace this box with `![Diagnostic viewer during a run](images/diagnostic-viewer-main.png)`.

`kexp.util.guis.diagnostic_viewer` shows, shot by shot, the MOT, GM and 2D-MOT fluorescence frames and, for every diagnostic frame (including the MOT/GM beam frames on xy and z), the count of the latest shot and of the run so far against a saved reference.

**Open it:** liveOD's **Diagnostics** button (acquisition window or remote viewer), the **Diagnostic Viewer** dashboard panel, `_bat/diagnostic_viewer.bat`, or `python -m kexp.util.guis.diagnostic_viewer`. The top bar says `searching for liveOD…` until it connects.

**Save a reference** (after a good run, the MOT looking normal):
- [ ] Set **window** (top bar) to the number of shots to average (default 20).
- [ ] **Reference ▾ → Set from the last N shots**; read the list of means in the dialog, answer **Yes** to save it. (**Load…** picks an older saved reference; **Clear** drops it.)
- [ ] The viewer then compares every frame with it. The **Diagnostic values** table (click to expand) gives per-frame total or mean (drop-down per row); the trend plot below shows the per-shot total, with the reference dashed and ±1 σ dotted (filled points were taken at the reference's settings and frame size, hollow ones were not).

## If something's wrong

- **An image is missing from the file:** nothing is taken with diagnostics off, in warm-up shots, for a camera that could not be used, or for an image outside its `t_stage`. Check `frames_present(ad, 'img_<name>')`.
- **Placeholder (`img_<name>` is 1 byte):** the camera is the run's acquisition camera or shares its trigger line.
- **Frames dropped:** check `ad.aux_frames_dropped` (queue full or liveOD never took it; not resent).
- **Viewer shows "missing":** the frame never reached liveOD (placeholder, drop, cleared warm-up slot). It is never shown as zero.
- **Viewer gives no comparison:** the saved reference was taken at a different exposure/gain (or frame size for a total).
- **MOT/GM frame shows a band or the wrong moment:** rolling-shutter Baslers; see the warning above.

<details>
<summary><b>Reference: image arguments</b></summary>

| Argument | Meaning |
|---|---|
| camera (`cameras.*`) | Entry naming the camera and its trigger line (`trigger_ttl`). One triggered stream per camera serves all its images. |
| `t_offset` (s) | When it is taken, from the point in the sequence that calls it (negative = before). |
| `t_stage` (optional; s or an ExptParams name) | Length of the stage the image sits in. If `abs(t_offset)` is longer, the image is **not taken** (said at prepare): the frame would be mislabelled or in the past. A scanned param counts by its shortest value. |
| `exposure_time` (s), `gain` (dB), `roi` (`[x1, y1, x2, y2]`, sensor pixels, end-exclusive) | What this frame is taken at. Anything left out comes from the camera entry: its **absorption** exposure/gain (`exposure_time_abs`, `gain_abs`; `default_imaging_type` in `setup()` picks another set) and the **full frame**. The run file says which came from the entry. |
| `max_exposure_time` (s, optional) | Longest exposure this image's timing allows (its edge, the rolling shutter, the next frame's settings). Lets an operator override the exposure up to this from the Camera Viewer during a run; without it only the gain can be overridden. `exposure_time` must not exceed it. |
| `label`, `show` (`'image'`, `'counts'`, `None`) | For the Diagnostic viewer: its caption, and whether it gets an image or only counts. |

- The stream starts at its first image's exposure/gain and sets each other image's between frames. The camera always reads the full sensor and each frame is cropped on the host, so an ROI costs nothing.
- A camera's **frame index** is the order its images are assigned: assign them in the order the sequence takes them.
- `no_roi_downsample` (4): an image with no ROI is stored at 1/4 resolution (block average). Give it an ROI for full resolution.

</details>

<details>
<summary><b>Reference: where each image is triggered</b></summary>

| Image | Where it is triggered | Camera |
|---|---|---|
| `img_2dmot` | `mot()`, in the push-off 2D-MOT window (`t_2dmot_prephase`), 60 ms before the push comes on | 2D-MOT Basler |
| `img_mot_beams_xy`, `img_mot_beams_z` | `mot()`, 5 ms after the 3D beams switch on | xy, z |
| `img_mot` | `mot()`, 150 ms before the load ends | MOT Basler |
| `img_gm` | end of `cmot_d1()`, 25 ms before GM | MOT Basler |
| `img_gm_beams_xy`, `img_gm_beams_z` | `gm()`, after the D1 beams switch on: 0.25 ms (xy), at the switch-on (z) | xy, z |
| `img_tweezer_load_x` | `prepare_hf/lf_tweezers()`, at the end of the tweezer ramp-up (`t_offset` 0) | x |
| `img_tweezer_evap_x` | `prepare_hf/lf_tweezers()`, 1 ms after the last evap ramp | x |

- `img_tweezer_pickoff` (tweezer pickoff Basler) is parked: commented out in `camera_id.py` and in the sequence since 2026-11-14.

- An experiment with its own inline sequence calls the triggers itself (see `default_experiments/hf_tweezer_LOAD.py`).
- **A new image** = one `self.image(...)` line + its `trigger()` call, also for a camera with no image yet (it needs a `cameras.*` entry with `trigger_ttl`). No ExptParams, no other file.

</details>

<details>
<summary><b>Reference: where the frames end up (file layout, dropped frames)</b></summary>

## Where the frames end up

| In the run file | What |
|---|---|
| `data/img_<name>` | frames, `(*xvardims, H, W)` uint8, gzip, one chunk per frame |
| `data/img_<name>_meta` | one record per shot: seq, t, t_target, hw_ts, hw_idx, exposure, gain (`waxa.data.camera_frames.META_FIELDS`); NaN seq = no frame |
| root attr `camera_stream_<name>` | provenance: settings applied, this frame's `roi` / `downsample` / `frame_shape`, counts (ok, failed, late, pushed, ...), first events of each kind |
| root attr `diagnostic_images` | every image as taken: camera (entry key), `t_offset`, `t_stage`, frame index, `exposure_time` / `gain` / `roi`, `from_camera_entry`, `taken`; and `default_imaging_type` |
| root attr `aux_frames_dropped` | JSON per key: sent, dropped, reasons, first dropped slots, slot clears (written for every run with streams, zeros included) |

```python
from waxa.data.camera_frames import frames_present, frame_meta
ok = frames_present(ad, 'img_mot')          # bool per shot
exp = frame_meta(ad, 'img_mot')['exposure'] # what each frame was taken with
ad.run_records['camera_stream_img_mot']     # provenance JSON
ad.run_records['diagnostic_images']         # where each image was taken (JSON)
ad.aux_frames_dropped                       # {} when absent
```

- Each frame is pushed into the run's file as soon as the host has it (liveOD `PUT_DATA`), so END_RUN stays small.
- A camera that is the run's acquisition camera, or shares its trigger line, gets a **placeholder** (`img_<name>` is a 1-byte stand-in, record NaN) and a one-line note at the start.
- **The experiment keeps no copy of a stream frame.** Each shot goes through `Expt.queue_shot_data` into one bounded queue (`waxx.base.shot_data_queue`; `Expt.PUSH_QUEUE_MAX_BYTES` = 50 MiB, 2 retries, one sender thread). An item that does not fit, or that liveOD never takes, is **dropped and counted**, never resent at END_RUN, and its slot keeps liveOD's fill. `ad.aux_frames_dropped` and a banner show drops. `data_complete` is about the run camera only and is not changed by a drop. A warm-up or repeated slot queues a clear of that slot ahead of its new frame.

</details>

<details>
<summary><b>Reference: Diagnostic viewer details (counts, references)</b></summary>

- Counts are over the frame as stored, in camera counts, nothing subtracted. A frame is compared only with a reference taken at the **same exposure and gain** (a total only with the same frame size).
- A frame liveOD never received (placeholder, dropped frame, cleared warm-up slot) is shown as **missing**, never zero. `save_data=False` runs show too.
- **References** are saved from the viewer, one CSV row each (newest first) at `kexp.config.ip.DIAGNOSTIC_REFERENCE_CSV_PATH` (`<data>/diagnostic_reference.csv`): per frame key, the mean and spread of per-shot counts over the last frames at the current settings, with exposure, gain and frame size.
- Mechanism: liveOD broadcasts `AUX_NOTICE` per pushed frame (no arrays); the viewer fetches the latest frame of each announced key with its `_meta` record (`GET_AUX_DATA`) on one thread that merges requests.

</details>

<details>
<summary><b>Reference: camera_stream for any other camera</b></summary>

## Any other camera: `camera_stream`

```python
from kexp.control.cameras import camera_stream
self.cs = camera_stream(self, cameras.x_basler, 'img_mine', mode='triggered',
                        exposure_time=50.e-6, gain=10.)      # before finish_prepare()
...
@kernel
def scan_kernel(self):
    self.cs.trigger(0)        # frame 0 exposes at the cursor
```

- `mode='triggered'`: the camera waits for an edge on its TTL for the whole run. `trigger(j)` pulses the line (pre-advanced by the camera's exposure delay) and announces the expected time. A frame is kept only if the camera's own frame counter advanced by one and it came within the window; a counter gap marks every due frame missing and **nothing is back-filled**.
- `mode='snap'`: free-run; `grab(t_offset)` snaps at about that wall-clock time (RPC-limited, ~ms plus the snap latency).
- Several streams on one TTL are siblings: every edge goes to all, each keeps its own frames. Keep edges on one line more than ~50 ms apart.
- Each `cameras.*` entry names its trigger TTL (`trigger_ttl`), so `Cameras.choose_camera` and the streams never guess.
- A stream never raises into the run: failures are counted and printed at the end. Trigger mode and source are always restored at run end; exposure and gain only if nothing else changed them.

</details>

<details>
<summary><b>Reference: how it works and tests</b></summary>

## How it works

Every image holds its camera's trigger TTL (all camera lines are `TTL_OUT`) and reports its edge to its camera's stream from the host (an async RPC), so every image is one type to the ARTIQ compiler and there is no per-camera kernel code.

Tests: `k-exp/tests/test_diagnostic_images.py` (includes ARTIQ compiles with triggered, placeholder and inactive streams), `test_diagnostic_viewer.py`, `test_camera_trigger_ttl.py`, `test_assignment_line.py`; `wax/waxx-src/tests/test_camera_stream_client.py`.

</details>
