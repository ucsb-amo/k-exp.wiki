# Setting up an AOM

## DDS-controlled AOM

A typical arrangement is to have an AOM driven by an RF amplifier whose RF source is an ARTIQ DDS channel from one of the Urukul cards. The DDS (**d**irect **d**igital **s**ynthesizer) produces a static frequency RF tone in the range 1-400 MHz, with power up to +10 dBm (measured in software as "amplitude", ranging from 0.0 to 1.0).

<!-- <details>
<summary> <b> Step-by-step -- DDS driven AOM </b> </summary>
<br> -->

* Identify an available DDS channel on an Urukul card
* Determine the urukul card number and the channel number
    * The channel number goes from 0 at the top to 3 at the bottom of each card
    * The urukul card number can be tricky to determine. The best way to find it is probably to look in the device control GUI -- each column represents an urukul card, starting from `urukul0` on the left. Otherwise, consult the `device_db.py` file (for the K experiment, `kexp/util/db/device_db.py`) to see how the urukul cards are distributed among the different crates.
* Open `kexp/config/dds_id.py` where the `dds_frame` class is defined.
* Note how each DDS channel is assigned by a `dds_assign` statement. You will be adding another one for the DDS you are going to use.
    * We try to keep them in order by urukul index (first arguemnt in `dds_assign`) and then channel number
* Add a new assignment statement -- pick a name for your dds channel (for example, `my_dds`) and assign it as follows. In this example, the DDS channel is on urukul 1, channel 3:
    ```python
    self.my_dds = self.dds_assign(1,3,
                                default_freq = 80.e6,
                                default_amp = 0.3,
                                ao_order = -1)
    ```
<!-- </details> -->

## Controlling an AO power with an analog voltage (PID or direct VVA control)

One might also make use of a voltage-variable attenuator (VVA) between the DDS and the RF amplifier (installed by default in most of our amplifier boxes), in order to provide control over the RF power via an analog voltage. 

<details><summary> Enabling/disabling VVA control on an amplifier box </summary>
The VVA is overridden to pass as much RF as possible when its selector switch is in "MAN" (manual) mode. If the switch is instead set to "EXT" (external), the VVA control voltage is sourced from the BNC feedthru on the front panel of the box.
</details>

<details><summary> A note on VVA nonlinearity </summary>
The VVA we most commonly use is <a href="https://www.minicircuits.com/pdfs/ZX73-2500+.pdf">this one</a>, though it is discontinued. Newer replacement models function similarly. Note how the attentuation varies very nonlinearly with control voltage.
</details></br>

In this case, we usually want the DDS amplitude is kept constant and the RF power that reaches the AOM is controlled instead by a VVA. whose control pin voltage is controlled by a device which produces an analog voltage.

The most common configurations are either to get this analog voltage directly from ARTIQ via one of its **d**igital to **a**nalog **c**onverter (DAC) channels, or by using the DAC channel to provide a set-point to a device performing PID (feeding its output to the VVA) to stabilize the reading of a photodiode to a particular voltage.

