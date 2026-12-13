# ARTIQ basics

ARTIQ is the control system that drives the lab hardware; this page covers what you need to write experiments for it. An experiment is one class in a Python file (in `kexp/experiments`). **It inherits from `EnvExperiment` and `Base`; only code under `@kernel` runs on the hardware.** The full [ARTIQ manual](https://m-labs.hk/artiq/manual/index.html) explains the rest.

```python
from artiq.experiment import *
from kexp import Base

class MyExperiment(EnvExperiment, Base):
    def prepare(self):
        Base.__init__(self)
```

`Base` standardizes variable names (so analysis code and copied experiments work). See [Base experiment parent class](Base-experiment-parent-class).

## 1. The four methods

ARTIQ calls these in order; you override them.

| Method | Use |
|---|---|
| `prepare()` | All setup: variables, arrays, devices (via `Base.__init__`) |
| `build()` | Not used by us |
| `run()` | Compiled and run on the control hardware. Anything that changes hardware (channels on/off) goes here. The hardware supports only a subset of Python (next section) |
| `analyze()` | Processing after the run |

### What a kernel can and cannot do

The compiler accepts only a subset of Python ([ARTIQ compiler docs](https://m-labs.hk/artiq/manual/compiler.html)). What we hit most:

- **A variable keeps its type.** A float stays a float; a list cannot be assigned to it ([Scan loop](Scan-loop-and-parameter-scanning), section 6).
- **No numpy or scipy calls, dictionaries or ordinary Python functions in a kernel** (only `@portable` ones). Do that math on the host, in `prepare()` or in `ExptParams.compute_derived()`, and pass the result in as a parameter.
- Every function a kernel calls must itself be `@kernel` (or `@portable`, or an RPC, section 4).

## 2. Devices and the device database

The hardware is a set of cards in a crate (the Sinara hardware), controlled by the core device (the processor on the Kasli card, the FPGA carrier board). `device_db.py` is a dictionary with one entry per input/output and per internal device. Each entry has a **key** (unique string) and a **class** (the methods used to control it).

```python
device_db["ttl4"] = {
    "type": "local",
    "module": "artiq.coredevice.ttl",
    "class": "TTLOut",
    "arguments": {"channel": 0x000006},
}
```

### Getting a driver

```python
def prepare(self):
    Base.__init__(self)
    self.core = self.get_device("core")    # always needed; key is "core"
    self.ttl = self.get_device("ttl4")
```

- `get_device(key)` returns an instance of the device's class. ARTIQ normally does this in `build()`; we do it in `prepare()`.
- Common devices are already fetched and named by `Base.__init__`.
- Prefer `get_device()` over `setattr_device("key")`: the latter creates `self.key` implicitly, so you lose autocomplete and syntax highlighting.
- To find a device's methods: read its `"class"` in `device_db`, then look it up in the [ARTIQ core drivers reference](https://m-labs.hk/artiq/manual/core_drivers_reference.html) or the ARTIQ source.

## 3. Kernel functions

Mark **every** function that runs on the hardware with `@kernel`, including sub-sequences called from `run()`.

```python
@kernel
def run(self):
    ...
```

## 4. RPC functions (run on the PC)

Something that happens on the control PC, e.g. setting a camera parameter over USB, is an RPC (remote procedure call). Decorate with `@rpc`, or leave undecorated (the compiler treats it as an RPC).

```python
@rpc
def myfunc(): ...

@kernel
def run(self):
    self.myfunc()
```

### Timing

⚠️ An RPC runs **immediately** when the kernel reaches it, not at the timeline cursor. This RPC runs before the 1 s delay:

```python
@kernel
def run(self):
    self.core.reset()
    delay(1*s)
    self.myrpc()         # runs now, not 1 s later
```

To make it run on time, wait until real time catches up with the cursor:

```python
from artiq.language.core import now_mu

delay(1*s)
self.core.wait_until_mu(now_mu())
self.myrpc()
```

- ⚠️ That leaves the cursor in sync with real time. Add slack (3 ms or more) before scheduling more RTIO (real-time input/output) events, or they underflow.

### Return values

An RPC that returns a value needs an explicit return type. Supported types: [ARTIQ compiler docs](https://m-labs.hk/artiq/manual/compiler.html). A missing or unsupported type raises an exception.

```python
@rpc
def myfunc() -> TFloat:
    return thefloat
```

### Async RPCs

A normal RPC makes the kernel wait. To carry on without waiting (e.g. a camera that waits for triggers and grabs images during the whole experiment):

```python
@rpc(flags={"async"})
def myfunc(): ...
```
