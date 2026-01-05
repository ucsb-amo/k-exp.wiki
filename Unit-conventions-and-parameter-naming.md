# Unit Conventions and Parameter Naming

## The Golden Rule: Always SI Units

**All parameters in the codebase use SI base units. ** There are no exceptions. 

| Quantity | SI Unit | Example Value |
|----------|---------|---------------|
| Time | seconds (s) | `t_mot_load = 2.0` (2 seconds) |
| Frequency | hertz (Hz) | `frequency_imaging = 100.e6` (100 MHz) |
| Voltage | volts (V) | `v_pd_tweezer = 0.5` (0.5 V) |
| Current | amperes (A) | `i_magtrap = 150.0` (150 A) |
| Length | meters (m) | `waist = 50.e-6` (50 μm) |
| Power | watts (W) | `power_tweezer = 2.0` (2 W) |

---

## Why This Matters:  A Cautionary Tale

Consider this innocent-looking bug: 

```python
# WRONG:  Developer thinking in microseconds
delay(100)  # Intended:  100 μs, Actual: 100 seconds

# CORRECT: Always use SI
delay(100.e-6)  # 100 μs = 100 × 10⁻⁶ s
```

The first line will hang your experiment for nearly two minutes instead of 100 microseconds.  ARTIQ's `delay()` function expects seconds, and so does every other function in our codebase. 

Another common mistake:

```python
# WRONG:  Developer thinking in MHz
self. dds. imaging.set_dds(frequency=110)  # Sets to 110 Hz, not 110 MHz! 

# CORRECT:  Always use SI
self.dds.imaging.set_dds(frequency=110.e6)  # 110 MHz
```

**By enforcing SI units everywhere, we eliminate an entire class of bugs.**

---

## Parameter Naming Conventions

We use consistent prefixes to indicate the physical quantity a parameter represents:

### Time:  `t_`

All timing parameters are prefixed with `t_` and specified in **seconds**.

```python
t_mot_load = 3.0           # 3 seconds
t_tof = 20.e-3             # 20 ms time-of-flight
t_imaging_pulse = 10.e-6   # 10 μs imaging pulse
t_magtrap_ramp = 50.e-3    # 50 ms ramp duration
t_tweezer_hold = 100.e-3   # 100 ms hold time
```

### Frequency: `frequency_` or `f_`

Frequencies are in **hertz (Hz)**.

```python
frequency_imaging = 100.e6           # 100 MHz
frequency_raman_transition = 461.7e6 # 461.7 MHz
f_tweezer_aod = 75.e6                # 75 MHz
```

### Detuning: `detune_`

Detunings are in units of the **atomic transition linewidth**, typically relative to an atomic transition. Negative values indicate red-detuning (below resonance). For D1 and D2 transitions, a linewidth is about 6 MHz (in non-angular frequency).

```python
detune_d2_c_mot = -15.       # -15 Gamma (red-detuned)
detune_d2_r_mot = -5.        # -5 Gamma
detune_gm = -50.             # -50 Gamma gray molasses detuning
detune_imaging = 0.0         # On resonance
```

### Voltage: `v_`

Voltages are in **volts (V)**.

```python
v_pd_tweezer = 0.5             # 0.5 V photodiode setpoint
v_zshim_current = 2.3          # 2.3 V to shim coil driver
v_pd_lightsheet = 1.2          # 1.2 V
v_dac_max = 10.0               # 10 V DAC maximum
```

### Current: `i_`

Currents are in **amperes (A)**.

```python
i_magtrap = 150.0              # 150 A
i_outer_coil = 200.0           # 200 A
i_shim_x = 0.5                 # 0.5 A
```

### Amplitude: `amp_`

DDS amplitudes are **dimensionless fractions** from 0.0 to 1.0 (representing fraction of full-scale output).

```python
amp_d2_c_mot = 0.3             # 30% of full scale
amp_imaging = 0.1              # 10% of full scale
amp_raman = 0.5                # 50% of full scale
```

### Power Fraction: `fraction_`

When specifying a fraction of total power, use `fraction_` prefix.  Values are **dimensionless** from 0.0 to 1.0.

```python
fraction_power_raman = 0.5     # 50% of power in each Raman beam
fraction_tweezer_arm1 = 0.6    # 60% of power in arm 1
```

### Count/Integer: `n_` or `N_`

Integer counts use `n_` (lowercase) or `N_` (uppercase) prefix.

```python
N_repeats = 5                  # 5 repetitions per xvar value
N_shots = 100                  # 100 total shots
N_img = 300                    # 300 total images (3 per shot × 100 shots)
n_tweezer = 2                  # 2 tweezers
N_pwa_per_shot = 1             # 1 probe-with-atoms image per shot
```

### Index: `idx_`

Array indices use `idx_` prefix.

```python
idx_pwa = 0                    # Index of PWA image in sequence
idx_tweezer = 1                # Which tweezer (0-indexed)
```

---

## Summary Table

| Prefix | Quantity | Unit | Example |
|--------|----------|------|---------|
| `t_` | Time | seconds (s) | `t_mot_load = 2.0` |
| `frequency_`, `f_` | Frequency | hertz (Hz) | `frequency_imaging = 100.e6` |
| `detune_` | Detuning | hertz (Hz) | `detune_d2_c_mot = -15.e6` |
| `v_` | Voltage | volts (V) | `v_pd_tweezer = 0.5` |
| `i_` | Current | amperes (A) | `i_magtrap = 150.0` |
| `amp_` | DDS Amplitude | dimensionless [0,1] | `amp_imaging = 0.1` |
| `fraction_` | Power/other fraction | dimensionless [0,1] | `fraction_power_raman = 0.5` |
| `N_`, `n_` | Count/Integer | dimensionless | `N_repeats = 5` |
| `idx_` | Index | dimensionless | `idx_pwa = 0` |

