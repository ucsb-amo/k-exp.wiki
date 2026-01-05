# Placeholder Objects and Shared References

When reading through base classes like `Cooling`, `Image`, or `Devices`, you'll notice code that looks like this:

```python
class Cooling: 
    def __init__(self):
        self.dds = dds_frame()
        self.ttl = ttl_frame()
        self.params = ExptParams()
        self.inner_coil = hbridge_magnet()
        # ... 
```

**These are placeholder objects.**  They exist solely to enable IDE features like autocomplete and syntax highlighting in VSCode.   They are **never actually used at runtime** — they get overwritten when the experiment is prepared.

This page explains: 
1. Why we use placeholders
2. How they get replaced with real objects
3. Why we must pass shared objects as arguments when creating device controllers

---

## The Problem:  IDE Features in Inherited Classes

Python is dynamically typed, which means the IDE doesn't inherently know what type `self.dds` is until runtime.   Consider this simplified example:

```python
class Cooling:
    @kernel
    def mot(self):
        self.dds.d2_3d_c.on()  # ← VSCode has no idea what 'dds' is! 
        delay(self.params.t_mot_load)  # ← Or what 'params' is!
```

Without type information, VSCode cannot provide: 
- ❌ Autocomplete when you type `self.dds.`
- ❌ Go-to-definition for `d2_3d_c`
- ❌ Error highlighting if you typo `self.dds.d2_3d_cc`
- ❌ Parameter hints for method arguments

**The solution**: Create placeholder instances in `__init__` that tell VSCode what types to expect. 

---

## How Placeholders Work

### Step 1: Placeholders in Base Classes

Each base class creates its own placeholder objects for syntax highlighting: 

```python
# kexp/base/cooling.py
class Cooling:
    def __init__(self):
        # These are ONLY for syntax highlighting
        self.dds = dds_frame()
        self.ttl = ttl_frame()
        self.dac = dac_frame()
        self.params = ExptParams()
        self.inner_coil = hbridge_magnet()
        self.tweezer = tweezer()
        self.lightsheet = lightsheet()
```

```python
# kexp/base/image. py
class Image: 
    def __init__(self):
        self.dds = dds_frame()
        self.ttl = ttl_frame()
        self.params = ExptParams()
        self.imaging = BeatLockImagingPID(...)
        self.camera = DummyCamera()
```

Now when you write code in `Cooling`, VSCode knows exactly what `self.dds` is and can provide full autocomplete: 

```python
@kernel
def mot(self):
    self.dds.d2_3d_c.on()  # ✅ Autocomplete works! 
    self.dds.d2_3d_r.set_dds(amplitude=self.params.amp_d2_r_mot)  # ✅ Parameters too!
```

### Step 2: Real Objects Replace Placeholders

When you run an experiment, the `Base` class (which inherits from `Devices`, `Cooling`, `Image`, etc.) calls `prepare_devices()`, which creates the **real** objects: 

```python
class Base(...):
    def __init__(self, ...)
        self.params = ExptParams()
        # This eventually calls:
        self.prepare_devices(self.params)
```

Inside `prepare_devices()`:

```python
# kexp/base/devices.py
def prepare_devices(self, expt_params):
    # Create the REAL params object
    self.params = expt_params
    
    # Create the REAL device frames
    self.dac = dac_frame(expt_params=self.params, dac_device=zotino)
    self.ttl = ttl_frame()
    self.dds = dds_frame(dac_frame_obj=self.dac, core=self.core, expt_params=self.params)
    
    # Create the REAL composite device controllers
    self.inner_coil = hbridge_magnet(
        v_control_dac=self.dac.inner_coil_supply_voltage,
        i_control_dac=self.dac.inner_coil_supply_current,
        # ... more arguments
    )
```

The placeholder objects are simply overwritten — Python doesn't care that `self.dds` previously held a different `dds_frame` instance.

---

## The Critical Rule:  Shared References

Here's where things get important.   When creating composite device controllers, **you must pass the shared objects as arguments**. 

### ❌ Wrong:  Using Default Arguments

```python
class hbridge_magnet: 
    def __init__(self, v_control_dac=DAC_CH(), expt_params=ExptParams()):
        self.v_dac = v_control_dac
        self.params = expt_params
```

If you instantiate without arguments:

```python
self.inner_coil = hbridge_magnet()  # Uses defaults! 
```

Now `self.inner_coil.params` is a **different object** than `self.params`:

```
Experiment                    inner_coil
┌─────────────────┐          ┌─────────────────┐
│ self.params ────┼──────X   │ self.params ────┼───→ ExptParams() (DEFAULT)
│      │          │          │                 │
│      ▼          │          │                 │
│ ExptParams()    │          └─────────────────┘
│ (THE REAL ONE)  │
└─────────────────┘

Problems:

1. changes to params at the experiment level are not reflected by the params referenced by inner_coil!

2. dac channel was not properly assigned when inner_coil was created.
```

### ✅ Correct: Pass Shared Objects Explicitly

