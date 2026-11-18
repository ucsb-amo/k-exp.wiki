We use a [RelayPro 4 channel ethernet relay](https://relaypros.com/Relay/Device/R410PL_ETHERNET) to control things which we want to operate independently of the ARTIQ state (K sources, ARTIQ PSU interrupt for remote restart, ALS beam dump flip mirror).

You will need the NCD config tool, as well as some supporting files. [Download the repo from their GitHub page](https://github.com/ncd-io/NCD5500-Files).

## Controlling the Relays
Navigate to the webpage for the ethernet relay. Choose "Web-i" at left. Now you have buttons to control the relays.

You can also drive the relays from Python: `from kexp import EthernetRelay` exposes named methods like `source_on`/`source_off`, `read_source_status`, `read_relay_status`, `kill_magnets`/`enable_magnets`, `restart_artiq`, `toggle_artiq_main_power`, and `artiq_satellites_on`/`off`. From a terminal: `python -m kexp.control.ethernet_relay status | source on|off | magnets on|off | artiq-restart all|main|satellites`.

### One user at a time: the interlock server owns the relay (since 2026-11-17)

The board accepts **one TCP connection at a time**. When every dashboard's relay panel, the interlock server and scripts each opened their own connection (a new one every few seconds), the board refused the overlaps all day and, several times in 2026-11, stopped answering port 2101 until it was power cycled.

Now the **interlock server is the board's only user**. `EthernetRelay` is a client of the interlock server (same methods as before); so are the Ethernet Relay panels and remote control. The interlock server reads all four relays every 5 s; panels show that reading.

- Enabling the magnets from anywhere goes through the interlock's checks (refused while tripped, before PLC data, while the relay is not answering).
- ARTIQ restarts run as a job on the interlock server; one that is interrupted restores the crates' power.
- With no interlock server running, `kill_magnets()` and `source_off()` still go to the board directly (switching off is always safe); everything else raises.
- Do not open the board directly (`EthernetRelayDirect`, raw sockets, `relay_talk`-style notebooks) while the interlock server runs: that is a second user again. The Web-i page (port 80) and the NCD config tool are for setup; stop the interlock server first if the config tool needs the board.

## Connecting to a new relay board
Move the jumper near the ethernet port to the "setup"/"config" position. Connect the board to an ethernet port on your computer. Go to adapter options (Win + R, run ncpa.cpl), right click the adapter it is connected to, and choose "Properties". Find "Internet Protocol Version 4 (TCP/IPv4)", select it, and click the Properties button.

The default IP of the relay boards is 192.168.1.88. You need to change the static IP of the network adapter that the board is connected to so that it is on the same subnet (192.168.1.xx). Choose a number on that subnet and put it in for the IP address. Subnet mask is 255.255.255.0, and default gateway is 192.168.1.0.

Note: this is the same subnet that we use for the K LAN, and things might get confusing due to address conflicts. If the computer you are on is connected to the K LAN, temporarily disable the network adapter that connects to the K ethernet switch. Remember to re-enable it after you are done.

Now you can connect to the relay board using the NCD config tool. In the upper right select the IP of the network adapter the board is connected to (the one you just chose). You should see the relay board appear in the list on the left. On the right panel, choose "Use the Follow IP Address." Put in whatever you want the IP address to be on the K LAN, of the form 192.168.1.xx. Make sure it does not conflict with existing addresses on the LAN by consulting the spreadsheet (Tweezer Gdrive, "Spreadsheets" folder). Same subnet mask and default gateway as before. You can leave DNS server blank.

Now you can connect to the relay board by navigating to its IP in a browser from a computer connected to the K LAN. The default password is "admin".

## Changing button titles on the web interface

Find or re-download the [NCD5500 github repo](https://github.com/ncd-io/NCD5500-Files). Navigate to the folder "html", and find the file for the relay board you have (by choosing the right number of relays). Open it in VSCode, etc, and Ctrl+F for "get_standard_ui_json". On the lines that follow, the names of the relays are defined (default: 'Relay 1', 'Relay 2', ...). You can change the name of a button on the web interface by changing those strings.

To upload your changes to the board, run NCDConfigurator.exe (provided with the GitHub repo), choose the K LAN ethernet interface IP for your PC at the top left, and select your board. Under the "Connection" panel, change the "Work As" option to "3. Web-i". 

At the top of the window, select "Upload", and choose the html file you just edited. The webpage will be updated when you refresh the page.