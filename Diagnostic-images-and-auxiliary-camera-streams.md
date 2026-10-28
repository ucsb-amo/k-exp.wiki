# Diagnostic images and auxiliary camera streams

Every run that talks to liveOD takes reference frames of the cooling sequence with
the auxiliary Baslers, shot by shot, and saves them with the run. The same
machinery (`camera_stream`) lets any experiment take per-shot frames from any
camera that is not the run's acquisition camera. Built 2026-09-30 to 2026-10-04;
the config became a frame of named images on 2026-10-19 (no hooks, no `t_diag_*`
params), and each image got its own exposure, gain and ROI on 2026-10-20 (no
camera lines).

## The config: `diagnostic_frame` in `camera_id.py`

`kexp/config/camera_id.py`'s `diagnostic_frame` (on
`waxx.control.cameras.diagnostic_frame`) is the whole config, written like the
device frames: the named **images** the cameras take every shot, each naming its
camera entry directly.

```python
self.img_mot = self.image(cameras.mot_basler, t_offset=-150.e-3, t_stage='t_mot_load',
                          exposure_time=300.e-6, gain=3., roi=[1668, 1049, 2373, 1767],
                          label='MOT fluorescence', show='image')
self.img_gm = self.image(cameras.mot_basler, t_offset=-25.e-3,
                         exposure_time=3.e-3, gain=30., roi=[1668, 1049, 2373, 1767],
                         label='GM fluorescence', show='image')
```

* **image**: one frame per shot of a `cameras.*` entry (which names its trigger line,
  `trigger_ttl`), saved under its attribute name (`img_mot`).
  * `t_offset` (s): where it is taken, from the point in the sequence that calls it
    (negative: before it).
  * `t_stage` (optional; s, or an ExptParams name): the length of the stage the image
    sits in. An image whose `|t_offset|` is longer is not taken (said at prepare): a
    frame before its stage starts would be mislabelled, and could be in the past. A
    scanned param counts by its shortest value. `img_mot` uses `'t_mot_load'`.
  * `exposure_time` (s), `gain` (dB), `roi` (`[x1, y1, x2, y2]`, sensor pixels,
    end-exclusive): what this frame is taken at. One left out comes from the camera
    entry: its **absorption** exposure / gain (`exposure_time_abs`, `gain_abs`; the
    frame's `default_imaging_type` in `setup()` picks another set), and the **full
    frame** for the ROI. The run file says which values came from the entry.
  * `label`, `show` (`'image'`, `'counts'` or `None`): for the Diagnostic viewer.
* **The cameras** are the entries the images name, each known by its key
  (`mot_basler`); one triggered stream per camera serves all its images. The stream
  starts at its first image's exposure / gain and sets each other image's between
  frames; the camera always reads out the full sensor and each frame is cropped to
  its own image's ROI on the host, so the ROI costs nothing between frames.
* A camera's **frame index** is the order its images are assigned: assign them in
  the order the sequence takes them.
* `no_roi_downsample` (4): the block-average factor for an image with no ROI (the
  full frame is stored at 1/4 resolution; give it an ROI for full resolution).

To change an image's settings: open its camera in the **Camera Viewer**, set the ROI,
exposure and gain, then right-click **Save** → **Copy assignment line** and paste the
lines over the entry's. With one frame key shown alone (Options → Frames) that is the
one image's line; otherwise it is every image of that camera, all given the viewer's
values (check any that ran at their own). Tag value changes with a run id, like a
calibration.

With one frame key shown, the viewer's ROI box is that image's ROI: the stream sends each
frame's crop with its tag (`TAG_FRAME` carries `roi`, which becomes the frame's `tag_roi`). The
camera's own box, which **Save** stores, comes back when Options → Frames shows all frames.

## Taking them: `self.diag.img_<name>.trigger()`

`Base(diagnostic_images=True)` is the default. `self.diag` is a fresh copy of the
frame bound to the run (`kexp.control.cameras.diagnostic_images`): one
hardware-triggered stream per camera, set up together. The sequence takes each image
where it belongs:

```python
self.tweezer.exponential_ramp(...)          # end of the tweezer ramp-up
self.diag.img_tweezer_load_x.trigger()
self.diag.img_tweezer_pickoff.trigger()
```

