The artiq class for controlling DDS channels leaves a lot to be desired. There are two classes provided in `kexp` which help with dealing with DDS channels.

# `DDS` class ([source](https://github.com/ucsb-amo/k-exp/blob/main/kexp/control/artiq/DDS.py))
This is provided in `kexp.contol.artiq.DDS`. It has attributes for storing information about the DDS channel:
* `urukul_idx`
* `ch`
* `freq_MHz`
* `att_dB`
* `aom_order`
* Others containing information from or derived from the device database (mostly unused).

The useful methods are:
* `init_dds`: initializes the dds channel and the associated cpld channel.
* `set_dds`: sets the dds device to the given frequency and attenuation, and updates the corresponding attributes. If a frequency or attenuation are not supplied as an argument, sets the dds to the values stored in the corresponding attributes (`self.freq_MHz` and `self.att_dB`).
* `on`/`off`: turns the dds channel rf switch on/off
* `detuning_to_frequency`: returns the DDS setting which results in the detuning (units of linewidths) given as an argument. Requires the aom order to have been specified, which is taken care of by `dds_frame` (see next section).

# `dds_frame` class ([source](https://github.com/ucsb-amo/k-exp/blob/main/kexp/config/dds_id.py))
This class is located in `kexp.config.dds_id`. It is basically a container to store `DDS` objects.

This file is where we manually associate each DDS with the variable we will use to call it in an artiq experiment, as well as the AOM order which is coupled for each DDS. This information is of course just based on how we plug in and couple the AOMs, so inputting this information correctly is critical.

The lines in `__init__` where the AOM orders are recorded and the DDS channels are matched up with variables need to be updated any time an AOM is installed (or moved from one channel to another, or recoupled to a different order).

 Of its attributes/methods, the useful ones are:
* An attribute of class `DDS` for each DDS channel. The names are given in `dds_frame.__init__()`.
* `get_dds_devices(self,expt)`: Here, `expt` is the artiq experiment itself (to provide the `get_device` method). Loops over the DDS channels and associates the device drivers with each `DDS` object.

An object of this class is instantiated in `devices.__init__()` and stored as `self.dds`. This object has an attribute for every DDS channel. Use autocomplete to your advantage here -- type `self.dds` and a list of the assigned DDS channels will pop up.

Since `Base` inherits from `devices`, and all our experiments inherit from `Base`, as long as you initialize `Base` in your experiment (`Base.__init__(self)`) you will have access to the AOMs by their names defined in `dds_frame`.

# Adding a new DDS
* Pull origin to make sure `k-exp` is up to date.
* Make a new branch.
* Go to `k-exp\kexp\config\dds_id.py`
* At the top, make sure the value of `N_uru` is accurate (the total number of urukul cards we are using). If not, increase it so that it is accurate.
* Add a new line under the lines that start with `self._aom_order`, of the format `self._aom_order[urukul_idx][ch_idx] = order`. Where `order` is `1` or `-1`.
* Add a new line under the lines containing `dds_assign`. Your new line should be of the format `self.{your_aom_name} = self.dds_assign(urukul_idx,ch_idx)`.
    * When choosing a new name, choose something descriptive.
* Save the file, commit your change, and open a pull request. Request review.