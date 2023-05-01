# Specifying independent variables ("xvars")

The independent variables for a given experiment must be stored in the `ExptParams` object. 

The names of the independent variables for a given experiment must be specified in `build` as the attribute `xvarnames`: a list of strings which match the variable names of the parameter varied. This is how the analysis code will know how to associate the images with the xvar values.

If multiple variables are being scanned, the xvarnames must be specified in order of the for loops -- the variable looped over in the outermost loop is specified first, and the variable looped over in the innermost loop is specified last.

The `xvarnames` attribute is also used to determine how many images will be taken. **After** `xvarnames` is specified, call `get_N_img()` to prepare the camera to grab the correct number of images.

For an experiment which scans over the parameters `detune_d1_c` and `t_tof`, the experiment might look like:
```python
from artiq.experiment import *
from kexp import Base
import numpy as np

class myExperiment(EnvExperiment, Base):
    def build(self):
        Base.__init__(self)

        # the independent variable values
        self.params.t_tof = np.linspace(100,5000,5) * 1.e-6
        self.params.detune_d1_c = np.linspace(1.,5.,5)

        # specify xvarnames, noting the order of the for loops in run()
        self.xvarnames = ['detune_d1_c','t_tof']

        # compute the number of images to grab from the xvars
        self.get_N_img()
    
    @kernel
    def run(self):
        self.init_kernel()
        self.StartTriggeredGrab()
        
        for d in self.params.detune_d1_c:
            for t in self.params.t_tof:
                # your experiment here
```

# Run info

Useful information about each run is stored in the `RunInfo` class. This is automatically created as the `run_info` attribute of an experiment during `Base.__init__`.

It is very useful if the user specifies the `_run_description` attribute of the run info as part of their experiment. This should be a short string which specifies what the purpose of that run is, so that it can easily be located or understood at a later date.

```python
from artiq.experiment import *
from kexp import Base

class tof(EnvExperiment, Base):

    def build(self):
        Base.__init__(self)
        self.run_info._run_description = "gm tof"
```

# How we save data

Our data is saved using the `save_data` method of the `kexp.util.data.data_vault.DataSaver` class. As part of `Base.__init__`, a `DataSaver` object is created as an attribute `ds` of the experiment class. To save data from a given experiment, call `self.ds.save_data(self)` in `analyze`.

Data is saved as .hdf5 files on the Citadel (`Z:\PotassiumData`) containing the images, parameters, and run info. This is pretty barebones, but is easily human readable using HDF5Viewer to see the contents graphically, or by opening the file using the python module h5py.

# Data loading and analysis

The hdf5 objects load quickly from file, but are not well organized, especially in the case of runs with 2D scans. To deal with this, we have the `kexp.analysis.base_analysis.Atomdata` class, and an associated `load_atomdata` function.

The purpose of `load_atomdata` is to pull data from an hdf5 file and construct it into a useful form -- the `Atomdata` -- and additionally to compute useful things from the data like ODs, fits to the data, atom number, etc. For n-dimensional scans, each attribute of the atomdata has `n+d` axes for `d` dimensional data (where floats or int have `d=0`). Thus a scan over two independent variables `xvar1` and `xvar2` will have `Atomdata.OD` of shape `(len(xvar1),len(xvar2),px,py)`, where the OD has `px` by `py` pixels.

The loading process and associated analysis is very quick, so I am not that concerned about having it happen every time we want to access data. This has the added benefit of reanalyzed data updating alongside our analysis code.

For now, we use Jupyter notebooks in `k-jam/analysis` to do the post-run analysis while we run the machine. For 1D scans, use `k-jam/analysis/tof_thermometry_pickle.ipynb`, and for 2D scans, use `k-jam/analysis/tof_temp_optimize.ipynb`.