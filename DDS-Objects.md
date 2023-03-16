The artiq class for controlling DDS channels leaves a lot to be desired. There are two classes provided in `kexp` which help with dealing with DDS channels.

### `DDS`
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

### `dds_frame`
