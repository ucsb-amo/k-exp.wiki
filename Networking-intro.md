# Networking — a very gentle introduction

This page is for lab members who have never had to think about networking before.
No prior knowledge assumed.

---

## What is a network adapter?

Every computer that connects to a network — wired or wireless — does so through a
**network adapter** (also called a **network interface card**, or NIC).  Think of it
as the plug socket on the computer that a network cable goes into.  A laptop will
also have a Wi-Fi adapter, which is the same idea but wireless.

Each adapter has a unique hardware identifier burned into it at the factory called a
**MAC address** (e.g. `A4:C3:F0:12:34:56`).  You can ignore this most of the time,
but PCS (Physics Computing Services) uses it when registering a machine on the Broida
network.

### Viewing your network adapters on Windows

Press **Win + R**, type `ncpa.cpl`, and hit Enter.  This opens the **Network
Connections** window and shows every adapter on the machine — both wired Ethernet
ports and Wi-Fi.  A greyed-out icon means the adapter is disconnected or disabled; a
coloured icon means it has an active connection.

---

## IPv4 addresses — the "phone number" of a computer

Every device on a network gets an **IP address** — a number that uniquely identifies
it on that network.  The kind we use day-to-day is called **IPv4**, and it looks like
four numbers separated by dots:

```
192.168.1.76
```

Each of the four numbers is between 0 and 255.  When you want to send data *to* a
machine, you address it by its IP.

### How does a machine get its IP?

Usually automatically, via a protocol called **DHCP**.  A DHCP server (often built
into a router) hands out addresses from a pool when a machine connects.  On our lab
LAN, IP addresses are assigned statically (fixed by hand) so that the same machine
always has the same address — important when experiments need to find instruments
reliably.

---

## What is a LAN?

A **LAN** (Local Area Network) is a group of computers and devices that are
connected *directly* to each other — physically, in the same building or room — and
can talk to each other at high speed without going through the internet.

Our lab has its own LAN.  The machines on it (ARTIQ server, analysis PCs, laser
controllers, etc.) can send data between each other at up to 10 gigabits per second
without leaving the building.

---

## Broida network vs the lab LAN

The **Broida network** is the campus Ethernet run by PCS that connects all offices
and labs in Broida Hall to the physics department and, from there, to the internet.
When you plug a computer into a wall port and register it with PCS, the machine
appears on the Broida network and can reach the internet.

The **lab LAN** is separate.  It is a private network just for our experiment
machines.  Traffic between lab machines never leaves the rack — it never touches
Broida, the campus network, or the internet.

```
Internet ──► Campus network ──► Broida network ──► Wall port ──► Your PC
                                                                  (public IP)

                   Lab LAN (our rack)
        ┌────────────────────────────────┐
        │  ARTIQ PC ── Switch ── Analysis PC  │
        │              │                    │
        │          Laser controller         │
        └────────────────────────────────┘
                (traffic stays here)
```

A machine can be on *both* — it just needs two network adapters (one for Broida, one
for the lab LAN).  In `ncpa.cpl` you would see two entries.

---

## VLAN99 — the physics department's isolated network

PCS maintains a special set of wall ports around Broida called **VLAN99** (sometimes
called the "instrument network" or "isolated network").

Normally, two wall ports in different rooms are on different network segments and
cannot talk to each other without going through PCS routers first.  VLAN99 is
different: PCS has configured a specific group of ports so that anything plugged into
*any* VLAN99 port appears to be on the same flat network as everything else on VLAN99
— as if there were a single giant cable connecting all those ports directly.

**What this means for us:**

- A machine in one room can communicate directly (at LAN speed, low latency) with a
  machine in a different room, as long as both are on VLAN99 ports.
- VLAN99 traffic does *not* pass through the Broida internet router, so it is not
  exposed to the campus network.
- It is still separate from our in-rack lab LAN — we just use whichever is more
  convenient for a given connection.

---

## What is a network switch?

A **network switch** is the box that all the Ethernet cables plug into in our rack.
It works like a power strip, but for network cables: you plug multiple devices into
it and they can all communicate with each other.

