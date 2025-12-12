When our experiments trigger the camera to capture an image, the image is generally not relayed to the ARTIQ hardware directly, nor is it picked up by the python process in which our ARTIQ experiment is running. Instead, a separate python process called `liveOD` runs in parallel with the experiment. It can be run 

liveOD watches for new experiments to be executed, connects to the camera indicated by the experiment, receives the images from the camera as the captures are triggered, and displays both the raw images and a computed OD in near real-time so that the user can monitor experiment progress.

Keeping these actions separate from the ARTIQ python process leaves the host machine side of that process free to perform other operations, such as computing quantities with methods not supported by the compiled ARTIQ language running on the core device (the ARTIQ/Sinara hardware), or communicating with the AWG or other devices via serial or other protocols.

## Interface between liveOD and the ARTIQ process

liveOD functions as a sort of server, where the means of communication between the experiments and the server are the data files created when each new experiment reaches its `run` phase and executes the `init_kernel` function. This data file contains information about the experiment that is being run, such how many images to expect, which camera is to be used, and which camera parameters to use (exposure time, EM gain for the EMCCD, etc). liveOD constantly checks the latest files in the `_K\PotassiumData` folder on the BananaStand server. When it sees a new data file, it spawns a threaded process that connects to the camera and updates the camera settings, then starts a loop of trying to grab images from the camera.

### 

A note on what we mean by "new data file". To keep track of the last data file, there is a folder in the `_K\PotassiumData` folder called `run_id.py`. This file contains a single integer that labels the last run. Once a run ends this number is incremented. Sometimes a run will crash or be aborted, so that the run_id integer does not get updated. liveOD will get confused by this and get stuck. To get out of this annoying situation, you can run `Fix RunID` (a batch file that I add to the Start Menu of all the K PCs), which forces the Run ID to increment by 1.

### Handshake protocol

There is a brief handshake protocol that takes place through the data file when a new file is detected. First, liveOD opens the file and flips a bit that indicates it has seen the file and that the camera is ready. Then, the experiment opens the file and flips a bit to acknowledge the camera ready. From there, the experiment continues. If too much time passes without completing the handshake, an error should be thrown. This is one of the errors that often bugs out and doesn't ever throw -- if need be, go ahead and restart liveOD.

### Camera connection

liveOD must be run on whichever computer is connected to the cameras via USB (their primary communication bus) so that the communication with the cameras can happen -- note that this computer may change depending on the state of the [USB matrix switch](https://github.com/ucsb-amo/k-exp/wiki/Ethernet-Devices).

There is a button along the top of the GUI for each camera. Clicking a button will attempt to connect to the camera. If successful, the button will turn green, otherwise the button will turn red. Clicking the button for a camera with an open connection will close the connection. Additional cameras (so long as they are Andor or Basler cameras) can be easily added by just adding another `CameraConnectionWidget` object to the GUI layout in the `liveOD` file.

### Image queue

As images are received by the grab loop thread, they are appended into a Queue object that is shared with the liveOD parent process. The arrays representing the images are passed to another thread, this one responsible for computing an OD and plotting the images and OD. For absorption images, the images are treated as the PWA, PWOA, and dark image in sequence. For fluorescence or dispersive imaging, which may have more than one "PWA" before a light and dark image are taken, it will only plot one "OD" (see `atomdata` for what we mean by "OD" for these imaging types) per shot.

As each image is retrieved from the queue, it overwrites the appropriate index of the images array in the data file (which was initialized by the experiment to be full of zeros).

## Saving data

Once the anticipated number of images have been received, the liveOD process lets go of the data file. The experiment file (in the `end` method) then opens up the data file and updates the parameters to replace any scanned parameters with the lists corresponding to the values which were scanned. If the data was taken in random order, the data is then unshuffled and then the data file is closed.