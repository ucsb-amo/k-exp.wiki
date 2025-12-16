# AOM

A typical arrangement is to have an AOM driven by an RF amplifier whose RF source is an ARTIQ DDS channel from one of the Urukul cards.

<details>
<summary> <b> Typical AOM setup </b> </summary>
<br>

* Identify an available DDS channel on an Urukul card
* Determine the urukul card number and the channel number
    * The channel number goes from 0 at the top to 3 at the bottom of each card
    * The urukul card number can be tricky to determine. The best way to find it is probably to look in the device control GUI -- each column represents an urukul card, starting from `urukul0` on the left. Otherwise, consult the `device_db.py` file (for the K experiment, `kexp/util/db/device_db.py`) to see how the urukul cards are distributed among the different crates.
* Open `kexp/config/dds_id.py` where the `dds_frame` class is defined.
* Note how each DDS channel is assigned by 
</details>
<br>

One might also have a VVA between the DDS and the RF amplifier, in order to provide control over the RF power via an analog voltage.

# New device on the LAN

The Potassium experiment has many devices which are useful to access from a number of different computers. 

<details>
<summary> How our network is configured </summary>

We use unmanaged network switches in order to connect as many of our devices together as possible via Ethernet on a local area network. Any device plugged in to any port on any of the network switches can see all of the other devices.

All of the devices connected to a LAN have to have IP addresses of the same format in order to talk to each other. Common formats include `192.168.1.xxx` or `10.0.0.xxx`, but there are many others, and various formats are reserved for different types of networks. Since we are just doing a local area network for all our devices, and don't plan to route outside traffic through the network, we really don't care. We use `192.168.1.xxx`.
</details>

## Existing devices

All of our device IP addresses are listed in the `Tweezer LAN` spreadsheet (hosted on our Google drive in the `Spreadsheets` folder). This should be maintained so that we can quickly reference which IP is what, and to avoid conflicts.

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