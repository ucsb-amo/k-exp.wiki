The artiq class for controlling DDS channels leaves a lot to be desired. There are two classes provided in `kexp` which help with dealing with DDS channels.

# `DDS` class
This is provided in `kexp.contol.artiq.DDS` ([source](https://github.com/ucsb-amo/k-exp/blob/main/kexp/control/artiq/DDS.py)). It has attributes for storing information about the DDS channel:
* `urukul_idx`
* `ch`
* `frequency`
* `amplitude`
* `att_dB`
* `aom_order`
* Others containing information from or derived from the device database (mostly unused).

The useful methods are:
* `set_dds`: sets the dds device to the given frequency and attenuation, and updates the corresponding attributes. If a frequency, amplitude, or attenuation are not supplied as an argument, sets the dds to the values stored in the corresponding attributes (`self.frequency`, `self.amplitude`, `self.att_dB`).
    * If the supplied frequency is zero, turns the dds off. Does **not** turn on the dds channel. Call `on` explicitly.
* `on`/`off`: turns the dds channel rf switch on/off
* `detuning_to_frequency`: returns the DDS setting which results in the detuning (units of linewidths) given as an argument. Requires the aom order to have been specified, which is taken care of by `dds_frame` (see next section).

# `dds_frame` class
This class is located in `kexp.config.dds_id` ([source](https://github.com/ucsb-amo/k-exp/blob/main/kexp/config/dds_id.py)). It is basically a container to store `DDS` objects.

This file is where we manually associate each DDS with the variable we will use to call it in an artiq experiment, as well as the AOM order which is coupled for each DDS. This information is of course just based on how we plug in and couple the AOMs, so inputting this information correctly is critical.

The lines in `__init__` where the AOM orders are recorded and the DDS channels are matched up with variables need to be updated any time an AOM is installed (or moved from one channel to another, or recoupled to a different order).

 Of its attributes/methods, the useful ones are:
* An attribute of class `DDS` for each DDS channel. The names are given in `dds_frame.__init__()`.
* `get_dds_devices(self,expt)`: Here, `expt` is the artiq experiment itself (to provide the `get_device` method). Loops over the DDS channels and associates the device drivers with each `DDS` object.
* `get_amplitude_ramp_list(self, t_ramp, power_i, power_f)`: generates a list of amplitudes corresponding to a linear ramp of optical power between `power_i` and `power_f`. The powers are relative to maximum power -- maximum power is given for `power_{i,f} = 1.0`.
* `set_amplitude_profile(self, dds, t_ramp, amp, p_i, p_f, dwell_end)`: Generates a RAM profile for the specified `dds` for an amplitude ramp corresponding to a linear ramp from optical power `power_i` and `power_f` (relative to maximum `power_{i,f} = 1.0`). Appends the RAM profile to the experiment's `dds_manager` (an object of the `jax.AD9910Manager` class).

An object of this class is instantiated in `devices.__init__()` and stored as `self.dds`. This object has an attribute for every DDS channel. Use autocomplete to your advantage here -- type `self.dds` and a list of the assigned DDS channels will pop up.

Since `Base` inherits from `devices`, and all our experiments inherit from `Base`, as long as you initialize `Base` in your experiment (`Base.__init__(self)`) you will have access to the AOMs by their names defined in `dds_frame`.

# Adding a new DDS
[See this page](https://github.com/ucsb-amo/k-exp/wiki/Adding-a-new-device).