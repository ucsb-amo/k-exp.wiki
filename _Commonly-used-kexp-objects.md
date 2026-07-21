For various reasons (avoiding errors during code duplication, standardizing analysis code, oddities of how the ARTIQ compiler works), initializing the `Base` class creates a bunch of attributes of the experiment with predefined names. They are:

## From `Base` (and its parents)
* `params`: an `ExptParams` object (`kexp.config.expt_params` - [source](https://github.com/ucsb-amo/k-exp/blob/main/kexp/config/expt_params.py)).
    * Variables which are used (nearly) every run are defined in the source file. 
    * Other variables can be assigned on-the-fly as attributes of `params` in your experiment file.
    * We also define `p` as a shorthand key for this attribute, since we reference it so often.
* `camera`: an instance of the camera object, either `BaslerUSB` or `AndorEMCCD`.
* `dds`: the dds frame
* `dac`: the dac frame
* `ttl`: the ttl frame
* `shuttler`: the shuttler frame

### Composite devices
* `tweezer`: an object for organizing all the artiq devices that together control the tweezers. Also provides useful methods for simplifying tweezer operation.
* `lightsheet`: ditto of `tweezer`, except controls the lightsheet.
* `inner_coil`: controls the inner coil, including the H-bridge.
* `outer_coil`: controls the outer coil.
* `rf`: controls (for now) just the Urukul that gets frequency doubled to feed our big RF amp to the antenna.
    * This will get more complicated if we add more antennas, etc.
* `raman`, `raman_nf`: `RamanBeamPair` objects grouping the Raman beam AOMs (with the fast-frequency-update machinery).

