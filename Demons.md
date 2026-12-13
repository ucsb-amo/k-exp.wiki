# Demons

Failure modes that are silent or look like something else. **Each entry: what you see, why, what to do.** Date it and say whether the cause is confirmed.

| Symptom | Entry |
|---|---|
| SLM server prints `Failed to load LUT!`, patterns never apply | [SLM ignores every pattern](#slm-ignores-every-pattern-when-its-server-is-started-over-remote-desktop) |
| A list param in `ad.p` loads in scrambled order | [Array params saved permuted](#array-params-with-the-same-length-as-a-scan-axis-are-saved-permuted) |
| Servers time out, kong unreachable, "core device did not answer" | [Kong drops off the lab network](#kong-drops-off-the-lab-network-when-all-its-servers-are-running) |

## SLM ignores every pattern when its server is started over Remote Desktop
*Seen 2026-09-26; cause is the best explanation, not confirmed.*

- **See:** `Error: Failed to load LUT!` at start-up, then `Received command: ...` but never `-> mask: ...`. Experiments look normal and save SLM settings that were never applied.
- **Why:** Remote Desktop hides the real monitors, so the SLM (spatial light modulator, driven as an HDMI display) isn't found and its LUT (look-up table, the SLM's calibration file) fails to load; the writer thread stops, the listener keeps running.
- **Fix:** start with `server.bat` (`wax/waxx-src/waxx/control/slm/server/`), look for `LUT Loaded Successfully.` and `SLM Cleared to Blank Pattern.`, and view the SLM PC with VNC or AnyDesk, not Remote Desktop.
- ⚠️ Treat SLM params of runs taken in this state as unknown.

## Array params with the same length as a scan axis are saved permuted
*Seen in run 87285; confirmed in code, still live.*

- **See:** a list param in `ad.p` (e.g. `v_pd_c_gmramp_list`, 100 long, in a 100-shot scan) loads scrambled. The hardware used the right list.
- **Why:** `waxa/data/data_saver.py` "unshuffles" every numeric array param whose length matches a shuffled scan axis.
- **Fix:** don't trust such a list from `ad.p`; avoid scan axes whose length matches a list you care about (common lengths: 1, 4, 100).

## Kong drops off the lab network when all its servers are running
*Seen 2026-11-19 and 11-20; measured with a packet capture and the fix worked. Why it began on 11-19 is unknown.*

- **See:** seconds after the Server Dashboard starts everything, servers time out (Keysights, ethernet relay, wavemeter, SLM), runs fail with "the ARTIQ core device did not answer", other lab PCs cannot reach kong, and `ping 192.168.1.75` from kong (a lab-network address) slows each second (0.3 s, 0.8 s, 1.3 s ...) then times out. Stopping servers cures it. It looks like the monitor server's fault when that is the last server started.
- **Why:** every server announces itself with a small broadcast twice a second (the "beacon"). Kong runs 15 servers and each sent two copies: 60 broadcasts a second. The lab switch then pauses kong's network port ("flow control") and kong stops sending one second in three; everything it sent arrives seconds late. It is not the monitor server's fault: any server that tips the total over does it.
- **Fix (both):**
  1. Set **Flow Control = Disabled** on kong's `Ethernet Switch` adapter (steps below).
  2. Make lab PCs send one copy per broadcast, not two: beacon commit `cc53862`. A PC has it once its `beacon` checkout includes that commit **and** its servers are restarted. Kong then sends 30 a second.
- **Check:** with all servers up, a ping to a lab device from kong should answer in under 1 ms. If the time climbs, check Flow Control first.

<details>
<summary><b>Details: kong network fix</b></summary>

- Flow Control is in Device Manager > the adapter > Advanced. A driver update or a new adapter can turn it back on. Check and set from an admin PowerShell:
  ```powershell
  Get-NetAdapterAdvancedProperty -Name 'Ethernet Switch' -DisplayName 'Flow Control'
  Set-NetAdapterAdvancedProperty -Name 'Ethernet Switch' -RegistryKeyword '*FlowControl' -RegistryValue 0
  ```
- With the beacon commit on every PC, kong sends 30 broadcasts a second.
- The capture and its scripts: `C:\lab\skynet_log\outputs\2026-11-20_12-44_kong_lan_watch` on kong.

</details>
