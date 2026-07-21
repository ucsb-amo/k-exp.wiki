Welcome to the k-exp wiki!

This is intended to be a guide for writing ARTIQ experiments using our code suite, as well as for keeping in line with the design intent when writing new extensions, device classes, etc.

If you are just starting out, start with the pages in the sidebar under "Start Here".

The code is split across three layers — `kexp` (our potassium-specific config and experiments), `waxx` (the ARTIQ experiment layer), and `waxa` (the analysis/data layer). If you're ever unsure where something lives, read [Code architecture: kexp / waxa / waxx](Code-architecture---kexp-waxa-waxx) — it has a where-does-X-live table.