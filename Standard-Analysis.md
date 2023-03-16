# Data

Data is stored as hdf5 files on the Citadel (`Z:\PotassiumData\results`). They can be read using HDF5Viewer to see the contents graphically, or by opening the file using the python module h5py.

# Saving variables to data file

For now we are saving our variables to a data file using the built-in ARTIQ `set_dataset` function. Use it as:

```python
def analyze(self):
    self.set_dataset("variable_name_in_file",var)
```

To save the contents of `self.params`, use its `params_to_dataset` method:
```python
def analyze(self):
    self.params.params_to_dataset(self)
```

# Standard analysis

The current default analysis is performed by running `analyze_and_save_absorption_images(self)` (provided by `kexp.analysis.image_processing.compute_ODs`. 

This associates the atom, light, and dark images and computes the ODs, summedODx/y, and saves them to file.

Also in `compute_ODs.py`, you can find functions for computing the ODs without saving them to file. This is useful for putting together external analysis code.

# Further analysis

The set of standard analysis functions, and how they are implemented will be developed over time. For now, use Jupyter notebooks in `k-jam/analysis` to do more specific analysis.