# DataVault and DataContainers

The **DataVault** is the general pipeline for logging arbitrary per-shot data (not just images) to the experiment's HDF5 file. You access it as `self.data` in an experiment. Anything you register with it gets allocated, filled in shot-by-shot at its grid position, and saved automatically.

Historically only a fixed set of things (camera images, timestamps, params) were saved. DataVault generalizes that: you declare a **DataContainer** for whatever you want to record — a sampler voltage, an APD count, a scope trace — and it rides along with the rest of the data.

## Where the code lives

- The base classes `DataVault` and `DataContainer` live in **`waxx.config.data_vault`** (part of `waxx`, the shared ARTIQ layer).
- The potassium-specific `DataVault` subclass lives in **`kexp.config.data_vault`** — this is where globally-useful containers (like `apd`) are declared. It's this subclass that gets instantiated as `self.data` in `Base`.

> Heads up if you've seen older docs: the DataVault does **not** live in `waxa.data.data_vault` (that path doesn't exist). It's `waxx.config.data_vault`.

## The one hard rule: supported shapes and dtypes

A DataContainer must be **1D or 2D** per shot, with dtype **`float64`, `int32`, or `int64`**. That's it. `add_data_container` infers the dimensionality from the shape you pass (a 1-element shape → 1D, a 2-element shape → 2D) and dispatches to a concrete typed subclass (`DataContainer1D_f64`, `DataContainer2D_i32`, …). These narrow types exist because the ARTIQ kernel compiler needs to know each container's exact type at compile time.

If you ask for anything else you get a `ValueError`:

```
Unsupported data container (ndim=3, dtype=uint16).
Supported: 1D/2D of float64, int32, int64.
```

