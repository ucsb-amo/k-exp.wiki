# Syncing the venv

Keep the Python environment (`.venv`) matching the [code](https://github.com/ucsb-amo/code) repo; `%code%` is itself a clone of it. **Pull, then `uv sync`. Never use `uv pip install` for anything you want to keep.**

## Update (someone changed `pyproject.toml` / `uv.lock`, or something is missing)

```cmd
git -C %code% pull
cd %code%
uv sync
```

(GitHub Desktop: select `code`, **Pull origin**, then run `uv sync`.)

- `uv sync` installs every package in `uv.lock` at the recorded version, including editable `kexp`, `waxa`, `waxx`, `kamo`.
- Safe to run bare since 2026-09-23: analysis extras (pytest, tensorflow, M-LOOP, scikit-learn, PySide6, qualang-tools, xarray, ...) sit in the `dev` group under `[dependency-groups]`, so they are installed, not removed.
- ⚠️ If `git -C %code% status` shows `uv.lock` modified after a sync, a lab repo's own `pyproject.toml` (e.g. `k-exp`) changed. Pull that repo too; if the lock still changes, commit and push it.
- ⚠️ The Google Drive copy `G:\Shared drives\Tweezers\Environments and Profiles\kpy\` is **deprecated (2026-09-26)**: do not copy from it or save to it. (The rest of that folder, e.g. email credential files, is still used.)

## Add a package so it survives

- [ ] Add it, pinned, to the `dev` list in `%code%\pyproject.toml`:
    ```toml
    [dependency-groups]
    dev = [
        ...
        "mynewpackage==1.2.3",
    ]
    ```
- [ ] `cd %code%` then `uv sync` (also updates `uv.lock`).
- [ ] When it works, commit and push both files so every machine gets it by pull + sync:
    ```cmd
    git -C %code% add pyproject.toml uv.lock
    git -C %code% commit -m "Add mynewpackage"
    git -C %code% push
    ```
  (Or use GitHub Desktop.)
- ⚠️ `uv pip install` works only until the next `uv sync`, which removes every package not in the lock. Throwaway experiments only.

## Rebuild a broken venv

Needs `uv` installed and `%code%` set; on a fresh machine do the [PC Setup](PC-Setup) first.

- [ ] (Optional) Delete the broken venv: `rmdir /s /q %code%\.venv`
  - ⚠️ If Windows refuses, restart and retry right after logging in.
- [ ] Get the committed environment files. ⚠️ `git checkout` discards your own edits to them:
    ```cmd
    cd %code%
    git checkout -- pyproject.toml uv.lock
    git pull
    uv venv --python 3.13 --prompt kpy
    uv sync
    ```
- [ ] Restart open terminals so they pick up the new `kpy` environment.
- [ ] Check: `python -c "import kexp, waxa, waxx; print('ok')"` prints `ok`.

## Go back to an older environment

```cmd
cd %code%
git log --oneline -- uv.lock
git checkout <commit> -- pyproject.toml uv.lock
uv sync
```

To return to the latest: `git checkout HEAD -- pyproject.toml uv.lock`, then `uv sync`.

## If something's wrong

- **`git pull` says "not a git repository":** the PC was set up before 2026-09-26, when `%code%` was a plain folder. Convert it once:
    ```cmd
    cd %code%
    git init
    git remote add origin https://github.com/ucsb-amo/code.git
    git fetch origin
    git checkout -f -B main origin/main
    ```
  This replaces your local `pyproject.toml`, `uv.lock` and `.claude\` files with the repo's; other repos and `.venv` are untouched. If you added packages locally, copy `pyproject.toml` aside first and re-add them (see above). Then `uv sync`.
