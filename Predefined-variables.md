For various reasons (avoiding errors during code duplication, standardizing analysis code, oddities of how the ARTIQ compiler works), initializing the `Base` class ([here](https://github.com/ucsb-amo/k-exp/wiki/The-Base-class)) creates a bunch of attributes of the experiment with predefined names. They are:

* `params`: an `ExptParams` object (`kexp.config.expt_params` - [source](https://github.com/ucsb-amo/k-exp/blob/main/kexp/config/expt_params.py)).
* `camera`: an instance of the camera object, right now `BaslerUSB`.
* `images`: an empty array to store images in.
* `image_timestamps`: an empty array to store image timestamps in.
* `StartTriggeredGrab()`: Starts the camera waiting for `N` triggers. Whenever an image is ready on the camera, grabs it (and its timestamp) and puts it in `self.images` (`self.image_timestamps`).
    * For some reason, ARTIQ is very unhappy if you try to give the `StartTriggeredGrab` function the empty arrays to store images and timestamps as arguments. That is why they are explicitly defined in `Base`.