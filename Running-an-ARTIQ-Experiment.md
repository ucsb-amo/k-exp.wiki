ARTIQ experiments must be run from the computer that is connected to the control hardware.

There are two ways to run an ARTIQ experiment defined in a .py file.

# From the ARTIQ Dashboard
If the experiment saves data, you should run the experiment from the ARTIQ Dashboard. If the shortcuts have been set up correctly on your PC, you should be able to just type `Dashboard` in the Windows Start Menu (Windows key) and run the shortcut. Otherwise, run `start_artiq_dashboard.bat` from `k-exp/exp/bat`.

To run an experiment from the dashboard, it must be located in `k-exp/exp/experiments`.

Find your experiment in the list under the "Explorer" tab in the Dashboard. Note that it will appear as the name of the class you defined as your experiment, not as the file name.

# From command line
For now, we should mostly only use this for learning or troubleshooting. Command line running does not provide access to the data saving features that Dashboard natively provides.

You can run an experiment by opening Terminal in the directory that contains the experiment file, and running `artiq_run {my_expt}.py`.