# Monitor System: Real-Time Device Control Between Experiments

The Monitor lets you set DDS (RF source), TTL (digital line) and DAC (analog output) channels from a GUI while no experiment is running. **Every experiment must call `self.end(...)` in `analyze()`, or the GUI shows stale values and the monitor does not restart.**

Three pieces: the **Monitor** (a background ARTIQ experiment that applies changes; the GUIs call it **live control**), the **Monitor Server** (in the Server Dashboard; the only writer of the JSON state file) and the **Device Control GUI** (a panel in the Server and Client Dashboards; tabs DDS / DAC / TTL / Composite).

![Device Control, DDS tab](images/monitor-device-control-dds.png)

## 1. The status row (top of the panel)

| Item | Meaning |
|---|---|
| Pill **Live control ready** (green) | The Monitor is running and applies your edits. This is what you want. (**starting…**, amber: compiling, wait.) The text beside it ("for 1 h 42 min") is how long it has been in this state |
| Pill **Live control off** (amber) | Edits are **not** applied. A notice beside it says why, with a **Start** button |
| Pill **Live control on hold** / **paused** (blue) | A run has the machine. Normal, never an alarm; the run is named beside the pill |
| Pill **Monitor server unreachable** | The server does not answer. Click the pill to retry |
| Pill right-click | **Start / Restart / Stop live control…**; **Regenerate state file…** (every channel back to its default; keeps a backup) |
| **Connected devices** | Pills for the Tweezer AWG, APD stage and SLM (see Reference: connected devices) |
| **Log** | The *Device changes* window: every edit made from this GUI. Its **Server journal** button shows the server's record |

## 2. Everyday use

- [ ] **Type a value, press Enter.** It reaches the hardware in about 100 ms. With instant apply off, any edit (typing or the arrow buttons) is only staged: the field turns orange and **default** becomes **undo**. The DDS **On/Off** and TTL buttons act at once.
  - ⚠️ **Instant apply** sends every keystroke: typing `85.` sets 85.0 before `85.5`. The button at the right of the DDS (and DAC) step bar is **red and reads "turn off instant apply" when it is ON**; click it. Off is amber, "turn on instant apply".
- [ ] **Units:** dropdowns beside a DDS field switch MHz / detuning Γ (channels with a transition) and **Amp** / **V** (power-control voltage `v_pd`, channels that have one).
- [ ] **TTL buttons** toggle. Right-click one and choose **Pulse mode** to make it a pulse button (on, 0.3 s, off).
- [ ] **default** (DDS or DAC card) fills that card's default values and becomes **undo**. Press Enter to send; the Monitor then re-writes every parameter of that device.
- [ ] **Experiment code:** call `end()` in `analyze()`:

```python
def analyze(self):
    import os
    self.end(os.path.abspath(__file__))   # sends the end state, restarts the monitor
```

- [ ] **Pill not green?** Monitor off after an experiment: click **Start**. Green but the hardware ignores the GUI: right-click the pill, **Restart live control…**. **Stop live control…** frees the core for non-experiment use.
- [ ] **Before submitting a run:** ramp coils down from the Composite tab (or **Make safe…**); a run's `init_kernel` steps the supply setpoint to zero from its own cached 0 A.

## 3. Gotchas

- ⚠️ **Banner "The tabs may not match the hardware" (state untrusted):** a run took the core and has not reported its end state, or was killed (also after an aborted run, a killed process or Ctrl+C). Click **Run MOT Observe** to put the hardware in a known state, or **Trust state…** if you know the file is right. Hover the banner for the reason.

> 📷 **Screenshot needed:** Device Control panel (any tab) while the state is untrusted: the banner "The tabs may not match the hardware." with its **Run MOT Observe** and **Trust state…** buttons visible under the status row.
> Save as `images/monitor-untrusted-banner.png` and replace this box with `![Untrusted-state banner with Run MOT Observe and Trust state buttons](images/monitor-untrusted-banner.png)`.

