I will unapologetically use the following terms throughout the wiki.

# Standard K lingo

* **shot** - a single execution of an experimental sequence corresponding to a unique set of values of the independent variables.
* **run** - a set of shots 
* **scan** - to change a parameter between shots
* **ramp** - to vary a parameter in time within a shot
* **xvar** - a parameter which is varied -- an independent variable.
* **repeat** - a shot taken again at the same xvar value (set via `N_repeats`), so you can average.
* **adjust** - a parameter exposed in the live-tuning panel so you can nudge it between shots while the machine runs (via `self.adjust(...)`).
* **params** - the `ExptParams` object (`kexp.config.expt_params.ExptParams`) where our parameters are stored. Accessible within an experiment as `self.params` (or `self.p` for short).
* __a__ **param** - a specific attribute of the `params` object corresponding to a specific parameter in the experiment.
* **liveOD** - the GUI we use to connect to the camera; it saves images into our data files. It's a separate process that talks to the experiment over a network socket.
* **the BananaStand** - the server the lab uses to store data and other common info.
* **PWA** - "picture with atoms", one of three images taken to determine the absorption of an image (and used to compute an OD). The atoms scatter light away from the imaging beam. When the beam is collected on the camera sensor, the beam has a shadow in it whose darkness corresponds to the density of atoms the beam passed through.
* **PWOA** - "picture without atoms", another image taken to compute an OD. This image is taken shortly after the PWA, but long enough that the atoms have fallen away and only the undisturbed imaging beam remains to be collected on the camera sensor.
* **Dark image** - the last image needed to compute OD, a completely dark image with no beams applied. This helps correct for background counts on the camera sensor.

# Standard AMO lingo
* **OD** - "optical density", a logarithmic measure of light absorption by an atom distribution. See __Atomic Physics__ by Christopher Foot for more details.