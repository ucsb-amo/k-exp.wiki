# Code architecture: kexp, waxa, waxx

If you only remember one thing from this page: **our code lives in three layers, and knowing which layer a thing lives in tells you where to look for it.** A lot of older wiki text (and old muscle memory) assumes everything is inside `kexp`. It used to be. It isn't anymore.

## The three layers

```
   kexp          <-  potassium-specific: our device IDs, our parameters, our experiments
     |  builds on
   waxx          <-  the ARTIQ layer: Expt base class, device wrappers, cameras, scanning
     |  builds on
   waxa          <-  the analysis/data layer: atomdata, fitting, DataVault, plotting, browser
```

- **`waxa`** — *machine-agnostic analysis and data.* No ARTIQ, no hardware. This is where the data lives after a run: `atomdata`, `load_atomdata`, the `DataSaver`, fitting classes, image processing (OD computation, Gaussian cloud fits), plotting, the data browser, and `ROI`. If you're in a Jupyter notebook analyzing data, you're almost entirely in `waxa`.
- **`waxx`** — *machine-agnostic experiment control.* This is the ARTIQ layer: the `Expt` base class (scanning, parameter transfer, the `end()`/analysis plumbing), the device wrapper classes (`DDS`, `DAC_CH`, `TTL`, …), camera control, the Monitor, the SLM/tweezer control, and the network comms server. Nothing here knows it's a potassium experiment — a second ARTIQ machine (different species, different setup) could reuse all of it.
- **`kexp`** — *the potassium machine.* Everything specific to *our* experiment: which AOM is on which DDS channel (`config/*_id.py`), our parameter values (`config/expt_params.py`), our composite devices (coils, lightsheet, tweezers, Raman), and the actual experiment files in `kexp/experiments/`. `kexp.Base` stitches the layers together.

`kexp.Base` is literally the glue:

```python
# kexp/base/base.py
from waxx.base.expt import Expt          # the waxx experiment backbone
class Base(Expt, Devices, Cooling, Image, Cameras, Control, Clients):
    ...
```

`Expt` comes from `waxx`; `Devices`, `Cooling`, `Image`, `Cameras`, `Control`, `Clients` are the mixins in `kexp/base/`. (See [Base experiment parent class](https://github.com/ucsb-amo/k-exp/wiki/Base-experiment-parent-class).)

## Where the repos are

`waxa` and `waxx` live in one GitHub repo, [`ucsb-amo/wax`](https://github.com/ucsb-amo/wax), under `waxa-src/waxa/` and `waxx-src/waxx/`. `kexp` is [`ucsb-amo/k-exp`](https://github.com/ucsb-amo/k-exp). All of them (plus `kamo`) are members of one `uv` workspace rooted at your `%code%` directory, installed as editable packages — so you import them as `waxa`, `waxx`, `kexp` regardless of the folder layout. (See [Repositories and design philosophy](https://github.com/ucsb-amo/k-exp/wiki/Repositories-and-design-philosophy) for the design rationale, and [Restoring the code environment](https://github.com/ucsb-amo/k-exp/wiki/Restoring-the-code-environment-from-a-backup) for the `uv` setup.)

## Where does X live? (quick lookup)

| You want… | It's in | Import as |
|---|---|---|
| The `Base` class | `kexp/base/base.py` | `from kexp import Base` |
| A cooling/imaging sequence (`mot`, `gm`, `abs_image`) | `kexp/base/cooling.py`, `image.py` | (methods on `self`) |
| DDS/DAC/TTL **channel assignments** (which AOM is where) | `kexp/config/*_id.py` | `dds_frame`, `dac_frame`, `ttl_frame` |
| Parameter **values** | `kexp/config/expt_params.py` | `self.p.*` |
| Composite devices (coils, tweezer, lightsheet, Raman) | `kexp/control/`, wired in `kexp/base/devices.py` | `self.inner_coil`, `self.tweezer`, … |
| The DDS/DAC/TTL **wrapper classes** | `waxx/control/artiq/` | `waxx.control.artiq.DDS`, … |
| Camera control | `waxx/control/cameras/` | `waxx.control.cameras.basler_usb.BaslerUSB` |
| Scanning (`xvar`, `scan`, `finish_prepare`) | `waxx/base/scanner.py`, `expt.py` | (methods on `self`) |
| The Monitor (real-time control between shots) | `waxx/base/monitor.py` | `from waxx.base import Monitor` |
| DataVault / DataContainer (saving arbitrary per-shot data) | `waxx/config/data_vault.py` (base), `kexp/config/data_vault.py` (ours) | `self.data` |
| `atomdata`, `load_atomdata` | `waxa/atomdata.py`, `waxa/data/` | `from waxa import atomdata, load_atomdata` |
| Fitting classes | `waxa/fitting/` | `from waxa.fitting import GaussianFit, …` |
| OD computation, cloud fits | `waxa/image_processing/` | — |
| The data browser | `waxa/browser/` | — |
| liveOD (camera GUI + previewer) | `waxx/util/live_od/` (kexp keeps the launchers, its config `kexp/config/live_od.py`, and `kexp.util.live_od.*` as aliases) | `from waxx.util.live_od.live_od_client import LiveODClient` |

> **One trap to remember:** the DataVault classes are in **`waxx.config.data_vault`**, *not* `waxa.data.data_vault`. It's an easy wrong guess because most other data stuff is in `waxa`.

## A tip that beats memorizing paths

In VS Code, put your cursor on any method or class and hit **F12** ("Go to Definition") — it jumps straight to the source, in whichever layer it lives. This is the fastest way to answer "where is this defined?" and "which parameters does this stage use?" without guessing. It's also the reason a lot of these pages tell you to F12 into a cooling stage to see which `self.p.*` knobs it reads.
