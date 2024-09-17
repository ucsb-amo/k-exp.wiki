# A skeleton of an experiment

A very basic experiment looks something like this:

```python
from artiq.experiment import *
from kexp import Base

class MyExperiment(EnvExperiment, Base):
    def prepare(self):
        # Base init, sets up device objects + parameters
        Base.__init__(self)

        # set up a scanned variable ("xvar") called 't_tof'
        self.xvar(`t_tof`, np.linspace(100,500,5)*1.e-6)
  
        self.finish_prepare()

    # set up the run. the loop over xvar values happens in scan. For each value of the xvar, `scan_kernel` will be run once.
    @kernel
    def run(self):
        self.init_kernel()
        self.load_2d_mot()
        self.scan()

    # define scan_kernel, which is run once per value of the xvars
    @kernel
    def scan_kernel(self):
        self.mot()                 # traps a mot (kexp.base.sub.cooling)
        self.release()             # kills mot beams + field (kexp.base.sub.cooling)
        delay(self.params.t_tof)   # moves the timeline cursor for time = the value of the t_tof parameter
        self.abs_image()           # performs an absorption image

    # run the save data step after the experiment is done.
    # I don't know how to put this stuff in a wrapper, since I want the actual path to the experiment file.
    def analyze(self):
        import os
        expt_filepath = os.path.abspath(__file__)
        self.end(expt_filepath)
        
```

### Inheritance and init
All experiments start by defining the experiment as a class which inherits from `artiq.experiment.EnvExperiment` and `kexp.Base`, then running the `Base.__init__`. Note that we do not run the init for `EnvExperiment`.

### Experiment setup
You should then write your experiment-specific setup code in the `prepare` method below the `Base.__init__`. This includes things like inidicating scanned parameters, overwriting default parameters or defining temporary new parameters for this experiment, or even setting up some new device that you are testing out or only plan to use for this experiment. 

Here, I've 

Once all this is done, you should finish your `prepare` method with `finish_prepare()`.

### The scan_kernel