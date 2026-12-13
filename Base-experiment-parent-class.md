# Base experiment parent class

`Base` gives every experiment its standard devices, parameters and methods. **Call `Base.__init__(self, ...)` first in `prepare()`.** Source: [kexp/base/base.py](https://github.com/ucsb-amo/k-exp/blob/main/kexp/base/base.py).

```python
from artiq.experiment import *
from kexp import Base

class MyExperiment(EnvExperiment, Base):
    def prepare(self):
        Base.__init__(self)
```

## 1. Attributes `Base` creates

| Attribute | What it is |
|---|---|
| `params` (short: `p`) | `ExptParams` object ([source](https://github.com/ucsb-amo/k-exp/blob/main/kexp/config/expt_params.py)). Frequently used variables are defined in the source; add others on the fly as attributes in your experiment. Any scanned variable must be an attribute of `params` |
| `camera_params` | Like `ExptParams`, but for the camera. Assigned by `kexp.base.cameras.Cameras.choose_camera` from `kexp.config.camera_id` |
| `camera` | `BaslerUSB` or `AndorEMCCD` instance |
| `dds`, `dac`, `ttl`, `shuttler` | The device frames (DDS = RF source channels, DAC = analog outputs, TTL = digital lines) |

**Composite devices** (several ARTIQ devices grouped into one object):

| Attribute | What it controls |
|---|---|
| `tweezer` | All devices that drive the tweezers, plus helper methods |
| `lightsheet` | Same, for the light sheet |
| `inner_coil` | Inner coil, including the H-bridge |
| `outer_coil` | Outer coil |
| `rf` | For now just the Urukul (DDS card) that is frequency-doubled to feed the big RF amp to the antenna |
| `raman` | `RamanBeamsPID` (the two Raman beam AOMs with power-PID control) |
| `raman_nf` | `RamanBeamPair` (Raman beam AOMs with fast frequency updates, [Fast DDS page](Fast-DDS-freuqency-updates-‐‐-pre‐staged-register-writes)) |

## 2. Parent classes

```python
# kexp/base/base.py
class Base(Expt, Devices, Cooling, Image, Cameras, Control, Clients):
```

| Class | Where | Provides |
|---|---|---|
| `Expt` | `waxx.base.expt` | Scanning (`xvar`, `scan`, `finish_prepare`), parameter transfer to the kernel, data handling, `end()` ([Scan loop](Scan-loop-and-parameter-scanning)) |
| `Devices` | `kexp.base` | Builds the `dds`/`dac`/`ttl`/`shuttler` frames and composite devices; gets the drivers. `dds_frame` (`kexp.config.dds_id`) assigns DDS variable names itself |
| `Cooling` | `kexp.base` | `mot`, `gm`, `release`, `load_2D_mot`, ...: magnets and groups of AOMs, each taking a time argument |
| `Image` | `kexp.base` | Camera triggers with the right pretrigger, imaging light pulses (`abs_image`, `dispersive_image`, `light_image`, `dark_image`, ...) |
| `Cameras` | `kexp.base` | `choose_camera`: picks `CameraParams` and the camera trigger TTL from `camera_select` |
| `Control` | `kexp.base` | Potassium-specific routines: `reset_coils`, `read_magnetometer`, `prep_raman`, `tof_apd_abs_image`, ... |
| `Clients` | `kexp.base` | Network clients: liveOD (camera frames and data saving) and magnetometer/monitor |

- ⚠️ `Clients` raises `RuntimeError: [LiveOD] Could not connect to LiveOD server` from `Base.__init__` when `setup_camera` is on and no liveOD server is listening. Start liveOD first, or pass `suppress_live_od=True, setup_camera=False`.
- There is also a `Feedback` mixin in `kexp.base` for feedback experiments. It is not part of the standard `Base`.
- The old `kexp.base.sub` layout no longer exists.

## 3. `Base.__init__` arguments

Most-used arguments (full list in the source):

```python
Base.__init__(self,
    setup_camera=True,                 # acquire with the chosen detector
    save_data=True,                    # preallocate + save the data file (needs liveOD server)
    imaging_type=img_types.ABSORPTION, # exposure/beam defaults + images per shot
    camera_select=cameras.xy_basler,   # which detector (also sets the trigger TTL)
    override_apd_stage=None,           # force the PDXC pickoff stage: True in, False out
    suppress_live_od=False,            # no liveOD: no camera frames, no saving
    save_on_underflow=False)           # keep data even if an RTIO underflow occurs
```

Other arguments (defaults in the `Base.__init__` signature):

| Argument | Default | Effect |
|---|---|---|
| `warmup_shots` | `0` | Full-sequence warm-up shots before the scan, with no camera and no data. A run's first shot is about 25% low in atom number without them (runs 78510-78570); `warmup_shots=2` fixes it. Stored as `p.N_warmup_shots` |
| `diagnostic_images` | `True` | Reference images of the cooling sequence, sent to liveOD every shot; off when `suppress_live_od=True` ([Diagnostic images](Diagnostic-images-and-auxiliary-camera-streams)) |
| `fast_coil_reset` | `True` | `reset_coils` skips the ramps of a coil that is already off after a normal shot |
| `read_magnetometer_per_shot` | `True` | Read \|B\| at the start of each shot into `data.b`; `False` stores 0. |
| `mot_preload` | `True` | Switch the MOT on at the end of each shot so it loads through the gap to the next `mot()`; the field read then moves to the end of the shot and `data.b` is about 4x noisier and not comparable with a shot-start read |
| `verbosity` | `None` | Console output level; beats the `WAX_VERBOSITY` environment variable |
| `expt_params`, `data_vault` | `None` | Supply your own `ExptParams` or `DataVault` instead of the defaults |
| `absorption_image` | `None` | Deprecated (prints a warning); use `imaging_type` |

<details>
<summary><b>Reference: choosing a detector (`camera_select` and `setup_camera`)</b></summary>

### Choosing a detector

| `camera_select` | `setup_camera` | Acquisition | APD pickoff stage |
|---|---|---|---|
| a real camera | `True` | liveOD grabs frames | out (camera clear) |
| `cameras.apd` | `True` | your kernel reads the APD; no liveOD frames | in |
| either | `False` | nothing | left where it is |

- `cameras.apd` is the APD sharing the Andor's optical port: an `APDParams(AndorParams)` with its own values in `kexp.config.camera_id`. Its `optical_path_key = "andor"` routes it to the Andor's imaging shutter and SLM phase mask.
- Internally `self.setup_camera` means "liveOD grabs frames", so it is `False` for an APD run even though you passed `True`.
- `imaging_type` is independent of the detector and defaults to `ABSORPTION` for all of them, including the APD. Pass `img_types.DISPERSIVE` when you want it.
- `suppress_live_od=True` turns off liveOD (frames and saving) but not the APD, which never goes through liveOD.
- `override_apd_stage=True` is for experiments that take camera frames *and* read the APD in the same run (e.g. `Image.abs_image_and_apd()`). Leave it `None` otherwise.

</details>
