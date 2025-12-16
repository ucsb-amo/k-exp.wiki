# So you borked the virtual environment

You can get it back. Follow these instructions exactly.

* Delete the `.venv` folder, which if you followed instructions should be in the user folder at `%USERNAME%/.venv`.

    * If the system complains about admin privileges, you can remove it from command line by running `rmdir /s %USERNAME%/.venv`. Be careful with this, there is no going back.

* Create a new virtual environment the same way described in the [PC Setup page on weldwiki](https://github.com/weldlabucsb/weldwiki/wiki/PC-Setup):
    ```cmd
    python -m venv %USERNAME%/.venv/kpy
    ```

* Find the backup `requirements.txt` file that you want to restore from.
    * This file keeps track of all the versions of all the packages installed in a given environment.

* Open terminal and `cd` to the directory that contains the backup `requirements.txt` file you want to use.
    * These files should be located on the shared drive, `G:\Shared drives\Tweezers\Environments and Profiles`.

* Install the non-editable packages (those we don't clone from our own GitHub repos) by running the following in terminal:
    ```cmd
    pip install -r requirements.txt --no-deps
    ```
    * This may generate a large number of angry red error messages resulting from conflicting version requirements, usually resulting from the version of the `numba` package that we have to use for ARTIQ. If things were working on the computer you got the `requirements.txt` file from, you can ignore them.

* Install the editable packages from the GitHub repos you likely already have cloned to your `code` directory.
    * See the first code block in [the python setup section of the PC setup guide](https://github.com/weldlabucsb/weldwiki/wiki/PC-Setup#install-python-k-only) where the `pip install -e` commands are listed.

* You'll need to remake the `ar` shortcut as described [here](https://github.com/weldlabucsb/weldwiki/wiki/PC-Setup#artiq_run-to-ar-shortcut).

# Generating a backup of the environment

Make sure the virtual environment you want to back up is active in terminal. This is usually `kpy`, and is usually automatically activated (at least on K PCs) whenever a terminal is opened.

Generate a new <code>requirements.txt</code> from an environment by running the following in terminal: 
```cmd
pip freeze > requirements.txt --exclude-editable
```

The file will be dumped into the current directory. Move it into a folder on the Google Drive (for K, in `G:\Shared drives\Tweezers\Environments and Profiles`) and label the folder with the date.