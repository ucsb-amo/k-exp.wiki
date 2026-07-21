The `Base` class, via its own methods and those it inherits from the other classes in `kexp.base` (plus `Expt` from `waxx`), defines a standard set of device variables (DDS, TTL, DAC) and array names that should be used in an experiment. 

The source code for `Base()` can be seen [here](https://github.com/ucsb-amo/k-exp/blob/main/kexp/base/base.py).

### Setting up an experiment
To gain access to the standardized variables and methods of the `Base` class, you should always run the initialization of the `Base` class in `prepare()`:

```python
from artiq.experiment import *

class MyExperiment(EnvExperiment, Base):
    def prepare(self):
        Base.__init__(self)
```

# Attributes quick-reference

For various reasons (avoiding errors during code duplication, standardizing analysis code, oddities of how the ARTIQ compiler works), initializing the `Base` class creates a bunch of attributes of the experiment corresponding to commonly used parameters and devices.

## From `Base` (and its parents)
* `params`: an `ExptParams` object (`kexp.config.expt_params` - [source](https://github.com/ucsb-amo/k-exp/blob/main/kexp/config/expt_params.py)).
    * Variables which are used (nearly) every run are defined in the source file. 
    * Other variables can be assigned on-the-fly as attributes of `params` in your experiment file.
    * We also define `p` as a shorthand key for this attribute, since we reference it so often.
    * Any scanned variable should be an attribute of `params`.
* `camera_params`: like `ExptParams`, but just pertaining to the camera.
    * There is switching logic in `kexp.base.cameras.Cameras.choose_camera` to assign `camera_params` to the correct `CameraParams` object (defined in `kexp.config.camera_id`).
* `camera`: an instance of the camera object, either `BaslerUSB` or `AndorEMCCD`.
* `dds`: the dds frame
* `dac`: the dac frame
* `ttl`: the ttl frame
* `shuttler`: the shuttler frame

### Composite devices
* `tweezer`: an object for organizing all the artiq devices that together control the tweezers. Also provides useful methods for simplifying tweezer operation.
* `lightsheet`: ditto of `tweezer`, except controls the lightsheet.
* `inner_coil`: controls the inner coil, including the H-bridge.
* `outer_coil`: controls the outer coil.
* `rf`: controls (for now) just the Urukul that gets frequency doubled to feed our big RF amp to the antenna.
    * This will get more complicated if we add more antennas, etc.
* `raman`, `raman_nf`: `RamanBeamPair` objects grouping the Raman beam AOMs (including the fast-frequency-update machinery — see the [Fast DDS page](https://github.com/ucsb-amo/k-exp/wiki/Fast-DDS-freuqency-updates-%E2%80%90%E2%80%90-pre%E2%80%90staged-register-writes)).

## Base parent classes
`Base` inherits from a stack of parent classes. The full definition is:

```python
# kexp/base/base.py
class Base(Expt, Devices, Cooling, Image, Cameras, Control, Clients):
    ...
```

`Expt` comes from **`waxx`** (`waxx.base.expt`); the other six live directly in **`kexp.base`** (there is no `kexp.base.sub` anymore — that was the old layout). Each parent class is where we define variables and functions reused in (nearly) every experiment.

### Parent class: `Expt` (from `waxx`)
The generic experiment backbone, shared across all `waxx`-based experiments (not just potassium). This is where scanning (`xvar`, `scan`, `finish_prepare`), parameter transfer to the kernel, data handling, and the `end()`/analysis plumbing come from. See the [scan-loop page](https://github.com/ucsb-amo/k-exp/wiki/Scan-loop-and-parameter-scanning).

### Parent class: `Devices`
This is where we assign devices to variables and get their drivers (building the `dds`/`dac`/`ttl`/`shuttler` frames and the composite devices below). Some devices have wrapper classes which extend their functionality and handle the variable-name assignment themselves — this is the case for DDS channels, handled by the `dds_frame` class in `kexp.config.dds_id`.

### Parent class: `Cooling`
This provides a set of commonly used functions for making a MOT and other operations relating to cooling light, including switching the magnets on/off and switching on/off groups of AOMs. (These are the `mot`, `gm`, `release`, `load_2D_mot`, etc. methods — each takes a time argument.)

### Parent class: `Image`
Provides functions to trigger an image from the camera with the appropriate pretrigger, or pulse the imaging light (`abs_image`, `flash_repump`, etc.).

### Parent class: `Cameras`
Handles camera selection and configuration — the `choose_camera` logic that picks the right `CameraParams` and camera-trigger TTL based on the `camera_select` you pass to `Base.__init__`.

### Parent class: `Control`
Wires up the potassium-specific composite devices (tweezer, lightsheet, coils, RF, Raman) — the machine-specific control layer.

### Parent class: `Clients`
Sets up the network clients the experiment talks to: the `liveOD` client (camera acquisition + data saving) and the magnetometer/monitor clients. This is the layer that raises the "start the liveOD server first" `RuntimeError` if `save_data=True` and nothing is listening.

> There is also a `Feedback` mixin defined in `kexp.base`, used by feedback experiments; it is not part of the standard `Base` MRO above.

## `Base.__init__` arguments
The most commonly used keyword arguments (see [source](https://github.com/ucsb-amo/k-exp/blob/main/kexp/base/base.py) for the full list):

```python
Base.__init__(self,
    setup_camera=True,                 # connect to the camera and wait for images
    save_data=True,                    # preallocate + save the data file (needs liveOD server)
    imaging_type=img_types.ABSORPTION, # exposure/beam defaults + images-per-shot
    camera_select=cameras.xy_basler,   # which camera (also sets the trigger TTL)
    suppress_live_od=False,            # skip camera + saving entirely (forces both off)
    save_on_underflow=False)           # keep data even if an RTIO underflow occurs
```

