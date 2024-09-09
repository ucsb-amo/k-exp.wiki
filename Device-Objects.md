So you've plugged in a new device to a port on the Sinara control system, and now you want to make it work with your experiment.

# Device objects and frame objects

For each of the devices on ARTIQ, we have a wrapper class that simplifies or extends the built-in ARTIQ functionalities. The wrapper classes are contained in `kexp\control\artiq\`. Generally, we instantiate an object for each in/output channel of the ARTIQ crate.

Since it would be cumbersome to have every channel of every device be its own attribute of the experiment, all device objects of the same class are grouped within a "frame" object. The frame class for each device type has an attribute for each device object, and additionally provides some useful functions for operating on every device of a given type. 

The frame classes are defined in `kexp\control\config\`, where you will find an "id" file for each device type -- they are placed here since the assignment of I/O to the software objects is spiritually a type of configuration for the experiment.

The different device objects are instantiated within the `__init__` of their respective frame class. This is done by an "assign" method that does some of the lifting in order to make the device assignments as human readable as possible.

The frame objects are themselves instantiated as attributes of the experiment in the `devices` base class. There they become available to be used in the experiments or passed to other objects.

# Adding new devices

## DDS
* Go to `k-exp\kexp\config\dds_id.py`
* At the top, make sure the value of `N_uru` is accurate (the total number of urukul cards we are using). If not, increase it so that it is accurate. This will only need to be changed when the control system is expanded with new Urukul cards.
* Add a new line under the lines containing `dds_assign`. Your new line should be of the format `self.{your_aom_name} = self.dds_assign(urukul_idx,ch_idx)`.
    * When choosing a new name, choose something descriptive.
    * See docstring for default arugments. Important ones are connecting a DAC channel (support for Shuttler channels to be added in the future) with `dac_ch_vpd`, default DDS amplitude with `default_amp`, and `ao_order` for automatic frequency to detuning conversion.

## TTL
* Similar to DDS, but use `k-exp\kexp\config\ttl_id.py`.

## DAC (Zotino)
* Similar to DDS, but use `k-exp\kexp\config\dac_id.py`.

## Shuttler
* Similar to DDS, but use `k-exp\kexp\config\shuttler_id.py`.