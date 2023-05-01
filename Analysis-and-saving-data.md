Data is stored as hdf5 files on the Citadel (`Z:\PotassiumData`). They can be read using HDF5Viewer to see the contents graphically, or by opening the file using the python module h5py.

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

# How we save data

Our data is saved using the `save_data` method of the `kexp.util.data.data_vault.DataSaver` class. As part of `Base.__init__`, a `DataSaver` object is created as an attribute `ds` of the experiment class. To save data from a given experiment, call `self.ds.save_data(self)` in `analyze`.



# Further analysis

The set of standard analysis functions, and how they are implemented will be developed over time. For now, use Jupyter notebooks in `k-jam/analysis` to do more specific analysis.