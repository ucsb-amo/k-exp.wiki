# Quick start: anatomy of an experiment

An experiment is a class with `prepare`, `run` and `analyze` methods. **Always inherit from both `EnvExperiment` and `kexp.Base`, call `Base.__init__` first in `prepare`, and end `prepare` with `finish_prepare()`.**

```python
from artiq.experiment import *
from kexp import Base, img_types, cameras
import numpy as np

class MyExperiment(EnvExperiment, Base):
    def prepare(self):
        Base.__init__(self,
            camera_select=cameras.xy_basler,
            imaging_type=img_types.ABSORPTION,
            save_data=True)

        self.xvar('t_tof', np.linspace(100,500,5)*1.e-6)   # scanned variable
        self.finish_prepare(shuffle=True)                  # required

    @kernel
    def scan_kernel(self):                # once per xvar value (one "shot")
        self.mot(self.p.t_mot_load)       # trap a MOT (kexp.base.cooling)
        self.release()                    # MOT beams + field off
        delay(self.p.t_tof)               # advance the timeline: time of flight
        self.abs_image()                  # absorption image (kexp.base.image)

    @kernel
    def run(self):
        self.init_kernel()
        self.load_2D_mot(self.p.t_2D_mot_load_delay)
        self.scan()

    def analyze(self):                    # copy exactly
        import os
        expt_filepath = os.path.abspath(__file__)
        self.end(expt_filepath)
```

Words used below: an **xvar** is a scanned parameter; a **shot** is one run of the sequence (one atom cloud); a **kernel** is code compiled and run on the ARTIQ hardware (the Sinara crates); the **timeline** is the hardware's schedule of events, which `delay(t)` moves forward ([ARTIQ basics](ARTIQ-basics)).

To run it: save the file under `kexp/experiments/` (working templates: `default_experiments/gm_tof.py`, `cmot_tof.py`), then from a `kpy` terminal in that folder run `ar my_expt.py`. The queue runs kong's copy of the file, which must match yours and lie under `%code%`; the liveOD server must be running first. See [Starting up the experiment](Starting-up-the-experiment), section 4.

## 1. `prepare`

- **Do not** run `EnvExperiment.__init__`; only `Base.__init__`.
- Put experiment-specific setup below it: xvars, overridden parameters, new temporary parameters, a device you are testing.
- Parameters are attributes of `self.params` (short: `self.p`), an `ExptParams` object from `kexp.config`. "A parameter" always means one of these.

`Base.__init__` options you will use most:

| Argument | Effect |
|---|---|
| `camera_select` | Detector: `cameras.andor`, `cameras.xy_basler`, ... (defined in `kexp/config/camera_id.py`). Also picks the camera trigger TTL |
| `cameras.apd` | Not a camera: the APD behind the pickoff beamsplitter on the Andor port. The stage moves in and your kernel reads the APD |
| `imaging_type` | `img_types.ABSORPTION` or `DISPERSIVE`. Sets exposure, beam intensity, images per shot, SLM configuration |
| `save_data=False` | Takes images but saves nothing and preallocates no file. For live tuning with e.g. 10000 repeats |
| `setup_camera=False` | Runs everything in `Base` but acquires nothing (no frames, no APD, stage left where it is). Does not turn off `save_data` |
| `suppress_live_od=True` | Turns off liveOD entirely (frames and saving) |
| `warmup_shots=N` | `N` full-sequence warm-up shots before the scan, with no camera and no data (default 0) |

Full list and the detector table: [Base experiment parent class](Base-experiment-parent-class).

`finish_prepare(shuffle=True)` takes shots in random order (the default). See [Scan loop](Scan-loop-and-parameter-scanning).

## 2. `run`

Runs on the ARTIQ hardware (the Sinara crates), so it needs `@kernel`.

- **`init_kernel()`**: initializes DDS, DAC, samplers, shuttler, imaging. Has keyword arguments to skip parts, so you don't reset a device someone else is using.
  - The data file is created earlier, in `finish_prepare`, when the run registers with the liveOD server (which returns the run ID and file path). Experiment and liveOD talk over a network socket and acknowledge each shot's images.
  - ⚠️ With the defaults (`save_data=True`, `setup_camera=True`) and no liveOD server running, `Base.__init__` or `finish_prepare` raises a `RuntimeError` ("Could not connect to LiveOD server" / "No liveOD server connection found"). Start the [liveOD](LiveOD---Camera-acquisition-and-previewer) GUI first.
- **`load_2D_mot(t)`**: makes sure the 2D MOT is on before starting. Note the capital `D` and the time argument.
- **`scan()`**: loops over xvar values. Per shot: get the next xvar values, update parameters and derived parameters on the host, send them to the hardware, run `init_scan_kernel`, `scan_kernel`, `cleanup_scan_kernel`, step to the next indices.
  - ⚠️ `init_scan_kernel` and `cleanup_scan_kernel` are overridden in `Base`, so edits affect every experiment. Change your `scan_kernel` instead.

## 3. `scan_kernel`

Your sequence for one shot. Stages like `mot`, `release`, `abs_image` read their own parameters, so you can scan those even though they don't appear in your file.

- Put the cursor on a stage and press `F12` (or right click, "go to source") to see which `self.p.*` it uses. See [Numerology](Numerology-‐-which-parameters-do-what).

## 4. `analyze`

Runs at the end of every experiment. Copy it exactly.

- liveOD (a separate process, see [LiveOD](LiveOD---Camera-acquisition-and-previewer)) has already created the file and written the images.
- `end()` swaps each scanned parameter back from its last value to the full list scanned. This has to wait until the kernel is done, because the compiler won't let you overwrite a float with a list.
- With `save_data=False`, no file is kept.
