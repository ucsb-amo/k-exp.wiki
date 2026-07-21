# Network and Firewall Setup

This page documents the one-time Windows Firewall configuration required for the
Waxx service-discovery system to work across the lab machines.

> **Lab members:** actual hostnames, IP addresses, and ready-to-run commands with real
> values are in the [private config doc](https://drive.google.com/open?id=1xOIJiGYJBVjtyat_tmTiF8vW1fJ6ouxt&usp=drive_fs)
> (restricted GDrive — lab access only).

## Architecture overview

All Waxx servers (precilaser, ALS laser, magnetometer, liveOD, monitor) run on the
**server PC** (the ARTIQ host).  Each server broadcasts a UDP beacon every ~0.5 s on
port 50099 advertising its `server_id` and the ephemeral TCP port it is listening on.
Client machines (analysis PCs, GUI workstations) listen for these beacons and connect
to whichever port was most recently advertised.

```
Server PC  ──(UDP 50099 broadcast)──►  Client PC
           ◄──(TCP dynamic port)──────
```

Because all TCP ports are dynamic (assigned by the OS on each server start), Windows
Firewall rules must allow the entire ephemeral port range rather than individual ports.

## Security model

Windows Firewall's default inbound policy is **block everything** unless an explicit
allow rule matches.  All rules on this page restrict `RemoteAddress` to the lab LAN
subnet, so:

- Traffic from the lab subnet → allowed for the specific ports and executables listed below.
- Traffic from outside the lab subnet (internet, campus network, other VLANs) → blocked
  by the default policy.  No extra rules are needed to achieve this.

Before relying on this, verify the default inbound policy on the server machine:

```powershell
Get-NetFirewallProfile | Select-Object Name, DefaultInboundAction | Format-Table -AutoSize
```

All three profiles (Domain, Private, Public) should show `Block` or `NotConfigured`.
`NotConfigured` means the Windows built-in factory default is in effect, which is
**Block** — this is safe.  Only `Allow` is a problem: if any profile shows `Allow`,
that machine's firewall is effectively open and the subnet-scoped rules below offer no
meaningful protection — fix the default policy before proceeding.

---

## Set the lab LAN to the Private network profile

Windows applies one of three firewall profiles to each network adapter:
**Domain**, **Private**, or **Public**.  A freshly installed machine or a new network
connection often defaults to **Public**, which is why Windows pops up the security
alert asking whether to allow inbound connections on "public" networks.

For a trusted lab LAN you should switch the profile to **Private**.  Two benefits:

- The firewall pop-up will no longer ask about public network access — clicking
  "Private networks" in the popup won't create a public rule.
- Rules can be scoped with `-Profile Private` so they are automatically inactive
  when the machine is taken to an untrusted (public) network.

### Check the current profile

```powershell
Get-NetConnectionProfile | Select-Object Name, NetworkCategory, InterfaceAlias | Format-Table -AutoSize
```

Look for the adapter on the lab LAN subnet.  If its `NetworkCategory` is `Public`, change it:

### Switch the lab LAN adapter to Private

Use the lab subnet prefix to auto-detect the right adapter — no need to know the adapter name.
`<LAB_SUBNET_PREFIX>` is the first three octets of the lab subnet (e.g. `192.168.1.`);
see the private config doc for the value used in this lab.

```powershell
# Replace <LAB_SUBNET_PREFIX> with e.g. "192.168.1."
$labIface = Get-NetIPAddress -AddressFamily IPv4 |
    Where-Object { $_.IPAddress -like "<LAB_SUBNET_PREFIX>*" } |
    Select-Object -ExpandProperty InterfaceIndex -First 1

Get-NetConnectionProfile -InterfaceIndex $labIface |
    Set-NetConnectionProfile -NetworkCategory Private
```

Re-run `Get-NetConnectionProfile` to confirm the change.  After this, firewall pop-ups
for programs listening on that adapter will default to the Private profile, and no
public-network rules will be created automatically.

---

## Server PC setup

Run the following in an **admin PowerShell** on the server machine.

### 1 — Remove any Python block rules

Windows Firewall sometimes creates per-executable block rules the first time Python
opens a listening socket (if the pop-up is dismissed or "Block" is clicked).  These
override all allow rules and must be removed first.

```powershell
# Identify Python block rules (review before deleting)
Get-NetFirewallRule -Direction Inbound -Action Block |
    Get-NetFirewallApplicationFilter |
    Where-Object { $_.Program -match "python" }
```

If the output lists Python entries, delete them:

```powershell
Get-NetFirewallRule -Direction Inbound -Action Block |
    Where-Object { ($_ | Get-NetFirewallApplicationFilter).Program -match "python" } |
    Remove-NetFirewallRule
```

### 2 — Allow inbound TCP on ephemeral ports (from lab subnet)

This lets client machines connect to whichever TCP ports the Waxx servers bind at
runtime.  Restrict to the lab subnet so the rule does not open ports to the internet.

```powershell
New-NetFirewallRule -DisplayName "WaxxServers-IN" `
    -Direction Inbound -Action Allow `
    -Protocol TCP -LocalPort 49152-65535 `
    -RemoteAddress "<LAB_SUBNET_CIDR>" `
    -Profile Any
```

Replace `<LAB_SUBNET_CIDR>` with your lab subnet in CIDR notation
(e.g. `192.168.1.0/24`).  See the private configuration document for the
specific value used in this lab.

### 3 — Allow the Python executable explicitly (prevents future pop-up blocks)

The firewall rule targets the virtual environment's `python.exe` directly.  uv creates
a real Python executable copy inside the venv, so Windows Firewall tracks it
independently from the base interpreter.

Using the `%CODE%` system environment variable makes this rule portable — set it once
on each machine and the path resolves correctly everywhere:

```powershell
# Step 0: set CODE as a system-level env var (must be Machine scope, not User)
[System.Environment]::SetEnvironmentVariable("CODE", "C:\path\to\your\code", "Machine")
# Restart PowerShell after running this.
```

```powershell
New-NetFirewallRule -DisplayName "Python kexp/waxx (Inbound)" `
    -Direction Inbound -Action Allow `
    -Program "%CODE%\.venv\Scripts\python.exe" `
    -Profile Any -RemoteAddress "<LAB_SUBNET_CIDR>"
```

> **Note:** `%CODE%` must be a **system** (Machine-scope) environment variable.
> Windows Firewall is a system service and cannot read user-scoped variables.
> Set the actual path value in the private configuration document.

### 3b — Allow the uv executable (if using `uv run`)

If you launch experiments or servers with `uv run ...` (e.g. `uv run python myexpt.py`
or `uv run artiq_master`), Windows Firewall sees **uv.exe** as the process opening
ports, not `python.exe`.  `uv.exe` lives inside the user's `AppData\Local\uv\` folder,
so its path varies by machine and user.

Windows Firewall rules cannot store user-scoped environment variables such as
`%LOCALAPPDATA%` directly (Firewall is a system service).  However, you can use
`$env:LOCALAPPDATA` in the PowerShell command that *creates* the rule — PowerShell
expands it to the literal path at rule-creation time, and that resolved path is what
gets stored in the rule.

First verify the executable exists:

```powershell
Test-Path "$env:LOCALAPPDATA\uv\uv.exe"
```

If `True`, create the allow rule:

```powershell
$uvExe = "$env:LOCALAPPDATA\uv\uv.exe"
New-NetFirewallRule -DisplayName "uv runner (Inbound)" `
    -Direction Inbound -Action Allow `
    -Program $uvExe `
    -Profile Private -RemoteAddress "<LAB_SUBNET_CIDR>"
```

If `Test-Path` returns `False`, uv may have been installed system-wide; check
`"$env:ProgramFiles\uv\uv.exe"` and adjust the path accordingly.

> **Why `-Profile Private` here?**  Once the lab LAN is set to Private (see above),
> using `-Profile Private` means this rule is inactive when the machine is on a public
> network — no extra exposure if the PC is taken off-campus.

---

### 4 — (Optional) Allow UDP 50099 inbound

Only needed if the server machine also runs GUI clients that need to receive beacons
from other servers.

```powershell
New-NetFirewallRule -DisplayName "WaxxDiscovery-IN" `
    -Direction Inbound -Action Allow `
    -Protocol UDP -LocalPort 50099 `
    -RemoteAddress "<LAB_SUBNET_CIDR>" `
    -Profile Any
```

---

## Client PC setup

Run the following in an **admin PowerShell** on each client/analysis machine.

### 1 — Allow UDP 50099 inbound (beacon reception)

```powershell
New-NetFirewallRule -DisplayName "WaxxDiscovery-IN" `
    -Direction Inbound -Action Allow `
    -Protocol UDP -LocalPort 50099 `
    -RemoteAddress "<LAB_SUBNET_CIDR>" `
    -Profile Any
```

That is the only rule a pure-client machine needs.  Outbound TCP (to connect to server
ports) is allowed by Windows Firewall by default.

---

## Verification

### Confirm rules are applied correctly

```powershell
Get-NetFirewallRule | Where-Object { $_.DisplayName -match "Waxx" } |
    Select-Object DisplayName, Direction, Profile, Enabled, Action |
    Format-Table -AutoSize

Get-NetFirewallRule | Where-Object { $_.DisplayName -match "Waxx" } |
    Get-NetFirewallPortFilter | Format-Table -AutoSize

Get-NetFirewallRule | Where-Object { $_.DisplayName -match "Waxx" } |
    Get-NetFirewallAddressFilter | Format-Table -AutoSize
```

### Test beacon reception (run on the client machine)

Paste into a Python terminal; you should see one line per server every ~0.5 s:

```python
import socket, time, json
s = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
s.setsockopt(socket.SOL_SOCKET, socket.SO_REUSEADDR, 1)
s.setsockopt(socket.SOL_SOCKET, socket.SO_BROADCAST, 1)
s.settimeout(0.5)
s.bind(('0.0.0.0', 50099))
print("Listening for beacons on UDP 50099 for 10 s...")
deadline = time.monotonic() + 10
while time.monotonic() < deadline:
    try:
        data, addr = s.recvfrom(1024)
        print(f"From {addr}: {data.decode()}")
    except socket.timeout:
        pass
s.close()
```

Expected output (one line per server per beacon interval):
```
From ('<SERVER_IP>', XXXXX): {"server_id": "monitor", "ip": "<SERVER_IP>", "port": YYYYY}
From ('<SERVER_IP>', XXXXX): {"server_id": "precilaser", "ip": "<SERVER_IP>", "port": YYYYY}
...
```

### Verify a server is listening (run on the server machine)

```powershell
netstat -an | findstr "<PORT>"
```

Expected: `0.0.0.0:<PORT>` — the server is reachable from all interfaces.  
`127.0.0.1:<PORT>` means it is loopback-only and cannot accept remote connections.  
No output means the server process is not running.

---

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| Beacon test shows nothing | UDP 50099 blocked on client | Add `WaxxDiscovery-IN` rule on client |
| Beacons arrive but GUI times out (`WinError 10060`) | Python block rule on server, or server-side TCP rule missing | Steps 1–2 on server |
| `WinError 10061` (connection refused, instant) | Server process not running | Start the server |
| GUI shows "connected" but no data | Stale cached port after server restart | GUI auto-rediscovers within ~1 s; wait or restart GUI |
| Wrong IP in beacon (campus IP instead of lab IP) | Multiple NICs; beacon went out wrong adapter | Check `_get_local_ip()` log on server; lab subnet probe takes priority |
