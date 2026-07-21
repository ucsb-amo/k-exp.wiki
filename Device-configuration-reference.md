# Device configuration reference (DDS / DAC / TTL)

This is the reference companion to [Adding new hardware](https://github.com/ucsb-amo/k-exp/wiki/Adding-new-hardware) (the how-to/tutorial) and [Device Frames](https://github.com/ucsb-amo/k-exp/wiki/Device-Frames) (the concept). It collects the exact "assign" signatures you use to declare channels.

**Where these live:** each device type has an `*_id.py` file in `kexp/config/` defining a *frame* class (`dds_frame`, `dac_frame`, `ttl_frame`, …). You declare channels inside the frame's `__init__` by calling its assign method. The `assign` methods themselves are defined on the base frames in `waxx/config/`, but our channel assignments live in `kexp/config/`. The frames get instantiated in `kexp/base/devices.py` and become `self.dds`, `self.dac`, `self.ttl` on the experiment.

Everything below uses **SI units** (Hz, V, s). See [Unit conventions](https://github.com/ucsb-amo/k-exp/wiki/Unit-conventions-and-parameter-naming).

---

## DDS channels — `dds_assign`

In `kexp/config/dds_id.py`, inside `dds_frame.__init__`:

```python
def dds_assign(self, uru, ch,
               default_freq=dv, default_detuning=dv, default_amp=dv,
               ao_order=0, double_pass=True, transition='None',
               dac_ch_vpd=-1) -> DDS
```

| Argument | Meaning |
|---|---|
| `uru` | Urukul card index (0-indexed). |
| `ch` | Channel on that Urukul, 0 (top) to 3 (bottom). |
| `default_freq` | Frequency in **Hz** the channel turns on to. (Note: `default_freq`, not `default_frequency`.) |
| `default_detuning` | Alternative to `default_freq`: a detuning (in linewidths) from `transition`. Requires `ao_order` and `transition` to be set. |
| `default_amp` | DDS amplitude, 0.0–1.0 (fraction of full scale). |
| `ao_order` | The diffraction order the AOM is coupled on (e.g. `+1`, `-1`). Needed for detuning ↔ frequency conversion. |
| `double_pass` | Whether the AOM is in a double-pass (affects the frequency→detuning factor). |
| `transition` | Which atomic transition detunings are referenced to. |
| `dac_ch_vpd` | If the RF power is controlled by an analog voltage (VVA/PID) instead of DDS amplitude, set this to the DAC channel number. Best sourced from a named DAC channel, e.g. `self._dac_frame.my_dac.ch`. |

Example:

```python
self.my_dds = self.dds_assign(1, 3,
                              default_freq=80.e6,
                              default_amp=0.3,
                              ao_order=-1)
```

The returned object is a `waxx.control.artiq.DDS` (see [DDS Objects](https://github.com/ucsb-amo/k-exp/wiki/_DDS-Objects) for its methods: `set_dds`, `set_dds_gamma`, `on`/`off`, …).

---

## DAC (Zotino) channels — `assign_dac_ch`

In `kexp/config/dac_id.py`, inside `dac_frame.__init__`:

```python
def assign_dac_ch(self, ch, v=0., max_v=9.99) -> DAC_CH
```

| Argument | Meaning |
|---|---|
| `ch` | DAC channel number. Some channels are reserved (`FORBIDDEN_CH`) and will raise if you try to use them. |
| `v` | Default output voltage. |
| `max_v` | Safety clamp — the channel will not be driven above this (defaults to 9.99 V). Set this to protect whatever the channel drives. |

Example:

```python
self.my_dac = self.assign_dac_ch(5, v=0., max_v=5.0)
```

Returns a `waxx.control.artiq.DAC_CH`. Use the `max_v` clamp deliberately: it's the guardrail that keeps a scan or a typo from sending 10 V into something that shouldn't see it.

---

## TTL channels — `assign_ttl_out` / `assign_ttl_in`

In `kexp/config/ttl_id.py`, inside `ttl_frame.__init__`:

```python
def assign_ttl_out(self, ch) -> TTL_OUT
def assign_ttl_in(self,  ch) -> TTL_IN
```

TTLs are digital lines: ~0 V low, ~3.3–4.4 V high. Whether a bank of four channels is input or output is fixed in hardware — the LED by each group of four is **green for output, red for input**.

| Argument | Meaning |
|---|---|
| `ch` | TTL channel number. |

Figuring out the channel number: work down from the top-left of the relevant card. (For example, the top-left TTL of the Shuttler crate is the `line_trigger` input, number 40; the next column starts eight higher.) The device database (`kexp/util/db/device_db.py`) is the source of truth for how channels map to hardware.

Example:

```python
self.my_ttl      = self.assign_ttl_out(12)
self.my_trigger  = self.assign_ttl_in(40)
```

---

## Adding a channel — the short version

1. Open the right `kexp/config/*_id.py`.
2. Add an assign line in the frame's `__init__`, keeping entries ordered (by card/channel).
3. Pick a clear attribute name — it's how you'll call the device (`self.dds.my_dds`, `self.ttl.my_ttl`, …), and autocomplete will surface it.
4. Get the physical wiring info right (card index, channel, AOM order): the software can't check it, so a wrong `ao_order` or `ch` means silently controlling the wrong thing.

For the full walkthrough (AOMs, VVA/PID power control, cameras, LAN devices), see [Adding new hardware](https://github.com/ucsb-amo/k-exp/wiki/Adding-new-hardware).
