# Network and Firewall Setup

One-time Windows Firewall setup so Waxx service discovery works across the lab PCs. **Run the PowerShell below as administrator; the server PC needs the TCP and Python rules, every client PC needs the UDP 50099 rule.**

> Real hostnames, IPs and ready-to-run commands are in the [private config doc](https://drive.google.com/open?id=1xOIJiGYJBVjtyat_tmTiF8vW1fJ6ouxt&usp=drive_fs) (restricted GDrive, lab only). Below, `<LAB_SUBNET_CIDR>` is the lab subnet (e.g. `192.168.1.0/24`) and `<LAB_SUBNET_PREFIX>` its first three octets (e.g. `192.168.1.`).

## Quick route: the script does all of this

On a lab PC whose MAC address is in the `Tweezer LAN` spreadsheet ([Adding new hardware](Adding-new-hardware#new-device-on-the-lan)), run `code\setup\setup.bat -Network` (or `kexp\_bat\set_adapter_ip.bat`, which asks for administrator rights). It runs `beacon\beacon\network\set_adapter_ip.ps1`, which, for the adapter whose MAC is in the sheet:

- sets the static lab IP (mask from the sheet, **no default gateway**) and the lab connection to the Private profile (step 2 in the by-hand reference below);
- removes Python block rules (step 3 of the reference), and adds `WaxxDiscovery-IN` (UDP 50099), `WaxxServers-IN` (TCP 49152-65535), `Python netgui (Inbound)` (the venv's `python.exe`) and `uv runner (Inbound)`, each limited to `192.168.1.0/24`; rules that already exist are skipped.

It is the same set as the by-hand steps below (the Python rule is named `Python netgui (Inbound)` instead of `Python kexp/waxx (Inbound)`), applied to every PC alike. Do the by-hand steps to fix one rule, or on a PC the script cannot handle. Afterwards run section 5 (Verify).

## How it works

- All Waxx servers (precilaser, ALS laser, magnetometer, liveOD, monitor) run on the **server PC** (the ARTIQ host, **kong**, `192.168.1.76`; the other lab PCs are clients).
- Each sends a UDP beacon every ~0.5 s to port **50099** with its `server_id` and its TCP port. Clients listen and connect to the latest port.
- TCP ports are assigned by the OS at each server start, so rules must allow the whole ephemeral range.
- Every rule is limited to the lab subnet; everything else stays blocked by Windows' default inbound policy.

```
Server PC --(UDP 50099 broadcast)--> Client PC
          <--(TCP dynamic port)-----
```

<details>
<summary><b>Reference: by-hand steps 1-4 (what the script automates)</b></summary>

## 1. Check the default policy

```powershell
Get-NetFirewallProfile | Select-Object Name, DefaultInboundAction | Format-Table -AutoSize
```

- [ ] Domain, Private and Public all show `Block` or `NotConfigured` (both safe).
  - ⚠️ If any shows `Allow`, the firewall is effectively open. Fix that first.

## 2. Set the lab LAN to the Private profile

New connections often default to **Public**, which triggers the security pop-up. Private lets rules apply only on the lab network (`-Profile Private`).

> 📷 **Screenshot needed:** The "Windows Security Alert" pop-up ("Windows Defender Firewall has blocked some features of this app") for `python.exe`, with the Private/Public network check boxes and the **Allow access** and **Cancel** buttons visible.
> Save as `images/firewall-windows-security-alert.png` and replace this box with `![Windows Security Alert for python.exe](images/firewall-windows-security-alert.png)`.

When this pop-up appears, tick **Private networks** and click **Allow access**. **Cancel or closing it creates a hidden Block rule** (step 3 removes those).

- [ ] Check: `Get-NetConnectionProfile | Select-Object Name, NetworkCategory, InterfaceAlias | Format-Table -AutoSize`
- [ ] If the lab adapter is `Public`, switch it (finds the adapter by subnet prefix):
    ```powershell
    $labIface = Get-NetIPAddress -AddressFamily IPv4 |
        Where-Object { $_.IPAddress -like "<LAB_SUBNET_PREFIX>*" } |
        Select-Object -ExpandProperty InterfaceIndex -First 1
    Get-NetConnectionProfile -InterfaceIndex $labIface |
        Set-NetConnectionProfile -NetworkCategory Private
    ```
- [ ] Re-run the check to confirm.

## 3. Server PC (admin PowerShell)

- [ ] **Remove Python block rules first.** Windows makes them when the pop-up is dismissed or "Block" is clicked, and they override every allow rule.
    ```powershell
    # review first
    Get-NetFirewallRule -Direction Inbound -Action Block |
        Get-NetFirewallApplicationFilter | Where-Object { $_.Program -match "python" }
    # delete
    Get-NetFirewallRule -Direction Inbound -Action Block |
        Where-Object { ($_ | Get-NetFirewallApplicationFilter).Program -match "python" } |
        Remove-NetFirewallRule
    ```
- [ ] **Allow inbound TCP on ephemeral ports** from the lab subnet:
    ```powershell
    New-NetFirewallRule -DisplayName "WaxxServers-IN" `
        -Direction Inbound -Action Allow `
        -Protocol TCP -LocalPort 49152-65535 `
        -RemoteAddress "<LAB_SUBNET_CIDR>" -Profile Any
    ```
- [ ] **Allow the venv's `python.exe`** (stops future pop-up blocks; uv keeps its own copy in the venv). `CODE` must be a **system** (Machine) variable because the Firewall service cannot read user variables:
    ```powershell
    [System.Environment]::SetEnvironmentVariable("CODE", "C:\path\to\your\code", "Machine")  # then restart PowerShell
    New-NetFirewallRule -DisplayName "Python kexp/waxx (Inbound)" `
        -Direction Inbound -Action Allow `
        -Program "%CODE%\.venv\Scripts\python.exe" `
        -Profile Any -RemoteAddress "<LAB_SUBNET_CIDR>"
    ```
- [ ] **If you launch with `uv run`** (e.g. `uv run artiq_master`), the firewall sees `uv.exe`, not `python.exe`. Check `Test-Path "$env:LOCALAPPDATA\uv\uv.exe"`, then:
    ```powershell
    New-NetFirewallRule -DisplayName "uv runner (Inbound)" `
        -Direction Inbound -Action Allow `
        -Program "$env:LOCALAPPDATA\uv\uv.exe" `
        -Profile Private -RemoteAddress "<LAB_SUBNET_CIDR>"
    ```
  - If `False`, uv may be system-wide: try `"$env:ProgramFiles\uv\uv.exe"`.
  - ⚠️ `$env:LOCALAPPDATA` is expanded when the rule is created; rules cannot store user variables.
- [ ] **Optional:** the UDP 50099 rule below, if the server PC also runs GUI clients.

## 4. Client PCs (admin PowerShell)

The UDP rule is the only one a pure client needs (outbound TCP is allowed by default). It is also the rule for the server PC if it runs GUIs.

```powershell
New-NetFirewallRule -DisplayName "WaxxDiscovery-IN" `
    -Direction Inbound -Action Allow `
    -Protocol UDP -LocalPort 50099 `
    -RemoteAddress "<LAB_SUBNET_CIDR>" -Profile Any
```

</details>

## 5. Verify

- [ ] List the rules:
    ```powershell
    Get-NetFirewallRule | Where-Object { $_.DisplayName -match "Waxx" } |
        Select-Object DisplayName, Direction, Profile, Enabled, Action | Format-Table -AutoSize
    ```
  Pipe the same filter into `Get-NetFirewallPortFilter` or `Get-NetFirewallAddressFilter` for ports and addresses.
- [ ] **Beacon test (on a client):** one line per server about every 0.5 s means it works.
    ```python
    import socket, time
    s = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
    s.setsockopt(socket.SOL_SOCKET, socket.SO_REUSEADDR, 1)
    s.setsockopt(socket.SOL_SOCKET, socket.SO_BROADCAST, 1)
    s.settimeout(0.5)
    s.bind(('0.0.0.0', 50099))
    deadline = time.monotonic() + 10
    while time.monotonic() < deadline:
        try:
            data, addr = s.recvfrom(1024)
            print(f"From {addr}: {data.decode()}")
        except socket.timeout:
            pass
    s.close()
    ```
  Expected: lines like `From ('<SERVER_IP>', XXXXX): {"server_id": "monitor", "ip": "<SERVER_IP>", "port": YYYYY}` (extra fields may follow), one per running server id.
- [ ] **Server listening (on the server PC):** `netstat -an | findstr "<PORT>"`
  - `0.0.0.0:<PORT>`: reachable from all interfaces (good).
  - `127.0.0.1:<PORT>`: loopback only, remote clients cannot connect.
  - No output: the server is not running.

## If something's wrong

| Symptom | Likely cause | Fix |
|---|---|---|
| Beacon test shows nothing | UDP 50099 blocked on the client | Add `WaxxDiscovery-IN` on the client |
| Beacons arrive but GUI times out (`WinError 10060`) | Python block rule, or TCP rule missing on the server | Server steps 3 (block rules) and the TCP rule |
| `WinError 10061` (instant refusal) | Server process not running | Start the server |
| GUI "connected" but no data | Stale cached port after server restart | GUI re-discovers within ~1 s; wait or restart it |
| Beacon carries the campus IP, not the lab IP | Several adapters; beacon left on the wrong one | Check the `_get_local_ip()` log on the server; the lab-subnet probe takes priority |

Background and past incidents: [Networking intro](Networking-intro).
