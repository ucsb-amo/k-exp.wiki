# Demons

Failure modes that are silent or look like something else. Keep each entry
short: what you see, why, what to do. Date it and say whether the cause is
confirmed.

---

## SLM ignores every pattern when its server is started over Remote Desktop

*Seen 2026-09-26. Cause is the best explanation, not yet confirmed.*

- **See:** SLM server prints `Error: Failed to load LUT!` at start-up, then
  keeps printing `Received command: ...` but never `-> mask: ...`. Experiments
  look normal and save SLM settings that were never applied.
- **Why:** Remote Desktop hides the real monitors, so the SLM (an HDMI display)
  isn't found. The LUT load fails, the writer thread stops, the listener keeps
  running.
- **Fix:** start with `server.bat` (`wax/waxx-src/waxx/control/slm/server/`)
  and check for `LUT Loaded Successfully.` and `SLM Cleared to Blank Pattern.`
  View the SLM PC with VNC/AnyDesk, not Remote Desktop. Treat SLM params of runs
  taken in this state as unknown.

## Array params with the same length as a scan axis are saved permuted

*Seen in run 87285. Confirmed in code; still live.*

- **See:** a list param in `ad.p` (e.g. `v_pd_c_gmramp_list`, 100 long, in a
  100-shot scan) loads in a scrambled order. The hardware used the right list.
- **Why:** at save, `waxa/data/data_saver.py` "unshuffles" every numeric array
  param whose length matches a shuffled scan axis, as if it were per-shot data.
- **Fix:** don't trust such a list from `ad.p`; avoid scan axes whose length
  matches a list you care about (common lengths: 1, 4, 100).

## Kong drops off the lab network when all its servers are running

*Seen 2026-11-19 and 11-20. Measured with a packet capture; the fix worked. Why
it began on 11-19 is not known.*

- **See:** a few seconds after the Server Dashboard starts everything, kong
  can't talk to the lab network. Servers time out on the Keysights, the ethernet
  relay, the wavemeter and the SLM; runs fail with "the ARTIQ core device did
  not answer"; other lab PCs can't reach kong. A `ping 192.168.1.75` from kong
  gets slower every second (0.3 s, 0.8 s, 1.3 s ...) and then times out.
  Stopping the servers cures it. It looks like the monitor server's fault when
  that is the last server started. It is not: any server that takes the total
  over the limit does it.
- **Why:** every server says "I'm here" with a small broadcast twice a second.
  Kong runs 15 of them and each sent two copies: 60 broadcasts a second. At that
  rate the lab switch tells kong's network port to pause ("flow control"), and
  kong's adapter obeyed: it sent nothing for one second in every three.
  Everything kong sent piled up and arrived seconds late.
- **Fix:** two things.
  1. Flow Control is **Disabled** on kong's `Ethernet Switch` adapter (Device
     Manager > the adapter > Advanced). A driver update or a new adapter can
     turn it back on. Check, and set it from an admin PowerShell:
     ```powershell
     Get-NetAdapterAdvancedProperty -Name 'Ethernet Switch' -DisplayName 'Flow Control'
     Set-NetAdapterAdvancedProperty -Name 'Ethernet Switch' -RegistryKeyword '*FlowControl' -RegistryValue 0
     ```
  2. A lab PC now sends one copy of each broadcast, not two (beacon commit
     `cc53862`; a PC has it once its beacon checkout includes that commit and
     its servers are restarted). Kong then sends 30 a second.
- **If it comes back:** ping a lab device from kong with all servers up. It
  should answer in under 1 ms. If the time climbs, check Flow Control first.
  The capture and the scripts that read it are in
  `C:\lab\skynet_log\outputs\2026-11-20_12-44_kong_lan_watch` on kong.
