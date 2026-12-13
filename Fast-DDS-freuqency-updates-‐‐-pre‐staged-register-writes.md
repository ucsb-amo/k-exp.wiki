# Raman Beam Fast Frequency Update (FFU) System

`RamanBeamPair` can update both DDS frequencies with the fewest possible SPI bus writes, for tight scan loops. **Always pair `set_up_fast_frequency_update` with `clean_up_fast_frequency_update`; setup puts the AD9910 chips in RAM mode.**

Terms: AD9910 is the DDS chip (four per Urukul card); FTW = frequency tuning word register; POW = phase offset word; ASF = amplitude scale factor; SPI = the serial bus the Urukul CPLD uses to write chip registers.

Slack = idle time on the ARTIQ timeline before the next pulse, in which bus writes cost nothing. FFU = fast frequency update; `stage_ffua` / `stage_ffu` are its "aggressive" / "safe" staging calls. The methods belong to `RamanBeamPair` (`waxx/control/raman_beams.py`), so in an experiment they are called on `self.raman`; all are ARTIQ kernel methods.

## Usage

```python
# Setup (kernel): configures the AD9910 profile and does the first stage
self.raman.set_up_fast_frequency_update(aggressive_mode=1)   # default 0 = safe mode

# In the scan loop:
self.raman.stage_ffua()             # pre-write address in slack (dead time)
self.raman.set_frequency_fast(f)    # hot path: data word + io_update only

# Teardown
self.raman.clean_up_fast_frequency_update()
```

- `f` is the **two-photon transition frequency** in Hz (`frequency_transition`), not an AO frequency; the class splits it onto the two DDS.
- `set_frequency_fast(f, do_io_update=False)` skips the final `io_update`, for when you issue it yourself at a chosen time (`raman.io_update()` or `raman.io_update_and_phase_update(...)`).
- A working example: `kexp/experiments/HF_experiments/Hansel_and_Gretel/statistics_check.py`.
- Not covered here: `set_ao_mode(RAMAN_AO_SINGLE, frequency_reference)` with `prepare_direct_fast_path()` moves only one AO (one DDS written per update). Read their docstrings in `raman_beams.py` before using them.

## Two modes

| Mode | Stage call | Hot path writes |
|---|---|---|
| **Safe** | `stage_ffu` (pre-writes the 8-bit SPI header for both DDS) | Full transaction: address, config, data, io_update |
| **Aggressive** | `stage_ffua` (pre-writes FTW address and 32-bit config in slack) | Only the 32-bit data word, then io_update |

## Why only the FTW needs writing

`_configure_ffua_profile` (called by `set_up_fast_frequency_update`) decouples the three sources:

| Parameter | Source during fast updates |
|---|---|
| Frequency | FTW register, written each pulse |
| Phase | RAM, a single fixed POW entry, never rewritten (`ram_enable=1`, `RAM_DEST_POW`, `RAM_MODE_DIRECTSWITCH`) |
| Amplitude | ASF register, set once via `set_mu` (`osk_enable=1`, `asf_profile_enable=0`) |

The RAM profile goes in `urukul.DEFAULT_PROFILE` (profile 7).

## Effect on the other channels of the same Urukul

- **SPI writes:** chip-select gated; other channels untouched.
- **Profile select lines (F0/F1/F2):** shared across the card, but harmless because the other channels stay in single-tone mode (`ram_enable=0`).
- **`io_update`:** shared, pulses all four chips. Harmless unless another channel has `phase_autoclear=1` (ARTIQ sets it for any phase mode other than `PHASE_MODE_CONTINUOUS`); then each pulse resets that channel's phase. ⚠️ Channels in continuous phase mode are unaffected.

## How the staging works (for debugging)

**Stage / consume.** Each SPI transaction is split: the address and config words go out in slack (stage), and the hot path writes only the data (consume).

`stage_ffua` writes, per DDS: config (8-bit), then address byte (FTW register, `0x07 << 24`), then config (32-bit, `SPI_END`). It sets `_fast_freq_addr_pending0/1`, `_aggressive_config_pending0/1` and `_fast_freq_pending_token`.

**Double staging:** calling `stage_ffua` twice before a consume is a no-op. Calling `stage_ffu` twice *invalidates* state (a second header write would corrupt the bus).

**Tokens.** A stale stage must never be consumed.
- `_fast_freq_event_token` increments each time state is invalidated.
- `_fast_freq_pending_token` is set to the event token at stage time.
- If `set()` runs between a stage and a consume, it invalidates, the tokens differ, and the aggressive path is skipped.

**Path choice in `set_frequency_fast`.** Aggressive is used only if aggressive mode is on, both address-pending and both config-pending flags are set, and `pending_token == event_token`.
- Aggressive: writes `bus.write(ftw0)` and `bus.write(ftw1)` in parallel, then io_update.
- Safe fallback: if a stale pending address exists, invalidate first; if no stage is valid, call `stage_ffu()`; then write address, config and data for both channels in parallel.
- Either way `reset_fast_frequency_update_stage()` then clears the pending flags (without incrementing `event_token`).

## Cleanup

`clean_up_fast_frequency_update` reverses RAM mode:

1. `_finish_pending_fast_frequency_update`: if an address is staged but unconsumed, writes the current FTW to drain the bus (token-guarded).
2. `_invalidate_fast_frequency_update_state`: increments `event_token`, clears pending flags.
3. Resets `aggressive_enabled` and the config-pending flags.
4. `_restore_default_profile_mode`: writes CFR1 with `ram_enable=0` (normal single-tone), then pulses io_update.

## Flag reference

| Flag | Set by | Cleared by | Meaning |
|---|---|---|---|
| `_fast_freq_stage_valid` | `stage_ffu` | `_invalidate_...`, `reset_...` | 8-bit header pre-written (safe mode) |
| `_fast_freq_addr_pending0/1` | `stage_ffua` | `reset_...`, `_invalidate_...` | FTW address pre-written for DDS 0/1 |
| `_aggressive_config_pending0/1` | `stage_ffua` | `reset_...`, `_invalidate_...` | 32-bit SPI config pre-written |
| `_fast_freq_pending_token` | `stage_ffua` | `reset_...`, `_invalidate_...` | Generation at which the stage was written |
| `_fast_freq_event_token` | `_invalidate_...` (increments) | never reset | Current valid generation |
| `_fast_freq_aggressive_enabled` | `set_up_ffu`, `enable_aggressive_ffu` | `clean_up_ffu` | Aggressive mode on/off |
