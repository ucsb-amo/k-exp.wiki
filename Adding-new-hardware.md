# Adding a new device to the LAN

The Potassium experiment has many devices which are useful to access from a number of different computers. For this reason, we use unmanaged network switches in order to connect as many of our devices together as possible via Ethernet on a local area network.

All of the devices connected to a LAN have to have IP addresses of the same format in order to talk to each other. Common formats include `192.168.1.xxx` or `10.0.0.xxx`, but there are many others, and various formats are reserved for different types of networks. Since we are just doing a local area network for all our devices, and don't plan to route outside traffic through the network, we really don't care. We use `192.168.1.xxx`.

## Existing devices

All of our device IP addresses are listed in the `Tweezer LAN` spreadsheet (hosted on our Google drive in the `Spreadsheets` folder). This should be maintained so that we can quickly reference which IP is what, and to avoid conflicts.

## Adding a new device to a LAN

You need to make sure that the network adapter for your device is set to have an IP address of the appropriate format (for us, `192.168.1.xxx`).

### For an ethernet plug (including USB adapter) on a Windows computer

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

### For a device which will be controlled over the LAN

For a general device that you've connected to the LAN, you first need to solve the puzzle of how to set its IP. Look in the manual, or look in the settings menu of the device itself to see if there is a "Network Settings" or "Ethernet Configuration" or similar menu. Then enter whatever subset of the following information that the device asks for:
* IP address: `192.168.1.xxx`
    * `xxx` is a 3-digit number which is not yet taken by another device on the LAN.
    * Record the address you just used in the Tweezer LAN spreadsheet.
* Subnet mask: `255.255.255.0`
* Default gateway: `192.168.1.0`