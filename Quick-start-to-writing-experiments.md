# The experiment class

An ARTIQ experiment is a python file that defines a single class -- this class what I will refer to as "the experiment". Our experiment files are located in `k-exp/exp/experiments`.

The experiment always must inherit from `EnvExperiment`, which is provided by `artiq.experiments`. Import everything from `artiq.experiments` and define the class, naming it whatever you want.

In order to standardize certain variable names to standardize analysis code, avoid errors during code duplication, and other inconveniences, all experiments will also inherit from `Base`, provided by `kexp.base.base`.

```python
from artiq.experiment import *
from kexp.base.base import Base

class MyExperiment(EnvExperiment, Base):
    ...
```

When an ARTIQ experiment is run, it will execute four methods of `EnvExperiment` in order. What you are doing when writing an experiment is overwriting those methods to include all the instructions you want to happen during the experiment. These methods are (in the order they are executed when running an experiment):
* `prepare()`
    * Very basic variable definition, assigning arrays, etc. This is where we do all of our setup.
* `build()`
    * Mostly used for built-in ARTIQ functionality. We don't use `build` anymore.
* `run()`
    * This code will be compiled, then run on the actual control system hardware. Any code that actually changes things on the control system hardware (turning channels on/off, etc) must be placed here.
        * The hardware only supports a subset of python. See [this page on compiler quirks](https://github.com/ucsb-amo/k-exp/wiki/Compiler-Quirks) for details on the limitations.
* `analyze()`
    * Do processing of any data gathered during the experiment.

# [The Base class](https://github.com/ucsb-amo/k-exp/wiki/The-Base-class)

The `Base` class, via its own methods and those it inherits from the other classes in `kexp.experiments.base`, defines a standard set of device variables (DDS, TTL, DAC) and array names that should be used in an experiment. To gain access to the standardized variables and methods of the `Base` class, you should always run the `__init__` of the `Base` class in `prepare()`.

```python
from artiq.experiment import *
from kexp.base.base import Base

class MyExperiment(EnvExperiment, Base):
    def prepare(self):
        Base.__init__(self)
```

# A skeleton of an experiment

A very basic experiment looks something like this:

```python
from artiq.experiment import *
from kexp.base.base import Base

class MyExperiment(EnvExperiment, Base):
    def prepare(self):
        Base.__init__(self)
        self.xvar(`t_tof`, np.linspace(100,500,5)*1.e-6)
        self.finish_prepare()

    @kernel
    def scan_kernel(self):
        self.mot()
        self.release()
        delay(self.params.t_tof)
        self.abs_image()
  
    @kernel
    def run(self):
        self.init_kernel()
        self.scan()

    def analyze()
        
```

You should then write your experiment-specific setup code in the `prepare` method below the `Base.__init__`. This includes things like inidicating scanned parameters, overwriting default parameters or defining temporary new parameters for this experiment, or even setting up some new device that you are testing out or only plan to use for this experiment. Once all this is done, you should finish your `prepare` method with `finish_prepare()`:



For details on how the `Base` class works, see [the corresponding wiki page](https://github.com/ucsb-amo/k-exp/wiki/The-Base-class).

# Devices and the device database
The control system hardware has a bunch of cards plugged into a core device (the processor in the Kasli card).

Our control system hardware came with a python file called `device_db.py`, which is a python dictionary containing information about the devices in the crate. We call this the device database. 

Every device has an entry in the device database. There are entries for every input/output on the crate, and additional entries for devices which are entirely internal to the control system but that you might want to control.
 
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

## Getting device drivers
Whenever we want to control a device on a given card, we need the experiment to look up the class associated with that device so that we can use its built-in methods for controlling the device. This is accomplished by the `get_device()` method of our experiment class (provided by `EnvExperiment`). It takes in the key for a given device, looks it up in the artiq installation, and returns an instance of the device's associated class.

Obtaining device drivers must be done during the `build()` phase of an experiment.

**Note:** For most devices you will commonly use, the device drivers will likely have already been gotten and assigned to a standardized variable name by the `Base` class. This section is mostly for foundational knowledge. See [the wiki page on the Base class](https://github.com/ucsb-amo/k-exp/wiki/The-Base-class) for what is already defined by the base class.

One will always create an object for the core device, which has key "core" in the db.

Here is an example of getting the device drivers for the core device and a TTL channel (with key "ttl4").

```python
from artiq.experiment import *
from kexp.base.base import Base

class MyExperiment(EnvExperiment, Base):
    def prepare(self):
        Base.__init__(self)

        self.core = self.get_device("core")
        self.ttl = self.get_device("ttl4")
```

### `get_device()` vs `setattr_device()`
You can also obtain device drivers for a device with key "key" using `setattr_device("key")`. The difference is that the `setattr_device()` function does not return anything -- it instead creates an attribute for the experiment `self.key`. You can then access methods of the device as usual, `self.key.a_method()`. However, since the object (`self.key`) is not explicitly assigned in the script, you will not have autocomplete or syntax highlighting for the `self.key` object. This is annoying, so I recommend always using `get_device()`.

### Documentation for device classes
To see what functions are provided by a given device class, start by looking at the device database entry for that device. Note the value of "class" -- this is the name of the class which contains the functions that control your device. You can then look up that class in the [artiq manual section on device drivers](https://m-labs.hk/artiq/manual/core_drivers_reference.html), or by looking in the source code for the artiq installation.

# Kernel functions
The code in the `run()` phase of an experiment is compiled, then executed on the control system hardware. In order to indicate that a particular function is to be executed on the control hardware, we label the function with a decorator called `kernel`. This looks like:

```python
@kernel
def run(self):
    ...
```

You must label **any** function which will execute on the control system with this decorator. Thus, if you are breaking your `run()` phase into sub-sequences, each in their own functions, add the `kernel` decorator to each.

We say that a function with this decorator is a kernel -- that is, it is a function which executes on the control system hardware (rather than on the control PC).

## RPC functions
It is possible to run functions during the `run()` phase which do something which doesn't happen on the control system. An example is setting some parameter of a camera, which involves communicating over USB with the control computer (not the control system hardware). To indicate that a function called within a kernel should instead run on the control PC, you can use the `rpc` (Remote Procedure Call) decorator. We say that this function is an RPC. (You can also leave the function undecorated -- by default, the compiler will interpret it as an RPC).

```python
@rpc
def myfunc():
    ...

@kernel
def run(self):
    self.myfunc()
```

### Timely RPC execution

It is important to note that when the control system is running through the `run` method, it is executing each line to _schedule_ the written event. In order to ensure that these real-time (real-time-input-output, RTIO) events are executed on time, the scheduling necessarily must happen before the scheduled execution time. When the control system encounters an RPC, though, the host (the control PC) is commanded to execute the RPC immediately -- not at the position of the timeline cursor.

For example, the following code will execute the RPC immediately upon running, instead of after the 1 second delay.

```python
@rpc
def myrpc(self):
    print('this will print on time')

@kernel
def run(self):
    self.core.reset()
    delay(1*s)
    self.myrpc()
```

If you want to make sure your RPC occurs on time, you must wait to execute the RPC line until the timeline cursor is at the current time.

```python
from artiq.language.core import now_mu

@kernel
def run(self):
    self.core.reset()
    delay(1*s)

    self.core.wait_until_mu(now_mu())
    self.myrpc()
```

Note that the above leaves the timeline cursor in sync with real time. If you want to schedule more RTIO events after this, you must add slack so that the events have time to be scheduled and then executed on time. The appropriate amount of slack will vary, but generally you'll need to give it 3 ms or more.

### Returning values from RPCs

If an RPC returns a value, because that value will be returned in a kernel and thus be dealt with by the control system itself, the restrictions of the control system's compiled language requires that you explicitly specify the type (class) of the object returned by the RPC. The return types supported in a kernel are listed [in the artiq manual here](https://m-labs.hk/artiq/manual/compiler.html).

For example, suppose our rpc function `myfunc()` returns a float. We would write:

```python
@rpc
def myfunc() -> TFloat:
    ...
    return thefloat

@kernel
def run(self):
    x = self.myfunc()
```

A failure to specify the output class of an RPC, or returning a class which is not supported, will cause an exception to be thrown.

## async functions
Calling an RPC will cause the control system to wait for it to finish executing. If you want a function to be run in a kernel, and then want the control sequence to carry on without waiting for the RPC to finish, use the `async` flag for the `rpc` decorator:

```python
@rpc(flags={"async"})
def myfunc():
    ...
```

An example of when this would be useful is when setting up a camera to wait for triggers. We want the camera to be waiting for triggers, grabbing images, and assigning them to an array during the whole experiment, and obviously don't want to wait for that to stop before starting the experiment.