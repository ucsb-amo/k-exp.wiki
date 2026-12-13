# Placeholder Objects and Shared References

Base classes like `Cooling`, `Image` and `Devices` create dummy objects in `__init__` for VS Code autocomplete. **They are never used at runtime. When you build a device controller, always pass the real shared `params`, `dac`, `ttl`, `dds` and `core` objects explicitly.**

## 1. Placeholders

```python
# kexp/base/cooling.py
class Cooling:
    def __init__(self):
        # ONLY for syntax highlighting
        self.dds = dds_frame()
        self.ttl = ttl_frame()
        self.dac = dac_frame()
        self.params = ExptParams()
        self.inner_coil = hbridge_magnet()
        self.tweezer = tweezer()
        self.lightsheet = lightsheet()
```

- Python doesn't know the type of `self.dds` until runtime, so without these VS Code gives no autocomplete, go-to-definition, typo highlighting or argument hints in `self.dds.d2_3d_c.on()` or `self.params.t_mot_load`.
- `Image`, `Control` and `Devices` (all in `kexp/base/`) do the same (`Image` adds `self.imaging = BeatLockImagingPID(...)`, `self.camera = DummyCamera()`). `Base` inherits from all of them.
- When the experiment runs, `Base.__init__` calls `prepare_devices(self.params)` (in `kexp/base/devices.py`), which creates the real objects and overwrites the placeholders.

## 2. Wiring the real objects

Shortened excerpt; the real function also builds the outer coil, light sheet, tweezer, Raman beams and more, each the same way.

```python
# kexp/base/devices.py
class Devices:
    def prepare_devices(self, expt_params: ExptParams):
        self.params = expt_params
        self.params.compute_derived()

        self.core = self.get_device("core")
        zotino = self.get_device("zotino0")

        self.dac = dac_frame(expt_params=self.params, dac_device=zotino)
        self.ttl = ttl_frame()
        self.dds = dds_frame(dac_frame_obj=self.dac,   # dds needs dac for v_pd control
                             core=self.core,
                             expt_params=self.params)  # dds needs params for frequencies

        self.inner_coil = hbridge_magnet(
            max_current=170.,
            v_control_dac=self.dac.inner_coil_supply_voltage,
            i_control_dac=self.dac.inner_coil_supply_current,
            pid_dac=self.dac.inner_coil_pid,
            pid_ttl=self.ttl.inner_coil_pid_ttl,
            igbt_ttl=self.ttl.inner_coil_igbt,
            hbridge_ttl=self.ttl.hbridge_helmholtz,
            expt_params=self.params)                   # SHARED params
```

## 3. The rule: pass shared objects, never rely on defaults

```python
class hbridge_magnet(igbt_magnet):    # kexp/control/big_coil.py
    def __init__(self, v_control_dac=DAC_CH, ..., expt_params=ExptParams, ...): ...   # defaults are bare classes

self.inner_coil = hbridge_magnet()    # WRONG: uses the defaults
```

With defaults, the coil gets placeholder types, not the experiment's own `self.params` object, and its DAC channel was never assigned. Two failures follow:

- **Scans do nothing.** The scanner updates `self.params.i_magtrap_ramp_end` (say) each shot, but the coil object never sees that object, so every shot uses the same current.
- **Wrong hardware.** `inner_coil.v_dac.set(v)` drives a dummy channel, not the real DAC output.

Always pass `expt_params=self.params` and the specific DAC/TTL channels, as in section 2. A tell-tale symptom: you scan a parameter and every shot looks identical, or nothing on the hardware responds.

| Concept | Purpose |
|---|---|
| Placeholder objects | VS Code autocomplete in base classes only |
| `prepare_devices()` | Replaces placeholders with real, connected objects |
| Passing shared references | All components see the same params and control the same hardware |
| Default arguments | Placeholders only; always override |

See also [Adding new hardware](Adding-new-hardware) and [Composite system control classes](Composite-system-control-classes).