`trigger()` takes no arguments: it exposes the frame `t_offset` from the timeline
cursor and leaves the cursor where it was, so no `if` or `delay` is needed around
it. Nothing is taken with diagnostics off, in warm-up shots (`Base(warmup_shots=N)`),
for a camera that could not be used this run, or for an image outside its stage.
`self.diag.img_` autocompletes in the editor.

| Image | Where it is triggered | Camera |
|---|---|---|
| `img_2dmot` | `mot()`, in the push-off 2D-MOT window (`t_2dmot_prephase`), 60 ms before the push comes on | 2D-MOT Basler |
| `img_mot_beams_xy`, `img_mot_beams_z` | `mot()`, 5 ms after the 3D beams switch on | xy, z |
| `img_mot` | `mot()`, 150 ms before the load ends | MOT Basler |
| `img_gm` | end of `cmot_d1()`, 25 ms before GM | MOT Basler |
| `img_gm_beams_xy`, `img_gm_beams_z` | `gm()`, 0.25 ms after the D1 beams switch on | xy, z |
| `img_tweezer_load_x`, `img_tweezer_pickoff` | `prepare_hf/lf_tweezers()`, 1 ms after the tweezer ramp-up | x, tweezer pickoff |
| `img_tweezer_evap_x` | `prepare_hf/lf_tweezers()`, 1 ms after the last evap ramp | x |

An experiment with its own inline sequence calls the triggers itself (see
`default_experiments/hf_tweezer_LOAD.py`).

**A new image** = one `self.image(...)` line + its `trigger()` call where it is
taken, also for a camera with no image yet (it needs a `cameras.*` entry with its
`trigger_ttl`). Nothing else: no ExptParams, no other file.

Off only when liveOD is suppressed (`suppress_live_od=True`); `tools/monitor.py`
passes `diagnostic_images=False`. A run that does not save still takes and pushes
the frames (liveOD keeps the latest of each and broadcasts them, see below).

How it compiles: every image holds its camera's trigger TTL (all camera lines are
`TTL_OUT`) and reports its edge to its camera's stream from the host (an async
RPC), so every image is one type to the ARTIQ compiler and no per-camera kernel
code exists. Tests: `k-exp/tests/test_diagnostic_images.py` (incl. ARTIQ compiles
with triggered, placeholder and inactive streams, and a negative control).

The 2D-MOT and MOT Baslers (a2A3840-45um) are rolling-shutter cameras: a mid-sensor
ROI exposes 15–40 ms *after* the trigger edge and reads out over ~16 ms, so their
frames are triggered 25–60 ms ahead of the moment of interest and the scene must
hold still for that long. A 3 ms GM phase shows as a band on the MOT Basler. The
xy, z and x cameras are global-shutter ace classics.

## Where the frames end up

