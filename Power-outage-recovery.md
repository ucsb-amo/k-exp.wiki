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
- [ ] **Rydberg ECDLs:** on
- [ ] **Rydberg 980 TA:** OK

## 5. RF & AWGs
- [ ] **Tweezer painting AWG (Keysight):** on, with the right waveform (check the scope on the control desk)
- [ ] **Painting RF driver (Berkeley Nucleonics Corporation (BNC) RF generator, Model 835):** FM, external source, max FM depth
- [ ] **Light-sheet Siglent:** on, with the settings below
- [ ] **Tweezer Spectrum AWG:** might need a restart. Check that the **Tweezer AWG** pill under Connected devices in Device Control turns green.
- [ ] **SLM computer:** restart the SLM server on the SLM PC. Check that it prints `LUT Loaded Successfully.`
  - ⚠️ Start it while viewing the SLM PC through VNC or AnyDesk, not Remote Desktop, or it can't find the SLM ([Demons](Demons#slm-ignores-every-pattern-when-its-server-is-started-over-remote-desktop)).
- [ ] **RF sources still driving:** check these in case wall or PC power dropped, especially the ones without remote control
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
| Light-sheet Siglent | 80 MHz, 1.4 Vpp, 50 Ω load |
| Painting RF driver (Berkeley Nucleonics Corporation (BNC) RF generator, Model 835) | FM, external source, max FM depth |
| Painting AWG (Keysight) | 192.168.1.122 |

## If something's wrong

- **Painting waveform lost:** run `k-jam\mbl\keysight_tweezer_paint_33500b.py` to re-upload it. Then check that external AM is still on, because the script doesn't set it (the AM null is near −4.99 V). Notes: [switch to Keysight (2026-08-10)](https://docs.google.com/document/d/11tzbmMhPQ-lycEPc1OWHo9MnWyrR9bsQly9bz8DF_WQ/edit?tab=t.mgn8f5xypce3#heading=h.adilz5czzu8m).
- **Preci at 0 A:** this happened on 2026-12-11. It snapped back to 0 A after being turned up, because its chiller had turned off. Fix the chiller first.
- **Planned outage:** turn the Preci off beforehand.

*Remember something else to check? Add it here.*
