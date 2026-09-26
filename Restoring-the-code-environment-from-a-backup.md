# Syncing the venv

The environment is defined by `pyproject.toml` and `uv.lock` in the
[code](https://github.com/ucsb-amo/code) repo -- `%code%` itself is a clone of it. When
someone changes them, or something seems missing, pull and sync:

```cmd
git -C %code% pull
cd %code%
uv sync
```

(Or in GitHub Desktop: select the `code` repo, **Pull origin**, then run the last two lines.)

`uv sync` installs every package in `uv.lock` at the exact recorded version, including the
editable `kexp`, `waxa`, `waxx`, `kamo`, etc.

> **Since 2026-09-23 this is safe to run bare.** The analysis/tooling extras
> (pytest, tensorflow, M-LOOP, scikit-learn, PySide6, qualang-tools, xarray, …)
> are declared in a `[dependency-groups]` `dev` group in the root
> `pyproject.toml`, so `uv sync` installs them instead of uninstalling them.

If `git -C %code% status` shows `uv.lock` modified after a sync, one of the lab repos' own
`pyproject.toml` (e.g. `k-exp`'s) changed since the lock was last committed. Pull that repo
too; if the lock still changes, commit and push it as below.

> **The Google Drive snapshot is deprecated (2026-09-26).**
> `G:\Shared drives\Tweezers\Environments and Profiles\kpy\` is no longer updated -- don't
> copy from it, and don't save to it. The `code` repo replaces it. (The rest of
> `Environments and Profiles`, such as the email credential files the code reads, is still in use.)

### If `git pull` says "not a git repository"

Your machine was set up before 2026-09-26, when `%code%` was just a folder. Turn it into a
clone of the `code` repo in place, once:

```cmd
cd %code%
git init
git remote add origin https://github.com/ucsb-amo/code.git
git fetch origin
git checkout -f -B main origin/main
```

This replaces your local `pyproject.toml`, `uv.lock` and `.claude\` files with the repo's.
The other repos, `.venv` and everything else in the folder are left alone. If you had added
packages to your local `pyproject.toml`, copy it somewhere first and re-add them afterwards
(see below). Then run `uv sync`.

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
   This also updates `uv.lock`.
4. Once things work, commit and push both files so every machine gets the package with the
   pull + sync above:
   ```cmd
   git -C %code% add pyproject.toml uv.lock
   git -C %code% commit -m "Add mynewpackage"
   git -C %code% push
   ```
   (Or commit and push from GitHub Desktop.)

> **Don't use `uv pip install` for anything you want to keep.** It works until
> the next `uv sync`, which removes every package not declared in the lock.
> It's fine for throwaway experiments only.

---

# So you borked the virtual environment

You can get it back.

> **Prerequisites:** This procedure assumes `uv` is already installed and the
> `%code%` environment variable is already set.  If neither is true yet (fresh
> machine), follow the full [PC Setup guide on weldwiki](https://github.com/weldlabucsb/weldwiki/wiki/PC-Setup)
> first, then return here.

**Steps:**

1. (Optional) If the environment seems really fucked, delete the broken `.venv` folder.  It lives at `%code%\.venv`.

    ```cmd
    rmdir /s /q %code%\.venv
    ```

    If Windows complains about permissions, restart the computer and try again
    immediately after logging back in (before anything else opens the venv).

2. Get the latest committed environment files. If you edited `pyproject.toml` or `uv.lock`
   yourself and want the committed versions back, the `git checkout` line discards those edits:

    ```cmd
    cd %code%
    git checkout -- pyproject.toml uv.lock
    git pull
    ```

3. Recreate the virtual environment:

    ```cmd
    uv venv --python 3.13 --prompt kpy
    uv sync
    ```

That's it.  Restart any open terminal windows so they pick up the fresh `kpy`
environment, and you're back.

Copy-pastable for the lazy:

```cmd
cd %code%
git checkout -- pyproject.toml uv.lock
git pull
uv venv --python 3.13 --prompt kpy
uv sync
```

## Going back to an older environment

If a recent dependency change broke things, git keeps every earlier version:

```cmd
cd %code%
git log --oneline -- uv.lock
git checkout <commit> -- pyproject.toml uv.lock
uv sync
```

To return to the latest: `git checkout HEAD -- pyproject.toml uv.lock`, then `uv sync`.
