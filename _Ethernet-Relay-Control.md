# Ethernet relay control

A [RelayPro 4-channel ethernet relay](https://relaypros.com/Relay/Device/R410PL_ETHERNET) switches things that must work independently of ARTIQ: the K sources, the ARTIQ crates' power (remote restart), and the magnet inhibit. **Only the interlock server may talk to the board directly; everything else goes through it.**

The board is at **192.168.1.109**, TCP port **2101** (`ETHERNET_RELAY_IP`, `ETHERNET_RELAY_PORT` in `kexp/config/ip.py`). Its four channels (relay energised means):

| Channel | Energised = | Python name |
|---|---|---|
| 1 | ARTIQ **main** crate power **cut** | `artiq_main_on` / `artiq_main_off`, `toggle_artiq_main_power` |
| 2 | magnets **enabled** (the magnet inhibit; de-energised = magnets killed) | `enable_magnets`, `kill_magnets` |
| 3 | K sources **on** | `source_on`, `source_off` |
| 4 | ARTIQ **satellite** crates power **cut** | `artiq_satellites_on` / `_off`, `toggle_artiq_satellites_power` |

For setup you need the NCD config tool and support files: [NCD5500-Files repo](https://github.com/ncd-io/NCD5500-Files).

## 1. Controlling the relays

**Dashboard:** the **Ethernet Relay** panel shows:
- **Source Control:** the source status (green **ON** as in the picture) and a **Turn Source OFF** / **Turn Source ON** button (acts at once, no question).
- **Magnet Enable Status:** a button that shows the state. Grey **ON** = magnets enabled; red **INH - Reset?** = magnets inhibited (killed). ⚠️ Clicking it toggles the state, with no question: clicking grey **ON** kills the magnets. Enabling again goes through the interlock's checks (section 2).
- **ARTIQ Control:** **Restart ARTIQ** power-cycles both crate groups (satellites first); **Satellites** and **Main** restart just those; the gear opens the restart timing settings. Each asks "Are you sure" first; a restart interrupts any running experiment.
- **Refresh Status** re-reads the relays.

![Ethernet Relay panel in the Server Dashboard: Source Control, Magnet Enable Status, ARTIQ Control, Refresh Status](images/ethernet-relay-dashboard-panel.png)

**Web page (setup and emergencies):** open the relay's IP in a browser, choose **Web-i** at left, use the buttons. Default password `admin`.

> 📷 **Screenshot needed:** the relay board's Web-i page in a browser, showing the four relay buttons with their custom names.
> Save as `images/ethernet-relay-web-i.png` and replace this box with `![Relay board Web-i page](images/ethernet-relay-web-i.png)`.

**Python:**

```python
from kexp import EthernetRelay
EthernetRelay().source_off()
```

Methods: `source_on` / `source_off`, `read_source_status`, `read_relay_status`, `read_magnet_status`, `kill_magnets` / `enable_magnets`, `restart_artiq`, `toggle_artiq_main_power`, `artiq_satellites_on` / `off`.

**Terminal:**

```
python -m kexp.control.ethernet_relay status
python -m kexp.control.ethernet_relay source on|off
python -m kexp.control.ethernet_relay magnets on|off
python -m kexp.control.ethernet_relay artiq-restart all|main|satellites
```

`artiq-restart` cuts the crate power for 3 s (`--t-wait`); `all` does the satellites first and the main crate 5 s later (`--t-between`).

## 2. One user at a time (since 2026-11-17)

The board accepts **one TCP connection at a time**. When every panel, script and the interlock server opened their own, the board refused overlaps all day and several times in 2026-11 stopped answering port 2101 until power cycled.

Now the **interlock server is the only user**. `EthernetRelay`, the dashboard panels and remote control are all its clients. It reads all four relays every 5 s; panels show that reading.

- Enabling the magnets goes through the interlock's checks. It is refused while tripped, before PLC data arrives, or while the relay is not answering.
- ARTIQ restarts run as a job on the interlock server; an interrupted one restores the crates' power.
- With no interlock server running, `kill_magnets()` and `source_off()` still go straight to the board (switching off is always safe). Everything else raises.
- ⚠️ Do not open the board directly (`EthernetRelayDirect`, raw sockets, `relay_talk`-style notebooks) while the interlock server runs. That is a second user.
- The Web-i page (port 80) and the NCD config tool are for setup. Stop the interlock server first if the config tool needs the board.

<details>
<summary><b>Reference: connecting a new relay board, renaming the web-page buttons</b></summary>

### Connecting a new relay board

- [ ] Move the jumper near the ethernet port to **setup/config**. Plug the board into your computer's ethernet port.
- [ ] Set your adapter's static IP on the board's subnet: Win+R, `ncpa.cpl`, right-click the adapter, Properties, IPv4, Properties. Board default is **192.168.1.88**; pick another 192.168.1.xx for the PC, mask 255.255.255.0, gateway 192.168.1.0.
  - ⚠️ This is the K LAN subnet, so addresses can conflict. If the PC is on the K LAN, temporarily disable the adapter that goes to the K switch, and re-enable it afterwards.
- [ ] Open the NCD config tool. Top right: pick the IP of the adapter you just set. The board appears in the list on the left.
- [ ] Right panel: **Use the Follow IP Address**. Enter the K LAN address you want (192.168.1.xx), same mask and gateway, DNS blank. Check it does not conflict using the spreadsheet (Tweezer Gdrive, "Spreadsheets" folder).
- [ ] From a K LAN computer, browse to that IP. Default password: `admin`.
- [ ] If the address changed from 192.168.1.109, update `ETHERNET_RELAY_IP` in `kexp/config/ip.py` and restart the interlock server.

### Changing button titles on the web page

- [ ] Get the [NCD5500-Files repo](https://github.com/ncd-io/NCD5500-Files). In its `html` folder open the file for your relay count.
- [ ] Search for `get_standard_ui_json`. The lines after it define the names (default `'Relay 1'`, `'Relay 2'`, ...). Edit the strings.
- [ ] Run `NCDConfigurator.exe` (in the repo). Choose your PC's K LAN IP at top left and select the board.
- [ ] In the **Connection** panel set **Work As** to **3. Web-i**.
- [ ] At the top choose **Upload** and select the edited html file. Refresh the page.

</details>

## If something's wrong

- **`EthernetRelay` raises `RelayServerUnavailable`, or the panel cannot read the relays:** the interlock server is not running. Start it in the Server Dashboard (Running Servers panel); `kill_magnets()` and `source_off()` still work without it.
- **Board stops answering on port 2101:** something else holds a connection (a notebook, the NCD tool). Close it; if the board is still dead, power cycle it.
