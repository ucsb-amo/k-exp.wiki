# A skeleton of an experiment

A very basic experiment looks something like this:

```python
from artiq.experiment import *
from kexp.base.base import Base

class MyExperiment(EnvExperiment, Base):
    def prepare(self):
        Base.__init__(self)
        self.xvar(`t_tof`, np.linspace(100,500,5)*1.e-6)
        self.finish_prepare()

    @kernel
    def scan_kernel(self):
        self.mot()
        self.release()
        delay(self.params.t_tof)
        self.abs_image()
  
    @kernel
    def run(self):
        self.init_kernel()
        self.scan()

    def analyze()
        
```

You should then write your experiment-specific setup code in the `prepare` method below the `Base.__init__`. This includes things like inidicating scanned parameters, overwriting default parameters or defining temporary new parameters for this experiment, or even setting up some new device that you are testing out or only plan to use for this experiment. Once all this is done, you should finish your `prepare` method with `finish_prepare()`: