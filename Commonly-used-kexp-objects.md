For various reasons (avoiding errors during code duplication, standardizing analysis code, oddities of how the ARTIQ compiler works), initializing the `Base` class ([here](https://github.com/ucsb-amo/k-exp/wiki/The-Base-class)) creates a bunch of attributes of the experiment with predefined names. They are:

## From `Base`:
* `params`: an `ExptParams` object (`kexp.config.expt_params` - [source](https://github.com/ucsb-amo/k-exp/blob/main/kexp/config/expt_params.py)).
    * Variables which are used (nearly) every run are defined in the source file. 
    * Other variables can be assigned on-the-fly as attributes of `params` in your experiment file.
    * We also define `p` as a shorthand key for this attribute, since we reference it so often.
* `camera`: an instance of the camera object, either `BaslerUSB` or `AndorEMCCD`.
* `dds`: the dds frame
* `dac`: the dac frame
* `ttl`: the ttl frame
* `shuttler`: the shuttler frame

Composite devices