So: no 3D-per-shot containers, and no `np.float32`/`np.uint16`/etc. (Camera images are handled separately by the liveOD pipeline — you don't register those yourself.)

## `add_data_container`

```python
def add_data_container(self,
                       per_shot_data_shape=(1,),   # int, tuple, or array; 1 or 2 elements
                       dtype=np.float64,           # np.float64 | np.int32 | np.int64
                       external_data_bool=False):  # True if filled by an outside process
    ...
```

| Argument | Meaning |
|---|---|
| `per_shot_data_shape` | Shape of the data recorded on each shot. A 1-element shape → 1D container, a 2-element shape → 2D. Defaults to `(1,)`. |
| `dtype` | One of `np.float64`, `np.int32`, `np.int64`. Defaults to `np.float64`. |
| `external_data_bool` | Set `True` if an outside process writes the data straight into the HDF5 file (e.g. camera images via liveOD). Keeps the unshuffle step from clobbering it. Defaults to `False`. |

### You must assign it to a `self.data` attribute

The name of the container comes from the attribute you assign it to. DataVault reads those attribute names during `finish_prepare` and uses them as the HDF5 keys.

✅ Correct — saved under key `'my_data'`:
```python
self.data.my_data = self.data.add_data_container(...)
```

❌ Wrong — a local variable is never saved:
```python
my_data = self.data.add_data_container(...)
```

## Usage example

From [`kexp/experiments/test/sampler_data_saver_test.py`](https://github.com/ucsb-amo/k-exp/blob/main/kexp/experiments/test/sampler_data_saver_test.py):

```python
from artiq.experiment import *
from artiq.language.core import delay
from kexp import Base
import numpy as np

class capture_data(EnvExperiment, Base):

    def prepare(self):
        Base.__init__(self, save_data=True, setup_camera=True)

        self.xvar('test0', [0, 1])
        self.p.N_repeats = 1

        # register a container sized/typed to match the sampler's data
        self.data.all = self.data.add_data_container(
            per_shot_data_shape=self.sampler.data.shape,
            dtype=self.sampler.data.dtype)

        self.finish_prepare(shuffle=True)

    @kernel
    def run(self):
        self.init_kernel(setup_awg=False)
        self.scan()

    @kernel
    def scan_kernel(self):
        delay(10.e-3)
        self.sampler.sample()
        delay(10.e-3)

        self.abs_image()

        # write this shot's data into the containers
        self.data.all.shot_data = self.sampler.data       # whole array
        self.data.apd.shot_data[0] = self.sampler.data[0] # one element

    def analyze(self):
        import os
        expt_filepath = os.path.abspath(__file__)
        self.end(expt_filepath)
```

### Notes from the example
- `apd` was declared globally (in `kexp/config/data_vault.py`), so it's already there as `self.data.apd`.
- Inside the kernel, write the current shot's values into `container.shot_data`. The container knows which scan step you're on and stashes it in the right place. (Convenience `put_data()` / `put_data_1d()` / `put_data_2d()` methods also exist on each container if you prefer a method call.)
- If you write to a container twice on the same shot, the last write wins.

## Containers every run has

Declared in `kexp/config/data_vault.py` (see the file for the full list):

| Key | Per shot | Written by |
|---|---|---|
| `apd` | APD integrator voltage | imaging code that reads the APD |
| `post_shot_absorption` | `[v_up, v_down, v_light, v_dark]` | `tof_apd_abs_image` |
| `b` | magnetometer \|B\| (G); 0. = not read | `read_magnetometer`, start of each shot |
| `i_outer_imaging` | outer-coil current at the first camera trigger (A) | `record_imaging_conditions` |
| `frequency_detuned_raman` | Raman laser frequency − `p.frequency_raman_wavemeter_reference` (Hz) | `read_raman_wavemeter`, start of each shot |
| `frequency_raman_detuning_std` | sample std of the readings averaged (Hz) | same |
| `frequency_wavemeter_405/980`, `frequency_siglent_405/980` | Rydberg lock readings; 0. = not read | `RydbergBeamBase.lock_status` |

**Raman laser frequency.** At the start of every shot (after the magnetometer read), the
experiment asks the Bristol wavemeter server (`GET_AVERAGE`) for the mean and sample std of its
last `p.N_raman_wavemeter_avg` (20) readings no older than `p.t_raman_wavemeter_max_age` (10 s).
The server takes a reading about every 0.2 s, so the value describes the ~4 s **before** the shot,
not the Raman pulse itself. The reference is `p.frequency_raman_wavemeter_reference` = 389.28617 THz
(K-39 D1, the Bristol GUI's f₀), so absolute frequency = `frequency_detuned_raman` + reference.
Fewer fresh readings than asked are averaged as they are; none — server down, a server too old to
know `GET_AVERAGE` (restart it from the Server Dashboard), or a disconnected wavemeter — stores 0.
in both containers. The read never slows a run: one request with a 0.5 s deadline, and after a
failure it is skipped for 30 s (`waxx.util.guis.bristol.bristol_wavemeter_client.BristolAverageReader`).

## Adding a new container

### Globally (for data used across many experiments)

Add it to `kexp/config/data_vault.py`, in the `DataVault.__init__`. This is the same spirit as adding a channel in one of the `*_id.py` files — you're declaring something that will be around for every experiment.

```python
# kexp/config/data_vault.py
import numpy as np
from waxx.config.data_vault import DataVault as DataVaultWax, DataContainer

class DataVault(DataVaultWax):
    def __init__(self, expt):
        super().__init__(expt)

        self.apd = self.add_data_container(1, np.float64)
        self.my_new_data = self.add_data_container((10,), np.float64)  # 10 values/shot
```

### Per-experiment (one-off)

Declare it in your experiment's `prepare()`, just like setting a one-off `self.p.something`:

```python
def prepare(self):
    Base.__init__(self, save_data=True, setup_camera=True)
    self.xvar('frequency', [100.e6, 200.e6, 300.e6])

    self.data.my_temp_data = self.data.add_data_container(
        per_shot_data_shape=(5, 5),  # 5x5 array per shot (2D container)
        dtype=np.float64)

    self.finish_prepare(shuffle=True)
```

## Shapes and automatic squeezing

*Trailing* per-shot axes of size `1` are dropped so indexing stays clean. A
container holding one value per shot is stored as `(*xvardims)`, not
`(*xvardims, 1)`.

| You declared | Scan `xvardims` | Before squeeze | Stored shape |
|---|---|---|---|
| `add_data_container(1)` | `[4, 3]` | `(4, 3, 1)` → `array[i, j, 0]` | `(4, 3)` → `array[i, j]` |
| `add_data_container((10, 1))` | `[5]` | `(5, 10, 1)` | `(5, 10)` |
| `add_data_container((1, 10))` | `[5]` | `(5, 1, 10)` | `(5, 1, 10)` (leading size-1 axis kept) |
| `add_data_container((5, 5))` | `[4, 3]` | `(4, 3, 5, 5)` | `(4, 3, 5, 5)` (nothing to drop) |

The xvar axes are never touched, even when an xvar has a single value: a scan
with `xvardims = [1]` still stores `(1,)`, not a scalar.

The squeeze happens in `DataContainer.squeeze_axes()` (in `waxx/config/data_vault.py`):

```python
def squeeze_axes(self, xvardims):
    """Drops trailing per-shot axes of size 1 to avoid unnecessary indexing."""
    n_xvar_axes = len(xvardims)          # leading axes are the xvars; never dropped
    shape = list(self._run_data.shape)
    while len(shape) > n_xvar_axes and shape[-1] == 1:
        shape.pop()
    self._run_data = self._run_data.reshape(shape)
    self._cell_shape = tuple(shape[n_xvar_axes:])
```

`shot_data` keeps the shape you declared — only the stored `_run_data` is
squeezed, and `_put_shot_data_to_run_data` reshapes each shot into the smaller
cell on the way in. So `self.data.apd.shot_data[0] = v` still works for a
container declared with `add_data_container(1)`.

Runs saved before this was enabled have the un-squeezed shape on disk;
`atomdata` drops the trailing size-1 axes at load time, so `ad.data.<key>` is
`(*xvardims)` for old and new files alike.

## Host-filled containers and data written during the run

`self.data.add_host_data_container(per_shot_shape, dtype, fill_value)` is a
container a **host thread** fills (`put_shot_data_host(idx, value)`): any numpy
dtype, never shipped through the kernel. The auxiliary camera streams use it for
their frames (`uint8`, fill 0) and their per-shot records (float64, fill NaN).
`fill_value` is what a shot that never got data reads back as, in the file too:
liveOD pre-allocates every container at INIT_RUN with it.

Since 2026-10-03 a container's value can go into the run's file while the run is
on, instead of travelling in END_RUN: `self.push_shot_data([(dc, value)])` from
any host thread sends it to liveOD (`PUT_DATA`), which writes it at the slot the
shot has once the run is unshuffled. The camera streams and the scope reader do
this for every shot, so END_RUN carries no copy of those containers. A push
liveOD refuses falls back to END_RUN; nothing is lost either way. See the liveOD
page, *Data pushed during the run*.

## Getting the data back in analysis

Containers show up on the loaded `atomdata` object under their keys:

```python
import numpy as np
from waxa import atomdata     # <- from waxa, not kexp

ad = atomdata(run_id)

apd_values  = ad.data.apd    # shape = scan dims
all_sampler = ad.data.all    # shape = scan dims + (8,) for an 8-channel sampler
```

Or straight from the HDF5 file, under the `data` group:

```python
import h5py
with h5py.File('data_file.hdf5', 'r') as f:
    apd_data = f['data']['apd'][...]
    all_data = f['data']['all'][...]
```

## What DataVault handles for you

- **Scan tracking** — writes each shot into the right index based on the xvar counters.
- **Scan order** — each shot's data is written directly into its cell of the `(n0, ..., nN, ...)` grid, so the saved array is in sorted grid order whatever order the shots were taken in. With the default random order the acquisition sequence is recorded separately as `run_info/shot_order`. Only the legacy `shuffle='axis'` scheme shuffles the value lists themselves and unshuffles the arrays at the end.
- **External data** — with `external_data_bool=True`, the placeholder zeros are replaced by the externally-written HDF5 contents before unshuffling (this is how camera images survive).
- **Repeat averaging** — supports averaging (and reverting) repeats at each scan point, like scope traces.

Tested with 1D scans, 2D scans, repeat averaging, and shuffling/unshuffling. Transpose + averaging together still has some edge cases.

## Summary of key methods

| Method | Where | Purpose |
|---|---|---|
| `DataVault.add_data_container()` | `waxx.config.data_vault.DataVault` | Create and return a new (typed) DataContainer |
| `DataContainer.put_data()` | `waxx.config.data_vault.DataContainer` | Store this shot's data (alt. to assigning `shot_data`) |
| `DataContainer.squeeze_axes()` | `waxx.config.data_vault.DataContainer` | Drop size-1 per-shot axes |

## Related files

- `wax/waxx-src/waxx/config/data_vault.py` — DataVault + DataContainer implementation (base + typed subclasses)
- `kexp/config/data_vault.py` — potassium-specific global container definitions
- `kexp/experiments/test/sampler_data_saver_test.py` — worked example
