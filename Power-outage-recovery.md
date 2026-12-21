# Power outage recovery

Most things survive an outage. **Every time:** reset the interlock and clear `PF` on the core supplies. Go through the rest top to bottom.

## 1. Cooling (do first)
- [ ] **Chillers on (all 3):** Preci (SMC), HP (PolyScience), LP
  - ⚠️ The Preci chiller turns itself off after a power fault, and then the Preci overheats and shuts itself off.
  - ⚠️ Make sure the PolyScience is actually *running*, not just on.

## 2. Interlock & magnets
- [ ] **Interlock:** re-upload the code (in k-exp) from kong to the Opta
- [ ] **Magnet inhibit relay:** re-enable it through the [Ethernet relay](_Ethernet-Relay-Control). An interlock failure inhibits the coils here as a backup.
- [ ] **Core supplies (Keysight):** clear `PF` from the GUI buttons, then click again to turn the outputs on (the buttons show `OFF`)
  - `CXN_ERR` on the buttons means the supplies must be power cycled by hand in the core.
- [ ] **2D MOT coil supply:** output on
- [ ] **Earth shim supplies** (x shim: RXLightwave; z shim: GWinstek): outputs on
  - ⚠️ The GWinstek and the RXLightwave ones turn themselves off.

## 3. Vacuum & sources
- [ ] **Ion pumps:** both on ("SIP Power" program on kong)
- [ ] **Atom sources:** on

## 4. Lasers
- [ ] **Preci & ALS:** on
  - ⚠️ The Preci snaps to 0 A if its chiller is off (see step 1).
- [ ] **TAs:** OK
- [ ] **DBRs:** locked
- [ ] **Raman DBR offset lock:** working