| In the run file | What |
|---|---|
| `data/img_<name>` | the frames, `(*xvardims, H, W)` uint8, gzip one chunk per frame |
| `data/img_<name>_meta` | one record per shot: seq, t, t_target, hw_ts, hw_idx, exposure, gain (`waxa.data.camera_frames.META_FIELDS`); a NaN seq means no frame |
| root attribute `camera_stream_<name>` | the stream's provenance: settings applied, this frame's `roi` / `downsample` / `frame_shape`, counts (ok, failed, late, pushed, ...), the first events of each kind |
| root attribute `diagnostic_images` | every image as the run took it: camera (the entry key; before 2026-10-20 the frame's camera attribute, with the entry key in `camera_id`), `t_offset`, `t_stage` (and in s), frame index, `exposure_time` / `gain` / `roi`, `from_camera_entry` (which of them were not given), `taken`; and `default_imaging_type` |

```python
from waxa.data.camera_frames import frames_present, frame_meta
ok = frames_present(ad, 'img_mot')          # bool per shot
exp = frame_meta(ad, 'img_mot')['exposure'] # what each frame was taken with
ad.run_records['camera_stream_img_mot']     # the provenance JSON
ad.run_records['diagnostic_images']         # where each image was taken (JSON)
```

The frames do not wait for the end of the run: each one is pushed into the run's
file as soon as the host has it (liveOD's `PUT_DATA`; see the liveOD page), so
END_RUN stays small whatever the run's length. A camera that is the run's
acquisition camera, or shares its trigger line, gets a placeholder (`img_<name>`
is a 1-byte stand-in, the record NaN) and a one-line note at the start.

**The experiment keeps no copy of a stream frame** (since 2026-10-05). Stream containers are
stream-only (`HostDataContainer(keep_run_data=False)`, a zero-memory view of the fill). Each shot
goes through `Expt.queue_shot_data` into one bounded queue (`waxx.base.shot_data_queue`;
`Expt.PUSH_QUEUE_MAX_BYTES` = 50 MiB, 2 retries, one sender thread). An item that does not fit, or
that liveOD never takes, is **dropped and counted**, never resent at END_RUN, and its slot keeps
liveOD's fill. The root attribute `aux_frames_dropped` (JSON per key: sent, dropped, reasons, the
first dropped slots, slot clears) is written for every run with streams, zeros included;
`ad.aux_frames_dropped` (`{}` when absent) and a banner show drops. `data_complete` is about the run
camera only and is not changed by a drop. A warm-up or repeated slot queues a clear of that slot
ahead of its new frame.

## Watching them live: the Diagnostic viewer

`kexp.util.guis.diagnostic_viewer` (2026-10-05) shows, shot by shot while a run
goes, the MOT, GM and 2D-MOT fluorescence frames and, for every diagnostic frame
(those and the MOT / GM beam frames on the xy and z Baslers), the count of the
latest shot and of the run so far against a saved reference. liveOD's broadcast
announces each pushed frame (`AUX_NOTICE`, no arrays); the viewer then fetches
the latest frame of each announced key with its `_meta` record from liveOD
(`GET_AUX_DATA`), on one thread that merges requests so it never queues up behind
itself on the server's request thread. The numbers are over the frame as the run
stores it, in camera counts, nothing subtracted; a frame is compared only with a
reference taken at the same exposure and gain (a total only with one of the same
frame size); a frame liveOD never received — a placeholder, a dropped frame, a
cleared warm-up slot — is shown as missing, never as zero. A `save_data=False`
run shows too.

References are saved from the viewer, one CSV row each (newest first) at
`kexp.config.ip.DIAGNOSTIC_REFERENCE_CSV_PATH` (`<data>/diagnostic_reference.csv`):
per frame key, the mean and spread of the per-shot counts over the last frames at
the current settings, with their exposure, gain and frame size.

Open it from liveOD's **Diagnostics** toolbar button (in the acquisition window
and the remote viewer alike; each such tool window runs as a process of its own,
`LiveODConfig.tool_windows`), from the client dashboard's **Diagnostic Viewer**
panel, with `_bat/diagnostic_viewer.bat`, or with
`python -m kexp.util.guis.diagnostic_viewer`. Tests:
`k-exp/tests/test_diagnostic_viewer.py`.

## Any other camera: `camera_stream`

```python
from kexp.control.cameras import camera_stream
self.cs = camera_stream(self, cameras.x_basler, 'img_mine', mode='triggered',
                        exposure_time=50.e-6, gain=10.)      # before finish_prepare()
...
@kernel
def scan_kernel(self):
    ...
    self.cs.trigger(0)        # frame 0 exposes at the cursor
```

* `mode='triggered'`: the camera waits for an edge on its TTL for the whole run;
  `trigger(j)` pulses the line (pre-advanced by the camera's exposure delay) and
  announces the expected time. A frame is kept only when the camera's own frame
  counter advanced by one since the previous one and it came within the window;
  a counter gap marks every due frame missing and nothing is back-filled.
* `mode='snap'`: free-run; `grab(t_offset)` snaps the camera at about that
  wall-clock time (RPC-limited, ~ms plus the snap's own latency).
* Several streams on one TTL are siblings: every edge is announced to all of them
  and each keeps its own frames. Keep edges on one line more than ~50 ms apart.
* Each `cameras.*` entry names the TTL wired to its trigger input (`trigger_ttl`),
  so `Cameras.choose_camera` and the streams never guess.
* A stream never raises into the run: failures are counted and printed at the end.
  Trigger mode and source are always put back when the run ends; exposure and
  gain only if nothing else changed them meanwhile.

Tests: `wax/waxx-src/tests/test_camera_stream_client.py`,
`k-exp/tests/test_camera_trigger_ttl.py`, `k-exp/tests/test_assignment_line.py`,
`k-exp/tests/test_diagnostic_images.py`.
