# Scanning variables

See [the quick start experiment page](https://github.com/ucsb-amo/k-exp/wiki/Quick-Start---anatomy-of-an-experiment) for an example of the scanning syntax. Basically, we define an "xvar" for each of our independent variables. The experiment `scan` method runs one shot of the experimental sequence (`scan_kernel`) for each unique combination of the values of all the xvars, and takes a set of images for each shot which can be used to compute an OD.

# How we save data

Our data is saved using various methods of the `waxa.data.DataSaver` class (in `waxa`, the analysis/data layer). As part of `Base.__init__`, a `DataSaver` object is created as the attribute `ds` of the experiment class.

Images are the most common thing we save, but you can also log arbitrary per-shot quantities (sampler voltages, APD counts, scope traces) via the DataVault — see [DataVault — Saving experiment data](https://github.com/ucsb-amo/k-exp/wiki/DataVault---Saving-experiment-data).

The run's .hdf5 file on the BananaStand (`%data%`, `<date>/<run id>_<time>_<experiment>.hdf5`) is created by liveOD when the experiment registers the run (`finish_prepare`): it starts with the parameters, the run information (the run id) and a pre-allocated dataset for every DataVault container. liveOD then holds the one open handle on it for the whole run: the camera's images go in as they are taken, and so does everything the experiment pushes shot by shot (the diagnostic camera frames and their records, scope traces). At the end the experiment sends only the final parameters and the small containers; liveOD unshuffles what still needs it, finalises the file and marks it `run_complete`. See [LiveOD](https://github.com/ucsb-amo/k-exp/wiki/LiveOD---Camera-acquisition-and-previewer), *Data pushed during the run*.

Storage: `data/images` and every integer image stack of at least 256 kB are gzip-compressed one chunk per frame (`waxa.data.h5_image`); scope traces are float32, one chunk per shot. A run with the diagnostic frames is about four times smaller than it would be uncompressed, and reading needs nothing special. `ad.run_records` holds the string root attributes, among them each auxiliary stream's `camera_stream_<key>` provenance. The `_lite/` copies are made on demand by `atomdata` or the data browser, never by liveOD: the images cropped to the ROI, the camera-stream frame stacks (`img_<name>`) left out — they are most of a run file and not what a lite copy is for; their per-shot `_meta` records stay, so `frames_present` / `frame_meta` still answer, and the root attribute `lite_dropped_keys` (JSON, in `ad.run_records`) lists what was left out — and everything else verbatim. `ad.save_lite_copy(include_streams=True)` keeps the frames (since 2026-10-06; lite files made before carry them).

The file is human readable with HDF5Viewer (graphically) or with the python module h5py. The website for HDF5Viewer makes you give them all sorts of information, but we have the installer in the software folder on the shared google drive.

# Data loading and analysis

The hdf5 objects load quickly from file, but are not well organized, especially in the case of runs with 2D scans. To deal with this, we have the `atomdata` class (`from waxa import atomdata`), which you instantiate with a run ID (`ad = atomdata(run_id)`).

The purpose of `atomdata` is to pull data from an hdf5 file and construct it into a useful form, and additionally to compute useful things from the data like ODs, fits to the data, atom number, etc. 

The dimensionality of the attributes of the atomdata will depend on the number of independent variables -- they are in general going to be hypercubes of whatever thing you've computed (atom number, OD, images, etc), with one axis per xvar. For example, a scan over two independent variables `xvar1` and `xvar2` will have `atomdata.OD` of shape `(len(xvar1),len(xvar2),px,py)`, where the OD has `px` by `py` pixels. For runs which have multiple pictures taken per shot (as there might be with dispersive or fluorescence imaging), the data will have the dimensions `(len(xvar1),len(xvar2),N_img_per_shot,px,py)`. In analysis, the image index is treated like an xvar.

The loading process and associated analysis is very quick, so I am not that concerned about having it happen every time we want to access data. This has the added benefit of reanalyzed data updating alongside our analysis code.

## How a run file is read (since 2026-10-06)

A run file is one gzip chunk per frame, with the chunks of every dataset — the run camera's frames and each diagnostic stack — interleaved in the order they arrived, so no dataset can be read without passing over the whole file. Read chunk by chunk, as h5py does by default, the data share (BananaStand over SMB) serves about 15 MB/s: run 85125 (503 MB, nine diagnostic stacks) took 45 s to load, 39 s of it reading. Read in one sequential pass the same share serves 50–70 MB/s, and the bytes are the same either way. So `atomdata` opens the file with HDF5's core driver — one read of the whole file into memory, every dataset then read from there — when the file is under 4 GiB and a quarter of the memory available; up to half the available memory it makes one sequential pass to put the file into the OS cache and then opens it normally; a larger file is read chunk by chunk as before. 85125 now loads in about 12 s. The timing line printed on load shows the mode (`h5_open[core]=8.3s`), and `WAXA_H5_READ_MODE=auto|core|warm|direct` forces one for a process (`waxa.atomdata_base.open_run_file`).

The repeat statistics (`ad.avg`, `ad.std`, `ad.sem`) are computed on first use for a data container of 32 MiB or more (the diagnostic stacks) rather than at load — the rule the large attributes already followed — which on 85125 saved another 4 s and 3.5 GB per load. The change was checked bit for bit against the previous loader on seven runs.

For now, we use Jupyter notebooks in `k-jam/analysis` to do the post-run analysis while we run the machine.