## 5. RF & AWGs
- [ ] **Tweezer painting AWG (Keysight):** on, with the right waveform (check the scope on the control desk)
- [ ] **Painting RF driver (Berkeley Nucleonics Corporation (BNC) RF generator, Model 835, the touch-screen one):** set it as in [Painting RF driver](#painting-rf-driver-bnc-model-835) below (settings recorded 2026-12-20).
- [ ] **Light-sheet Siglent:** on, output set to **2 Vpp** (settings below)
- [ ] **Tweezer Spectrum AWG:** might need a restart. Check that the **Tweezer AWG** pill under Connected devices in Device Control turns green.
- [ ] **SLM computer:** restart the SLM server on the SLM PC. Check that it prints `LUT Loaded Successfully.`
  - ⚠️ Start it while viewing the SLM PC through VNC or AnyDesk, not Remote Desktop, or it can't find the SLM ([Demons](Demons#slm-ignores-every-pattern-when-its-server-is-started-over-remote-desktop)).

## 6. Rydberg (Ry)
- [ ] **Rydberg ECDLs:** on
- [ ] **Rydberg 980 TA:** OK
- [ ] **Spec cell heater supply:** on, in CV mode, amps range selector on "high" (values in [Ry settings](#ry-settings) below)
- [ ] **Ry EIT Siglents:** check the settings came back. Both are set to power on with "Last" settings, so they should restore themselves after an outage. If not, load the settings saved on each Siglent:
  - Siglent 1: "EIT 980 Lock-in"
  - Siglent 2: "EIT 405 Lock-in"
  - To load: press **Store/Recall**, select the file, then press **Recall**.
  - Check the outputs against [Ry settings](#ry-settings) below.
- [ ] **Ry RF Consultants:** check them against [Ry settings](#ry-settings) below
- [ ] **Ry RF sources still driving:** check these in case wall or PC power dropped, especially the ones without remote control
  - Ry 980 switch AO
  - Ry 980 fiber EO (remote via beacon)
  - Ry 405 fiber EO (remote via beacon)
  - Ry cavity AOs (if in use)
  - Ry 405 intensity stabilization AO
  - Ry 980 intensity stabilization AO
  - ...

## Settings

| Device | Setting |
|---|---|
| PolyScience HP chiller | 20 °C, ~85 psi |
| Light-sheet Siglent | 80 MHz, 2 Vpp, 50 Ω load |
| Painting RF driver (Berkeley Nucleonics Corporation (BNC) RF generator, Model 835-4, 192.168.1.123) | 70 MHz CW; −1.03 dBm; RF on; MOD on; FM, external source, AC coupling, sensitivity 2,887,500 Hz/V (2026-12-20) |
| Painting AWG (Keysight 33512B, 192.168.1.122) | CH1 arbitrary waveform `ZTRAJ` (2142 points at 149.94 MSa/s = 70 kHz), 1 Vpp, offset 0, output load High Z, AM on, external source, 100 % depth, burst off, CH1 output on (2026-12-20) |

### Ry settings

| Device | Setting |
|---|---|
| 980 EIT Siglent (Siglent 1, "EIT 980 Lock-in") | CH1: 4 kHz square, amplitude 2.5 V, offset +2.5 V (0–5 V) |
| 405 EIT Siglent (Siglent 2, "EIT 405 Lock-in") | CH1 and CH2: 20–30 kHz square, amplitude 2.5 V, offset +2.5 V (0–5 V) |
| RF Consultant SN0976: 980 Ry phase noise AO (also the EIT chopper) | 70 MHz, −9 dBm |
| Spec cell heater supply | CV, 24.5 V, 0.69 A, amps range selector "high" |

## Painting RF driver (BNC Model 835)

The BNC drives the painting AOD (the acousto-optic deflector that paints the tweezer) through an LA10-1-525-40 RF amplifier, with a 10 dB attenuator between the two to protect the amplifier. The Keysight AWG's painting waveform goes into the BNC's FM input.

![Painting RF chain: ARTIQ Zotino DAC to Keysight 33500B (painting waveform) to the BNC Model 835 (75 MHz carrier + FM) to the LA10-1-525-40-A1 amplifier and the AOD](images/painting-rf-chain.png)

Settings as of 2026-12-20, read from BNC's Signal Source GUI (version 2.148) on the control PC. **Do not raise the amplitude above this value** (user, 2026-12-20).

- [ ] **Frequency:** CW **70 MHz** (center).
- [ ] **Amplitude:** **−1.03 dBm**.
- [ ] **RF on**, **MOD on**.
- [ ] **Modulation tab → FM:** source **External**, coupling **AC**, sensitivity **2,887,500 Hz/V**. (The internal-modulation fields, sine at 400 Hz, are not used with an external source.)
- [ ] **Attenuator:** check the 10 dB attenuator is still on the amplifier's input. It sets the maximum below.
- [ ] **Check from the control PC:** `python -m kexp.control.misc.painting_rf` compares both painting instruments with the recorded values. It only reads them. The BNC answers only when its Signal Source GUI is closed: the GUI holds the instrument's remote links.

With the Keysight at 1 Vpp, full painting is ±0.5 V into the FM input, so ±1.44 MHz of deviation if that input is high impedance (not checked).

If the tweezer power has to be re-optimized (for example after a hardware change), the old procedure was:
  1. Turn the tweezer on from the GUI.
  2. Put a power meter in the tweezer beam.
  3. Adjust the BNC amplitude for maximum power on the meter.
  4. Write the amplitude you used (dBm) into the table above and into `k-exp/kexp/control/misc/painting_rf.py`.
  - ⚠️ **Never above about +1.4 dBm** at the BNC. The AOD takes at most 2.2 W, which is about −8.6 dBm into the amplifier (typical gain), so +1.4 dBm with the 10 dB attenuator in place. Without the attenuator the limit is about −8.6 dBm.

## If something's wrong

- **Painting waveform lost:** from the workspace root, run `python -m kexp.control.misc.painting_rf upload` to see what will be sent, then `python -m kexp.control.misc.painting_rf upload --yes` to upload it (70 kHz, 1 Vpp, High Z, external AM at 100 %; it refuses any amplitude above 1 Vpp and never touches the BNC). Then check with `python -m kexp.control.misc.painting_rf`. The AM null is near −4.99 V on the painting DAC. Notes: [switch to Keysight (2026-08-10)](https://docs.google.com/document/d/11tzbmMhPQ-lycEPc1OWHo9MnWyrR9bsQly9bz8DF_WQ/edit?tab=t.mgn8f5xypce3#heading=h.adilz5czzu8m).
- **Preci at 0 A:** this happened on 2026-12-11. It snapped back to 0 A after being turned up, because its chiller had turned off. Fix the chiller first.
- **Planned outage:** turn the Preci off beforehand.

*Remember something else to check? Add it here.*