```
        ┌──────────────────────────────────┐
        │           Network Switch          │
        │  [port1] [port2] [port3] [port4] │
        └──┬──────────┬────────┬───────────┘
           │          │        │
       ARTIQ PC   Analysis   Laser
                    PC      controller
```

Each port on the switch is its own independent connection.  The switch reads the MAC
address of each incoming packet and forwards it only to the port where the destination
device is connected — not to everyone at once (that would be a **hub**, which is
older and less efficient).

Our rack switch provides the backbone of the lab LAN.

---

## Connection speeds — 1G vs 5G vs 10G

When people talk about "a 1 gigabit connection" they mean the maximum rate at which
data can flow across that link.

| Name | Speed | Typical use |
|---|---|---|
| 1 Gigabit (1G, GbE) | ~125 MB/s | Standard office/lab Ethernet |
| 5 Gigabit (5G, 5GbE) | ~625 MB/s | High-end desktops, newer laptops |
| 10 Gigabit (10G, 10GbE) | ~1,250 MB/s | Servers, high-speed NAS, Sinara crate |

The speed of the *link* is limited by the slowest device at either end — if your PC
has a 10G card but plugs into a 1G port on the switch, you get 1G.

For context: a typical camera image from our Andor EMCCD is a few MB.  Even a 1G
link can stream those images faster than the camera can produce them.  We use 10G
links between the ARTIQ PC and the analysis PC mainly to keep software latency low
and to allow fast data copies.

---

## Subnets — dividing up the address space

With millions of possible IP addresses, networks use a **subnet** to define which
addresses are "local" (reachable without going through a router) and which are
"remote" (need a router to reach).

A subnet is written as an IP address plus a **prefix length**, for example:

```
192.168.1.0/24
```

The `/24` means "the first 24 bits are the network part; the last 8 bits identify
the individual host."  In practice for `192.168.1.0/24`:

- Valid host addresses: `192.168.1.1` through `192.168.1.254`
- All of these addresses are on the same subnet — they can talk to each other
  directly without a router

Our lab LAN uses the `192.168.1.0/24` subnet.  Every device on the LAN has an
address like `192.168.1.X`.

---

## Ports — the "apartment number" inside an address

An IP address gets a packet to the right *machine*.  A **port number** gets it to the
right *program* on that machine.

Ports are numbers from 0 to 65535.  When a program wants to receive network
connections it "listens" on a port.  Examples:

| Port | Typically used for |
|---|---|
| 80 | HTTP (websites) |
| 443 | HTTPS (secure websites) |
| 22 | SSH (remote terminal) |
| 50099 | Our Waxx service-discovery beacons |

When you connect to a server you specify both: `192.168.1.76:50099` means "machine
at `192.168.1.76`, program listening on port `50099`."

The OS prevents two programs from listening on the same port at the same time (on the
same machine).

---

## Broadcasts

Normally network packets are **unicast** — addressed to one specific machine.  A
**broadcast** is a packet addressed to *everyone* on the subnet at once.

The broadcast address for `192.168.1.0/24` is `192.168.1.255`.  Any packet sent to
that address is delivered to every device on the subnet.

We use broadcast for **service discovery**: when a Waxx server starts, it
periodically sends a small UDP broadcast to `192.168.1.255:50099` saying "I'm here,
my name is `live_od`, and you can reach me at `192.168.1.76:54321`."  Any client on
the LAN hears this and knows where to connect — no one has to know the port number in
advance.

