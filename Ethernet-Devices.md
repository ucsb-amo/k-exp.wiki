The Potassium experiment has many devices which are useful to access from a number of different computers. For this reason, we use an unmanaged network switch in order to connect as many of our devices together as possible via Ethernet on a local area network.

# LAN basics

Basically, all of the devices connected to a LAN have to have IP addresses of the same format in order to talk to each other. Common formats include `192.168.1.xxx` or `10.0.0.xxx`, but there are many others, and various formats are reserved for different types of networks. Since we are just doing a local area network for all our devices, and don't plan to route outside traffic through the network, we really don't care. We use `192.168.1.xxx`.

## Adding a new device to a LAN

You need to make sure that the network adapter for your device is set to have an IP address of the appropriate format (for us, `192.168.1.xxx`).

<details>
<summary>
For a Windows computer, or a USB-to-ethernet adapter plugged into a Windows computer.
</summary>
Press the `Windows + R` keys together to bring up "Run". 
Enter `ncpa.cpl` and click "Ok" to bring up the network connections menu.
</details>


All of our device IP addresses are listed in the `K LAN` spreadsheet (hosted on our Google drive).