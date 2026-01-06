# Device objects and frame objects

For each of the devices on ARTIQ, we have a wrapper class that simplifies or extends the built-in ARTIQ functionalities. The wrapper classes are contained in `waxx\control\artiq\`. Generally, we instantiate an object for each in/output channel of the ARTIQ crate.

Since it would be cumbersome to have every channel of every device be its own attribute of the experiment, all device objects of the same class are grouped within a "frame" object. The frame class for each device type has an attribute for each device object, and additionally provides some useful functions for operating on every device of a given type. 

The frame classes are defined in `kexp\control\config\`, where you will find an "id" file for each device type -- they are placed here since the assignment of I/O to the software objects is spiritually a type of configuration for the experiment.

The different device objects are instantiated within the `__init__` of their respective frame class. This is done by an "assign" method that does some of the lifting in order to make the device assignments as human readable as possible.

The frame objects are themselves instantiated as attributes of the experiment in the `devices` base class. There they become available to be used in the experiments or passed to other objects. For example, the DDS frame is accessed as `self.dds`, and the TTL frame as `self.ttl`.