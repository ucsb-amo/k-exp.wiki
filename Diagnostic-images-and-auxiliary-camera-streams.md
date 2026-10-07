# Diagnostic images and auxiliary camera streams

Every run that talks to liveOD takes reference frames of the cooling sequence with
the auxiliary Baslers, shot by shot, and saves them with the run. The same
machinery (`camera_stream`) lets any experiment take per-shot frames from any
camera that is not the run's acquisition camera. Built 2026-09-30 to 2026-10-04.

## What a run records by default

`Base(diagnostic_images=True)` is the default. `self.diag` fires, every shot:

| Method on `self.diag` | When (`cooling.py` calls it) | Camera | Keys |
|---|---|---|---|
| `mot_2d()` | in `mot()`'s 150 ms push-off 2D-MOT pre-phase (`t_2dmot_prephase`), `t_diag_2dmot_before_push` before the push comes on | 2D-MOT Basler | `img_2dmot` |
| `mot_beams()` | `t_diag_mot_beams_after_on` after the 3D beams switch on | xy, z | `img_mot_beams_xy`, `img_mot_beams_z` |
| `mot_fluorescence(t)` | `t_diag_mot_before_end` before the MOT load ends | MOT Basler | `img_mot` |
| `gm_fluorescence()` | end of the D1 CMOT, `t_diag_gm_trigger_lead` before GM | MOT Basler | `img_gm` |
| `gm_beams()` | `t_diag_gm_beams_after_start` into GM | xy, z | `img_gm_beams_xy`, `img_gm_beams_z` |
| `tweezer_load()` / `tweezer_evap()` | after the tweezer ramp-up / after the last evap ramp | x | `img_tweezer_load_x`, `img_tweezer_evap_x` |
| `lightsheet_load()` / `lightsheet_evap()` | hooks kept; no camera configured (the z Basler does not see the lightsheet) | — | — |

An experiment with its own inline sequence calls the methods itself (see
`default_experiments/hf_lightsheet_evap.py`, `hf_tweezer_LOAD.py`). Each method is
net-zero on the timeline cursor and a no-op when diagnostics are off, so no `if`
is needed around it. Warm-up shots (`Base(warmup_shots=N)`) take none.

Off only when liveOD is suppressed (`suppress_live_od=True`); `tools/monitor.py`
passes `diagnostic_images=False`. A run that does not save still takes and pushes
the frames (liveOD keeps the latest of each and broadcasts them, see below).

## Which camera, which settings: `diagnostic_cameras`

`kexp/config/camera_id.py` holds a `diagnostic_frame` of `DiagnosticCamera` entries:

```python
self.mot = DiagnosticCamera(cameras.mot_basler, frames=['img_mot', 'img_gm'],
                            exposure_time=300.e-6, gain=3., roi=[1668, 1049, 2373, 1767],
                            frame_settings={'img_gm': dict(exposure_time=3.e-3, gain=30.)})
```

`frames` lists the keys in sequence order; `exposure_time`, `gain`, `roi` are the
run defaults for that camera (the beacon server's saved defaults are read only for
a value left out); `frame_settings` gives one frame its own exposure and gain, set
between frames. To change them: open the camera in the **Camera Viewer**, set the
ROI, exposure and gain as you want them, then right-click **Save** → **Copy
assignment line** and paste the line over the entry. `no_roi_downsample` is the
block-average factor for a camera with no ROI at all.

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
| root attribute `camera_stream_<name>` | the stream's provenance: settings applied, counts (ok, failed, late, pushed, ...), the first events of each kind |

```python
from waxa.data.camera_frames import frames_present, frame_meta
ok = frames_present(ad, 'img_mot')          # bool per shot
exp = frame_meta(ad, 'img_mot')['exposure'] # what each frame was taken with
ad.run_records['camera_stream_img_mot']     # the provenance JSON
```

The frames do not wait for the end of the run: each one is pushed into the run's
file as soon as the host has it (liveOD's `PUT_DATA`; see the liveOD page), so
END_RUN stays small whatever the run's length. A camera that is the run's
acquisition camera, or shares its trigger line, gets a placeholder (`img_<name>`
is a 1-byte stand-in, the record NaN) and a one-line note at the start.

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
`k-exp/tests/test_camera_trigger_ttl.py`, `k-exp/tests/test_assignment_line.py`.
