# Syncing the venv

The everyday case: your venv is out of date (someone changed `pyproject.toml` /
`uv.lock`, or something seems missing). Two lines:

```cmd
cd %code%
uv sync
```

Done. `uv sync` installs every package in `uv.lock` at the exact recorded
version, including the editable `kexp`, `waxa`, `waxx`, `kamo`, etc.

> **Since 2026-09-23 this is safe to run bare.** The analysis/tooling extras
> (pytest, tensorflow, M-LOOP, scikit-learn, PySide6, qualang-tools, xarray, …)
> are declared in a `[dependency-groups]` `dev` group in the root
> `pyproject.toml`, so `uv sync` installs them instead of uninstalling them.

## Adding a package (so it survives)

1. Open `%code%\pyproject.toml`.
2. Add the package to the `dev` list under `[dependency-groups]`, pinned:
   ```toml
   [dependency-groups]
   dev = [
       ...
       "mynewpackage==1.2.3",
   ]
   ```
3. ```cmd
   cd %code%
   uv sync
   ```

> **Don't use `uv pip install` for anything you want to keep.** It works until
> the next `uv sync`, which removes every package not declared in the lock.
> It's fine for throwaway experiments only.

## Saving a snapshot to Google Drive

After changing dependencies (and confirming things work), update the shared
snapshot so other machines can sync to it:

```cmd
cd %code%
uv lock
uv pip freeze > requirements.txt
```

Then copy these three files from `%code%` to the drive (back up the old ones
first):

```
uv.lock
pyproject.toml
requirements.txt
        ↓
G:\Shared drives\Tweezers\Environments and Profiles\kpy\
```

---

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

That's it.  Restart any open terminal windows so they pick up the fresh `kpy`
environment, and you're back.

Copy-pastable for the lazy:

```cmd
cd %code%
robocopy "G:\Shared drives\Tweezers\Environments and Profiles\kpy" %code%
uv venv --python 3.13 --prompt kpy
uv sync
```
