# Raman Beam Fast Frequency Update (FFU) System

The FFU system in `RamanBeamPair` minimizes SPI bus transactions when updating both DDS frequencies on the hot path (e.g., inside a tight scan loop).

---

## AD9910 Profile Configuration for Fast Updates

Before the fast update loop begins, `_configure_ffua_profile` (called by `set_up_fast_frequency_update`) reconfigures each AD9910 so that **only the FTW register needs to be written** to change frequency — no amplitude or phase data needs to accompany it.

This is achieved through three cooperating settings:

**1. RAM mode sourcing POW (`ram_enable=1`, `RAM_DEST_POW`)**
The AD9910 is placed in RAM playback mode, but the RAM is loaded with a single entry containing only the phase offset word (POW) for that channel:

```python
ram_word = int32((self.dds._pow << 16))  # ASF bits ignored in RAM_DEST_POW mode
```

With `RAM_MODE_DIRECTSWITCH` and a single-entry RAM, the phase is permanently fixed at the pre-programmed POW value. The DDS reads phase from RAM and frequency from the FTW register — these two sources are independent, so writing only the FTW register is sufficient to change frequency without disturbing phase.

**2. OSK enable (`osk_enable=1`) with ASF profile disabled (`asf_profile_enable=0`)**
`osk_enable=1` routes amplitude control through the Output Shift Keying (OSK) / ASF register path. `asf_profile_enable=0` prevents the profile RAM from overwriting the ASF. Together, amplitude is locked to the value in the ASF register (set once via `set_mu`) and is not affected by subsequent FTW writes.

**3. Net result**
The three sources are decoupled:

| Parameter | Source during fast updates |
|---|---|
| Frequency | FTW register (written each pulse) |
| Phase | RAM (single fixed POW entry, never rewritten) |
| Amplitude | ASF register (set once, never rewritten) |

This is why the hot path can update frequency with a single 32-bit write rather than a full profile update.

**4. Profile used**
The RAM profile is written into `urukul.DEFAULT_PROFILE` (profile 7). Since all AD9910s on a Urukul card share the same profile select pins (F0/F1/F2) driven by the CPLD, all chips on the card simultaneously track the same active profile number. However, the other channels are unaffected in practice: their `ram_enable=0` (they remain in single-tone mode), so the profile RAM configuration is irrelevant to them regardless of which profile number is selected.

---

## Effect on Other AD9910 Chips on the Same Urukul CPLD

Three resources are shared across all four AD9910s on a Urukul v1.5 card:

**SPI writes (CFR1, CFR2, RAM, set_mu) — chip-select gated, safe.**
All register writes are addressed via chip select. The other channels on the CPLD are not touched.

**Profile select lines (F0/F1/F2) — shared, benign.**
Profile selection is board-wide. As noted above, this has no effect on channels still in single-tone mode (`ram_enable=0`).

**`io_update` — shared, conditionally relevant.**
The io_update line is driven by the CPLD and pulses all four AD9910s simultaneously. In normal operation this is benign: if the other channels have not had their staging registers modified, the latch is a no-op. The one case where a shared io_update has a real effect is if another channel has `phase_autoclear=1` set in CFR1 — in that configuration, each io_update resets the phase accumulator to zero, producing a phase discontinuity. In ARTIQ, `phase_autoclear=1` is set automatically when a DDS channel is programmed in `PHASE_MODE_ABSOLUTE` or `PHASE_MODE_TRACKING` mode (i.e., anything other than `PHASE_MODE_CONTINUOUS`). A channel in continuous phase mode (`phase_autoclear=0`) is unaffected by the shared io_update pulses from the Raman FFU system.

---

## The Two Modes

**Safe mode (`stage_ffu`):** Each `set_frequency_fast` call writes the full SPI transaction: address byte → config → data → io_update.

**Aggressive mode (`stage_ffua`):** Pre-writes the FTW register address and SPI config words *in slack* (during dead time between pulses). The hot path then only writes the 32-bit data word — the shortest possible transaction.

---

## The Staging Mechanism

Each SPI transaction is split into two phases:

1. **Stage (in slack):** write address + config words → sets up the SPI bus to be ready
2. **Consume (hot path):** write only the data word → minimum latency

### `stage_ffu` (safe)
Pre-writes only the 8-bit SPI config header for both DDS channels. Sets `_fast_freq_stage_valid = 1`.

### `stage_ffua` (aggressive)
For each DDS, pre-writes three things in advance:

