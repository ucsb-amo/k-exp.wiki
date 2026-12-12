# Power outage recovery

Most of our stuff should be OK after an outage. The interlock will need to be reset, and the Keysight supplies in the core will need their PF error cleared. Go through this list:

1. **Chillers.** All 3 should be on: the Preci chiller (SMC), the HP chiller (PolyScience, 20 °C, ~85 psi) and the LP chiller.
   - The Preci chiller turns itself off after a power fault. This one is sneaky, because the Preci then shuts itself off when it gets too hot.
   - Make sure the PolyScience chiller is actually running.
2. **Interlock.** Reset it by re-uploading the code (in k-exp) from kong to the Opta.
3. **Magnet inhibit relay.** Re-enable it through the Ethernet relay (see [Ethernet relay control](_Ethernet-Relay-Control)). An interlock failure inhibits the coils here as a backup.
4. **2D MOT coil current supply.** Check that its output is on.
5. **Earth shim current supplies.** Check that their outputs are on. The Gwinstek and the Thorlabs ones are the ones that turn themselves off.
6. **Ion pumps.** Check that both are still on, using the "SIP Power" program on kong.
7. **Tweezer painting.**
   - The AWG is still on and has the correct waveform loaded. You can see it on the scope at the control desk.
   - The RF driver (BNC) is still set to FM, with external source and maximum FM depth.
   - If the waveform was lost, re-upload it with `k-jam\mbl\keysight_tweezer_paint_33500b.py`, which pushes it to the Keysight at 192.168.1.122. For background, see the notes: [Switching to Keysight from Siglent for tweezer painting](https://docs.google.com/document/d/11tzbmMhPQ-lycEPc1OWHo9MnWyrR9bsQly9bz8DF_WQ/edit?tab=t.mgn8f5xypce3#heading=h.adilz5czzu8m) (2026-08-10) and [the final RF chain](https://docs.google.com/document/d/11tzbmMhPQ-lycEPc1OWHo9MnWyrR9bsQly9bz8DF_WQ/edit?tab=t.mgn8f5xypce3#heading=h.2sj22v960iyk) (2026-08-12). The script doesn't set external AM, so check that external AM is still on (the paint-amp DAC sets the depth, with the null near -4.99 V).
8. **Light-sheet Siglent.** Still on, at 80 MHz and 1.4 Vpp with a 50 Ω load.
9. **Preci and ALS.** Check that both are still on.
   - After the 2026-12-11 outage the Preci was at 0 A. Once it was turned back up, it snapped to 0 A driver current again because it was overheating: its chiller had turned off (see step 1).
10. **Atom sources.** Check that they are still on.
11. **TAs.** Check that they are OK.
12. **DBRs.** Check that they are still locked.
13. **Raman DBR offset lock.** Check that it is still working.
14. **Core current supplies (Keysight).**
    - Clear the power-failure (`PF`) error by clicking the buttons on the GUI, if the GUI is connected to the supplies.
    - If the buttons that normally clear errors show `CXN_ERR`, power cycle the supplies by hand in the core.
    - Then enable the outputs. If the GUI is working, the buttons will say `OFF`, and clicking them turns the outputs on.
15. **Rydberg ECDLs.** Check that they are still on.
16. **Rydberg 980 TA.** Check that it is OK.
17. **RF sources.** Check they are still driving OK, in case wall power or PC power was interrupted. This matters most for the ones without remote control set up:
    - Ry 980 switch AO
    - Ry 980 fiber EO (remote controlled via beacon)
    - Ry 405 fiber EO (remote controlled via beacon)
    - Ry cavity AOs, if in use
    - Ry 405 intensity stabilization AO
    - Ry 980 intensity stabilization AO
    - ...

If you remember something else to check, add it here.
