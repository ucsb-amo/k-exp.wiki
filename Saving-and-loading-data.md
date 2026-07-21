# Scanning variables

See [the quick start experiment page](https://github.com/ucsb-amo/k-exp/wiki/Quick-Start---anatomy-of-an-experiment) for an example of the scanning syntax. Basically, we define an "xvar" for each of our independent variables. The experiment `scan` method runs one shot of the experimental sequence (`scan_kernel`) for each unique combination of the values of all the xvars, and takes a set of images for each shot which can be used to compute an OD.

# How we save data

Our data is saved using various methods of the `waxa.data.DataSaver` class (in `waxa`, the analysis/data layer). As part of `Base.__init__`, a `DataSaver` object is created as the attribute `ds` of the experiment class.

Images are the most common thing we save, but you can also log arbitrary per-shot quantities (sampler voltages, APD counts, scope traces) via the DataVault — see [DataVault — Saving experiment data](https://github.com/ucsb-amo/k-exp/wiki/DataVault---Saving-experiment-data).

A data file is initially saved by the experiment itself as an .hdf5 file on the BananaStand (`B:\_K\PotassiumData`), an initially contains the parameters and some run information including an identifier number called "run ID". The data file is then opened by our camera GUI ('liveOD'), which places the images into the data file as they are taken.

This is pretty barebones, but is easily human readable using HDF5Viewer to see the contents graphically, or by opening the file using the python module h5py. The website for HDF5Viewer makes you give them all sorts of information, but we have the installer in the software folder on the shared google drive.

# Data loading and analysis

The hdf5 objects load quickly from file, but are not well organized, especially in the case of runs with 2D scans. To deal with this, we have the `atomdata` class (`from waxa import atomdata`), which you instantiate with a run ID (`ad = atomdata(run_id)`).

The purpose of `atomdata` is to pull data from an hdf5 file and construct it into a useful form, and additionally to compute useful things from the data like ODs, fits to the data, atom number, etc. 

The dimensionality of the attributes of the atomdata will depend on the number of independent variables -- they are in general going to be hypercubes of whatever thing you've computed (atom number, OD, images, etc), with one axis per xvar. For example, a scan over two independent variables `xvar1` and `xvar2` will have `atomdata.OD` of shape `(len(xvar1),len(xvar2),px,py)`, where the OD has `px` by `py` pixels. For runs which have multiple pictures taken per shot (as there might be with dispersive or fluorescence imaging), the data will have the dimensions `(len(xvar1),len(xvar2),N_img_per_shot,px,py)`. In analysis, the image index is treated like an xvar.

The loading process and associated analysis is very quick, so I am not that concerned about having it happen every time we want to access data. This has the added benefit of reanalyzed data updating alongside our analysis code.

For now, we use Jupyter notebooks in `k-jam/analysis` to do the post-run analysis while we run the machine.