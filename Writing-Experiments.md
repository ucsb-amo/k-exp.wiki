An ARTIQ experiment is a python file that defines a single class -- this class what I will refer to as "the experiment".

The experiment always must inherit from `EnvExperiment`, which is provided by `artiq.experiments`. Import everything from `artiq.experiments` and define the class, naming it whatever you want.

In order to standardize certain variable names to standardize analysis code, avoid errors during code duplication, and other inconveniences, all experiments will also inherit from `Base`, provided by `kexp.experiments.base.Base`.

```python
from artiq.experiment import *

class MyExperiment(EnvExperiment, Base):
    ...
```

When an ARTIQ experiment is run, it will execute four methods of `EnvExperiment`. What you are doing when writing an experiment is overwriting those methods to include all the instructions you want to happen during the experiment. These methods are:
* `prepare()`
    * Optional. Very basic variable definition, assigning arrays, etc.
* `build()`
    * Required. Getting device drivers, etc.
* `run()`
    * Required. This code will be compiled, then run on the actual control system hardware. Any code that actually changes things on the control system hardware (turning channels on/off, etc) must be placed here.
        * The hardware only supports a subset of python. See [this page on compiler quirks](https://github.com/ucsb-amo/k-exp/wiki/Compiler-Quirks) for details on the limitations.
* `analyze()`
    * Optional. Do processing of any data gathered during the experiment.


