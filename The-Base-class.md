The `Base` class, via its own methods and those it inherits from the other classes in `kexp.experiments.base`, defines a standard set of device variables (DDS, TTL, DAC) and array names that should be used in an experiment. 

The source code for `Base()` can be seen [here](https://github.com/ucsb-amo/k-exp/blob/3a21e8829dc6ee93064010f023de4861756aa97d/kexp/experiments/base/base.py).

### Init Base in `build()`
To gain access to the standardized variables and methods of the `Base` class, you should always run the initialization of the `Base` class in `build()`:

```python
from artiq.experiment import *

class MyExperiment(EnvExperiment, Base):
    def build(self):
        Base.__init__(self)
```

# Parent classes
`Base` inherits from the base subclasses. These are stored in `kexp.base.sub`. The base subclasses are 

