# Adding new hardware

How to add hardware to the K experiment: an AOM (acousto-optic modulator) channel, a TTL or DAC line, a camera, a LAN device, an Ethernet relay. **Name every channel in its `*_id.py` file and keep the `Tweezer LAN` spreadsheet current.**

## DDS-controlled AOM

An AOM is usually driven by an RF amplifier fed by a DDS (direct digital synthesizer) channel on an Urukul card: a fixed-frequency tone, 1-400 MHz, up to +10 dBm (software "amplitude" 0.0-1.0).

- [ ] Pick a free DDS channel and find its Urukul card number and channel number.
  - Channel: 0 at the top to 3 at the bottom of the card.
  - Card: in the device control GUI each column is a card, starting at `urukul0` on the left. Or see `kexp/util/db/device_db.py`.
- [ ] Open `kexp/config/dds_id.py` (class `dds_frame`) and add a `dds_assign` line, in order by Urukul index then channel. This one is Urukul 1, channel 3:
    ```python
    self.my_dds = self.dds_assign(1,3,
                                default_freq = 80.e6,
                                default_amp = 0.3,
                                ao_order = -1)
    ```
  - `default_freq` (Hz), `default_amp` (0 to 1): what the channel turns on to.
  - `ao_order`: the AOM diffraction order used, `+1` or `-1`.
  - `double_pass` (default `True`): the AOM is double-passed, used in detuning calculations.
  - `transition` (`'D1'` or `'D2'`, default `'None'`): set for near-resonant light, so detunings can be given in linewidths (`default_detuning`).
  - `dac_ch_vpd` (default `-1`, none): DAC channel that sets the power by voltage.
- **Power by analog voltage** (VVA, PID set point): add `dac_ch_vpd = self._dac_frame.test_dac.ch` to `dds_assign` (details in the reference below).

## TTL and DAC lines

- **TTL** (digital, ~0 V low, ~4.4 V high): add in `kexp/config/ttl_id.py`, class `ttl_frame`, with `self.name = self.assign_ttl_out(n)` or `self.assign_ttl_in(n)`, `n` the TTL number (how to count them: TTL reference below).
- **DAC** (analog voltage output, a Zotino card with 32 channels): name it in `kexp/config/dac_id.py`, class `dac_frame`, with `self.name = self.assign_dac_ch(n, v=<start voltage>)`.

## Cameras

Each camera is one named entry in `camera_frame` in `kexp/config/camera_id.py`; the experiment picks it with `camera_select=cameras.<name>` (see [LiveOD](LiveOD---Camera-acquisition-and-previewer)). Put defaults (exposures, amplitudes, resolution, magnification) **there**, not in the parameter classes.

| Camera | Entry in `camera_id.py` | Driver |
|---|---|---|
| Basler USB3 | `BaslerParams(serial_number='...', trigger_ttl=_ttl.<line>, ...)` | `waxx.control.cameras.basler_usb.BaslerUSB`; several Baslers can share a PC, the serial number picks one |
| Andor 897 EMCCD | `AndorParams(serial_number='...', trigger_ttl=_ttl.andor, ...)` | `beacon.drivers.andor.driver` (`waxx.control.cameras.andor` re-exports it), served by the Andor camera server |
| Other | needs a new params class and a wrapper class | |

- [ ] Name the camera's trigger input in `ttl_id.py` first; `trigger_ttl=_ttl.<line>` points at it.
- [ ] Add `self.my_camera = BaslerParams(...)` in `camera_frame`. The attribute name becomes the camera's `key`.

## New device on the LAN

