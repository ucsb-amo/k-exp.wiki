# Code architecture: kexp, waxa, waxx

**Our code lives in three layers; knowing which layer something is in tells you where to look.** Older wiki text assumes everything is inside `kexp`. It no longer is.

```
   kexp    <- potassium-specific: our device IDs, parameters, experiments
     |  builds on
   waxx    <- ARTIQ layer: Expt base class, device wrappers, cameras, scanning, DataVault
     |  builds on
   waxa    <- analysis/data layer: atomdata, fitting, plotting, data browser
```

Separate from these layers: `beacon` (device servers, hardware drivers such as the Andor camera driver, UDP service discovery, network setup scripts) and `kamo` (atomic-physics calculations; [Repositories](Repositories-and-design-philosophy)).

| Layer | Contains | Machine-specific? |
|---|---|---|
| **`waxa`** | Analysis and data: `atomdata`, `AtomdataVault` (many runs as one dataset), `load_atomdata`, `DataSaver`, fitting, OD computation and Gaussian cloud fits, plotting, data browser, `ROI`, whole-measurement analyses (`waxa.analysis`: Rabi, Ramsey, light shift, ...). No ARTIQ, no hardware. Notebooks live almost entirely here | No |
| **`waxx`** | Experiment control: `Expt` (scanning, parameter transfer, `end()`), device wrappers (`DDS`, `DAC_CH`, `TTL`, ...), cameras, Monitor, SLM/tweezer control, network comms server | No: a second ARTIQ machine could reuse it |
| **`kexp`** | Our machine: which AOM is on which DDS channel (`config/*_id.py`), parameter values (`config/expt_params.py`), composite devices (coils, lightsheet, tweezers, Raman), experiment files in `kexp/experiments/` | Yes |

`kexp.Base` ties them together:

```python
# kexp/base/base.py
from waxx.base.expt import Expt
class Base(Expt, Devices, Cooling, Image, Cameras, Control, Clients):
```

`Expt` is from `waxx`; the other six are mixins in `kexp/base/`. See [Base experiment parent class](Base-experiment-parent-class).

## 1. Where the repos are

- `waxa` and `waxx`: one GitHub repo, [`ucsb-amo/wax`](https://github.com/ucsb-amo/wax), under `waxa-src/waxa/` and `waxx-src/waxx/` (`%code%\wax\...`).
- `kexp`: [`ucsb-amo/k-exp`](https://github.com/ucsb-amo/k-exp) (`%code%\k-exp\kexp\`).
- All of them (plus `kamo` from `k-amo`, `beacon` and the others) are members of one `uv` workspace rooted at your `%code%` directory, installed as editable packages. Import them as `waxa`, `waxx`, `kexp` regardless of folder layout.
- See [Repositories and design philosophy](Repositories-and-design-philosophy) and [Restoring the code environment](Restoring-the-code-environment-from-a-backup).

## 2. Where does X live?

| You want | It's in | Import as |
|---|---|---|
| `Base` class | `kexp/base/base.py` | `from kexp import Base` |
| Cooling / imaging sequences (`mot`, `gm`, `abs_image`) | `kexp/base/cooling.py`, `image.py` | methods on `self` |
| DDS/DAC/TTL **channel assignments** (which AOM is where) | `kexp/config/*_id.py` | `dds_frame`, `dac_frame`, `ttl_frame` |
| Parameter **values** | `kexp/config/expt_params.py` | `self.p.*` |
| Composite devices (coils, tweezer, lightsheet, Raman) | `kexp/control/`, wired in `kexp/base/devices.py` | `self.inner_coil`, `self.tweezer`, ... |
| DDS/DAC/TTL **wrapper classes** | `waxx/control/artiq/` | `waxx.control.artiq.DDS`, ... |
| Camera control | `waxx/control/cameras/` (Basler and camera parameter classes; the Andor driver is in `beacon/beacon/drivers/andor/`) | `waxx.control.cameras.basler_usb.BaslerUSB` |
| UDP service discovery, device servers | `beacon/beacon/` (`discovery`, `drivers`, ...) | n/a |
| Scanning (`xvar`, `scan`, `finish_prepare`) | `waxx/base/scanner.py`, `expt.py` | methods on `self` |
| Monitor (real-time control between shots) | `waxx/base/monitor.py` | `from waxx.base import Monitor` |
| DataVault / DataContainer (arbitrary per-shot data) | `waxx/config/data_vault.py` (base), `kexp/config/data_vault.py` (ours) | `self.data` |
| `atomdata`, `load_atomdata` | `waxa/atomdata.py`, `waxa/data/` | `from waxa import atomdata, load_atomdata` |
| Fitting classes | `waxa/fitting/` | `from waxa.fitting import GaussianFit, ...` |
| OD computation, cloud fits | `waxa/image_processing/` | n/a |
| Data browser | `waxa/browser/` | n/a |
| liveOD | `waxx/util/live_od/` (kexp keeps the launchers, `kexp/config/live_od.py`, and `kexp.util.live_od.*` aliases) | `from waxx.util.live_od.live_od_client import LiveODClient` |

⚠️ DataVault classes are in **`waxx.config.data_vault`**, *not* `waxa.data.data_vault`.

## 3. Finding things fast

In VS Code, put the cursor on a method or class and press **F12** (Go to Definition). It works across all three layers and shows which `self.p.*` a stage uses.
