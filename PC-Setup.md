# PC Setup

How to set up a PC for the K experiment code (running experiments, servers, analysis). **Use the setup script; do the by-hand steps (at the bottom) only to redo one step.** First do the lab-wide [PC Setup on weldwiki](https://github.com/weldlabucsb/weldwiki/wiki/PC-Setup) (Windows, network, programs).

All K code lives in one folder, your **`%code%` directory**. The [code](https://github.com/ucsb-amo/code) repo is its top level (shared `uv` environment, VS Code and Claude Code settings); the other repos (`k-exp`, `wax`, `k-amo`, ...) are cloned inside it and form one `uv` workspace.

## Quick setup (recommended)

For machine control computers, and for now analysis computers too (they need the full repo list).

- [ ] Do the weldwiki [PC Setup](https://github.com/weldlabucsb/weldwiki/wiki/PC-Setup) up to and including **Network setup** (Windows, the offline `scientist` account, internet). Skip its **Programs** section; the script installs them.
- [ ] Open a terminal as yourself (**not** "as administrator") and paste:
    ```cmd
    powershell -NoProfile -ExecutionPolicy Bypass -Command "irm https://raw.githubusercontent.com/ucsb-amo/k-exp/main/kexp/_bat/bootstrap_pc.ps1 | iex"
    ```
    It installs Git, asks where the `code` folder goes (normally `C:\Users\scientist\code`), clones `code` (sign in to GitHub when asked) and starts the setup.
- [ ] Follow the prompts: two administrator (UAC) prompts, and a Google Drive sign-in as `weldlabucsb@ucsb.edu`.
- [ ] Read the final report. Still yours to do:
  - Spectrum AWG driver
  - PCS spreadsheet entry (the report prints the MAC address)
  - drive-mapping password and app sign-ins
  - lab LAN: once the PC is in the lab device sheet, run `code\setup\setup.bat -Network` for its IP and firewall rules

The script installs (via winget, Windows' package installer) Git, Python 3.13 and `uv` (the Python package manager), LLVM 22.1.3 (the compiler ARTIQ needs), the C++ build tools, Google Drive, VS Code, GitHub Desktop, Slack, Firefox, 7-Zip, Inkscape, Zoom and Zotero; clones the repos; sets the environment variables; builds the venv (the Python environment); adds the `kpy` Terminal profile (a Windows Terminal tab that opens with that environment active). "Done" in its report means the step did its part; what is still yours to do is listed separately at the end. If a step fails the report names it: rerun just that step (table below).

| Want to | Run |
|---|---|
| Redo or finish after a reboot or failed step | `code\setup\setup.bat` (skips what is done) |
| See what it would do (changes nothing) | `setup.bat -WhatIf` |
| Run one or more steps | `setup.bat -Only <step>` (e.g. `-Only repos,venv`) |
| Run everything except some steps | `setup.bat -Skip <step>` |
| Look up steps and options | top of `code\setup\setup.ps1`; programs, repos, variables in `code\setup\pc_setup.json` |

| Step | What it does |
|---|---|
| `windows` | sleep and hibernate off, Storage Sense off, Store auto-updates off (admin) |
| `programs` | the winget programs above that need admin rights |
| `userapps` | GitHub Desktop, Slack, Windows Terminal, VS Code Python extension |
| `drive` | waits for you to sign in to Google Drive (`G:\Shared drives\Tweezers`) |
| `drives` | a Start-menu "Map Network Drives" shortcut (maps `B:`, the Bananastand data server) |
| `repos` | clones the repos into the `code` folder |
| `desktop` | adds the cloned repos to GitHub Desktop |
| `envvars` | the environment variables, LLVM on `PATH`, the lab launch shortcuts (admin) |
| `network` | lab-LAN IP and firewall; **runs only with `-Network`** (admin) |
| `venv` | builds `.venv` and runs `uv sync` |
| `terminal` | the `kpy` Windows Terminal profile |
| `verify` | prints what is in place and what is still yours to do |

- ⚠️ **Start it with `setup.bat`, not `setup.ps1`.** Windows blocks a bare `.ps1`. From a PowerShell prompt instead: `powershell -NoProfile -ExecutionPolicy Bypass -File .\setup\setup.ps1 <options>`.
- ⚠️ **GitHub Desktop** ignores repos until you have signed in and finished its welcome screen. The `desktop` step waits for you (Enter after each **Add repository**).
- ⚠️ `setup.bat -Only terminal` needs Windows Terminal opened once first.
- On a PC set up before 2026-09-26 the same one-liner turns the existing code folder into a clone of `code` (it lists what it would replace and asks first).

## Then verify

- [ ] In a new `kpy` terminal (or any terminal after running `%kpy%`): `python -c "import kexp, waxa, waxx; print('ok')"`. You should see `ok` and no traceback.
- [ ] Start the Server Dashboard and LiveOD server: [Starting up the experiment](Starting-up-the-experiment).
- [ ] Machine control PCs: lab LAN and firewall: [New device on the LAN](Adding-new-hardware#new-device-on-the-lan), then [Network and Firewall Setup](Network-and-Firewall-Setup). Without them the device-control GUI, liveOD and other Waxx services fail to connect even when the cable works. New to networking: [Networking intro](Networking-intro).

## If something's wrong

- **"running scripts is disabled on this system":** you ran `setup.ps1`; use `setup.bat`.
- **A step failed in the report:** rerun just that step, `setup.bat -Only <step>`, or do it by hand (reference below).
- **Repos missing in GitHub Desktop:** sign in and finish its welcome screen, then `setup.bat -Only desktop` (it adds every cloned repo).
- **`ar`, `%kpy%` or other variables not found:** restart every terminal window; variables only reach new ones.
- **`uv sync` fails on a missing repo:** clone every repo in the table below, analysis PCs included.
- **Environment broken later:** [Restoring the code environment](Restoring-the-code-environment-from-a-backup).

<details>
<summary><b>Reference: by-hand setup (what the script automates)</b></summary>

Use these to set up without the script or redo one step.

### 1. Clone the repos

- [ ] Create `code` under your user folder (lab PCs: `C:\Users\scientist\code`; analysis-only PCs may use another place if `%code%` points at it).
- [ ] **Clone [code](https://github.com/ucsb-amo/code.git) into that empty folder itself** (git only clones into an empty folder):
  - GitHub Desktop: set the Local path to the `code` folder, not a subfolder.
  - Or, in a terminal inside it: `git clone https://github.com/ucsb-amo/code.git .`
- [ ] Clone the others into `code`:

| Repo | Machine control | Analysis only | Notes |
|---|---|---|---|
| [artiq](https://git.m-labs.hk/jpagett/artiq.git) | yes | (see below) | Delete any old GitHub ARTIQ clone first. Branch `release-9`. |
| [beacon](https://github.com/weldlabucsb/beacon) | yes | yes | |
| [k-exp](https://github.com/ucsb-amo/k-exp.git) | yes | (see below) | |
| [wax](https://github.com/ucsb-amo/wax.git) | yes | yes | |
| [k-amo](https://github.com/ucsb-amo/k-amo.git) | yes | yes | |
| [k-jam](https://github.com/ucsb-amo/k-jam) | yes | yes | |
| [spcm](https://github.com/ucsb-amo/spcm.git) | yes | | Our fork ("for my own purposes"). Branch `jep/suppress-unit-redefinition-warnings`. |
| [pylablib](https://github.com/ucsb-amo/pyLabLib.git) | yes | | Our fork ("for my own purposes"). |
| [tweezer-design](https://github.com/ucsb-amo/tweezer-design.git) | yes | yes | |

- ⚠️ **For now analysis-only computers need the full list too.** Building the environment fails if any workspace repo, including `artiq` and `k-exp`, is missing. A separate analysis environment is being built.
- Mac: get git with `xcode-select --install` or `brew install git`.

### 2. Build tools, LLVM, AWG driver (machine control only)

- [ ] [Visual C++ build tools](https://visualstudio.microsoft.com/visual-cpp-build-tools/): select "Desktop development with C++". Needed to install packages like `artiq`. ⚠️ May need redoing after a Windows update.
- [ ] LLVM: `winget install --id LLVM.LLVM --version 22.1.3`
  - ⚠️ winget only upgrades. To roll back, add `--force`. Check with `clang --version`.
- [ ] [Spectrum AWG drivers](https://spectrum-instrumentation.com/support/downloads.php): Series "DN2", Family "22xx", tab "Windows Driver + Software", "Driver Win7/8/10/11", run the installer.

### 3. Environment variables

Launch scripts (`kexp/_bat/*`) and `waxa` read these machine-wide variables. Paths under the code folder are stored as `%code%\...`, so **if the folder moves, change `%code%` alone.**

| Variable | Set to |
|---|---|
| `%code%` | Your `code` folder |
| `%kpy%` | `%code%\.venv\Scripts\activate` (the `.bat` scripts `call %kpy%`) |
| `%db%` | ARTIQ device database, `%code%\k-exp\kexp\util\db\device_db.py` (`%dbtest%`: `...\device_db_test.py`) |
| `%bat%` | Launch scripts, `%code%\k-exp\kexp\_bat` |
| `%data%` | Data directory, `B:\_K\PotassiumData\` (the Bananastand). See [Changing the data directory](Changing-data-directory). |
| `%WAXA_DATA_UNC%` | `\\bananastand.physics.ucsb.edu\anewstart`, the share `B:` maps to. If `B:` drops, `waxa` re-maps it (with a time limit) instead of hanging; without this the drive check stops with `reason=unc_unknown`. |

**Windows**

> 📷 **Screenshot needed:** The Windows "Environment Variables" dialog (opened from "Edit the system environment variables") with the `code` variable listed under System variables and the New button visible.
> Save as `images/pc-setup-env-vars.png` and replace this box with `![Environment Variables dialog with the code variable](images/pc-setup-env-vars.png)`.

- [ ] Set `code` by hand: Windows key > type "Edit the system environment variables" > **Environment Variables** > **New** (under System variables), name `code`, value your code folder (e.g. `C:\Users\scientist\code`) > OK.
- [ ] Check Google Drive is running and `G:\Shared Drives\Tweezers` is visible (the experiment code reads its notification-email settings from there).
- [ ] Open an **admin PowerShell** (Windows key, type `powershell`, **Run as Administrator**) and run the block below (sets the other variables, adds LLVM to `PATH`, runs `setup_shortcuts.ps1`).
- [ ] **Restart all terminal windows.**

```powershell
# Append values to a semicolon-delimited machine variable (e.g. Path), skipping duplicates
function Add-ToMachineEnvList {
    param([Parameter(Mandatory)][string]$Name, [Parameter(Mandatory)][string[]]$Values)
    $old = [System.Environment]::GetEnvironmentVariable($Name, "Machine")
    $parts = @()
    if ($old) { $parts = $old -split ';' | ForEach-Object { $_.Trim() } | Where-Object { $_ } }
    foreach ($value in $Values) {
        if (-not $value) { continue }
        $exists = $false
        foreach ($p in $parts) {
            if ($p.Equals($value, [System.StringComparison]::OrdinalIgnoreCase)) { $exists = $true; break }
        }
        if (-not $exists) { $parts += $value }
    }
    [System.Environment]::SetEnvironmentVariable($Name, ($parts -join ';'), "Machine")
}
Add-ToMachineEnvList -Name "Path" -Values @("C:\Program Files\LLVM\bin")

# Values naming %code% are stored as REG_EXPAND_SZ, so they follow %code% if the folder moves
function Set-MachineEnvVar {
    param([Parameter(Mandatory)][hashtable]$Variables)
    $key = [Microsoft.Win32.Registry]::LocalMachine.OpenSubKey(
        'SYSTEM\CurrentControlSet\Control\Session Manager\Environment', $true)
    try {
        foreach ($entry in $Variables.GetEnumerator()) {
            $kind = if ($entry.Value.Contains('%')) { 'ExpandString' } else { 'String' }
            $key.SetValue($entry.Key, $entry.Value, [Microsoft.Win32.RegistryValueKind]$kind)
        }
    } finally { $key.Close() }
}

if (-not $env:code) { throw 'Set %code% first (above), then open this PowerShell again.' }

# single quotes: %code% is stored as is, not replaced by today's folder
Set-MachineEnvVar @{
    kpy    = '%code%\.venv\Scripts\activate'
    db     = '%code%\k-exp\kexp\util\db\device_db.py'
    dbtest = '%code%\k-exp\kexp\util\db\device_db_test.py'
    bat    = '%code%\k-exp\kexp\_bat'
    data   = 'B:\_K\PotassiumData\'
    WAXA_DATA_UNC = '\\bananastand.physics.ucsb.edu\anewstart'
}

# rewrite %code% unchanged; this also tells open programs the environment changed
[System.Environment]::SetEnvironmentVariable('code', $env:code, 'Machine')

# Launch shortcuts on PATH (so `ar` works in any terminal) and in Windows Search
powershell -NoProfile -ExecutionPolicy Bypass -File "$env:code\k-exp\kexp\_bat\setup_shortcuts.ps1"
```

- `setup_shortcuts.ps1` puts `kexp\_bat\shortcuts` on `PATH` and `.LNK` in `PATHEXT` (so `ar` works in any terminal) and adds the folder to Windows Search (so the Start menu finds "Server Dashboard" etc.). It is safe to rerun (it only adds what is missing, e.g. after moving the code folder), edits `PATH` in the registry directly (no 1024-character cut like `setx`) and backs `PATH` up to `%LOCALAPPDATA%\kexp\` first. Options: `-WhatIf`, `-ExcludeRestOfCode` (keep repos and `.venv` out of the search index).

**macOS:** in `~/.zshrc` (`nano ~/.zshrc`) add `export name=VALUE` lines: `code` = your `code` folder; `kpy` = `$code/.venv/bin/activate`; `data` = the Bananastand, subdirectory `/_K/PotassiumData/`.

### 4. Build the Python environment

- [ ] If an old venv exists (`%USERNAME%/.venv`), delete it. If permissions complain, restart and retry right after logging in.
- [ ] From the `code` folder (uses the `code` repo's `pyproject.toml` and `uv.lock`; the old Google Drive copy is deprecated, do not copy from it):
    ```cmd
    cd %code%
    uv venv --python 3.13 --prompt kpy
    uv sync
    ```
  `uv sync` installs every workspace repo as an editable package, so `import kexp`, `waxa`, `waxx` work anywhere. Updating later: [Syncing / restoring the code environment](Restoring-the-code-environment-from-a-backup).
- [ ] **Windows Terminal `kpy` profile** (in a new terminal, so it sees the variables), or `setup.bat -Only terminal`:
    ```cmd
    %code%\.venv\Scripts\python %code%\setup\windows_terminal.py
    ```
  It adds `kpy` (Command Prompt with `%kpy%` activated, starting in `k-exp\kexp\experiments`) and `kpy (admin)`, and makes `kpy` the default. It backs up Terminal's `settings.json` and is safe to rerun. Options: `--dry-run`, `--start-on-login`. If it finds no settings file, open Windows Terminal once and rerun.
- [ ] **VS Code:** install the Python extension, then File > Open Folder on the `code` folder. Its settings already point at `.venv`.

By hand instead: Terminal settings (dropdown arrow by the tabs) > Profiles > Add a new profile > duplicate "Command Prompt"; name `kpy`; command line `%SystemRoot%\System32\cmd.exe /k %kpy%`; Startup > Default profile `kpy`.

</details>