```
config(8-bit) → address byte (FTW register = 0x07 << 24) → config(32-bit, SPI_END)
```

The SPI bus is now pointed at the FTW register and configured to accept 32 bits. Sets:
- `_fast_freq_addr_pending0/1 = 1` — address pre-written for each DDS
- `_aggressive_config_pending0/1 = 1` — 32-bit config also pre-written
- `_fast_freq_pending_token = current event token`

#### Guard Against Double-Staging
In `stage_ffua`, calling it twice before a consume is a no-op:

```python
if self._fast_freq_addr_pending0 == 1 or self._fast_freq_addr_pending1 == 1:
    return  # already staged, skip
```

In `stage_ffu`, a double-call instead *invalidates* state (a second header write would corrupt the bus state).

---

## The Token System

Tokens prevent a stale pre-stage from being consumed after the state has been invalidated.

| Field | Role |
|---|---|
| `_fast_freq_event_token` | Generation counter — increments every time state is invalidated |
| `_fast_freq_pending_token` | Set to `event_token` at stage time |

Before consuming in `set_frequency_fast`:

```python
token_ok = self._fast_freq_pending_token == self._fast_freq_event_token
```

If `set()` is called between a stage and a consume (which calls `_invalidate_fast_frequency_update_state`, incrementing `event_token`), the tokens won't match and the aggressive path is skipped safely.

---

## `set_frequency_fast` Hot Path Logic

The method decides which path to take:

```python
use_aggressive = (
    aggressive_enabled == 1         AND
    addr_pending0 == 1              AND
    addr_pending1 == 1              AND
    config_pending0 == 1            AND
    config_pending1 == 1            AND
    pending_token == event_token        # stage is still valid
)
```

**Aggressive path:** writes only `bus.write(ftw0)` and `bus.write(ftw1)` in parallel, then io_update.

**Safe fallback:**
- If there's a stale pending address, invalidate first (prevents SPI corruption)
- If stage isn't valid, call `stage_ffu()` to write headers now
- Then write full address + config + data for both channels in parallel

After either path, `reset_fast_frequency_update_stage()` clears all pending flags (but does **not** increment `event_token` — the current generation is still valid, just unstaged).

---

## Typical Usage Pattern

```python
# Setup — configures RAM/OSK profile on AD9910 and performs the first stage
self.set_up_fast_frequency_update(aggressive_mode=1)

# In the scan loop:
self.stage_ffua()              # pre-write address in slack
self.set_frequency_fast(f)    # hot path: data only + io_update

# Teardown
self.clean_up_fast_frequency_update()
```

---

## `clean_up_fast_frequency_update`

Cleanup is required because `set_up_fast_frequency_update` places the AD9910 into **RAM mode** (`ram_enable=1`, `RAM_DEST_POW`, `osk_enable=1`). Cleanup reverses this back to normal single-tone operation.

The sequence:

1. **`_finish_pending_fast_frequency_update`** — if an address is still pre-staged but never consumed, completes the transaction by writing the current FTW data. This drains the SPI bus cleanly rather than leaving it in a half-written state. Guarded by the token check.
2. **`_invalidate_fast_frequency_update_state`** — increments `event_token`, clears all pending flags.
3. Resets `aggressive_enabled` and config-pending flags.
4. **`_restore_default_profile_mode`** — writes CFR1 to disable RAM mode (`ram_enable=0`) and re-enable normal single-tone profile operation, then pulses io_update.

---

## Flag Reference

| Flag | Set by | Cleared by | Meaning |
|---|---|---|---|
| `_fast_freq_stage_valid` | `stage_ffu` | `_invalidate_...`, `reset_...` | 8-bit header pre-written (safe mode) |
| `_fast_freq_addr_pending0/1` | `stage_ffua` | `reset_...`, `_invalidate_...` | FTW address pre-written for DDS 0/1 |
| `_aggressive_config_pending0/1` | `stage_ffua` | `reset_...`, `_invalidate_...` | 32-bit SPI config pre-written for DDS 0/1 |
| `_fast_freq_pending_token` | `stage_ffua` | `reset_...`, `_invalidate_...` | Generation at which stage was written |
| `_fast_freq_event_token` | `_invalidate_...` (increments) | Never reset | Current valid generation counter |
| `_fast_freq_aggressive_enabled` | `set_up_ffu`, `enable_aggressive_ffu` | `clean_up_ffu` | Aggressive mode on/off |