An ARTIQ experiment is a python file that defines a single class -- this class what I will refer to as "the experiment".

The experiment always must inherit from `EnvExperiment`, which is provided by `artiq.experiments`. Import everything from `artiq.experiments` and define the class, naming it whatever you want.

```python
from artiq.experiment import *

class MyExperiment(EnvExperiment):
    ...
```