Our LAN is unmanaged switches; every device needs a `192.168.1.xxx` address. **All device IPs are in the `Tweezer LAN` spreadsheet** (`G:\Shared drives\Tweezers\Spreadsheets\Tweezer LAN devices.gsheet`). Pick an unused address and record it, with the MAC address (the adapter's factory ID). A lab PC's IP is later set from that sheet by `code\setup\setup.bat -Network` ([PC Setup](PC-Setup)). A new device that runs a Waxx server or client also needs the firewall rules: [Network and Firewall Setup](Network-and-Firewall-Setup).

| Setting | Value |
|---|---|
| IP address | `192.168.1.xxx` (unused) |
| Subnet mask | `255.255.255.0` |
| Default gateway | leave blank: the lab LAN has no router, and the PC setup script sets none |
| DNS | leave blank |

**Windows computer or USB-Ethernet adapter**

> 📷 **Screenshot needed:** The "Internet Protocol Version 4 (TCP/IPv4) Properties" dialog with "Use the following IP address" selected and the lab values filled in (an example `192.168.1.xxx`, mask `255.255.255.0`, gateway `192.168.1.0`, DNS blank).
> Save as `images/adding-hardware-ipv4-properties.png` and replace this box with `![IPv4 Properties dialog set for the lab LAN](images/adding-hardware-ipv4-properties.png)`.

- [ ] Cable the adapter to a switch on the LAN.
- [ ] **Win + R**, `ncpa.cpl`, OK. Find the adapter (plug and unplug the cable to see which entry reacts).
- [ ] Right-click > Properties > "Internet Protocol Version 4 (TCP/IPv4)" > Properties.
- [ ] "Use the following IP address", enter the table values, OK.
- [ ] `ipconfig /all`: copy the adapter's physical address (MAC) into the spreadsheet.

**Other devices:** find the IP settings in the manual or the device's own menu ("Network Settings", "Ethernet Configuration", ...), enter whichever table values it asks for, record the IP. If a device will not save without a gateway, enter `192.168.1.0` (the value earlier versions of this page gave).

## Ethernet relay board

A [RelayPro 4-channel Ethernet relay](https://relaypros.com/Relay/Device/R410PL_ETHERNET) controls things that must work independent of ARTIQ: the K sources, the ARTIQ crates' power (remote restart) and the magnet inhibit. Channel table, IP and panel: [Ethernet relay control](_Ethernet-Relay-Control).

- **Use it:** the dashboard's **Ethernet Relay** panel, or open the board's IP (`192.168.1.109` for the lab's board) in a browser (default password `admin`), choose **Web-i** at left, click the relay buttons.
- **From Python:** `waxx.control.ethernet_relay.EthernetRelay` (subclass it in the experiment repo, e.g. `k-exp`).
- New board or button names: see the reference below.

## If something's wrong

- **New device not reachable:** check IP, mask and spreadsheet for a duplicate address; then `ping 192.168.1.xxx` ([Networking intro](Networking-intro)).
- **Relay board not listed in NCD tool:** the jumper must be in setup position and you must have picked the PC's `192.168.1.xxx` adapter.

<details>
<summary><b>Reference: AOM power by analog voltage (VVA / PID)</b></summary>

Most amplifier boxes have a voltage-variable attenuator (VVA) between DDS and amplifier. Keep the DDS amplitude constant and set RF power with a voltage from an ARTIQ DAC channel, either straight to the VVA or as the set point of a PID that stabilizes a photodiode. The DDS object then controls power by voltage, not DDS amplitude, via `dac_ch_vpd`; get the channel from a named channel in `dac_frame` (`test_dac` below stands for the name you gave yours in `dac_id.py`):

```python
self._dac_frame: dac_frame
self.my_dds = self.dds_assign(1,3,
                                default_freq = 80.e6,
                                default_amp = 0.3,
                                ao_order = -1,
                                dac_ch_vpd = self._dac_frame.test_dac.ch)
```

- Amplifier box selector switch: **MAN** passes maximum RF (control ignored); **EXT** takes the control voltage from the front-panel BNC.
- ⚠️ VVA attenuation is very nonlinear in control voltage. The usual part is the [ZX73-2500+](https://www.minicircuits.com/pdfs/ZX73-2500+.pdf) (discontinued; replacements behave similarly).

</details>

<details>
<summary><b>Reference: TTL details</b></summary>

- The experiment gets TTLs as `self.ttl = ttl_frame()` (created in `kexp.base.devices.prepare_devices`).
- Input or output: one LED per group of four channels on the card, **green = output, red = input**.
- Finding a TTL number: count from the top left. The top-left TTL of the Shuttler crate is the `line_trigger` input, number 40; for id 48, go down 8 (likely the next column).
- 🚧 This section is unfinished.

</details>

<details>
<summary><b>Reference: Ethernet relay setup (new board, rename buttons)</b></summary>

You need the NCD config tool: download the [NCD5500-Files repo](https://github.com/ncd-io/NCD5500-Files).

**Connect a new board**

> 📷 **Screenshot needed:** `NCDConfigurator.exe` with the PC's LAN adapter IP selected top left, the new relay board listed by MAC address on the left, and the IP settings panel ("Use the Follow IP Address", **Apply Settings**) on the right.
> Save as `images/adding-hardware-ncd-configurator.png` and replace this box with `![NCDConfigurator with a new relay board](images/adding-hardware-ncd-configurator.png)`.

- [ ] Move the jumper by the Ethernet port to "setup"/"config".
- [ ] Plug the board into a LAN switch. Its default IP is `192.168.1.88`, **kept reserved in the spreadsheet** so new boards can be set up.
- [ ] Run `NCDConfigurator.exe` from the repo folder.
- [ ] Top left: select your PC's LAN adapter IP (`192.168.1.xxx`).
- [ ] Select the board in the left list (shown by MAC, `xx:xx:xx:xx:xx:xx`).
- [ ] Right panel: "Use the Follow IP Address", enter the LAN table values (unused IP), click **Apply Settings** (top centre).
- [ ] Check it loads in a browser at the new IP; record the IP in the spreadsheet.

**Rename the web buttons**

- [ ] In the repo's `html` folder open the file for your relay count; search `get_standard_ui_json` and edit the names below it (default `'Relay 1'`, ...).
- [ ] In `NCDConfigurator.exe` select your LAN adapter IP and the board; in the "Connection" panel set "Work As" to "3. Web-i".
- [ ] Click **Upload** (top) and choose the edited html file. Refresh the web page.

</details>
