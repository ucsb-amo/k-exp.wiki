# Saving and loading data

How scans are run, how data is saved, and how to load it. A **run** is one submitted experiment; its **run id** is its number. **Load runs with `from waxa import atomdata; ad = atomdata(run_id)`; the file itself is messy for scans, `atomdata` organizes it.**

## Scanning

Define an "xvar" for each independent variable (syntax: [Quick Start](Quick-Start---anatomy-of-an-experiment)). `scan` runs one shot of `scan_kernel` for every unique combination of xvar values, taking a set of images per shot.

## Saving

- Data is saved by the `waxa.data.DataSaver` object `self.ds`, created in `Base.__init__`.
- Images are the most common data. Anything else per shot (sampler voltages, APD counts, scope traces) goes through the DataVault: [DataVault: Saving experiment data](DataVault---Saving-experiment-data).
- File: `%data%\<date>\<run id>_<time>_<experiment>.hdf5` on the BananaStand.

**Life of a run file**

1. liveOD creates it when the experiment registers the run (`finish_prepare`): parameters, run info (run id), and a pre-allocated dataset per DataVault container.
2. During the run liveOD holds the one open handle: camera images and everything pushed per shot (diagnostic camera frames and records, scope traces) go in as taken.
3. At the end the experiment sends only the final parameters and the small containers; liveOD unshuffles what needs it, finalises the file and marks it `run_complete`.

See [LiveOD](LiveOD---Camera-acquisition-and-previewer), *Data pushed during the run*.

**Storage**

- `data/images` and every integer image stack of at least 256 kB: gzip, one chunk per frame (`waxa.data.h5_image`). Scope traces: float32, one chunk per shot. Reading needs nothing special. A run with diagnostic frames is ~4x smaller than uncompressed.
- `ad.run_records` holds the string root attributes, including each auxiliary stream's `camera_stream_<key>` provenance.
- **`_lite/` copies** are made on demand by `atomdata` or the data browser, never by liveOD:
  - images cropped to the ROI; camera-stream frame stacks (`img_<name>`) left out (most of a run file), but their per-shot `_meta` records stay, so `frames_present` / `frame_meta` still work;
  - the root attribute `lite_dropped_keys` (JSON, in `ad.run_records`) lists what was left out; everything else is verbatim;
  - `ad.save_lite_copy(include_streams=True)` keeps the frames (since 2026-10-06; earlier lite files carry them).

**Looking inside a file:** HDF5Viewer (graphical; installer in the software folder on the shared Google Drive, since their website demands personal information) or Python `h5py`.

> 📷 **Screenshot needed:** HDF5Viewer open on a run file, showing the top-level groups (`data`, `run_info`, `params`) with the `data` group expanded to list the containers.
> Save as `images/saving-loading-hdf5viewer.png` and replace this box with `![HDF5Viewer showing a run file's groups](images/saving-loading-hdf5viewer.png)`.

## Finding a run: the Data Browser

Start it from the **Data Browser** Start-menu shortcut or `data_browser.bat` ([Starting up the experiment](Starting-up-the-experiment)).

![Data Browser: run list with date filters and searches, run summary, xvars and data containers](images/data-browser-window.png)

- **Top row:** **Refresh**; **From/To** dates; **3 hours / Today / 3 days / 1 week / 1 month** set the date range; **Auto** (green when on) reloads when new runs appear; **Loaded** is the number of runs listed.
- **Search row:** **by run ID** + **Go** jumps to a run; the experiment, xvarname and tag boxes filter the list. **Fields** chooses the columns; the cog holds options (data directory, dark mode, auto-refresh interval, hotkeys).
- **Bottom panels** for the selected row: run summary (tags, comment), xvars (min, max, unit, N), the DataVault containers the run saved, and links to the experiment file and the `.hdf5` file.
- **Double-click** a row to copy its run ID. **Right-click** for **Create Lite Dataset**, **Copy Run ID**, **Open H5 File**, **Search Params…**, tags and comment.

## Loading and analysis

`ad = atomdata(run_id)` pulls the data from the file and computes ODs (optical density images), fits, atom number, etc. Loading is fast, so it is redone every time; reanalysed data updates with the analysis code.

- `atomdata(0)` is the newest run, `atomdata(-1)` the one before it.
- **ROI** (the crop box around the atoms): if the run has none saved, a window asks you to draw one. Pass `roi_id=<other run id>` to reuse that run's ROI, or a key from `roi.xlsx` in the data folder.
- `lite=True` loads the small pre-cropped copy (the ROI is then ignored).

Attributes are hypercubes with one axis per xvar (scanned variable):

| Run | `ad.od` shape (ROI-cropped OD) |
|---|---|
| 2 xvars (`xvar1`, `xvar2`), `px` by `py` pixels | `(len(xvar1), len(xvar2), py, px)` |
| Several pictures per shot (dispersive, fluorescence) | `(len(xvar1), len(xvar2), N_img_per_shot, py, px)`; the image index is treated like an xvar |

**Repeats:** use the repeat statistics, which are always there: `ad.avg` (mean over repeats), `ad.std` (standard deviation) and `ad.sem` (standard error of the mean). Each has the same attributes as `ad`, e.g. plot `ad.avg.atom_number` with error bars from `ad.sem.atom_number`. With no repeats, `ad.avg` is the data and `ad.std` / `ad.sem` are zero. ⚠️ `ad.avg_repeats()` is deprecated and does nothing.

`ad.od_raw` is the full-frame OD. Post-run analysis while running the machine: Jupyter notebooks in `k-jam/analysis`.

<details>
<summary><b>Reference: how a run file is read (since 2026-10-06)</b></summary>

## How a run file is read (since 2026-10-06)

Chunks of every dataset (run camera plus each diagnostic stack) are interleaved in arrival order, so reading any dataset passes over the whole file. Chunk by chunk (h5py default) the BananaStand share (SMB) gives ~15 MB/s; one sequential pass gives 50-70 MB/s. Run 85125 (503 MB, nine diagnostic stacks) took 45 s (39 s reading) before, ~12 s now.

| File size vs available memory | How `atomdata` opens it |
|---|---|
| Under 4 GiB and a quarter of memory | HDF5 core driver: read the whole file into memory once |
| Up to half of memory | One sequential pass to warm the OS cache, then a normal open |
| Larger | Chunk by chunk, as before |

- The load line shows the mode (`h5_open[core]=8.3s`). Force one with `WAXA_H5_READ_MODE=auto|core|warm|direct` (`waxa.atomdata_base.open_run_file`).
- `ad.avg`, `ad.std`, `ad.sem` are computed on first use for data of 32 MiB or more (the diagnostic stacks), not at load. On 85125 this saved another 4 s and 3.5 GB per load. Checked bit for bit against the old loader on seven runs.

</details>

## If something's wrong

- **Slow load of a big run:** check the `h5_open[...]` mode in the load line; set `WAXA_H5_READ_MODE` if needed.
- **Missing diagnostic frames in a lite copy:** they were left out; use `ad.save_lite_copy(include_streams=True)`.
