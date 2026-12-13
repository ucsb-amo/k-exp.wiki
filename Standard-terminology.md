# Standard terminology

Terms used throughout the wiki.

## K lab terms

| Term | Meaning |
|---|---|
| **shot** | One run of the experimental sequence at one set of xvar values |
| **run** | A set of shots |
| **scan** | Change a parameter between shots |
| **ramp** | Vary a parameter in time within a shot |
| **xvar** | A parameter that is varied (independent variable) |
| **repeat** | A shot taken again at the same xvar value (`N_repeats`), for averaging |
| **adjust** | A parameter exposed in the live-tuning panel so you can nudge it between shots while the machine runs (`self.adjust(...)`) |
| **params** | The `ExptParams` object (`kexp.config.expt_params.ExptParams`), available as `self.params` or `self.p` |
| **a param** | One attribute of `params` |
| **liveOD** | The camera GUI. It saves images into the data files and talks to the experiment over a network socket ([LiveOD](LiveOD---Camera-acquisition-and-previewer)) |
| **run ID** | The number of a run; liveOD assigns it when the run starts and it names the data file |
| **Server Dashboard** | The window that starts the lab's servers and shows their GUIs as panels ([Starting up](Starting-up-the-experiment)) |
| **monitor server** | The server that runs the run queue and keeps the live device state ([Real-time device control (Monitor)](Real-Time-Device-Control-(Monitor))) |
| **BananaStand** | The lab server that stores data and other common info; mapped as drive `B:` (data in `B:\_K\PotassiumData`) |
| **kong** | The main lab control PC (`192.168.1.76`): runs the ARTIQ master, the monitor server and the device servers |
| **`%code%`** | Environment variable naming the folder that holds all K repos ([PC Setup](PC-Setup)) |
| **`kpy`** | The shared Python environment (and the Windows Terminal profile that activates it) |
| **`ar`, `kq`** | Commands that submit an experiment file to the run queue (`ar my_expt.py`) and inspect the queue ([Run queue](Run-queue-(kq)-and-the-monitor-server)) |
| **`ad`, atomdata** | The analysis object for one run: `ad = atomdata(run_id)` ([Saving and loading data](Saving-and-loading-data)) |
| **ROI** | Region of interest: the part of the camera image used for fits and atom number |
| **lite copy** | A smaller copy of a run file (images cropped to the ROI, diagnostic frames left out) made for fast analysis |
| **PWA** | "Picture with atoms": the atoms scatter light out of the imaging beam, so the beam has a shadow whose darkness tracks atom density |
| **PWOA** | "Picture without atoms": taken shortly after the PWA, once the atoms have fallen away, so only the undisturbed beam remains |
| **Dark image** | Third image for OD: no beams, to correct for background counts on the sensor |

## Control-system terms

| Term | Meaning |
|---|---|
| **ARTIQ** | The real-time control system (from M-Labs) that runs the experiment hardware ([ARTIQ basics](ARTIQ-basics)) |
| **Sinara crate** | The ARTIQ hardware: cards in a crate, run by a **Kasli** (the carrier board holding the core device, the processor that runs kernels) |
| **Urukul / Zotino / Sampler** | The Sinara cards for DDS (4 RF channels each), DAC (32 analog outputs) and analog input (8 channels) |
| **DDS** | Direct digital synthesizer: an RF source channel with settable frequency and amplitude (0-1) |
| **DAC / TTL** | Analog voltage output / digital on-off line |
| **AOM (AO)** | Acousto-optic modulator: switches and shifts a laser beam using an RF signal from a DDS |
| **VVA** | Voltage-variable attenuator: sets RF power (and so beam power) with an analog voltage |
| **kernel** | A function marked `@kernel`: compiled and run on the hardware |
| **RPC** | Remote procedure call: a kernel asks the PC to run a function |
| **RTIO / timeline cursor** | Real-time input/output events the hardware plays at exact times; `delay()` moves the cursor that schedules them. A late event is an **underflow** |

## Sequence stages

| Term | Meaning |
|---|---|
| **MOT / CMOT** | Magneto-optical trap / compressed MOT: first cooling and trapping of the gas |
| **GM** | Gray molasses: sub-Doppler cooling stage after the CMOT |
| **mag trap** | Magnetic trap: atoms held by a coil field |
| **ODT / light sheet** | Optical dipole trap (laser-light trap) / the sheet-shaped beam used to load and evaporate |
| **tweezer** | A tightly focused 1064 nm beam that holds a small sample of atoms |
| **TOF** | Time of flight: release the atoms, wait `t_tof`, image; cloud size versus time gives temperature |
| **Γ (Gamma)** | Natural linewidth of the transition (about 6 MHz for K); detunings are in Γ |

## AMO terms

| Term | Meaning |
|---|---|
| **OD** | Optical density, a logarithmic measure of light absorption by an atom distribution (see *Atomic Physics*, C. Foot) |
