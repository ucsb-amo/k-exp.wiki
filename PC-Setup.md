# PC Setup

Setting up a new lab PC so it can run experiments, servers, and analysis. The general Windows/networking setup follows the [weldlab PC-Setup page](https://github.com/weldlabucsb/weldwiki/wiki/PC-Setup); this page covers what's specific to *our* code.

## 1. Get the code

Everything is one `uv` workspace: `k-exp`, `wax` (which contains `waxa` and `waxx`), `k-amo`, etc., cloned side-by-side into a single folder. That folder is your **`%code%` directory**. First clone [code](https://github.com/ucsb-amo/code.git) into the empty folder itself -- it holds the workspace's `pyproject.toml`/`uv.lock`, VS Code settings and Claude Code setup -- then clone the repos from [ucsb-amo](https://github.com/ucsb-amo) into it.

## 2. Install `uv` and build the environment

We use [`uv`](https://docs.astral.sh/uv/) with Python 3.13. From the workspace root (`%code%`):

```cmd
uv venv --python 3.13
uv sync
```

`uv sync` installs all workspace members as editable packages, so `import kexp`, `import waxa`, `import waxx` work from anywhere. To update it later (pull the `code` repo, then `uv sync`), add a package, or fix a broken venv, see [Syncing / restoring the code environment](https://github.com/ucsb-amo/k-exp/wiki/Restoring-the-code-environment-from-a-backup).

## 3. Set the environment variables

Several launch scripts (`kexp/_bat/*`) and `waxa`'s data layer depend on machine-level environment variables. Set these (System Properties → Environment Variables, or `setx`):

| Variable | Set to |
|---|---|
| `%code%` | Your workspace root (the folder holding `k-exp`, `wax`, …). Set this **machine-wide**. |
| `%kpy%` | A command/script that activates the workspace `uv` venv (the `.bat` scripts `call %kpy%`). |
| `%db%` | Path to the ARTIQ device database, `%code%\k-exp\kexp\util\db\device_db.py`. |
| `%data%` | The data directory (BananaStand mount, or a local dir). See [Changing the data directory](https://github.com/ucsb-amo/k-exp/wiki/Changing-data-directory). |

## 4. Network

The lab runs a flat `192.168.1.x` LAN and relies on UDP service discovery. A new PC needs its lab-facing adapter on that subnet, and its Windows firewall configured to allow the discovery beacons. See:

- [Intro to networking concepts](https://github.com/ucsb-amo/k-exp/wiki/Networking-intro)
- [Network and Firewall Setup](https://github.com/ucsb-amo/k-exp/wiki/Network-and-Firewall-Setup)

## 5. Verify

Open a terminal, activate the environment (`%kpy%`), and check the packages import:

```cmd
python -c "import kexp, waxa, waxx; print('ok')"
```

Then follow [Starting up the experiment](https://github.com/ucsb-amo/k-exp/wiki/Starting-up-the-experiment) to launch the ARTIQ dashboard, liveOD, and the device servers.
