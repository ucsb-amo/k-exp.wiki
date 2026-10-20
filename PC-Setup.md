# PC Setup

Setting up a PC for the K experiment's code: running experiments, servers, and analysis. Do the lab-wide [PC Setup on weldwiki](https://github.com/weldlabucsb/weldwiki/wiki/PC-Setup) first -- Windows, the network, and programs, including Git, GitHub Desktop, Python 3.13 and `uv`.

> **The best way to set up a K PC is the setup script: see [Quick setup](#quick-setup-recommended) below.** One line in a terminal installs the programs, clones the repos, sets the environment variables, builds the Python environment and the `kpy` Terminal profile, and ends with a report of what is still yours to do. The [by-hand steps](#by-hand) are the fallback, for redoing a single step or a PC the script cannot handle.

All the K code lives in one folder, your **`%code%` directory**. At its top is the [code](https://github.com/ucsb-amo/code) repo -- the shared `uv` environment (`pyproject.toml`, `uv.lock`), VS Code settings and Claude Code setup. The other repos (`k-exp`, `wax` with `waxa` and `waxx`, `k-amo`, …) are cloned side by side inside it and together form one `uv` workspace.

## Quick setup (recommended)

For machine control computers, and for now analysis-only computers too (they need the full repo list anyway, see step 2 below). Used to set up a lab PC on 2026-10-20. If a step fails, the report says which: re-run just that step with `setup.bat -Only <step>` (below), or do it by hand.

1. Do the lab-wide [PC Setup on weldwiki](https://github.com/weldlabucsb/weldwiki/wiki/PC-Setup) up to and including **Network setup**: Windows, the offline `scientist` account, internet. Skip its **Programs** section -- this setup installs them.
2. Open a terminal as yourself (not "as administrator") and paste this one line:
    ```cmd
    powershell -NoProfile -ExecutionPolicy Bypass -Command "irm https://raw.githubusercontent.com/ucsb-amo/k-exp/main/kexp/_bat/bootstrap_pc.ps1 | iex"
    ```
    It installs Git, asks where the `code` folder goes (normally `C:\Users\scientist\code`), clones the `code` repo -- sign in to GitHub when a window asks -- and starts the setup.
3. Follow the prompts. There are two administrator (UAC) prompts, and it waits while you sign in to Google Drive as `weldlabucsb@ucsb.edu`. Meanwhile it installs the programs with winget (Git, Python 3.13 and `uv`, LLVM 22.1.3, the C++ build tools, Google Drive, VS Code, GitHub Desktop, ...), clones the repos below, sets the environment variables, builds the venv and adds the `kpy` Terminal profile: by-hand steps 1-5 and 7 below, except the AWG driver (step 6 runs with `-Network`).
4. It ends with a report, including what is still yours to do: the Spectrum AWG driver, the PCS spreadsheet (it prints the MAC address), the drive-mapping password, the app sign-ins, and the lab LAN -- once the PC is in the lab device sheet, run `code\setup\setup.bat -Network` for its IP and firewall rules.

Run `code\setup\setup.bat` again any time: it skips what is already done, so re-run it after a reboot or a failed step. `setup.bat -WhatIf` says what it would do and changes nothing; the top of `code\setup\setup.ps1` lists every step and option, and `code\setup\pc_setup.json` holds the programs, repos and variables. On a PC set up before 2026-09-26, the same one line turns the existing code folder into a clone of `code` -- it lists the files it would replace and asks first.

**Tips from using it**

* **Start it with `setup.bat`**, not `setup.ps1`: Windows blocks running a `.ps1` directly ("running scripts is disabled on this system"). `setup.bat` passes the bypass for that one run. The same from a PowerShell prompt: `powershell -NoProfile -ExecutionPolicy Bypass -File .\setup\setup.ps1 <options>`.
* **One step at a time:** `setup.bat -Only <step>` (several: `-Only repos,venv`). The steps are `windows`, `programs`, `userapps`, `drive`, `drives`, `repos`, `desktop`, `envvars`, `network`, `venv`, `terminal`, `verify`. For example `setup.bat -Only terminal` redoes the `kpy` Terminal profile (open Windows Terminal once first, so it has written its settings).
* **GitHub Desktop:** it ignores repos sent to it until you have signed in and finished its welcome screen, and it asks you to confirm each one. The `desktop` step waits for you: it asks you to sign in first, then sends one repo at a time and waits for Enter after you click **Add repository**. If repos are missing from GitHub Desktop, run `setup.bat -Only desktop` (it adds every cloned repo).
* **"Done" in the report** means the step did its part; anything you still have to do is listed separately at the end.

## By hand

These are the steps the [quick setup](#quick-setup-recommended) automates -- use it if you can. Use these to set up a PC without it, or to redo one step (or re-run that step of the script with `setup.bat -Only <step>`).

## 1. Make the `code` folder and clone `code` into it

1. Under your user folder, create a folder called `code` (on a lab PC with the standard user name, `C:\Users\scientist\code`). An analysis-only computer can put it somewhere else, as long as the `code` environment variable (step 4) points at it.
2. **Clone [code](https://github.com/ucsb-amo/code.git) into that empty folder itself**, before anything else goes in it -- git only clones into an empty folder:
    * In GitHub Desktop, paste the link and set the Local path to the `code` folder itself, not a subfolder of it.
    * Or from a terminal inside the empty folder (the final `.` means "into this folder"):
      ```cmd
      git clone https://github.com/ucsb-amo/code.git .
      ```

On a Mac, get command-line git with `xcode-select --install` or `brew install git`.

## 2. Clone the other repos into it

Clone these into the `code` folder. In GitHub Desktop you can paste each link into the URL field.

### For machine control computers

- [artiq](https://git.m-labs.hk/jpagett/artiq.git)
    - If you already have the old GitHub ARTIQ repo cloned, delete it first.
    - The branch should be `release-9`.
- [beacon](https://github.com/weldlabucsb/beacon)
- [k-exp](https://github.com/ucsb-amo/k-exp.git)
- [wax](https://github.com/ucsb-amo/wax.git)
- [k-amo](https://github.com/ucsb-amo/k-amo.git)
- [k-jam](https://github.com/ucsb-amo/k-jam)
- [spcm](https://github.com/ucsb-amo/spcm.git)
    - When cloning, choose "for my own purposes" or whatever to select our fork of the repo
    - Switch to the branch `jep/suppress-unit-redefinition-warnings`.
- [pylablib](https://github.com/ucsb-amo/pyLabLib.git)
    - When cloning, choose "for my own purposes" or whatever to select our fork of the repo
- [tweezer-design](https://github.com/ucsb-amo/tweezer-design.git)

### For analysis-only computers

- [beacon](https://github.com/weldlabucsb/beacon)
- [wax](https://github.com/ucsb-amo/wax.git)
- [k-amo](https://github.com/ucsb-amo/k-amo.git)
- [k-jam](https://github.com/ucsb-amo/k-jam)
- [tweezer-design](https://github.com/ucsb-amo/tweezer-design.git)

> **For now, analysis-only computers need the machine-control list too.** Building the environment (step 5) needs every repo in the workspace, including `artiq` and `k-exp`, and fails if one is missing. A separate analysis environment without ARTIQ is being built; until it lands, clone the full list above.

## 3. Machine control computers: build tools, LLVM, AWG driver

* [Visual C++ build tools](https://visualstudio.microsoft.com/visual-cpp-build-tools/). Select "Desktop development with C++" in the installation. This is needed for installing python packages such as `artiq`. This step *may* need to be done again when you update Windows.

* Install the correct version of LLVM by running the following in terminal:
    ```cmd
    winget install --id LLVM.LLVM --version 22.1.3
    ```
    <details>
    <summary> If you need to roll back LLVM version </summary>

    By default, this command will only **upgrade** the LLVM version, but will not downgrade. If for whatever reason you need to force a rollback from whatever LLVM you currently have installed, you can add the `--force` after the winget command (on the same line). You can check the LLVM version on windows with `clang --version`.

    </details>

* [The drivers for the spectrum AWG](https://spectrum-instrumentation.com/support/downloads.php).
    * Select Series = "DN2" and then Families = "22xx"
    * Click the "Windows Driver + Software" tab
    * Click "Driver Win7/8/10/11" to download
    * Run the downloaded installer

## 4. Environment variables

The launch scripts (`kexp/_bat/*`) and `waxa`'s data layer read these machine-wide environment variables. The ones under the `code` folder are stored as `%code%\...`, not as full paths, so **if the `code` folder moves (or a new user takes over the PC), change `%code%` alone** and the rest follow it.

| Variable | Set to |
|---|---|
| `%code%` | Your `code` folder. |
| `%kpy%` | The script that activates the workspace venv, `%code%\.venv\Scripts\activate` (the `.bat` scripts `call %kpy%`). |
| `%db%` | The ARTIQ device database, `%code%\k-exp\kexp\util\db\device_db.py` (`%dbtest%`: `%code%\k-exp\kexp\util\db\device_db_test.py`). |
| `%bat%` | The launch scripts, `%code%\k-exp\kexp\_bat`. |
| `%data%` | The data directory, `B:\_K\PotassiumData\` (the Bananastand). See [Changing the data directory](https://github.com/ucsb-amo/k-exp/wiki/Changing-data-directory). |
| `%WAXA_DATA_UNC%` | The Bananastand share that `B:` maps to, `\\bananastand.physics.ucsb.edu\anewstart`. If `B:` drops, `waxa` re-maps it to this share with a time limit instead of hanging; without it the drive check stops with `reason=unc_unknown`. |

<details>
<summary> Windows instructions </summary>

* Set up the `code` environment variable:
    * Open "Edit the system environment variables", and click "Environment Variables" button.
    * Click "New" in System variables
        * variable name: `code`
        * variable value: the path of your `code` folder, e.g. `C:\Users\scientist\code`
    * Click `Ok` and close the Environment Variables windows.

* Make sure Google Drive is installed and running, and that you can see the `Tweezers` drive at `G:\Shared Drives\Tweezers` (the experiment code reads its notification-email settings from there).

* Hit the Windows key, type `powershell`, and click **Run as Administrator** to open an admin PowerShell. Then run the following, which sets the rest of the variables, adds LLVM to `PATH`, and sets up the launch shortcuts:

```powershell
# Reusable helper for semicolon-delimited machine env vars (Path, PATHEXT, etc.)
function Add-ToMachineEnvList {
    param(
        [Parameter(Mandatory)]
        [string]$Name,

        [Parameter(Mandatory)]
        [string[]]$Values
    )

    $oldValue = [System.Environment]::GetEnvironmentVariable($Name, "Machine")
    $parts = @()
    if ($oldValue) {
        $parts = $oldValue -split ';' | ForEach-Object { $_.Trim() } | Where-Object { $_ }
    }

    foreach ($value in $Values) {
        if (-not $value) { continue }

        # Case-insensitive "already present" check
        $exists = $false
        foreach ($p in $parts) {
            if ($p.Equals($value, [System.StringComparison]::OrdinalIgnoreCase)) {
                $exists = $true
                break
            }
        }

        if (-not $exists) {
            $parts += $value
        }
    }

    [System.Environment]::SetEnvironmentVariable($Name, ($parts -join ';'), "Machine")
}

Add-ToMachineEnvList -Name "Path" -Values @(
    "C:\Program Files\LLVM\bin"
)

# Stores each value as written. A value naming %code% is stored as an expandable string
# (REG_EXPAND_SZ), so it follows %code% if the code folder ever moves.
function Set-MachineEnvVar {
    param(
        [Parameter(Mandatory)]
        [hashtable]$Variables
    )

    $key = [Microsoft.Win32.Registry]::LocalMachine.OpenSubKey(
        'SYSTEM\CurrentControlSet\Control\Session Manager\Environment', $true)
    try {
        foreach ($entry in $Variables.GetEnumerator()) {
            $kind = if ($entry.Value.Contains('%')) { 'ExpandString' } else { 'String' }
            $key.SetValue($entry.Key, $entry.Value, [Microsoft.Win32.RegistryValueKind]$kind)
        }
    } finally {
        $key.Close()
    }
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

# writes %code% again unchanged; this call also tells open programs the environment changed
[System.Environment]::SetEnvironmentVariable('code', $env:code, 'Machine')

# Launch shortcuts: kexp\_bat\shortcuts on PATH and .LNK in PATHEXT (so `ar` works in any
# terminal), and the folder in Windows Search (so the Start menu finds "Server Dashboard" etc.)
powershell -NoProfile -ExecutionPolicy Bypass -File "$env:code\k-exp\kexp\_bat\setup_shortcuts.ps1"
```

* `setup_shortcuts.ps1` only adds what is missing, so it is safe to rerun (e.g. after moving the `code` folder). It edits `PATH` in the registry directly, so a long `PATH` is not cut at 1024 characters the way `setx` cuts it, and it saves a backup to `%LOCALAPPDATA%\kexp\` before changing anything. Add `-WhatIf` to see what it would change, or `-ExcludeRestOfCode` to keep the rest of the `code` folder (repos, `.venv`) out of the search index.

* **Restart all terminal windows for the changes to environment variables to take effect.**

</details>

<details>
<summary> MacOS instructions </summary>

To create an environment variable `name` with value `VALUE`, open your configuration file by running `nano ~/.zshrc` in terminal and add a line at the end: `export name=VALUE`. Create:

* `code`: the path of your `code` folder
* `kpy`: `$code/.venv/bin/activate`
* `data`: the path to the Bananastand, subdirectory `/_K/PotassiumData/`

</details>

## 5. Build the Python environment

<details>
<summary> If this computer had already been set up the old way (old kpy venv) </summary>

* Delete the old venv if you had previously set one up for running potassium control/analysis code.
    * It should be at `%USERNAME%/.venv`
    * If permissions are angry, restart the computer and try again just after logging back in.

</details>

From the `code` folder, create the venv and install everything recorded in the `code` repo's `pyproject.toml` and `uv.lock` (the old Google Drive copy of these files is deprecated -- don't copy from it):

```cmd
cd %code%
uv venv --python 3.13 --prompt kpy
uv sync
```

`uv sync` installs every workspace repo as an editable package, so `import kexp`, `import waxa`, `import waxx` work from anywhere. To update it later (pull the `code` repo, then `uv sync`), add a package, or fix a broken venv, see [Syncing / restoring the code environment](https://github.com/ucsb-amo/k-exp/wiki/Restoring-the-code-environment-from-a-backup).

**Windows Terminal:** make new terminals open in the `kpy` environment. The setup script's `terminal` step does this (`setup.bat -Only terminal`); by hand, in a new terminal window (so it sees the environment variables from step 4), run:

```cmd
%code%\.venv\Scripts\python %code%\setup\windows_terminal.py
```

This adds a `kpy` profile (Command Prompt with `%kpy%` activated, starting in `k-exp\kexp\experiments`) and a `kpy (admin)` profile that runs as administrator, and makes `kpy` the default. It backs up Terminal's `settings.json` before writing and is safe to rerun. Add `--dry-run` to see what it would change without writing anything, or `--start-on-login` to also launch Terminal when you log in. If it says no settings file was found, open Windows Terminal once and run it again.

<details>
<summary> Doing it by hand instead </summary>

1. Open the settings in Terminal (the dropdown arrow up near the tabs)
2. Click "Profiles" on the left and click "Add a new profile" (might have to scroll down)
3. Under "duplicate a profile" in the middle of the screen, select "Command Prompt", then click the "Duplicate" button
4. Configure the profile:
    - Change the "Name" field (top) to `kpy`
    - Change the command line to `%SystemRoot%\System32\cmd.exe /k %kpy%`
    - In the left bar, scroll to the top and click "Startup". Set the "Default profile" as `kpy`.

</details>

**VS Code:** install the Python extension, then open the `code` folder itself (File → Open Folder). The `code` repo's VS Code settings point it at the `.venv` you just built, so there's no interpreter to set by hand.

## 6. Network (machine control computers)

The lab runs a flat `192.168.1.x` LAN and relies on UDP service discovery, so a machine control computer needs its lab-facing adapter on that subnet and its Windows firewall open to the discovery beacons:

1. Connect the machine to the lab LAN and reserve its IP: [New device on the LAN](https://github.com/ucsb-amo/k-exp/wiki/Adding-new-hardware#new-device-on-the-lan).
2. Follow [Network and Firewall Setup](https://github.com/ucsb-amo/k-exp/wiki/Network-and-Firewall-Setup). Without it, the device-control GUI, liveOD, and other Waxx services fail to connect even when the physical network works.

New to this? See [Intro to networking concepts](https://github.com/ucsb-amo/k-exp/wiki/Networking-intro).

## 7. Verify

Open a new terminal (the `kpy` profile activates the environment; without it, run `%kpy%` first) and check the packages import:

```cmd
python -c "import kexp, waxa, waxx; print('ok')"
```

Then follow [Starting up the experiment](https://github.com/ucsb-amo/k-exp/wiki/Starting-up-the-experiment) to start the Server Dashboard and the LiveOD server.
