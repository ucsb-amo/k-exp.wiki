Welcome to the k-exp wiki: how to run the K machine (the potassium quantum-gas experiment) and write ARTIQ experiments with our code. ARTIQ is the real-time control system that drives the hardware.

**New here?** Read the "Start Here" pages in the sidebar, in this order:

1. [PC Setup](PC-Setup): set up a computer for the K code.
2. [Starting up the experiment](Starting-up-the-experiment): what to launch when you sit down at the control PC.
3. [Standard terminology](Standard-terminology): the lab words used everywhere.
4. [Quick start: anatomy of an experiment](Quick-Start---anatomy-of-an-experiment): write and run your first experiment.
5. [Saving and loading data](Saving-and-loading-data): get your run's data into a notebook.

After a power cut: [Power outage recovery](Power-outage-recovery). Network or firewall trouble: [Setup & Networking](Network-and-Firewall-Setup) in the sidebar.

## Where code lives

| Layer | What it holds |
|---|---|
| `kexp` | Potassium-specific config and experiments |
| `waxx` | The ARTIQ experiment layer (devices, scan loop, base class) |
| `waxa` | Analysis and data (loading runs, fitting, data browser) |

Not sure where something is? See [Code architecture: kexp / waxa / waxx](Code-architecture---kexp-waxa-waxx).

## Things that changed

- **2026-10-09:** `ar` submits to the run queue in the monitor server. The old direct path is `ar_direct`. See [Run queue (kq) and the monitor server](Run-queue-(kq)-and-the-monitor-server).
- Calibration experiments can declare what they calibrate and have the result checked, recorded and written back. See [Calibration write-back](Calibration-write-back-(waxx.calibration)).