- ⚠️ **After editing an `_id` file** (`dds_id.py`, `ttl_id.py`, `dac_id.py`) **or a composite op definition, restart the Monitor.** JSON keys must match the `_id` attribute names exactly (unmatched keys are skipped); the server refuses ops whose code changed.
- ⚠️ **Coils on:** after 30 min a watchdog warns, then ramps them down 2 min later unless you click **Keep on**.
- ⚠️ **Composite tab is only partly proven on hardware.** Go one device at a time and watch the measured-current chips.

## 4. If something's wrong

- **Monitor not applying changes:** check the pill is **Live control ready** (`MonitorClient().get_status()` gives `state_name`, `sub_state`, `reason`; see Reference: monitor state). Check JSON keys match the `_id` files. Check Monitor and server use the same state file (Reference: how the pieces fit).
- **Monitor not restarting after an experiment:** check `end()` is in `analyze()` and the server is running. `MonitorClient` raises `RuntimeError` when it cannot find the server's beacon within 3 s: check UDP 50099 in the firewall ([Network and Firewall Setup](Network-and-Firewall-Setup)). Then click **Start**.
- **GUI shows stale values:** run an experiment with `end()`, restart the Monitor if devices were added or removed, or restart the GUI.
- **Composite op refused ("signature") or "expired"/"lost":** see Reference: Composite tab.
- **Blue banner "Run N (...) started and has not ended: controls stay blocked":** a run announced itself and never ended. If it is dead (killed, compile error), click **Run is dead, unlock controls…** (recorded in the journal), or wait 120 s.

<details>
<summary><b>Reference: connected devices (Tweezer AWG, APD stage, SLM pills)</b></summary>

| Pill | What it is | Click for |
|---|---|---|
| **Tweezer AWG** | The monitor server's connection to the tweezer AWG card (Spectrum, a fast arbitrary-waveform card) | Grey/red: connect. Green: disconnect |
| **APD stage · in/out** | Piezo stage (PDXC) that puts a pickoff beamsplitter in front of the APD (avalanche photodiode): **in** = light to the APD, Andor camera blocked; **out** = Andor clear | **Move in** / **Move out** (**Check now** re-reads the position) |
| **SLM** | The SLM (spatial light modulator) server's hourly reinit | Next reinit time and last result, **Re-initialise SLM now…**, **Restart SLM server…**, **View SLM server log…**, **Launch spot finder** |

- ⚠️ **Tweezer AWG green:** notebooks that open `spcm.Card` directly find it in use. Disconnect it on the pill first.
- ⚠️ **APD stage:** a move is sent at once, with no question, even during a run, and can block that run's camera or APD.

</details>

<details>
<summary><b>Reference: how the pieces fit, JSON file and keys</b></summary>

```
GUI --TCP update--> Monitor Server --writes--> JSON state file (network share)
GUI <--UDP push---- Monitor Server <--get_version / poll-- Monitor experiment
```

| Piece | Where | Job |
|---|---|---|
| Monitor | `waxx.base.monitor.Monitor`, experiment `kexp/experiments/tools/monitor.py` | Checks the state version every 100 ms and writes changes to hardware |
| Monitor Server | `waxx.util.guis.monitor_server_headless` | Starts/stops the Monitor, sole JSON writer, pushes changes to GUIs |
| Device Control GUI | `waxx.util.guis.device_control_gui` | Sends edits to the server; never touches the file |

- The server bumps a **version** on every accepted change; the Monitor re-reads the file only when it moved.
- The Monitor finds the server by UDP beacon (port 50099); no IP is configured. See [Network and Firewall Setup](Network-and-Firewall-Setup).
- Server id is tied to the hardware (`"monitor:86"`, last octet of `core_addr`): two machines can share a subnet, and a second server for the same hardware refuses to start.
- Config is only the file path: `MONITOR_STATE_FILEPATH` in `kexp/config/ip.py`: `<DATA_DIR>/device_state_config_<hardware id>.json` (e.g. `..._86.json`), or `device_state_config.json` when the hardware id cannot be read (env var `db` unset). The server log shows `device state file: ...`; `no config path` in the GUI means the server started without one (unset env var or unmapped drive).