```python
self.inner_coil = hbridge_magnet(
    v_control_dac=self.dac.inner_coil_supply_voltage,  # Pass the REAL DAC channel
    i_control_dac=self.dac.inner_coil_supply_current,
    expt_params=self.params  # Pass the REAL params
)
```

Now everything references the same objects: 

```
Experiment                              inner_coil
┌─────────────────┐                    ┌─────────────────┐
│ self.params ────┼───────────────────►│ self.params     │
│      │          │                    │      │          │
│      ▼          │                    │      ▼          │
│ ExptParams() ◄──┼────────────────────┼──────┘          │
│ (SHARED)        │                    │                 │
│                 │                    │                 │
│ self.dac.inner_ │                    │                 │
│ coil_supply_v ──┼───────────────────►│ self.v_dac      │
│      │          │                    │      │          │
│      ▼          │                    │      ▼          │
│ DAC_CH(ch=0) ◄──┼────────────────────┼──────┘          │
│ (SHARED)        │                    │                 │
└─────────────────┘                    └─────────────────┘

✅ Changes to self.params are seen by inner_coil
✅ inner_coil.v_dac.set(v) controls the right DAC channel
```

---

## Complete Example: The `Devices` Class

Here's how `Devices.prepare_devices()` correctly wires everything together:

```python
# kexp/base/devices.py

class Devices: 
    def prepare_devices(self, expt_params:  ExptParams):
        # ═══════════════════════════════════════════════════════════
        # STEP 1: Store the shared params object
        # ═══════════════════════════════════════════════════════════
        self.params = expt_params
        self.params.compute_derived()
        
        # ═══════════════════════════════════════════════════════════
        # STEP 2: Get core ARTIQ devices
        # ═══════════════════════════════════════════════════════════
        self.core = self.get_device("core")
        zotino = self.get_device("zotino0")
        
        # ═══════════════════════════════════════════════════════════
        # STEP 3: Create device frames, passing shared objects
        # ═══════════════════════════════════════════════════════════
        self.dac = dac_frame(expt_params=self.params, dac_device=zotino)
        self.ttl = ttl_frame()
        self.dds = dds_frame(
            dac_frame_obj=self.dac,      # ← dds needs dac for v_pd control
            core=self.core,
            expt_params=self.params      # ← dds needs params for frequencies
        )
        
        # ═══════════════════════════════════════════════════════════
        # STEP 4: Create composite controllers, passing shared objects
        # ═══════════════════════════════════════════════════════════
        
        # Magnetic coil controller needs:
        #   - Specific DAC channels for voltage/current control
        #   - Specific TTL channels for IGBT/H-bridge switching  
        #   - Shared params for current setpoints
        self.inner_coil = hbridge_magnet(
            max_current=170.,
            v_control_dac=self.dac.inner_coil_supply_voltage,  # ← Specific DAC
            i_control_dac=self.dac.inner_coil_supply_current,  # ← Specific DAC
            pid_dac=self.dac.inner_coil_pid,                   # ← Specific DAC
            pid_ttl=self.ttl.inner_coil_pid_ttl,               # ← Specific TTL
            igbt_ttl=self.ttl.inner_coil_igbt,                 # ← Specific TTL
            hbridge_ttl=self.ttl.hbridge_helmholtz,            # ← Specific TTL
            expt_params=self.params                            # ← SHARED params
        )
```

---

## Why This Matters:  A Concrete Example

Consider what happens during a scan over magnetic trap current:

```python
# In your experiment: 
self.xvar('i_magtrap', [50., 100., 150.])

@kernel
def scan_kernel(self):
    # Scanner updates self.params.i_magtrap before each shot
    self.magtrap()  
```

Inside `magtrap()` (in the `Cooling` class):

```python
@kernel
def magtrap(self):
    # This needs to see the CURRENT value of i_magtrap!
    self.inner_coil.set_current(self.params.i_magtrap)
```

Inside `inner_coil.set_current()`:

```python
@kernel
def set_current(self, current):
    # Convert current to DAC voltage using calibration
    v = current / self.params.slope_current_per_vdac  # ← Uses params! 
    self.i_control_dac.set(v)  # ← Uses the real DAC channel! 
```

**If `inner_coil` had its own separate `params` object**, it would never see the updated `i_magtrap` value, and every shot would use the same current! 

---

## Summary

| Concept | Purpose |
|---------|---------|
| **Placeholder objects** | Enable VSCode autocomplete and syntax highlighting in base classes |
| **`prepare_devices()`** | Replaces placeholders with real, connected objects |
| **Passing shared references** | Ensures all components see the same params and control the same hardware |
| **Default arguments** | Provide placeholders but should be overridden with real objects |

### The Golden Rule

> **When instantiating a device controller class, always pass the shared `params`, `dac`, `ttl`, `dds`, and `core` objects explicitly.**

This ensures that:
1. Parameter updates during scans are visible to all components
2. Device controllers actually control the correct hardware channels
3. The experiment behaves as a unified system, not isolated components