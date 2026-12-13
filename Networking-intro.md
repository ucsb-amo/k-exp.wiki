# Networking: a very gentle introduction

For lab members new to networking. **Lab machines talk to each other on a private LAN (`192.168.1.0/24`); programs find each other by UDP broadcast, and Windows Firewall must let that traffic through** ([Network and Firewall Setup](Network-and-Firewall-Setup)).

## The basics

| Term | Plain meaning |
|---|---|
| **Network adapter (NIC)** | The network socket on a computer (Ethernet port or Wi-Fi). Has a factory **MAC address** (e.g. `A4:C3:F0:12:34:56`); PCS (Physics Computing Services) asks for it to register a machine on the Broida network. |
| **IPv4 address** | A computer's "phone number": four numbers 0-255, e.g. `192.168.1.76`. |
| **DHCP** | Automatic address handout by a server. Not used on our LAN: addresses are fixed by hand so instruments are always found. |
| **LAN** | Machines connected directly (same building), no internet involved. Ours is `192.168.1.0/24` (hosts `192.168.1.1` to `.254`). |
| **Switch** | The box the Ethernet cables plug into, like a power strip for network cables. Forwards each packet only to the right port (a hub would send it to every port). Ours are unmanaged: any device on any switch port sees all the others. |
| **Subnet (`/24`)** | The first 24 bits are the network, the last 8 the host. Machines on one subnet talk without a router. |
| **Port** | Number 0-65535 that picks the program on a machine: `192.168.1.76:50099`. Only one program can listen on a port at a time. |
| **Unicast / broadcast** | Unicast goes to one machine. Broadcast goes to everyone on the subnet (`192.168.1.255` for ours). Waxx servers broadcast "I'm here, at this IP and port" every ~0.5 s (**service discovery**), so no one types an address. Every PC must receive every broadcast, so too many from one PC is a problem (see the kong entry at the bottom). |
| **Server / client** | A server waits for connections; a client starts them. One PC can be both. |
| **Firewall** | Software that allows or blocks incoming traffic by program, port or source address. |

### See your adapters (Windows)

> 📷 **Screenshot needed:** The "Network Connections" window (opened with `ncpa.cpl`) listing the Ethernet adapters and Wi-Fi, with one adapter greyed out (disconnected) and one showing its network name.
> Save as `images/networking-intro-ncpa.png` and replace this box with `![Network Connections window listing the adapters](images/networking-intro-ncpa.png)`.

Press **Win + R**, type `ncpa.cpl`, Enter. A greyed icon means disconnected or disabled; a coloured one has an active connection. To see which adapter has which address, run `ipconfig /all` in a terminal.

### Common ports

| Port | Use |
|---|---|
| 80 / 443 | HTTP / HTTPS |
| 22 | SSH |
| 50099 | Waxx service-discovery beacons (UDP) |

## Broida network vs lab LAN

- **Broida network:** campus Ethernet run by PCS. Wall ports you register with PCS reach the internet.
- **Lab LAN:** private, our rack only. Lab traffic never touches Broida, the campus or the internet. Link speeds go up to 10 Gbit/s.
- A PC can be on both with two adapters (two entries in `ncpa.cpl`).
- **VLAN99** ("instrument network"): PCS wall ports in different rooms that behave as one flat network. Rooms can talk at LAN speed, and the traffic is not exposed to campus. It is separate from our in-rack LAN.

```
Internet -> Campus network -> Broida network -> Wall port -> Your PC (public IP)

        Lab LAN (our rack, traffic stays here)
        ARTIQ PC --- Switch --- Analysis PC
                       |
                 Laser controller
```

<details>
<summary><b>Reference: link speeds (1G / 5G / 10G)</b></summary>

## Link speeds

| Name | Speed | Typical use |
|---|---|---|
| 1G | ~125 MB/s | Standard lab Ethernet |
| 5G | ~625 MB/s | Newer desktops and laptops |
| 10G | ~1,250 MB/s | Servers, NAS, Sinara crate |

- A link runs at the speed of its slower end (10G card in a 1G port = 1G).
- An Andor EMCCD image is a few MB, so 1G is plenty. We use 10G between the ARTIQ PC and the analysis PC for low latency and fast copies.

</details>

## Servers and clients in our lab

Today all the servers run on kong, so these pairs often talk on one PC; the same code works across PCs.

| Server | Client | What happens |
|---|---|---|
| `LiveODServer` (inside the liveOD GUI) | `LiveODClient` (inside the running experiment) | Experiment says "new run starting"; liveOD starts the camera |
| `MonitorServer` (the monitor server) | `MonitorClient` (the device-control GUI) | GUI asks "what is the DDS frequency?"; server replies |

## Ping

`ping 192.168.1.76` checks a machine is reachable. Replies on our LAN take under 1 ms.

- **"Request timed out" / "Destination host unreachable":** the machine is off, on another subnet, or a firewall blocks it.

## Firewalls

- Windows blocks incoming traffic unless a rule allows it. **Block rules always win over allow rules.**
- A new program opening a listening port triggers a pop-up. **Allow** makes an allow rule; **Cancel or closing it makes a hidden block rule**, a common cause of mysterious failures (e.g. on `python.exe`).
- Setup for the lab: [Network and Firewall Setup](Network-and-Firewall-Setup).

<details>
<summary><b>Reference: worked example, how the experiment finds liveOD</b></summary>

## Worked example: how the experiment finds liveOD

The addresses are illustrative (today liveOD runs on kong, the main control PC, `192.168.1.76`; see [Starting up the experiment](Starting-up-the-experiment)). The mechanism is the same when server and client are different PCs, as here.

1. liveOD GUI runs on the analysis PC (`192.168.1.79`); `LiveODServer` opens a ZMQ socket (a message-passing network socket) on a random port (say `54321`).
2. It broadcasts a UDP packet to `192.168.1.255:50099`:
   ```
   {"server_id": "live_od", "ip": "192.168.1.79", "port": 54321}
   ```
3. The ARTIQ PC (`192.168.1.76`) is on the same subnet; `_ServiceDiscoveryRegistry` in the experiment process caches `"live_od" -> (192.168.1.79, 54321)`.
4. `LiveODClient.__init__` calls `_registry.discover("live_od")` and gets that address.
5. In `init_kernel()`, `LiveODClient.init_run(...)` sends a ZMQ message to `tcp://192.168.1.79:54321`; liveOD spawns a `CameraBaby` (its camera-control thread) to run the camera.

No one types an IP address; the broadcast does it.

</details>

## Network problems we have seen

Newest first. Add new ones here.

- **Kong drops off the lab network when all its servers run** (2026-11-20). Kong (the main control PC, `192.168.1.76`) sent 60 discovery broadcasts per second and the lab switch paused its port. Fixed by turning Flow Control off on kong's lab adapter and sending each broadcast once instead of twice. [Details in Demons](Demons#kong-drops-off-the-lab-network-when-all-its-servers-are-running).
- **Kong's servers advertised its Broida address, not its lab address** (2026-11-19). Clients with a Broida connection reached kong the wrong way and liveOD's camera host refused them. Fixed in beacon (commit `9064b7f`): a PC with a `192.168.1.x` address always advertises that one.
