

# A basic example experiment

A very basic experiment looks something like this:

```python
from artiq.experiment import *
from kexp import Base

class MyExperiment(EnvExperiment, Base):
    def prepare(self):
        # Base init, sets up device objects + parameters
        Base.__init__(self, camera_select='andor', save_data=True)

        # set up a scanned variable ("xvar") called 't_tof'
        self.xvar(`t_tof`, np.linspace(100,500,5)*1.e-6)
  
        self.finish_prepare(shuffle=True)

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


In the following sections, I'll break down what each part of the above example experiment does, and why it is necessary.

## prepare

### Inheritance and init
All experiments start by defining the experiment as a class (henceforth, "the experiment") which inherits from `artiq.experiment.EnvExperiment` and `kexp.Base`, then running the `Base.__init__`. Note that we do not run the init for `EnvExperiment`.

The selection of the camera also happens here, as an argument to `Base.__init__`. Valid camera strings are the keys of the `CameraParams` objects defined at the bottom of `kexp.config.camera_params` -- as of 2024/09/16: `andor`, `xy_basler`, `xy2_basler`, `x_basler`, and `z_basler`.

We can also choose to run an experiment, take images, but not save the data. This is useful for experiments which repeat the same sequence forever, allowing us to tweak things in real-time and see the effects on different parts of the experiment. You can disable saving of data by passing `save_data=False` to `Base.__init__`.

Lastly, you can choose to run an experiment with all the bells and whistles of `Base` (and all of its peculiarities), but without connecting to a camera and waiting for images. Do so by passing to `Base.__init__` the argument `setup_camera=False`. This will automatically set `save_data=False`.

### Experiment setup
You should then write your experiment-specific setup code in the `prepare` method below the `Base.__init__`. This includes things like inidicating scanned parameters, overwriting default parameters or defining temporary new parameters for this experiment, or even setting up some new device that you are testing out or only plan to use for this experiment. 

Here, I've defined one parameter to be scanned over with the key `t_tof` using the experiment method `xvar` (provided by `Base`). This refers to the key of an attribute of the `kexp.config.ExptParams` object, which is itself an attribute of the experiment accessible with key `params` (or `p`, for short) defined in `Base.__init__`. That is, you can access the parameters via `self.p` or `self.params`. Unless otherwise noted, when we refer to something as "a parameter", we mean an attribute of the experiment's `kexp.config.ExptParams` object.

Once all this is done, you should finish your `prepare` method with `finish_prepare()`. This method accepts a few arguments, most important of which I've explicitly passed in the code above. This causes the experimental runs ("shots") to be taken in random order, and defaults to true if not passed explicitly.

## `run`
This is the built-in ARTIQ method that refers to everything that will happen during the experiment, including all the code that will be compiled and run on the hardware (Sinara, the crates). Since it generically contains things that will run on the hardware, it must have a `@kernel` decorator. This way the ARTIQ compiler will know to check it and compile for the control system if necessary.

We do not put so much in the `run` method these days, but 2/3 of the following are mandatory.

### `init_kernel`
This function creates the data file (where the camera GUI `liveOD` will save the images), then initializes all of the hardware devices. There are large number of keyword arguments that allow the user to disable various parts of the initialization process, in order to avoid bugs in certain testing scenarios, or avoid resetting a device that another lab member may be using. 

In the case of experiments which make use of the camera (most of them -- any experiment with `save_data=True`), there is also a handshaking protocol that occurs via the data file between the camera GUI (`liveOD`) and the experiment process, which ensures both ends are ready before proceeding with the experiment.

### `load_2d_mot`
While I won't call out every method I use in the example experiment above, the `load_2d_mot` is done here in `run` (before `scan`) since we only need to turn on the 2D MOT once per run -- we have shown that it is sufficient to just kill the 2D MOT beams and the push beam between shots (leaving the field gradient on) to sufficiently suppress the atom flux.

### `scan`
This method does a few things in sequence, once per value of the xvar (or per unique set of values, in the case of multiple xvars).

1. Obtain the next set of xvar values to be used.
2. Use those xvar values to compute any derived parameters (say, lists of voltages for a voltage ramp, where the voltage end point is being varied).


## The scan_kernel