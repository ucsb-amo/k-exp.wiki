# Creating Composite Device Control Objects

A composite object groups several low-level channels (DDS, DAC, TTL) behind one logical device, such as a Raman beam pair or the lightsheet, with methods like `on()`, `off()`, `set()`, `pulse()` (not every object has all four: the lightsheet has `on`, `off`, `set_power` and more). **Pass the shared `params` object in, and only write to hardware when a value actually changed.**

Examples: `RamanBeamPair` (`waxx/control/raman_beams.py`; the K machine uses its subclass `RamanBeamsPID` from `kexp/control/misc/raman_beams_pid.py` as `self.raman`) and `lightsheet` (`kexp/control/painted_lightsheet.py`, `self.lightsheet`). The Monitor's Composite tab drives these same objects from its cards; see [Monitor](Real-Time-Device-Control-(Monitor)). (Do not confuse the two: a *composite object* is the Python class on this page, a *composite device* is a card in the Monitor GUI.)

On this page `dv` is the "default value" sentinel, `DAC_CH` / `TTL_OUT` are the wrapper objects for one analog-output or digital-output channel ([Device Frames](Device-Frames)), and "kernel" code is ARTIQ code that runs on the FPGA core device (it is timed, hence "writes cost timeline time").

## Design rules

| Pattern | Why |
|---|---|
| Take device references as constructor arguments | Channel assignments can change without editing the class |
| Take the shared `params` object | Reads live parameter values during scans |
| Sentinel defaults (`dv`, `di`) | Detect which arguments the caller wants to change |
| Track internal state, compare before writing | Avoids needless hardware writes (they cost timeline time and can slip phase or interrupt a beam) |
| `init=True` flag | Forces a full hardware update |
| Provide `on()`, `off()`, `set()` (and `pulse()` where it makes sense) | Same interface across composite objects |

## The sentinel pattern

Each file defines a "no change" value no real parameter would take:

```python
dv = -0.1   # default value (float): "don't change"
di = 0      # default integer
```

⚠️ The sentinel differs per file (`-0.1` in `raman_beams.py`, `-1.` in `big_coil.py`, `-102.` in `painted_lightsheet.py`). Don't assume a global `dv`.

`set()` has four steps: detect changes, update internal state, apply `init`, write hardware only if something changed.

```python
@kernel
def set(self, frequency=dv, power=dv, init=False):
    freq_changed  = (frequency >= 0.) and (frequency != self._frequency)
    power_changed = (power >= 0.) and (power != self._power)
    if freq_changed:  self._frequency = frequency
    if power_changed: self._power = power
    if init:
        freq_changed = True
        power_changed = True
    if freq_changed:  self.dds.set_dds(frequency=self._frequency)
    if power_changed: self.dac.set(v=self._power)
```

`RamanBeamPair.set` follows the same steps (it checks `init` first, with the same result) with these parameters: `frequency_transition` (two-photon transition frequency, Hz), `fraction_power_raman`, `global_phase`, `relative_phase`, `t_phase_origin_mu`, `phase_mode`, `init`. It writes both DDS channels together. Its other methods: `on()`, `off()`, `pulse(t)` (toggles only the shared switch DDS `dds_sw`; it does **not** set the channels, so call `set(..., init=True)` first), `sweep(t, frequency_center, frequency_sweep_fullwidth, n_steps=100)`, and the fast-update methods on [Fast DDS frequency updates](Fast-DDS-freuqency-updates-‐‐-pre‐staged-register-writes).

## Defaults from params

Methods fall back to `self.params` when the argument is the sentinel (`lightsheet.set_power`):

```python
if v_lightsheet_vva == dv:
    v_lightsheet_vva = self.params.v_pd_lightsheet
```

## Registering in `kexp.Devices`

In `kexp/base/devices.py`, create a placeholder in `__init__` (for IDE autocomplete), then the real object in `prepare_devices`:

```python
class Devices():
    def __init__(self):
        self.lightsheet = lightsheet()                       # placeholder: no arguments
        self.raman = RamanBeamsPID()                         # placeholder

    def prepare_devices(self, expt_params):
        self.params = expt_params
        self.lightsheet = lightsheet(
            pid_dac=self.dac.vva_lightsheet,
            paint_amp_dac=self.dac.lightsheet_paint_amp,
            alignment_shim_dac=self.dac.zshim_current_control,
            sw_ttl=self.ttl.lightsheet_sw,
            pid_int_hold_zero_ttl=self.ttl.lightsheet_pid_int_hold_zero,
            v_paint_min=V_LIGHTSHEET_PAINT_MIN,
            expt_params=self.params,                         # shared params
            core=self.core)
        self.raman_nf = RamanBeamPair(                       # the plain pair (no PID setpoints)
            dds0=self.dds.raman_150_minus, dds1=self.dds.raman_80_plus,
            dds_sw=self.dds.raman_switch,                    # required
            frequency_transition=self.params.frequency_raman_transition,
            fraction_power=self.params.fraction_power_raman,
            params=self.params)                              # shared params
```

`self.raman` is built the same way as `raman_nf` but as `RamanBeamsPID(..., dac_pid0=self.dac.raman_150_pid, dac_pid1=self.dac.raman_80_pid, core=self.core, ...)`; read the block in `kexp/base/devices.py` for the real arguments.

⚠️ Always pass `self.params`, or the object will not see parameter values updated during scans.

## New composite object: steps

- [ ] **Create the file.** Machine-agnostic: `waxx-src/waxx/control/my_composite.py`. K-machine specific: `kexp/control/my_composite.py`.
- [ ] **Write the class.** Template below.
- [ ] **Import it** at the top of `kexp/base/devices.py` from its module (`from waxx.control.my_composite import MyCompositeDevice`, or `from kexp.control.my_composite import ...`). `waxx/control/__init__.py` exports nothing for these, so there is no export step.
- [ ] **Instantiate** in `kexp/base/devices.py` as above (placeholder in `__init__`, real one in `prepare_devices`).
- [ ] **Use it** in an experiment:

```python
self.my_device.set(frequency=100.e6, power=0.5, init=True)
self.my_device.on()
delay(1.e-3)
self.my_device.set(power=0.8)   # only the power is written
self.my_device.off()
```

Class template:

```python
import numpy as np
from artiq.experiment import kernel, delay
from waxx.control.artiq.DDS import DDS
from waxx.control.artiq.DAC_CH import DAC_CH
from waxx.control.artiq.TTL import TTL_OUT
from waxx.config.expt_params import ExptParams

dv = -1.0   # "no change" sentinel (float)

class MyCompositeDevice():
    def __init__(self, dds_ch=DDS(), dac_power=DAC_CH(), ttl_switch=TTL_OUT(),
                 params=ExptParams()):
        self.dds, self.dac, self.ttl = dds_ch, dac_power, ttl_switch
        self.params = params
        self.p = self.params          # shorthand alias
        self._frequency = 0.
        self._power = 0.

    @kernel
    def on(self):  self.ttl.on()
    @kernel
    def off(self): self.ttl.off()

    @kernel
    def set(self, frequency=dv, power=dv, init=False):
        ...   # as in "The sentinel pattern"

    @kernel
    def pulse(self, t):
        self.on(); delay(t); self.off()
```
