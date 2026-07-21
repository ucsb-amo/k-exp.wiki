The artiq class for controlling DDS channels leaves a lot to be desired. Two classes help with dealing with DDS channels: the `DDS` wrapper (in `waxx`) and the `dds_frame` container (in `kexp`).

# `DDS` class
This is provided in `waxx.control.artiq.DDS` ([source](https://github.com/ucsb-amo/wax/blob/main/waxx-src/waxx/control/artiq/DDS.py)). It has attributes for storing information about the DDS channel:
* `urukul_idx`
* `ch`
* `frequency`
* `amplitude`
* `att_dB`
* `aom_order`
* `sw_state`
* Others containing information from or derived from the device database (mostly unused).

The useful methods are:
* `set_dds`: sets the dds device to the given frequency and amplitude, and updates the corresponding attributes. If a frequency, amplitude, or attenuation are not supplied as an argument, sets the dds to the values stored in the corresponding attributes (`self.frequency`, `self.amplitude`, `self.att_dB`).
    * If the supplied frequency is zero, turns the dds off. Does **not** turn on the dds channel. Call `on` explicitly.
* `set_dds_gamma`: sets the dds device in terms of the detuning (in linewidths) from the relevant transition.
* `on`/`off`: turns the dds channel rf switch on/off.
    * Note that there may be some RF leakage through the switch. If you really need to extinguish any remaining light, set the amplitude for that channel to zero.
* `detuning_to_frequency`: returns the DDS setting which results in the detuning (units of linewidths) given as an argument. Requires the aom order to have been specified, which is taken care of by `dds_frame` (see next section).

# `dds_frame` class
This class is located in `kexp.config.dds_id` ([source](https://github.com/ucsb-amo/k-exp/blob/main/kexp/config/dds_id.py)). It is basically a container to store `DDS` objects.

This file is where we manually associate each DDS with the variable we will use to call it in an artiq experiment, as well as the AOM order which is coupled for each DDS. This information is of course just based on how we plug in and couple the AOMs, so inputting this information correctly is critical.

The lines in `__init__` where the AOM orders are recorded and the DDS channels are matched up with variables need to be updated any time an AOM is installed (or moved from one channel to another, or recoupled to a different order). There is one attribute of the `DDS` class for each DDS output (often associated 1-to-1 with AOs).

An object of this class is instantiated in `devices.__init__()` and stored as `self.dds`. This object has an attribute for every DDS channel. Use autocomplete to your advantage here -- type `self.dds` and a list of the assigned DDS channels will pop up.

Since `Base` inherits from `devices`, and all our experiments inherit from `Base`, as long as you initialize `Base` in your experiment (`Base.__init__(self)`) you will have access to the AOMs by their names defined in `dds_frame`.

# Adding a new DDS
[See this page](https://github.com/ucsb-amo/k-exp/wiki/Adding-new-hardware).