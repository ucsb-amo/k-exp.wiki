# So you borked the virtual environment

You can get it back.

> **Prerequisites:** This procedure assumes `uv` is already installed and the
> `%code%` environment variable is already set.  If neither is true yet (fresh
> machine), follow the full [PC Setup guide on weldwiki](https://github.com/weldlabucsb/weldwiki/wiki/PC-Setup)
> first, then return here.

## Restore from a saved environment snapshot

The canonical environment snapshots live on the shared Google Drive at:
```
G:\Shared drives\Tweezers\Environments and Profiles\kpy\
```
That folder contains `pyproject.toml` and `uv.lock` — everything `uv sync`
needs to recreate the exact same environment.

**Steps:**

1. (Optional) If the environment seems really fucked, delete the broken `.venv` folder.  It lives at `%code%\.venv`.

    ```cmd
    rmdir /s /q %code%\.venv
    ```

    If Windows complains about permissions, restart the computer and try again
    immediately after logging back in (before anything else opens the venv).

2. Copy the saved environment files from Google Drive into your `code` directory:

    ```cmd
    robocopy "G:\Shared drives\Tweezers\Environments and Profiles\kpy" %code%
    ```

3. `cd` into your `code` directory and recreate the virtual environment:

    ```cmd
    cd %code%
    uv venv --python 3.13 --prompt kpy
    uv sync
    ```

    `uv sync` reads `pyproject.toml` and `uv.lock` and installs every
    dependency — including the editable `kexp`, `waxa`, `waxx`, `kamo`, etc. packages
    — at exactly the recorded versions.

That's it.  Restart any open terminal windows so they pick up the fresh `kpy`
environment, and you're back.

Copy-pastable for the lazy:

```cmd
cd %code%
robocopy "G:\Shared drives\Tweezers\Environments and Profiles\kpy" %code%
uv venv --python 3.13 --prompt kpy
uv sync
```

---

# Saving a new environment snapshot

Make sure the `kpy` environment is active.  Run the following to export the
current locked state:

```cmd
cd %code%
uv lock
```

Then make a backup of the existing files on the drive, then overwrite them with your `uv.lock` (and `pyproject.toml` if it changed). The path on the drive is below:

```
G:\Shared drives\Tweezers\Environments and Profiles\kpy\
```