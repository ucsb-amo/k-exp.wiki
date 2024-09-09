The `Base` class, via its own methods and those it inherits from the other classes in `kexp.experiments.base`, defines a standard set of device variables (DDS, TTL, DAC) and array names that should be used in an experiment. 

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

For various reasons (avoiding errors during code duplication, standardizing analysis code, oddities of how the ARTIQ compiler works), initializing the `Base` class ([here](https://github.com/ucsb-amo/k-exp/wiki/The-Base-class)) creates a bunch of attributes of the experiment corresponding to commonly used parameters and devices.

## From `Base` (and its parents)
* `params`: an `ExptParams` object (`kexp.config.expt_params` - [source](https://github.com/ucsb-amo/k-exp/blob/main/kexp/config/expt_params.py)).
    * Variables which are used (nearly) every run are defined in the source file. 
    * Other variables can be assigned on-the-fly as attributes of `params` in your experiment file.
    * We also define `p` as a shorthand key for this attribute, since we reference it so often.
    * Any scanned variable should be an attribute of `params`.
* `camera_params`: like `ExptParams`, but just pertaining to the camera.
    * There is switching logic in `kexp.base.sub.cameras.Cameras.choose_camera` to assign `camera_params` to the correct `CameraParams` object (defined in `kexp.config.camera_params`).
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

# Base and its parent classes
For a list of variables and methods provided by `Base` and its parent classes, see [this page](https://github.com/ucsb-amo/k-exp/wiki/Predefined-variables).

## Base parent classes ("subclasses")
`Base` inherits from the base subclasses. These are stored in `kexp.base.sub`. The base subclasses are where we define variables and functions that will be reused in (nearly) every experiment. The base subclasses created so far are:
* `devices`
* `cooling`
* `image`

### Base subclass: `devices`
This is where we assign devices to variables and get their drivers. We can also define functions which control a device or a group of devices that we might frequently want to call in an experiment.

Some devices will have wrapper classes which extend their functionality, and those wrapper classes might handle the assignment of variable names themselves. This is currently the case for DDS channels, which are handled by the `dds_frame` class in `kexp.config.dds_id`.

### Base subclass: `cooling`
This provides a set of commonly used functions for making a MOT and other operations relating to cooling light, including switching the magnets on/off and switching on/off groups of AOMs.

### Base subclass: `image`
Provides functions to trigger an image from the camera with the appropriate pretrigger, or pulse the imaging light.