Broadcasts are not free: every device on the subnet has to receive each one.  Too many
from one PC has taken kong off the network before (see
[Network problems we have seen](#network-problems-we-have-seen)).

---

## Ping — checking if a machine is reachable

`ping` is the simplest network diagnostic tool.  It sends a small "are you there?"
packet to a target IP and waits for a reply.

```cmd
ping 192.168.1.76
```

If the machine is alive and not blocking ICMP, you get replies back with a round-trip
time in milliseconds.  If you get "Request timed out" or "Destination host
unreachable", the machine is either off, on a different subnet, or a firewall is
blocking it.

Typical round-trip times on our LAN: < 1 ms.  To the internet: tens to hundreds of ms.

---

## Servers and clients

These two words come up everywhere.  The idea is simple:

- A **server** is a program that *waits* for connections.  It listens on a port and
  responds when someone talks to it.
- A **client** is a program that *initiates* a connection to a server.

The same physical machine can run a server, a client, or both at the same time.

### Examples in our lab

| Server | Client | What happens |
|---|---|---|
| `LiveODServer` (in the liveOD GUI, on the analysis PC) | `LiveODClient` (in the experiment, on the ARTIQ PC) | Experiment sends "new run starting", liveOD starts the camera |
| `MonitorServer` (running on the ARTIQ PC) | `MonitorClient` (in the device-control GUI) | GUI asks "what is the DDS frequency?", server replies |
| A web server at `physics.ucsb.edu` | Your browser | You type a URL, browser connects to port 443, server sends back the page |

A useful mental model: the server is like a restaurant (it stays in one place and
waits for customers), and the client is like you (you go to the restaurant and place
an order).

---

## Firewalls — a bouncer for network traffic

A **firewall** is software (or hardware) that inspects network packets and decides
whether to let them through or block them.

Windows Firewall runs on every Windows PC and checks every incoming connection
against a list of rules:

- **Allow rule**: packets matching this rule get through
- **Block rule**: packets matching this rule are dropped

Rules can match on things like:
- Which program is receiving the connection
- Which port number
- Which source IP address or subnet

**The default Windows stance for inbound traffic is "block unless a rule allows it."**
This means a new program that opens a listening socket will be blocked until you add
an allow rule.  Windows sometimes pops up a dialog asking "do you want to allow this
app on private/public networks?" — clicking "allow" creates an allow rule; clicking
"cancel" or closing the dialog creates a *block* rule that is hard to find later.

**Block rules always win over allow rules.** If both a block rule and an allow rule
match the same packet, the packet is blocked.  This is why mysterious connectivity
failures often turn out to be a hidden block rule on python.exe.

For how we configure firewall rules for the lab, see
[Network and Firewall Setup](Network-and-Firewall-Setup).

---

## Putting it all together — a worked example

Here is what happens when the experiment `prepare()` method runs and `LiveODClient`
tries to connect to the liveOD GUI:

1. The liveOD GUI is running on the **analysis PC** (`192.168.1.79`).  Its
   `LiveODServer` started up and opened a ZMQ socket on a random port, say `54321`.

2. `LiveODServer` broadcasts a UDP packet to `192.168.1.255:50099`:
   ```
   {"server_id": "live_od", "ip": "192.168.1.79", "port": 54321}
   ```

3. The **ARTIQ PC** (`192.168.1.76`) is also on `192.168.1.0/24`, so it receives
   the broadcast.  The `_ServiceDiscoveryRegistry` running in the experiment process
   hears it and caches `"live_od" → (192.168.1.79, 54321)`.

4. `LiveODClient.__init__` calls `_registry.discover("live_od")` and gets back
   `(192.168.1.79, 54321)`.  It stores these and considers itself connected.

5. The experiment proceeds.  When `init_kernel()` runs, `LiveODClient.init_run(...)`
   sends a ZMQ message to `tcp://192.168.1.79:54321`.  The liveOD GUI receives it
   and spawns a `CameraBaby` to control the camera.

All of this happens automatically — no one typed in any IP addresses.  The broadcast
is what makes it work.

---

## Network problems we have seen

Real failures on the lab LAN, newest first.  Add to this list when you find one.

- **Kong drops off the lab network when all its servers are running** (2026-11-20).
  Kong sent 60 discovery broadcasts a second and the lab switch paused its network
  port.  Fixed by turning Flow Control off on kong's lab adapter and by sending each
  broadcast once instead of twice.
  [Full entry in Demons](Demons#kong-drops-off-the-lab-network-when-all-its-servers-are-running).
- **Kong's servers advertised its Broida address instead of its lab address**
  (2026-11-19).  Clients that also had a Broida connection reached kong over the
  wrong network, and liveOD's camera host refused them.  Fixed in beacon (commit
  `9064b7f`): a PC with a `192.168.1.x` address always advertises that one.