---

## Automatic Unit Detection for Plot Labels

Jing-Wei has implemented automatic unit detection in the analysis code to generate human-readable axis labels. The system parses parameter names and applies appropriate unit prefixes for readability.

### How It Works

When generating plot axes, the analysis code: 

1. **Parses the parameter prefix** to determine the quantity type
2. **Detects the magnitude** of the values
3. **Applies an appropriate SI prefix** (μ, m, k, M, etc.)
4. **Generates a formatted label**

```python
# Example:  scanning t_tof from 1 ms to 20 ms
self.xvar('t_tof', np.linspace(1. e-3, 20.e-3, 10))

# The stored values are in SI (seconds):
# [0.001, 0.00311, 0.00522, .. ., 0.02]

# But the auto-generated plot label shows:
# "t_tof (ms)"
# With axis values: [1, 3. 11, 5.22, ..., 20]
```

### Supported Prefixes

| Prefix | Factor | Example |
|--------|--------|---------|
| μ (micro) | 10⁻⁶ | `t_imaging_pulse (μs)` |
| m (milli) | 10⁻³ | `t_tof (ms)` |
| (none) | 10⁰ | `t_mot_load (s)` |
| k (kilo) | 10³ | `frequency_beat (kHz)` |
| M (mega) | 10⁶ | `frequency_imaging (MHz)` |
| G (giga) | 10⁹ | `frequency_optical (GHz)` |

### Example Output

```python
# In your experiment:
self.xvar('detune_imaging', np.linspace(-10.e6, 10.e6, 21))

# Auto-generated plot: 
#
#  Atom Number vs detune_imaging (MHz)
#  │
#  │    ●
#  │   ● ●
#  │  ●   ●
#  │ ●     ●
#  └──────────────────────
#   -10  -5   0   5   10
```

The values are stored as `-10000000. 0` to `10000000.0` Hz, but displayed as `-10` to `10` MHz. 

---

## Best Practices

### Always Write Out Scientific Notation

Use explicit scientific notation to make units clear:

```python
# GOOD:  Clear and unambiguous
t_pulse = 100.e-6      # Obviously 100 μs
f_aom = 80.e6          # Obviously 80 MHz
v_setpoint = 2.5       # Obviously 2.5 V (no scaling needed)

# BAD: Ambiguous and error-prone
t_pulse = 0.0001       # Is this 100 μs or 0.1 ms?  Hard to read
f_aom = 80000000       # Hard to count zeros
```

### Use Comments for Clarity When Needed

For unusual values or critical parameters, add a comment: 

```python
t_raman_pi = 12.7e-6   # 12.7 μs π-pulse (calibrated 2024-01-15)
i_feshbach = 193.2     # 193.2 A → 560 G (near resonance)
```

### Use ARTIQ Unit Helpers Sparingly

ARTIQ provides unit helpers like `us`, `ms`, `MHz`, but we generally avoid them in parameter definitions to maintain consistency: 

```python
# We avoid this style in ExptParams:
from artiq.experiment import us, MHz
t_pulse = 100 * us     # Works but inconsistent with our convention

# We prefer this style: 
t_pulse = 100.e-6      # Pure SI, no imports needed
```

However, the ARTIQ unit helpers can be useful in kernel code for readability:

```python
@kernel
def pulse_sequence(self):
    delay(100 * us)           # Readable in context
    delay(self.p.t_pulse)     # Parameter is already in SI
```

---

## Common Pitfalls

### Pitfall 1: Forgetting the `e`

```python
# WRONG: Missing 'e' makes this 10006 Hz, not 100.06 MHz
frequency = 100.06        # Probably meant 100.06e6

# CORRECT
frequency = 100.06e6      # 100.06 MHz
```

### Pitfall 2: Wrong Sign Convention for Detuning

```python
# Convention: Negative = red-detuned (below resonance)
detune_mot = -2.       # Red-detuned by 2*Gamma  (correct for MOT)
detune_mot = 2.        # Blue-detuned!  Atoms will be pushed away
```

### Pitfall 3: Confusing Amplitude and Power

```python
# DDS amplitude is NOT power! 
# Power ∝ amplitude²

amp_half_power = 0.707    # √0.5 ≈ 0.707 gives half power
amp_half_power = 0.5      # This gives 25% power, not 50%! 
```

### Pitfall 4: Using `int` Instead of `float` for Times

```python
# WRONG: Integer division in Python 3 still requires care
t_step = 1/10             # = 0.1, but risky with integer-like values

# BETTER:  Explicit float
t_step = 0.1              # Unambiguous
t_step = 100.e-3          # Even clearer:  100 ms
```

---

## Summary

1. **Always use SI base units** — seconds, hertz, volts, amperes, meters, watts
2. **Use consistent prefixes** — `t_`, `frequency_`, `detune_`, `v_`, `i_`, `amp_`, `N_`
3. **Write scientific notation explicitly** — `100.e-6` not `0.0001`
4. **Automatic plot labeling** parses prefixes and scales values for readability
5. **Double-check units** when copying code or values from external sources

Following these conventions eliminates unit confusion bugs and enables automatic, human-readable plot generation throughout the analysis pipeline. 