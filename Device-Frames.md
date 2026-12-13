# Device objects and frame objects

Every ARTIQ channel gets a wrapper object, and all channels of one type are grouped in a "frame". **In an experiment you reach a channel as `self.<frame>.<name>`, e.g. `self.dds.imaging`, `self.ttl.andor`, `self.dac.vva_lightsheet`.**

| Layer | Where | What |
|---|---|---|
| Device wrappers | `waxx\control\artiq\` | One class per device type (`DDS`, `DAC_CH`, `TTL_OUT`, ...) that simplifies or extends the built-in ARTIQ one. One object per in/output channel |
| Frame classes | `kexp\config\` (one `*_id.py` per device type) | Hold one attribute per device object, plus helpers that act on every device of that type. Live in config because assigning I/O to software objects is configuration |
| Frame instances | `Devices` base class (`kexp/base/devices.py`) | Attributes of the experiment: `self.dds`, `self.ttl`, `self.dac` (and `self.sampler`, `self.shuttler`, `self.siglent`, `self.rf_consultant`) |

Device objects are created in the frame's `__init__` by an "assign" method (`dds_assign`, `assign_dac_ch`, `assign_ttl_out`) that keeps the assignments readable. The attribute name you give a channel there is the name you use in experiments and the key the Monitor GUI shows (type `self.dds.` in an editor for autocomplete).

Frame files, one per device type: `dds_id.py` (RF channels), `ttl_id.py` (digital lines), `dac_id.py` (analog outputs), `sampler_id.py` (analog inputs), `shuttler_id.py`, `siglent_id.py` (Siglent signal generators), `rf_consultant_id.py`, `camera_id.py`, `wavemeter_id.py`.

Example, in an experiment:

```python
self.ttl.andor.pulse(1.e-3)                       # digital line
self.dac.vva_lightsheet.set(v=2.0)                # analog output, volts
self.dds.imaging.set_dds(frequency=100.e6, amplitude=0.2)
self.dds.imaging.on()                             # RF channel: set, then switch on
```

See also: [Device configuration reference](Device-configuration-reference) (assign signatures), [DDS Objects](_DDS-Objects), [Adding new hardware](Adding-new-hardware).
