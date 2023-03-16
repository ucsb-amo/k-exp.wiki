# The experiment class

An ARTIQ experiment is a python file that defines a single class -- this class what I will refer to as "the experiment".

The experiment always must inherit from `EnvExperiment`, which is provided by `artiq.experiments`. Import everything from `artiq.experiments` and define the class, naming it whatever you want.

In order to standardize certain variable names to standardize analysis code, avoid errors during code duplication, and other inconveniences, all experiments will also inherit from `Base`, provided by `kexp.experiments.base.base`. 

```python
from artiq.experiment import *

class MyExperiment(EnvExperiment, Base):
    ...
```

When an ARTIQ experiment is run, it will execute four methods of `EnvExperiment` in order. What you are doing when writing an experiment is overwriting those methods to include all the instructions you want to happen during the experiment. These methods are (in the order they are executed when running an experiment):
* `prepare()`
    * Optional. Very basic variable definition, assigning arrays, etc.
* `build()`
    * Required. Getting device drivers, etc.
* `run()`
    * Required. This code will be compiled, then run on the actual control system hardware. Any code that actually changes things on the control system hardware (turning channels on/off, etc) must be placed here.
        * The hardware only supports a subset of python. See [this page on compiler quirks](https://github.com/ucsb-amo/k-exp/wiki/Compiler-Quirks) for details on the limitations.
* `analyze()`
    * Optional. Do processing of any data gathered during the experiment.

# [The Base class](https://github.com/ucsb-amo/k-exp/wiki/The-Base-class)

The `Base` class, via its own methods and those it inherits from the other classes in `kexp.experiments.base`, defines a standard set of device variables (DDS, TTL, DAC) and array names that should be used in an experiment. To gain access to the standardized variables and methods of the `Base` class, you should always run the initialization of the `Base` class in `build()`:

```python
from artiq.experiment import *

class MyExperiment(EnvExperiment, Base):
    def build(self):
        Base.__init__(self)
```

For details on what is provided by the `Base` class, see [the corresponding wiki page](https://github.com/ucsb-amo/k-exp/wiki/The-Base-class)

# Devices and `device_db.py`
The control system hardware has a bunch of cards plugged into a core device (the processor in the Kasli card).

Our control system hardware came with a python file called `device_db.py`, which is a python dictionary containing information about the devices in the crate. Every device has an entry in that dictionary. There are entries for every input/output on the crate, and additional entries for devices which are entirely internal to the control system but that you might want to control.

The entry in `device_db` for a given device contains a lot of information, but the main things we care about are the **key** for the device (a string which uniquely identifies the device) and the **class** associated with the device (which contains methods and attributes we will use to control the device).

Here is a snippet of `device_db` for a TTL channel:
```python
device_db["ttl4"] = {
    "type": "local",
    "module": "artiq.coredevice.ttl",
    "class": "TTLOut",
    "arguments": {"channel": 0x000006},
}
```

## Device drivers
Whenever we want to control a device on a given card, we need the experiment to look up the class associated with that device so that we can use its built-in methods for controlling the device. This is accomplished by the `get_device()` method of our experiment class (provided by `EnvExperiment`). It takes in the key for a given device, looks it up in the artiq installation, and returns an instance of the device's associated class.

Obtaining device drivers must be done during the `build()` phase of an experiment.

One will always create an object for the core device, which has key "core" in the db.

Here is an example of getting the device drivers for the core device and a TTL channel (with key "ttl4").

```python
from artiq.experiment import *

class MyExperiment(EnvExperiment, Base):
    def build(self):
        Base.__init__(self)

        self.core = self.get_device("core")
        self.ttl = self.get_device("ttl4")
```

### `get_device()` vs `setattr_device()`
You can also obtain device drivers for a device with key "key" using `setattr_device("key")`. The difference is that the `setattr_device()` function does not return anything -- it instead creates an attribute for the experiment `self.key`. You can then access methods of the device as usual, `self.key.a_method()`. 

However, since the object (`self.key`) is not explicitly assigned in the script, you will not have autocomplete or syntax highlighting for the `self.key` object. This is annoying, so I recommend always using `get_device()`.


