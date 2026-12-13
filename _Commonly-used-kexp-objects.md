# Commonly used kexp objects

Attributes every experiment has after `Base.__init__`, with fixed names so analysis code and copied experiments work. Details: [Base experiment parent class](Base-experiment-parent-class).

| Attribute | What it is |
|---|---|
| `params` (short: `p`) | `ExptParams` object ([source](https://github.com/ucsb-amo/k-exp/blob/main/kexp/config/expt_params.py)). Add other variables on the fly as attributes |
| `camera_params` | Like `ExptParams`, but for the camera (chosen by `camera_select`, from `kexp/config/camera_id.py`) |
| `camera` | `BaslerUSB` or `AndorEMCCD` instance |
| `core` | The ARTIQ core device (the kernel processor) |
| `dds`, `dac`, `ttl`, `shuttler` | Device frames: DDS = RF source channels, DAC = analog outputs, TTL = digital lines ([Device frames](Device-Frames)) |
| `sampler` | The analog-input card (Sampler); `sampler.data` holds its readings |
| `data` | The `DataVault`: per-shot data containers ([DataVault](DataVault---Saving-experiment-data)) |
| `tweezer` | All devices that control the tweezers, with helper methods |
| `lightsheet` | Same, for the light sheet |
| `inner_coil` | Inner coil, including the H-bridge |
| `outer_coil` | Outer coil |
| `rf` | For now just the Urukul that is frequency-doubled to feed the big RF amp to the antenna |
| `raman` | `RamanBeamsPID`: the two Raman beam AOMs with power-PID control |
| `raman_nf` | `RamanBeamPair`: Raman beam AOMs with fast frequency updates ([Fast DDS](Fast-DDS-freuqency-updates-‐‐-pre‐staged-register-writes)) |
