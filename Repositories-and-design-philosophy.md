# Repositories and design philosophy

The K code is a set of git repositories cloned side by side in your `%code%` folder ([PC Setup](PC-Setup)). The five **packages** you work with are `waxa`, `waxx`, `kexp`, `kamo` and the `k-jam` notebooks; `waxa` and `waxx` share one repo (`wax`). **Use branches and pull requests everywhere except k-jam, where you work only in your own folder and commit to `main`.** Layer overview: [Code architecture](Code-architecture---kexp-waxa-waxx).

| Repo | Purpose | Philosophy |
|---|---|---|
| **waxa** ([ucsb-amo/wax](https://github.com/ucsb-amo/wax)) | Analysis and light data access | Few dependencies, so you can analyze on any laptop with Python, no hardware needed |
| **waxx** ([ucsb-amo/wax](https://github.com/ucsb-amo/wax)) | ARTIQ control layer | Machine-agnostic; reusable for another ARTIQ machine or species |
| **k-exp** ([ucsb-amo/k-exp](https://github.com/ucsb-amo/k-exp)) | K machine implementation and config (package `kexp`) | Maps waxx classes to our hardware (e.g. which AOM a `DDS` object drives) |
| **k-amo** ([ucsb-amo/k-amo](https://github.com/ucsb-amo/k-amo)) | Atomic physics calculations (package `kamo`) | Physics kept apart from control; extends ARC (Alkali Rydberg Calculator) |
| **k-jam** ([ucsb-amo/k-jam](https://github.com/ucsb-amo/k-jam)) | Personal notebooks, quick analysis, testing | Per-user folders, no branches, avoids notebook merge conflicts |
| **beacon** ([weldlabucsb/beacon](https://github.com/weldlabucsb/beacon)) | Device servers and GUIs for lab hardware on the network: Basler, Andor and PCO camera servers, the TPI RF generators (the "RF consultants" that drive the Ry 980 and 405 fiber EOs, `beacon.tpi`), Thorlabs PM100 power meters, UDP service discovery (`beacon.discovery`) and the network setup scripts (`beacon.network`) | Run the server on the PC the hardware is plugged into; any lab PC opens the same GUI and finds it by itself, no IP addresses typed |

Also in `%code%`: **code** (the top-level repo: shared `uv` environment, VS Code and Claude Code settings), **artiq** (our ARTIQ build, branch `release-9`), **spcm** and **pyLabLib** (our forks of the Spectrum AWG and instrument libraries) and **tweezer-design** (design calculations: shim and MOT coils, objective, water cooling).

ARTIQ wrapper classes track device state to avoid redundant hardware updates.

## 1. waxa: analysis

**`atomdata`** is one experimental run:

```python
from waxa import atomdata
ad = atomdata(0)                      # 0 = most recent run
print(ad.fit_sd_x, ad.atom_number)
```

- Loads the HDF5 file by run ID; computes ODs and Gaussian fits automatically.
- Repeat statistics `ad.avg`, `ad.std`, `ad.sem`; `slice_atomdata()`, `unshuffle()` / `reshuffle()`; manages ROI cropping and saving.

Other pieces:
- **`Dealer`**: shuffles xvars before acquisition, unshuffles after, handles repeats, and deals images into PWA, PWOA and dark frames. (`Scanner.xvar` in waxx defines xvars; the Dealer shuffles/repeats/deals them.)
- `compute_ODs.py` (OD from raw images), `compute_gaussian_cloud_params.py` (Gaussian fits of integrated OD), `ROI` (regions of interest saved to an Excel sheet).
- **`DataSaver`**: reads/writes HDF5. Normally liveOD creates the file and writes images; `DataSaver` is the underlying machinery and a fallback.
- `load_atomdata()` loads by run index; `server_talk.py` resolves network paths and run IDs.

## 2. waxx: control

- **`Scanner`**: iterates xvars between shots (nested for multiple xvars), updates parameters host-to-kernel, provides the hooks `pre_scan`, `init_scan_kernel`, `cleanup_scan_kernel` (overridden in `kexp.Base`). See [Scan loop](Scan-loop-and-parameter-scanning).
- **`Monitor`**: runs as the background experiment when no user experiment is active. Real-time device control via a GUI (device state file); only changed parameters are updated, using pre-compiled kernels per device.

| Area | Classes |
|---|---|
| ARTIQ wrappers | `DDS` (AD9910 channels, optional DAC power control), `TTL_OUT`/`TTL_IN`, `DAC_CH` (Zotino), `Shuttler_CH`, `Mirny`, `Grabber` |
| Cameras | `BaslerUSB`, `AndorEMCCD` (gain/exposure; the Andor driver itself now lives in `beacon.drivers.andor`), `DummyCamera` (testing) |
| Peripherals | `SLM`, `BeatLockImaging`, `RamanBeamPair`, oscilloscopes (Keysight, Tektronix) |

## 3. k-exp: our machine

- **Channel mappings:** `_id.py` files in `kexp/config/`.
- **Calibrations** (`kexp/calibrations/`): imaging detuning vs field, tweezer power, coil current to field. Calibrated `ExptParams` values can be written back automatically by a calibration experiment (since 2026-10-09); the conversion constants in `kexp/calibrations/*.py` cannot. See [Calibration write-back (waxx.calibration)](Calibration-write-back-(waxx.calibration)).
- **`Devices`**: builds `dds`, `dac`, `ttl` etc. and maps channels to composite objects.
- **`Image`**: absorption (beat-locked probe), fluorescence (MOT beams), dispersive; high-field and low-field configurations.
- **`Cooling`**: MOT, CMOT, mag-trap, lightsheet load, composites like `prepare_lf_tweezers`.
- **`kexp/control/`:** `big_coil.py` (coils with current ramping), `painted_lightsheet.py` (`lightsheet`), `awg_tweezer.py` (`tweezer`, Spectrum AWG), `rydberg_lasers.py` (Rydberg lasers, limited cavity lock control).
- **`kexp/experiments/`:** your experiments inherit from `Base`. Example: [Quick start](Quick-Start---anatomy-of-an-experiment).

## 4. k-amo: atomic physics

**Use `kamo` for any atomic-physics number** (transition frequencies, Zeeman and light shifts, scattering lengths, trap frequencies) instead of re-deriving it or calling ARC directly. Each subpackage's `__init__.py` docstring has a quick start.

<details>
<summary><b>Reference: what is in kamo, with an example</b></summary>

- `Potassium39` (in `kamo/atom_properties/k39.py`) extends `arc.Potassium39` with portal (University of Delaware atomic data portal) matrix elements and our hyperfine constants: `get_zeeman_shift`, `get_transition_shift`, `get_scattering_length`, `state_label`. States are `(n, l, j, m_j, m_i)` tuples.
- `kamo.light_shift.ComputeLightShift`: AC Stark shifts for any wavelength and polarization.
- `kamo.trap` (`GaussianBeam`, `Tweezer`, `LightSheet`, `Trap`): beams, trap depths and frequencies, condensate density. Also `kamo.hamiltonian`, `kamo.scattering`, `kamo.imaging`, `kamo.spin`, `kamo.dipole_dipole`, `kamo.BEC_properties`.
- Units are SI except magnetic fields in gauss, scattering lengths in Bohr radii and the Zeeman shifts below in MHz.

```python
from kamo import Potassium39
K = Potassium39()
B = 520.583                                                  # gauss
shift = K.get_zeeman_shift(4, 0, 0.5, -0.5, -0.5, B=B)       # MHz: |4S1/2, m_j=-1/2, m_i=-1/2> = |F=1, mF=-1>
delta = K.get_transition_shift((4,0,0.5,-0.5,-0.5), (4,1,1.5,-1.5,-0.5), B=B)   # MHz, imaging line
```

</details>

## 5. k-jam rules

- [ ] **Never modify files in another user's folder.** Copy the notebook to your own folder first.
- [ ] **No branches:** commit directly to `main`.
- [ ] Use it for prototyping, exploratory analysis and testing; move mature code to waxa or k-exp.

Layout: `analysis/` (general notebooks) plus one personal folder per user. k-jam is not part of the `uv` workspace.

## 6. Installing

- **Do not `pip install` anything by hand.** All K code is one `uv` workspace rooted at `%code%`: its members are `artiq`, `beacon`, `k-amo`, `k-exp`, `pyLabLib`, `spcm`, and `waxa` and `waxx` (both in `wax`). `uv sync` installs every member as an editable package, so `import waxa, waxx, kexp, kamo` works anywhere in the `kpy` environment.
- `k-exp` depends on both `waxa` and `waxx`, and ARTIQ must be installed to run waxx and k-exp experiments.
- Setup and updates: [PC Setup](PC-Setup) and [Restoring the code environment](Restoring-the-code-environment-from-a-backup).
