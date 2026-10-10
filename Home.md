Welcome to the k-exp wiki!

This is intended to be a guide for writing ARTIQ experiments using our code suite, as well as for keeping in line with the design intent when writing new extensions, device classes, etc.

If you are just starting out, start with the pages in the sidebar under "Start Here".

The code is split across three layers — `kexp` (our potassium-specific config and experiments), `waxx` (the ARTIQ experiment layer), and `waxa` (the analysis/data layer). If you're ever unsure where something lives, read [Code architecture: kexp / waxa / waxx](Code-architecture---kexp-waxa-waxx) — it has a where-does-X-live table.

**Since 2026-10-09:** `ar` submits to the run queue in the monitor server -
see [Run queue (kq) and the monitor server](Run-queue-(kq)-and-the-monitor-server) (the old direct
path is `ar_direct`). Calibration experiments can declare what they calibrate and have the result
checked, recorded and written back - see
[Calibration write-back (waxx.calibration)](Calibration-write-back-(waxx.calibration)).