**JSON keys must match `_id` files.** The Monitor's kernels refer to devices by attribute names in `dds_id.py`, `ttl_id.py`, `dac_id.py` (`"d2_3d_c"`, not `"D2_3D_Cooler"`).

- Entries hold DDS: `frequency`, `amplitude`, `v_pd`, `urukul_idx`, `ch`, `sw_state`; TTL: `ch`, `ttl_state`; DAC: `ch`, `voltage`; plus `force_update_counter` (bumped when a send comes from a **default** button, so the Monitor re-sends that device's every parameter) and, for DDS with power control, `dac_ch_key`.
- On start, `Monitor.reconcile_state_file()` rebuilds the key set from the device frames (values kept, migrated by channel across a rename) and logs changes. If it still sees keys with no kernel, it asks the server for a restart.
- Manual regeneration (every channel back to its default): right-click the status pill, **Regenerate state file…** (the server keeps a backup), or run `kexp/util/guis/device_state_gui/generate_state_file.py`, or `regenerate_device_state_file.bat` in `kexp/_bat` (Start Menu shortcut **Regenerate State File** on kong).
- **Linked power (`v_pd`):** a DDS with `dac_ch_vpd` in `dds_id.py` is kept in sync with that DAC entry by the server, so both tabs agree.

</details>

<details>
<summary><b>Reference: monitor state and the Monitor panel (queue, hold, loops)</b></summary>

| `state_name` | `sub_state` | Meaning |
|---|---|---|
| `READY` | `running` | Loop is applying changes |
| `LOADING` | `starting` | Process up, compiling, not ready yet |
| `NOT_READY` | `never_started` | Server just came up. It does **not** auto-start (that would interrupt a running experiment) |
| `NOT_READY` | `stopped_on_request` | `stop` sent; stays off until `reset` or `run complete` |
| `NOT_READY` | `interrupted_by_run` | Another experiment took the core (expected) |
| `NOT_READY` | `exited` | Exited with code 0 |
| `NOT_READY` | `failed` | Non-zero exit (compile/import error, core unreachable); read the server log |
| `NOT_READY` | `preflight_failed` | Monitor experiment path unset or missing |

There is no "Reset" button in the GUIs now. **Start live control** (shown only while it is off) and **Restart live control…** both send the server's `reset` message, which kills any running Monitor and starts it again; **Stop live control…** sends `stop`. Use Start when the state stays `NOT_READY` after an experiment, Restart after changing Monitor code or when the Monitor is `READY` but the hardware ignores the GUI. Both are in the Device Control status-pill right-click menu; Start / Restart are also in the Monitor panel's **⋯** menu.

![Monitor panel: Live control ready bar, Loops, Start liveOD, Abort, Hold/Pause and the job table](images/kq-monitor-panel.png)

> 📷 **Screenshot needed:** Monitor panel in the Server Dashboard with the arrow left of "Live control ready" opened (the details: Live control, Device tabs, Run, Activity journal), ideally while the state is untrusted so the "may not match the hardware" line shows.
> Save as `images/monitor-panel-state-details.png` and replace this box with `![Monitor panel details](images/monitor-panel-state-details.png)`.

The dashboard **Monitor** panel shows one **bar**: a dot and a sentence (**Live control ready** / **starting…** / **off** / **paused: Run N**), the **arrow** at its left (opens the details: Live control state and reason, Device tabs trust, Run fence, Activity journal), **Loops**, **Start liveOD** (only while no liveOD runs) and **Abort** (liveOD's Abort, red while a run holds the machine). Below it are the run queue (filter, **Hold...**, **Pause**, job table). Full detail: [Run queue (kq) and the monitor server](Run-queue-(kq)-and-the-monitor-server).

- **Person hold** ("a person has the machine"): agents' queued jobs wait and run loops stop after their current run. Set by **Hold...**, `kq hold`, or a person's Reset in liveOD. It lapses by itself under the lab's rule (for a Reset in liveOD: an hour after the last person activity; `kq hold --never` never lapses; see [When a hold lapses](Run-queue-(kq)-and-the-monitor-server#when-a-hold-lapses)); an agent cannot release it unless a person told it to. Stored in `person_hold.json` (`~/.waxx/run_queue` on kong); an unreadable file makes the server start held.
- **Run loops** (e.g. TOF loop) are `yields` (default) or `holds`. A person's queued job stops any loop; an agent's job stops a yielding loop and waits behind a holding one. A start naming no category yields. See [Run queue: yields or holds](Run-queue-(kq)-and-the-monitor-server#run-loops-yields-or-holds).
- **Queue runs** do not restart the Monitor at their end; the server starts it when the queue empties.
- **Clean server restart:** `{"type": "server", "action": "restart", "by": ..., "owner": "person"}` (exit code 3, the dashboard supervisor restarts it). Refused in the first 12 s, while a job or loop run is in progress, or while the Monitor is starting. The dashboard's own Restart/Stop is a process-tree kill.

</details>

<details>
<summary><b>Reference: trusted state, aborted runs, run fence, pre-run check</b></summary>

`end()` sends the run's device values to the server (`replace_state`, state trusted again), then `run complete` starts the Monitor.

**Aborted runs** (liveOD **Abort**, an error in a shot, `raise_underflow=True`): `scan()` snapshots the kernel's channel values and sends them as `abort_state`, then re-raises. The state is **trusted** unless the exception came from a channel write itself (`RTIOUnderflow`, `RTIODestinationUnreachable`, `ValueError`), where it is saved but **untrusted**.

Still untrusted afterwards: an exception before `scan()` (e.g. in `init_kernel`), a liveOD reset during the camera wait, Ctrl+C, a killed process.

**Trust.** From the moment a run takes the core until its end state arrives, the server marks the state **untrusted**; every GUI tab shows a banner "The tabs may not match the hardware." (hover it for the reason). The banner is hidden while a run has the machine, because that run's end state settles it.

- Cleared by the next `replace_state`, a trusted `abort_state`, or **Trust state…** (you vouch; the server journals it with this PC's name).
- **Run MOT Observe** (button on the banner; its name comes from the first words of `mot_observe.py`'s docstring) runs `kexp/experiments/tools/mot_observe.py`: re-initialises and turns off every DDS, then sets the MOT with the inner coil on at `i_mot`. It takes the core, cutting off anything on it. If it fails or runs past 180 s, the state stays untrusted.
- Restarting the Monitor does **not** make state trusted; it writes nothing to hardware on start.
- While untrusted, coil ramps start from the Keysight's *measured* current and are refused with no reading younger than 5 s.

**Run fence.** `finish_prepare` tells the server a run is about to start (`run_pending`); composite ops are refused until the run takes the core, ends, or withdraws. A run that dies before taking the core withdraws itself at exit. While it stands, the GUI shows "Run N (...) started and has not ended: controls stay blocked until it ends." (only when the queue has no job in its slot; the queue watches its own jobs). For a run killed hard click **Run is dead, unlock controls…** on that banner (a confirm dialog, **Unlock the controls**; recorded in the journal) or wait 120 s. Unlock only if the run is really dead: if it is still going, a control sent now can cut it off half-way.

**Pre-run check.** `finish_prepare` prints `[device state] *** ... ***` warnings (e.g. a coil left at current) and stores the full report in the run's data as `device_state_at_start`. It warns, never refuses.

</details>

<details>
<summary><b>Reference: Device Control GUI details</b></summary>

- The GUI asks the server for the full state on start (`get_state`), sends each edit as an `update` delta, and applies UDP `state_update` pushes so several open GUIs stay in sync.
- **TTL Pulse mode:** sends 1, waits for the server ack, holds `TTL_PULSE_HOLD_S` (0.3 s), sends 0. The ack wait matters: rapid edits to one device coalesce last-wins, so back-to-back on/off would collapse to off. A channel already on ends the pulse off. No ack within 2 s: off is sent anyway. Choice stored per device in `QSettings` (org `waxx`, app `device_control_gui`).

![Device Control, DAC tab: one card per DAC channel (voltage and default); the instant-apply button here is off (amber)](images/monitor-device-control-dac.png)

![Device Control, TTL tab: one On/Off button per TTL line, green when on](images/monitor-device-control-ttl.png)

- **Journal:** every op, channel update, run start/end, trust change, scene and watchdog goes to `LOG_DIR/ops_journal/ops_journal_YYYY-MM-DD.jsonl`. View in the GUI: **Log** button (status row) > *Device changes* window > **Server journal**.

</details>

<details>
<summary><b>Reference: Composite tab (cards, connection pills, watchdogs, scenes)</b></summary>

![Device Control, Composite tab: grouped device cards and connected-device chips](images/monitor-composite-tab.png)

A composite device is something whose simplest action touches several channels. "Raman on" is two AO (acousto-optic modulator) frequencies, RF switches, a switch AO, a shutter and the OPX hand-off line; the card does it in one click by running the same class methods an experiment runs (`expt.raman.init(...)`, `expt.outer_coil.ramp_supply(...)`) inside the Monitor.

⚠️ Deliberately not on the cards: the Precilaser (lightsheet) and ALS (tweezer) lasers, and the Rydberg siglents. Cards only switch and servo the AOs downstream of them.

**Strip above every tab**
- **Hazard chips:** a coil above 1 A, or a coil the Keysight measures current in while the file says it is open. Click to show its card.
- **Make safe…** lists each hazardous device's safe op (coils: *Off (ramp down)*); ticked ones are sent.

> 📷 **Screenshot needed:** Composite tab with a coil above 1 A: the red hazard row (hazard chip plus **Make safe…**) and the open **Make safe** dialog with its tick boxes and the red **Make safe** button.
> Save as `images/monitor-make-safe-dialog.png` and replace this box with `![Hazard chip and Make safe dialog](images/monitor-make-safe-dialog.png)`.

- **Banners:** state untrusted, a run started and has not ended, interlock tripped or magnets disabled (read-only), watchdog about to act, hardware busy. "Live control off" is not a banner: it is the notice beside the status pill.

**Cards**
- Groups: **Probe light, Rydberg, Traps, Coils & fields, Cooling, Scenes**. All start collapsed to one line (title, state pill, and a quick button such as **Turn on**); click the title or the arrow to open. Ctrl+F or the **Search...** box filters cards.
- An edited field is **filled orange** and not overwritten by incoming state until an op using it *succeeds*. **Esc** reverts it. The mouse wheel only changes a focused field.
- Orange/red field *borders* are soft/hard limit findings. Refusals show on the card, not in a pop-up.
- Right-click an op button: **Copy as experiment code**. **⋯ → Copy 'adopt as ExptParams default' diff** puts the `expt_params.py` lines on the clipboard (writes nothing).
- Every op is journaled with this PC's name (there is no operator-name field).
- **↺** fills a field with its default (does not send). **Enter** in a field sends that row's first op.
- Dashed chips show **measured** values: Keysight output current (500 A at .78 = outer coil, 170 A at .77 = inner coil) and interlock state. Orange = off from commanded by more than the tolerance; `--` = no reading in 5 s. No laser is read.

**Connection pills** (status row, under **Connected devices**). One pill per host connection the *server* holds between runs: grey = not connected, purple = connecting, green = connected, red = failed. Click grey/red to connect, green to disconnect. Works with the Monitor stopped. The server holds one such connection, the **Tweezer AWG** (`kexp/config/monitor_connections.py`); the **APD stage** and **SLM** pills beside it are not server connections (Reference: connected devices).
- The server opens the card when the Monitor runs and closes it (within 3.5 s) when a run announces itself; the run opens it in `init_kernel`.
- After a run the card stays released until the Monitor runs again. A Monitor restart without a run leaves it open with its tones.
- A failed connect is not retried by itself: restart the Monitor or click the pill.
- Who holds the card: <http://192.168.1.83/status_page.php> (`0.0.0.0` = free).
- New connection: add `Connection(key, label, driver="module:factory", driver_kwargs={...})` to `MONITOR_CONNECTIONS`. The driver needs `open()`, `close() -> bool`, `is_open()`, `detail()` and a `COMMANDS` tuple.

**Watchdogs.** A device with `max_on_s` (coils: 30 min) shows **Arm watchdog**. At the deadline every GUI is warned; `WATCHDOG_GRACE_S` (2 min) later, without **Keep on**, the server sends the safe op itself, even with no GUI open. Nothing arms itself. The safe op carries no measurement, so it ramps from the DAC value (⚠️ possibly wrong while state is untrusted).

**Scenes** (a card) run several ops in order on the server: *Outer coil: hold a field, then ramp down*, *MOT: on for a while, then off*, *All probe and cooling light off*. The cleanup (`finally_`) always runs. Defined in `COMPOSITE_SCENES` in `kexp/config/composite_devices.py`; a scene needs a cleanup or a `leaves_on` note.

**How an op travels**

```
GUI click -> monitor server -> (poll, 10 Hz) -> Monitor experiment runs the op's kernel
GUI footer <- op_result (UDP) <- server <- op_done <- Monitor
```

- Definitions: `kexp/config/composite_devices.py`; vocabulary in `waxx/util/device_state/composite.py`. The Monitor compiles one kernel per op at start.
- **Signatures:** each op has a hash of its code and arguments; the server refuses an op whose hash differs from what the *running* Monitor registered (the definition changed: restart the Monitor).
- **Queue:** ops are accepted only while READY and with no run announced. One not taken within 3 s fails as *expired*; *lost* means the Monitor stopped mid-op. Either way the hardware may or may not have changed. "Done" means the events have played out.
- **Limits:** hard limits are refused by the GUI and re-checked by the Monitor. Soft limits are shown and asked about on send. Dangerous ops (**Snap off**) are red and always confirmed.
- **Failures do not kill the Monitor:** an RTIO underflow or `ValueError` is reported on the card; the hardware may be partly set.
- **State write-back:** after ops the Monitor writes changed channels back (`update_batch`), so the DDS/DAC/TTL tabs follow. Refused write-backs retry every 2 s.
- ⚠️ An op and a DDS/DAC/TTL-tab edit to the **same channel** within ~100 ms: whichever reaches the server last wins.

**What each device does**

| Device | Main controls | Notes |
|---|---|---|
| Imaging beam | On (beat ref, detuning + power, PID AO, axis shutter, switch AO) / Off | Axis x = Andor/APD, xy = xy Basler. Detuning refused below the beat lock's minimum offset |
| Raman beams | On / Off; Set f/p keeps each AO's on/off state | Warns if the 150 MHz AO is more than 10 MHz from centre (`RAMAN_AO_WINDOW`, span used so far, not a measured bandwidth) |
| Lightsheet | On / Off; setpoint Set / Ramp; painting | PID integrator hold (ttl 12), Clear integrator pulse |
| Tweezer | On / Off; PID1 and PID2 setpoints (Set / Ramp); High (PID1) / Low (PID2) servo; AWG trap table | **Apply traps** rewrites the tones through the server, then triggers them. AOD RF switch (ttl 13), PID1 integrator hold (ttl 11) |
| Rydberg 405 | On / Off; PID setpoint; switch AO amplitude | Intensity-PID clear line (ttl 56) is shared with the 980: clearing one clears both |
| Rydberg 980 | On / Off; PID setpoint | Same shared clear line |
| Outer coil | Ramp to I / **Off (ramp down)**; PID on / off; More: Discharge, Snap off (red) | **PID on** refused if already on, or if the overhead would exceed what the DAC can set (7 V ~ 356 A, i.e. above ~254 A). **PID off** refused if PID already off. Off ramps to 0 A over the ramp time, opens the IGBT, discharges; it does not call `igbt_magnet.off()` (which first ramps to `i_pid`) |
| Inner coil | Same, no PID; More: H-bridge Helmholtz / anti-Helmholtz (refused while on) | 17 A/V supply calibration (`kexp.calibrations.magnets`) |
| Shim coils | x/y/z voltages; presets MOT / GM / OP and Zero; z polarity (refused unless z shim is 0 V) | Asks above 3.5 V |
| MOT | On = `load_2D_mot(0)` + `mot(0, i_supply=I)` / **Off** = beams and push off, 2D coil 0 V, inner coil ramped down | On refused with the inner coil's PID on, H-bridge in Helmholtz, or coil more than 5 A above I. I is limited below 100 A |
| D1 gray molasses | On / Off; Set keeps switch state | Asks outside 0-15 Γ |

**Judgement-call constants** (all in `kexp/config/composite_devices.py`; no measurement behind them, change freely)

| Constant | Value | Meaning |
|---|---|---|
| `I_OUTER_WARN` / `I_INNER_WARN` | 200 A / 110 A | ask above |
| `RAMAN_AO_WINDOW` | ±10 MHz | 150 MHz AO deviation that asks |
| `I_MOT_MAX` / `I_MOT_WARN` | 70 A / 40 A | MOT coil hard limit / ask above |
| `V_SHIM_WARN` | 3.5 V | shim voltage that asks |
| `DETUNE_D1_WARN` / `DETUNE_D1_MAX` | 0-15 Γ / ±30 Γ | ask window / typo guard |
| `COIL_MAX_ON_S` | 30 min | coil on-time before warnings |
| `I_OUTER_MEASURED_TOL` / `I_INNER_MEASURED_TOL` | 5 A / 2 A | measured vs commanded before chip turns orange |
| `I_COIL_ON` | 1 A | coil counts as on above this |
| `WATCHDOG_GRACE_S` (waxx) | 2 min | warning to safe op |

</details>

<details>
<summary><b>Reference: adding a composite device or op</b></summary>

- [ ] Add a `CompositeDevice` (or `Op` / field / layout row) in `kexp/config/composite_devices.py`. Op code is ARTIQ kernel code run on `expt`; fields appear as `{name}` placeholders. Only `expt`, placeholders and ARTIQ builtins (`delay`, `now_mu`, `int`) are in scope, so constants go in as literals.
- [ ] Run `pytest k-exp/tests/test_composite_devices.py k-exp/tests/test_monitor_compiles.py` (compiles the Monitor with every op offline, ~5 s).
- [ ] Restart the Monitor and the GUI. Try the op once with low values and watch the card footer for its result.

For a single channel (a PID enable line) use a `ChannelToggle`.

</details>

<details>
<summary><b>Reference: how it works (code and message protocol, for debugging)</b></summary>

- **Loop:** `Monitor.monitor_loop` (kernel) calls `poll_changes()` every 100 ms (`T_MONITOR_UPDATE_INTERVAL`). It returns bit flags (`FLAG_CHANNELS`, `FLAG_OPS`, `FLAG_SCHEMA`); update lists and ops cross to the kernel only when set. Updates apply after 2 ms of slack, each write in its own `try/except`, so one failed write is logged by name and the rest continue.
- **Pre-compiled kernels:** ARTIQ kernels cannot look up devices by string, so `build_device_lookup` builds one kernel per device with `kernel_from_string`.
- **Version gate:** the Monitor sends `get_version` (or `poll` with composites) and reads the file only when it moved. If the request fails it reads next time and skips asking for 5 s. Versions start at the server's start time in epoch seconds, so a restarted server always hands out higher ones.
- **Server messages:** TCP, one newline-framed JSON message per request. Plain commands: `status`, `status_json`, `reset`, `stop`, `run complete`, `monitor ready`. JSON requests: `update`, `update_batch`, `get_state`, `get_version`, `poll`, `replace_state`, `abort_state`, `run_pending`, `reset_state`, `get_journal`, `run_loop`, `run_queue`, `server`. Errors: `{"status": "error", "msg": ...}`. UDP pushes: `state_update`, `op_result`, `state_reset`, `trust`, `run_pending`, `scene`, `watchdog`, `busy`, `reset_run`.
- **Python wrapper:** `MonitorClient` in `waxx/util/comms_server/comm_client.py` (`get_status`, `send_reset`, `send_stop`, `get_state`, `send_op`, `get_journal`, `request(obj)`).
- **State file I/O:** atomic, via `waxx/util/device_state/state_file_io.py`.

</details>
