# Changing the data directory

Data goes to the BananaStand server (network drive, e.g. `B:\_K\PotassiumData`) by default. **To point it elsewhere (a local folder for speed or offline work), change the `data` environment variable and restart every process that reads it. Run files are written by liveOD, so on kong that is the process that matters.** Analysis PCs only need it for loading.

## 1. Change it
- [ ] Set the `data` environment variable to the folder (System Properties → Environment Variables, or `setx data "<path>"` in a terminal). `setx` only affects programs started afterwards.
- [ ] Restart every process that reads it: **liveOD** (it assigns run IDs and writes the run files), the experiment process (submit again), the dashboard servers and GUIs, and any Jupyter kernel or Python session that loads data.
- [ ] Check: `python -c "import os; print(os.getenv('data'))"` prints the new path.

A lab Google Doc has the full step-by-step for local directories.

## 2. What hangs off it

`waxa`'s `server_talk` reads `os.getenv("data")` once, when it is imported, and `kexp.config.ip` does the same. Under that folder:

| Item | Where |
|---|---|
| Run files | `<data>\YYYY-MM-DD\<run id>_<time>_<Experiment>.hdf5` |
| Run-ID counter | `<data>\run_id.py` (a new folder numbers its runs separately from BananaStand) |
| ROI sheet | `<data>\roi.xlsx` |
| Logs and lab state | `_logs`, `device_state_config.json`, `diagnostic_reference.csv`, the magnetometer, Bristol and Raman lock logs, `remote_whitelist.json`, the calibration ledger |

## 3. `_lite` copies

`server_talk.set_data_dir(lite=True)` switches to the `_lite` subfolder of the data directory (`lite=False` goes back). It holds the **lite copies** of runs: pre-cropped copies with the ROI baked in, named `<run id>_lite_...`, that `atomdata(run_id, lite=True)` loads. It is not a place for throwaway runs.

## If something's wrong

- **BananaStand asks for a login:** the password is stored under the mapped-network-drive credentials (ask a lab member).
- **Drive disconnected (`B:` missing):** `server_talk` tries a "remap" batch file to reconnect it. Where `waxa.mount` is installed, `python -m waxa.mount --timeout 8` prints one line saying whether `B:` is reachable, and a `MountError` means stop and report (do not retry in a loop). `WAXA_NO_REMAP=1` turns the automatic remap off.
- **Data loaded from the wrong place or "not found":** a process started before the change still has the old value. Restart it.
