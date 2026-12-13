# Device configuration reference (DDS / DAC / TTL)

The exact "assign" signatures for declaring channels. **Wiring info (card index, channel, AOM order) cannot be checked by software; a wrong value silently controls the wrong thing.**

Companions: [Adding new hardware](Adding-new-hardware) (how-to), [Device Frames](Device-Frames) (concept), [Unit conventions](Unit-conventions-and-parameter-naming). Everything here is SI (Hz, V, s).

## Where things live

Each device type has an `*_id.py` file in `kexp/config/` with a frame class (`dds_frame`, `dac_frame`, `ttl_frame`, ...). You declare channels in the frame's `__init__` by calling its assign method. The assign methods are defined on the base frames in `waxx/config/`. The frames are instantiated in `kexp/base/devices.py` and become `self.dds`, `self.dac`, `self.ttl`.

## DDS channels: `dds_assign`

Defined on the base `dds_frame` in `waxx/config/dds_id.py`; you call it inside `dds_frame.__init__` in `kexp/config/dds_id.py`:

```python
def dds_assign(self, uru, ch,
               default_freq=dv, default_detuning=dv, default_amp=dv,
               ao_order=0, double_pass=True, transition='None',
               dac_ch_vpd=-1) -> DDS
```

| Argument | Meaning |
|---|---|
| `uru` | Urukul card index (0-indexed) |
| `ch` | Channel on that Urukul, 0 (top) to 3 (bottom) |
| `default_freq` | Frequency in **Hz** the channel turns on to (`default_freq`, not `default_frequency`) |
| `default_detuning` | Alternative to `default_freq`: detuning in linewidths from `transition`. Needs `ao_order` and `transition` |
| `default_amp` | Amplitude, 0.0 to 1.0 of full scale |
| `ao_order` | Diffraction order the AOM is coupled on (`+1`, `-1`; default 0 = unset). Needed for detuning/frequency conversion |
| `double_pass` | AOM in double pass (changes the frequency-to-detuning factor). Default `True` |
| `transition` | Atomic transition the detunings refer to: `'D1'`, `'D2'` or `'None'` (default) |
| `dac_ch_vpd` | If RF power is set by an analog voltage (VVA = voltage-variable attenuator, or a PID setpoint) instead of DDS amplitude, the DAC channel number (default -1 = none). Best taken from a named channel, e.g. `self._dac_frame.my_dac.ch` |

```python
self.my_dds = self.dds_assign(1, 3, default_freq=80.e6, default_amp=0.3, ao_order=-1)
```

Returns a `waxx.control.artiq.DDS`; methods are in [DDS Objects](_DDS-Objects). After adding a channel the Monitor needs a restart so its JSON keys match ([Monitor](Real-Time-Device-Control-(Monitor))).

## DAC (Zotino) channels: `assign_dac_ch`

Zotino is ARTIQ's 32-channel analog-output card. Defined in `waxx/config/dac_id.py`, called in `dac_frame.__init__` in `kexp/config/dac_id.py`:

```python
def assign_dac_ch(self, ch, v=0., max_v=9.99) -> DAC_CH
```

| Argument | Meaning |
|---|---|
| `ch` | DAC channel number. A channel listed in `FORBIDDEN_CH` (in the `*_id.py` file; the list is empty today) raises `ValueError`. Unassigned channels still appear in Device Control as `zotino0_chN` |
| `v` | Default output voltage |
| `max_v` | Safety clamp: the channel is never driven above this (default 9.99 V). Set it to protect whatever the channel drives |

```python
self.my_dac = self.assign_dac_ch(5, v=0., max_v=5.0)
```

## TTL channels: `assign_ttl_out` / `assign_ttl_in`

Defined in `waxx/config/ttl_id.py`, called in `ttl_frame.__init__` in `kexp/config/ttl_id.py`:

```python
def assign_ttl_out(self, ch) -> TTL_OUT
def assign_ttl_in(self, ch) -> TTL_IN
```

TTLs are digital lines: ~0 V low, ~3.3-4.4 V high. Each group of four channels is fixed as input or output in hardware; the LED by the group is **green for output, red for input**.

- `ch` is the TTL channel number. Count down from the top-left of the card (e.g. the Shuttler crate's top-left TTL is the `line_trigger` input, 40; the next column starts eight higher). `assign_ttl_out` returns a `TTL_OUT` (`.on()`, `.off()`, `.pulse(t)`), `assign_ttl_in` a `TTL_IN`.
- The device database `kexp/util/db/device_db.py` is the source of truth for channel-to-hardware mapping.

```python
self.my_ttl     = self.assign_ttl_out(12)
self.my_trigger = self.assign_ttl_in(40)
```

> 📷 **Screenshot needed:** photo of an ARTIQ TTL (digital I/O) card front panel with the channel numbers and the group-of-four LEDs labelled (green = output, red = input), and the Shuttler crate's top-left `line_trigger` input marked.
> Save as `images/device-config-ttl-front-panel.png` and replace this box with `![TTL card front panel with channel numbering](images/device-config-ttl-front-panel.png)`.

## Adding a channel (short version)

- [ ] Open the right `kexp/config/*_id.py`.
- [ ] Add an assign line in the frame's `__init__`, keeping entries ordered by card/channel.
- [ ] Choose a clear attribute name: it is how you call the device (`self.dds.my_dds`, `self.ttl.my_ttl`).
- [ ] Double-check the wiring (card, channel, AOM order).

Full walkthrough (AOMs, VVA/PID power control, cameras, LAN devices): [Adding new hardware](Adding-new-hardware).
