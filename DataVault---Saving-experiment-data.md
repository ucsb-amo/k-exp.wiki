# DataVault and DataContainers

The **DataVault** (`self.data` in an experiment) logs any per-shot quantity (sampler voltage, APD count, scope trace) to the run's HDF5 file. **Declare a `DataContainer`, assign it to a `self.data.<name>` attribute, and write to its `shot_data` in the kernel.**

## Rules

- **Shape:** 1D or 2D per shot. **dtype:** `float64`, `int32` or `int64` only (the kernel compiler needs exact types). Anything else raises `ValueError: Unsupported data container ...`.
- Camera images are not registered by you; liveOD handles them.
- **Assign the container to a `self.data` attribute.** The attribute name becomes the HDF5 key.
  - Right: `self.data.my_data = self.data.add_data_container(...)`
  - ❌ Wrong, never saved: `my_data = self.data.add_data_container(...)`

```python
add_data_container(per_shot_data_shape=(1,), dtype=np.float64, external_data_bool=False)
```

| Argument | Meaning |
|---|---|
| `per_shot_data_shape` | Data per shot: int, tuple or array of 1 element (1D) or 2 (2D). Default `(1,)`. |
| `dtype` | `np.float64` (default), `np.int32` or `np.int64`. |
| `external_data_bool` | `True` if an outside process writes it straight into the HDF5 file (e.g. camera images via liveOD); keeps the unshuffle step from clobbering it. |

## Example

From `kexp/experiments/test/sampler_data_saver_test.py`:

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
        # a container sized and typed to match the sampler's data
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
        self.data.all.shot_data = self.sampler.data        # whole array
        self.data.apd.shot_data[0] = self.sampler.data[0]  # one element

    def analyze(self):
        import os
        self.end(os.path.abspath(__file__))
```

- `apd` is declared globally, so `self.data.apd` already exists.
- `self.sampler` is the ARTIQ Sampler (the analog-input card); `self.sampler.data` holds its 8 channel readings.
- The container knows the scan step. `put_data()`, `put_data_1d()`, `put_data_2d()` are method alternatives.
- Writing twice in one shot: the last write wins.

## Adding a container

**Globally** (every experiment): in `kexp/config/data_vault.py`, `DataVault.__init__`:

```python
class DataVault(DataVaultWax):
    def __init__(self, expt):
        super().__init__(expt)
        self.my_new_data = self.add_data_container((10,), np.float64)  # 10 values/shot
```

**Per experiment:** in `prepare()`, before `finish_prepare`:

```python
self.data.my_temp_data = self.data.add_data_container(
    per_shot_data_shape=(5, 5), dtype=np.float64)   # 2D container
