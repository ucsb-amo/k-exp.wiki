For various reasons (avoiding errors during code duplication, standardizing analysis code, oddities of how the ARTIQ compiler works), initializing the `Base` class ([here](https://github.com/ucsb-amo/k-exp/wiki/The-Base-class)) creates a bunch of attributes of the experiment with predefined names. They are:

From `Base`:
* `params`: an `ExptParams` object (`kexp.config.expt_params` - [source](https://github.com/ucsb-amo/k-exp/blob/main/kexp/config/expt_params.py)).
    * Variables which are used (nearly) every run are defined in the source file. 
    * Other variables can be assigned as attributes in your experiment file.
* `camera`: an instance of the camera object, right now `BaslerUSB`.
* `images`: an empty array to store images in.
* `image_timestamps`: an empty array to store image timestamps in.
* `StartTriggeredGrab()`: Starts the camera waiting for `N` triggers. Whenever an image is ready on the camera, grabs it (and its timestamp) and puts it in `self.images` (`self.image_timestamps`).
    * For some reason, ARTIQ is very unhappy if you try to give the `StartTriggeredGrab` function the empty arrays to store images and timestamps as arguments. That is why they are explicitly defined in `Base`.

From `devices`:
* `init_kernel()`: to be run at the start of a `run()` sequence. Initializes all DDS channels (and their CPLDs), the Zotino, performs a core reset, and a break_realtime.
* `core`: the ARTIQ core device.
* `zotino`: the DAC device (for analog voltage in/output).
* `dds`: a `dds_frame` object with an attribute for each dds channel. They are (as of 2023-03-16)
    * `push`
    * `d2_2d_r`
    * `d2_2d_c`
    * `d2_3d_r`
    * `d2_3d_c`
    * `imaging`
    * `d1_3d_r`
    * `d1_3d_c`
* `dds_list`: a python list containing all the dds objects above (for easy iteration over all DDS channels in kernel). If not iterating over all DDS channels, just call the `DDS` object `self.dds.{dds_name}` directly.
* `dac_ch_3Dmot_current_control`: the channel number on the DAC that controls the 3D MOT current.
* `ttl_camera`: the TTL channel which triggers the camera.
* `ttl_magnets`: the TTL channel which controls the MOSFET on state.

From `image`:
* `pulse_imaging_light(t)`: pulses the imaging AOM for time `t`.
* `trigger_camera()`: pretriggers the camera (using `ttl_camera`) so that the exposure begins at the current position of the timeline cursor ("now").

From `cooling`:
* `switch_d2_2d` / `switch_d2_3d` / `switch_d1_3d`: Takes either 1 or 0 as an argument. Switches both AOMs in each group either on (1) or off (0).
* `set_magnet_current`: sets the analog control voltage to the MOT/Feshbach magnets.
* Cooling sequences: all of these have arguments corresponding to the beam detunings and AOM amplitudes. If none are specified, default values from the params file are used.
    * `mot`
    * `cmot_d2`: we don't currently use this
    * `cmot_d1`
    * `gm`
    * `gm_ramp`: uses the AO RAM profiles specified in `devices.gm_ramp_setup`
    * `mot_observe`: sets the system back to a steady mot load state, with D1 off.