In either case, we want the DDS object (which represents our AOM and has the functions we'll use to control it) to reflect the way we want to control the power -- with an analog voltage (either a setpoint for PID or directly driving the VVA), rather than with its DDS amplitude. To achieve this, we specify the `dac_ch_vpd` argument of the `dds_assign` method of `dds_frame` as an integer specifying the DAC channel we used.

We also name our DAC channels in a `dac_frame`, similarly to how we do DDS channels. Thus when you specify the `dac_ch_vpd`, it is best to get the channel from a named DAC channel in the `dac_frame`. See the following example, where we set the DDS on `urukul1_ch3` to be connected to the DAC channel `test_dac`:

```python
self._dac_frame: dac_frame
self.my_dds = self.dds_assign(1,3,
                                default_freq = 80.e6,
                                default_amp = 0.3,
                                ao_order = -1,
                                dac_ch_vpd = self._dac_frame.test_dac.ch)
```

# Adding a TTL or DAC connection

### TTL

A TTL is for digital control. ARTIQ TTLs go from ~0 V in the off/low state to ~4.4 V in the on/high state. 

TTLs are added in `kexp.config.ttl_id.py` in a class called `ttl_frame`. We assign a specific TTL channel to an attribute of the `ttl_frame` with the methods `assign_ttl_out` and `assign_ttl_in`.

A TTL can be identified as an In or Out TTL by two methods. There is an LED for each set of four TTL channels on an ARTIQ TTL card, which will be lit up green if the set is for output, or red if the set is for input.
The simplest way to work out which number in ttl_id corresponds with a given actual TTL is just to work down from the top left (eg the top left TTL of the Shuttler crate is the line_trigger input, which is number 40). To find id = 48, go down by 8 (likely to the next column).

**----- incomplete -- finish this later ----**

An object of the `ttl_frame` class is available in the experiment, created as `self.ttl = ttl_frame()` (where `self` is the experiment object) in `kexp.base.devices.prepare_devices`.

# Connecting a new camera

### Basler USB3 cameras

The camera is controlled via an object of the `waxx.control.cameras.basler_usb.BaslerUSB` class. It accepts the camera's serial number as an identifier, so multiple Baslers can be attached to one PC and addressed individually.

### Andor 897 EMCCD

The camera controlled via an object of the `waxx.control.cameras.andor.AndorEMCCD` class. So far it is not set up to accept any sort of identifier for the case where more than one camera is connected to the PC. It will need to be adapted for this case.

### Other cameras

This is more involved -- you'll need to write a wrapper class to interface the camera with our experiment. I'll write a separate page about this at some point.

# New device on the LAN

The Potassium experiment has many devices which are useful to access from a number of different computers. 

<details>
<summary> How our network is configured </summary>

We use unmanaged network switches in order to connect as many of our devices together as possible via Ethernet on a local area network. Any device plugged in to any port on any of the network switches can see all of the other devices.

All of the devices connected to a LAN have to have IP addresses of the same format in order to talk to each other. Common formats include `192.168.1.xxx` or `10.0.0.xxx`, but there are many others, and various formats are reserved for different types of networks. Since we are just doing a local area network for all our devices, and don't plan to route outside traffic through the network, we really don't care. We use `192.168.1.xxx`.
</details>

## Existing devices

All of our device IP addresses are listed in the `Tweezer LAN` spreadsheet (hosted on our Google drive at `G:\Shared drives\Tweezers\Spreadsheets\Tweezer LAN devices.gsheet`). This should be maintained so that we can quickly reference which IP is what, and to avoid conflicts.

## Adding a new device to a LAN

The ultimate goal is to make sure that the network adapter for your device is set to have an IP address of the appropriate format (for us, `192.168.1.xxx`), so that other devices on the LAN can talk to it.

### For an ethernet plug (including USB adapter) on a Windows computer

<details>
<summary> <b>Connecting a new computer or USB-to-ethernet adapter</b> </summary>
<br>

* Plug in your ethernet cable between the computer's adapter (or USB-to-ethernet adapter) and a network switch on the LAN
* Press the `Windows + R` keys together to bring up "Run"
* Enter `ncpa.cpl` and click "Ok" to bring up the network connections menu
* Find the entry in this list for the adapter you just connected a cable to
    * A good strategy is to plug/unplug the cable and see which entry responds to the change
* Right click the adapter and choose "Properties"
* In the list at the middle of the properties screen, find "Internet Protocol Version 4 (TCP/IPv4)
    * Click on it to highlight it
* Just below the list, click the "Properties" button to bring up the IPv4 properties
* Change the top selection to "Use the following IP address:"
* Enter the following information:
    * IP address: `192.168.1.xxx`
        * `xxx` is a 3-digit number which is not yet taken by another device on the LAN.
        * Record the address you just used in the Tweezer LAN spreadsheet.
    * Subnet mask: `255.255.255.0`
    * Default gateway: `192.168.1.0`
* The bottom selection will have changed automatically to "Use the following DNS server addresses". Leave all entries here blank.
* Click "OK". You can now close the Properties dialog.
* Add the MAC address / physical address for the network adapter to the Tweezer LAN spreadsheet spreadsheet entry for this device.
    * Open a Terminal.
    * Run `ipconfig /all`
    * Find your network adapter in the list -- it should have the IPV4 address that you just chose above.
    * Identify the physical address, and copy it into the Tweezer LAN spreadsheet.

</details>

### For a device which will be controlled over the LAN

<details>
<summary> <b>General device setup instructions</b> </summary>
<br>

For a general device that you've connected to the LAN, you first need to solve the puzzle of how to set its IP. 

Look in the manual, or look in the settings menu of the device itself to see if there is a "Network Settings" or "Ethernet Configuration" or similar menu.

Once you've found the interface, enter whatever subset of the following information that the device asks for:
* IP address: `192.168.1.xxx`
    * `xxx` is a 3-digit number which is not yet taken by another device on the LAN.
    * Record the address you just used in the Tweezer LAN spreadsheet.
* Subnet mask: `255.255.255.0`
* Default gateway: `192.168.1.0`

</details>

# Ethernet relay board

We use a [RelayPro 4 channel ethernet relay](https://relaypros.com/Relay/Device/R410PL_ETHERNET) to control things which we want to operate independently of the ARTIQ state (K sources, ARTIQ PSU interrupt for remote restart, ALS beam dump flip mirror).

You will need the NCD config tool, as well as some supporting files. [Download the repo from their GitHub page](https://github.com/ncd-io/NCD5500-Files).

<details>
<summary> <b>Controlling the Relays</b> </summary>

Navigate to the webpage for the ethernet relay. Choose "Web-i" at left. Now you have buttons to control the relays.

There is also python control class for dealing with the relays in `waxx.control.ethernet_relay.EthernetRelay`. This can be subclassed in the experiment repo (ex: `k-exp`) to add configuration-specific functionality.

</details>

<details>
<summary> <b>Connecting to a new relay board</b> </summary>
<br>

* Move the jumper near the ethernet port to the "setup"/"config" position.
* Connect the new board's ethernet to the LAN network switch.
    * The default IP of the relay boards is 192.168.1.88. There is a note in the Tweezer LAN spreadsheet that this IP should remain reserved to avoid conflicts and make setting up new boards easier.

Now you can connect to the relay board using the NCD software to configure it. To do so:
* If you haven't already, download [the GitHub repo](https://github.com/ncd-io/NCD5500-Files) for the NCD software
* Open the directory where you downloaded the repo
* Open NCD config tool by running `NCDConfigurator.exe`
* In the upper left, select the IP of the network adapter on your computer that is connected to the LAN -- this is the one with the format `192.168.1.xxx`. 
* You should see the relay board appear in the list on the left. It will be identified by its MAC address that looks like a bunch of letters and numbers in the format `xx:xx:xx:xx:xx:xx`
* In the right panel, choose "Use the Follow IP Address"
* Fill in the network info:
    * IP address: `192.168.1.xxx`
        * `xxx` is a 3-digit number which is not yet taken by another device on the LAN.
        * Record the address you just used in the Tweezer LAN spreadsheet.
    * Subnet mask: `255.255.255.0`
    * Default gateway: `192.168.1.0`
* Click "Apply Settings" at the top-center of the window

Now you should be able connect to the relay board by navigating to its IP in a browser from any computer connected to the LAN. The default password is "admin".
</details>

<details>

<summary> <b>Changing button titles on the web interface</b> </summary>
<br>
Find or re-download the [NCD5500 github repo](https://github.com/ncd-io/NCD5500-Files). Navigate to the folder "html", and find the file for the relay board you have (by choosing the right number of relays). Open it in VSCode, etc, and Ctrl+F for "get_standard_ui_json". On the lines that follow, the names of the relays are defined (default: 'Relay 1', 'Relay 2', ...). You can change the name of a button on the web interface by changing those strings.

To upload your changes to the board, run NCDConfigurator.exe (provided with the GitHub repo), choose the K LAN ethernet interface IP for your PC at the top left, and select your board. Under the "Connection" panel, change the "Work As" option to "3. Web-i". 

At the top of the window, select "Upload", and choose the html file you just edited. The webpage will be updated when you refresh the page.

</details>