```

## Getting the data back

```python
from waxa import atomdata     # from waxa, not kexp
ad = atomdata(run_id)
apd_values = ad.data.apd      # shape = scan dims
```

`ad.data.all` is the scan dims plus `(8,)` for an 8-channel sampler. Or with `h5py` (HDF5 reader): `with h5py.File('data_file.hdf5', 'r') as f: f['data']['apd'][...]` (group `data`).

## If something's wrong

- **Container missing from the file:** it was assigned to a local variable, not `self.data.<name>`.
- **`ValueError: Unsupported data container`:** use 1D or 2D `float64`/`int32`/`int64`.
- **Raman containers are 0.:** wavemeter server down or too old; restart it from the Server Dashboard.
- **Looking for the code:** it is `waxx.config.data_vault`, **not** `waxa.data.data_vault` (does not exist).

<details>
<summary><b>Reference: where the code lives</b></summary>

| What | Location |
|---|---|
| Base `DataVault` and `DataContainer` | `waxx.config.data_vault` (`wax/waxx-src/waxx/config/data_vault.py`) |
| Potassium subclass (global containers such as `apd`); this is `self.data` in `Base` | `kexp.config.data_vault` |
| Worked example | `kexp/experiments/test/sampler_data_saver_test.py` |

| Method | Where | Purpose |
|---|---|---|
| `DataVault.add_data_container()` | `waxx.config.data_vault.DataVault` | Create a typed DataContainer (`DataContainer1D_f64`, `DataContainer2D_i32`, ...) |
| `DataContainer.put_data()` | `waxx.config.data_vault.DataContainer` | Store this shot's data (or assign `shot_data`) |
| `DataContainer.squeeze_axes()` | same | Drop trailing size-1 per-shot axes |

</details>

<details>
<summary><b>Reference: containers every run has</b></summary>

Declared in `kexp/config/data_vault.py` (full list there).

| Key | Per shot | Written by |
|---|---|---|
| `apd` | APD integrator voltage | imaging code that reads the APD |
| `post_shot_absorption` | `[v_up, v_down, v_light, v_dark]` | `tof_apd_abs_image` |
| `b` | magnetometer \|B\| (G); 0. = not read (`Base(read_magnetometer_per_shot=False)` skips it) | `read_magnetometer`, start of each shot |
| `i_outer_imaging` | outer-coil current at the first camera trigger (A); 0. = the shot never imaged | `record_imaging_conditions` |
| `imaging_servo_setpoint` | imaging PID set point (V) the APD imaging servo left on the DAC; 0. = servo not called that shot | `BeatLockImagingPID` calls |
| `mot_preload` | 3 values: pre-load time (s), in-shot MOT load used by `mot()` (s), delay of the end-of-shot magnetometer read after the outer-coil discharge (s; -1. = no such read) | `mot()` with `Base(mot_preload=...)` |
| `frequency_detuned_raman` | Raman laser frequency minus `p.frequency_raman_wavemeter_reference` (Hz) | `read_raman_wavemeter`, start of each shot |
| `frequency_raman_detuning_std` | sample std of the readings averaged (Hz) | same |
| `frequency_wavemeter_405/980`, `frequency_siglent_405/980` | Rydberg lock readings; 0. = not read | `RydbergBeamBase.lock_status` |

**Raman frequency details**

- At each shot start (after the magnetometer read) the experiment asks the Bristol wavemeter server (`GET_AVERAGE`) for the mean and std of its last `p.N_raman_wavemeter_avg` (20) readings no older than `p.t_raman_wavemeter_max_age` (10 s).
- The server reads about every 0.2 s, so the value describes the ~4 s **before** the shot, not the Raman pulse itself.
- Absolute frequency = `frequency_detuned_raman` + `p.frequency_raman_wavemeter_reference` (389.28617 THz, K-39 D1, the Bristol GUI's f0).
- Fewer fresh readings than asked are averaged as they are. **No readings** (server down, server too old for `GET_AVERAGE` (restart it from the Server Dashboard), or wavemeter disconnected) stores 0. in both containers.
- The read never slows a run: one request with a 0.5 s deadline, skipped for 30 s after a failure (`waxx.util.guis.bristol.bristol_wavemeter_client.BristolAverageReader`).

</details>

<details>
<summary><b>Reference: stored shapes (automatic squeezing)</b></summary>

*Trailing* per-shot axes of size 1 are dropped. The xvar axes are never touched (`xvardims = [1]` still stores `(1,)`).

| Declared | Scan `xvardims` | Stored shape |
|---|---|---|
| `add_data_container(1)` | `[4, 3]` | `(4, 3)` (indexed `array[i, j]`) |
| `add_data_container((10, 1))` | `[5]` | `(5, 10)` |
| `add_data_container((1, 10))` | `[5]` | `(5, 1, 10)` (leading size-1 axis kept) |
| `add_data_container((5, 5))` | `[4, 3]` | `(4, 3, 5, 5)` |

- `shot_data` keeps the declared shape, so `self.data.apd.shot_data[0] = v` still works for `add_data_container(1)`. Only the stored array is squeezed.
- Older run files have the un-squeezed shape on disk; `atomdata` drops trailing size-1 axes at load, so `ad.data.<key>` is `(*xvardims)` for old and new files.

</details>

<details>
<summary><b>Reference: host-filled containers and data pushed during the run</b></summary>

- `self.data.add_host_data_container(per_shot_shape, dtype, fill_value)`: filled by a **host thread** with `put_shot_data_host(idx, value)`; any numpy dtype; never goes through the kernel. The auxiliary camera streams use it (frames: `uint8`, fill 0; per-shot records: float64, fill NaN). `fill_value` is what a shot with no data reads back as; liveOD pre-allocates every container with it at INIT_RUN.
- Since 2026-10-03, `self.push_shot_data([(dc, value)])` from any host thread sends a value to liveOD (`PUT_DATA`) during the run instead of in END_RUN. liveOD writes it at the shot's slot once unshuffled. Camera streams and the scope reader do this every shot. If liveOD refuses a push it falls back to END_RUN, so nothing is lost. See the liveOD page, *Data pushed during the run*.

</details>

<details>
<summary><b>Reference: what DataVault does for you</b></summary>

- **Scan tracking:** each shot goes into the right index from the xvar counters.
- **Scan order:** shots are written directly into their `(n0, ..., nN, ...)` grid cell, so saved arrays are in sorted order whatever the acquisition order. The default random order is recorded in `run_info/shot_order`. Only the legacy `shuffle='axis'` shuffles value lists and unshuffles at the end.
- **External data:** with `external_data_bool=True`, placeholder zeros are replaced by the externally written HDF5 contents before unshuffling (how camera images survive).
- **Repeat averaging:** supports averaging and reverting repeats, like scope traces.
- ⚠️ Tested with 1D and 2D scans, repeat averaging and shuffling. Transpose plus averaging together still has edge cases.

</details>
