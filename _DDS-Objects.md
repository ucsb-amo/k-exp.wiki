# DDS objects

A DDS (direct digital synthesizer) is an RF source channel on an Urukul board (ARTIQ's 4-channel RF card); most drive AOMs (acousto-optic modulators, which switch and shift a laser beam). Two classes wrap them: `DDS` (in `waxx`) is one channel, and `dds_frame` (in `kexp`) holds all of them. **A wrong `ao_order` or channel wiring in `dds_frame` fails silently, so get it right.**

## 1. `DDS` class

`waxx.control.artiq.DDS` ([source](https://github.com/ucsb-amo/wax/blob/main/waxx-src/waxx/control/artiq/DDS.py)). Do not construct it yourself; use `self.dds.<name>` in an experiment.

Attributes: `urukul_idx`, `ch`, `frequency` (Hz), `amplitude` (0 to 1), `v_pd` (the DAC voltage that sets the RF power, if the channel has one), `phase_offset`, `aom_order` (+1 or -1; set from the `ao_order` argument in `dds_frame`), `double_pass`, `transition` (`'D1'`, `'D2'` or `'None'`), `sw_state` (0 or 1), plus a few from the device database that are mostly unused.

| Method | What it does |
|---|---|
| `set_dds(frequency, amplitude, v_pd, phase, ...)` | Sets the channel and updates the attributes. An argument you leave out (default `-0.1`) keeps its stored value; only changed values are written. `init=True` forces a full write. ⚠️ It does **not** turn the channel on; call `on()` |
| `set_dds_gamma(delta, amplitude, ...)` | Sets the channel by detuning `delta`, in linewidths (Γ = 2π × 6 MHz) from the channel's `transition` |
| `on()` / `off()` | RF switch on/off. Also updates `sw_state`. On a channel with DAC power control, `off()` sets the DAC to 0 V (and remembers the setpoint) and `on()` restores it; pass `dac_update=False` to leave the DAC alone. ⚠️ Some RF leaks through the switch; to fully extinguish light also set the amplitude to zero |
| `set_sw(state)` | Sets the RF switch from `state` (1 on, 0 off); `-1` re-applies the stored `sw_state` |
| `detuning_to_frequency(linewidths)` | Returns the DDS setting for a detuning in linewidths. Needs `aom_order` (set by `dds_frame`) |
| `frequency_to_detuning(frequency)` | The inverse |

All of these are ARTIQ kernel methods (they run on the core device and take timeline time), except the two conversion functions, which also work on the host.

## 2. `dds_frame` class

`kexp.config.dds_id` ([source](https://github.com/ucsb-amo/k-exp/blob/main/kexp/config/dds_id.py)). A container with one `DDS` attribute per output (usually one per AO).

- It is where each DDS is tied to the variable name you use in experiments, and to its AOM order (`ao_order`: the diffraction order, +1 or -1, the AOM is coupled on; it sets the sign of detuning conversions).
- Edit its `__init__` whenever an AOM is installed, moved to another channel, or recoupled to a different order. Each line is `self.<name> = self.dds_assign(urukul, channel, ao_order=..., ...)`; all arguments are in the [Device configuration reference](Device-configuration-reference).
- It is instantiated in the `Devices` class (`kexp/base/devices.py`) as `self.dds`. Type `self.dds.` for autocomplete.
- `Base` inherits from `Devices`, so any experiment that calls `Base.__init__(self)` has every DDS by name (e.g. `self.dds.imaging.set_dds(frequency=100.e6, amplitude=0.2)` then `self.dds.imaging.on()`).

## 3. Adding a new DDS

See [Adding new hardware](Adding-new-hardware). Argument reference: [Device configuration reference](Device-configuration-reference). Controlling two DDS as one object (Raman beams, lightsheet): [Composite control classes](Composite-system-control-classes).
