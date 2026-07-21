# Changing the data directory

By default our data is written to the BananaStand server (mounted as a network drive, e.g. `B:\_K\PotassiumData`). Sometimes you want to point it somewhere else — a local folder for speed or offline work, or a `_lite` folder for quick throwaway runs.

## How the data directory is chosen

The data location comes from the **`%data%` environment variable**. `waxa`'s `server_talk` reads it (`os.getenv("data")`) and everything downstream — the `DataSaver`, the run-ID file, the ROI spreadsheet — hangs off that path. So to change where data goes, change the `data` environment variable (System Properties → Environment Variables, or `setx data "..."`), then restart the processes that read it (the experiment master and liveOD).

There is also a **`_lite`** mode: `server_talk.set_data_dir(lite=True)` redirects into a `_lite` subfolder of the data directory (and `lite=False` goes back up). This is used for lightweight/no-save runs so they don't clutter the main data tree.

> There is a lab Google Doc with the full step-by-step for pointing at local directories; this page names the underlying mechanism so you know *what* it's changing (`%data%` → `server_talk`).

## If BananaStand asks for a login

When the network drive prompts for credentials, the password is stored under the mapped-network-drive credentials (ask a lab member if you don't have it). If the drive has disconnected, `server_talk` also knows a "remap" batch file it can run to reconnect the mount.
