# LiveOD:  Real-Time Imaging During Experiments

## Overview

LiveOD is a real-time image acquisition and display system that shows optical density (OD) images, atom counts, and fit results as an experiment runs. It runs as a separate GUI application that coordinates with the ARTIQ experiment to capture images from the camera and display them shot-by-shot. 

**Key insight**:  The LiveOD GUI controls the camera, not the experiment. The experiment and GUI coordinate via flags in a shared HDF5 data file.

### System Architecture

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                                                                              │
│   ARTIQ Experiment                              LiveOD GUI                   │
│   ════════════════                              ══════════                   │
│                                                                              │
│   ┌──────────────┐     1. Creates file     ┌──────────────────┐             │
│   │              │ ───────────────────────►│                  │             │
│   │   prepare()  │                         │   CameraMother   │             │
│   │              │                         │   (file watcher) │             │
│   └──────────────┘                         │                  │             │
│         │                                  └────────┬─────────┘             │
│         │                                           │                        │
│         ▼                                           │ 2. Detects new file    │
│   ┌──────────────┐                                  ▼                        │
│   │              │                         ┌──────────────────┐             │
│   │  init_kernel │                         │                  │             │
│   │              │◄────── Handshake ──────►│   CameraBaby     │             │
│   │              │      (via HDF5 flags)   │   (camera ctrl)  │             │
│   └──────────────┘                         │                  │             │
│         │                                  └──────────────────┘             │
│         │                                                                    │
│         ▼                                                                    │
│  ┌──────────────────────────────────────────────────────────────────────┐   │
│  │                              scan()                                   │   │
│  │  ┌ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ┐  │   │
│  │    Experiment               │              LiveOD                    │   │
│  │  │                          │                                     │  │   │
│  │       ┌────────────┐        │                                        │   │
│  │  │    │ TTL pulse  │ ───────┼──────► ┌────────────────────┐       │  │   │
│  │       │ to camera  │        │        │ Capture image      │          │   │
│  │  │    └────────────┘        │        │ from camera        │       │  │   │
│  │                             │        └─────────┬──────────┘          │   │
│  │  │                          │                  │                  │  │   │
│  │                             │                  ▼                     │   │
│  │  │                          │        ┌────────────────────┐       │  │   │
│  │                             │        │ Save image to HDF5 │          │   │
│  │  │                          │        │ (DataHandler)      │       │  │   │
│  │                             │        └─────────┬──────────┘          │   │
│  │  │                          │                  │                  │  │   │
│  │                             │                  ▼                     │   │
│  │  │                          │        ┌────────────────────┐       │  │   │
│  │                             │        │ Compute OD         │          │   │
│  │  │                          │        │ (Analyzer)         │       │  │   │
│  │                             │        └─────────┬──────────┘          │   │
│  │  │                          │                  │                  │  │   │
│  │                             │                  ▼                     │   │
│  │  │                          │        ┌────────────────────┐       │  │   │
│  │                             │        │ Display OD image   │          │   │
│  │  │                          │        │ (LiveODViewer)     │       │  │   │
│  │                             │        └────────────────────┘          │   │
│  │  │    ┌────────────┐        │                                     │  │   │
│  │       │ Check file │        │                                        │   │
│  │  │    │ exists     │        │                                     │  │   │
│  │       └────────────┘        │                                        │   │
│  │  │                          │                                     │  │   │
│  │   ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ┼ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─   │   │
│  │                             │                                        │   │
│  │                      (repeat for each shot)                          │   │
│  └──────────────────────────────────────────────────────────────────────┘   │
│         │                                                                    │
│         ▼                                                                    │
│   ┌──────────────┐                                                          │
│   │   analyze()  │                                                          │
│   └──────────────┘                                                          │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Data Flow Summary

1. **Experiment creates HDF5 file** during `prepare()` with camera parameters and `camera_ready = 0`
2. **CameraMother detects** the new file (matches run ID)
3. **CameraBaby spawns**, reads parameters, opens camera, and performs **handshake**
4. **Experiment proceeds** with scan loop:
   - Sends TTL trigger to camera
   - LiveOD captures image, saves to HDF5, computes OD, displays
   - Experiment checks if data file still exists (abort detection)
5. **Repeat** for each shot until scan completes

---

## Using the LiveOD GUI

### Starting LiveOD

Launch the LiveOD GUI before running your experiment:

```bash
python -m kexp.util.live_od. gui.main_window
```

The GUI should show "Mother is watching..." in the output window, indicating it's waiting for a new experiment.

### Controls

| Control | Function |
|---------|----------|
| **Reset** | Aborts current acquisition, deletes incomplete data, increments run ID |
| **Screenshot** | Copies current window to clipboard |
| **ROI dropdown** | Selects predefined region of interest for OD cropping |
| **OD sliders** | Adjust colormap min/max for OD display |
| **Clear** | Clears the current plots |
| **Reset zoom** | Resets plot axes to default range |

### Status Lights

The status lights indicate the current state of the camera/handshake process:

| Light | Label | Meaning |
|-------|-------|---------|
| 🟢 | baby born | CameraBaby created, reading parameters |
| 🟢 | cam ready | Camera opened successfully |
| 🟢 | ready marked | `camera_ready = 1` written to HDF5 |
| 🟢 | ready ack | Experiment acknowledged, acquisition starting |

All lights off (gray) indicates idle state, waiting for next experiment.

### The Reset Button

The **Reset** button is used to abort the current acquisition and start fresh. 

**What Reset does:**
1. Sets `interrupted = True` on the CameraBaby and DataHandler
2. Stops the camera grab
3. **Deletes the incomplete data file**
4. Increments the run ID
5. Restarts the CameraMother to watch for the next file

**When to use Reset:**
- The experiment crashed or was manually stopped
- You want to abort the current run and start over
- The GUI seems stuck or unresponsive
- Camera connection failed

**Important**:  When you click Reset, the data file is deleted.  The ARTIQ experiment checks between shots if the data file still exists. When it finds the file missing, it will stop gracefully. This is the mechanism for aborting a running experiment from the GUI.

### ROI Selection

The ROI dropdown lets you select a predefined region of interest for cropping the OD display. These ROIs are loaded from the ROI spreadsheet (see the waxa ROI documentation).

---

## Camera Connectivity

### Common Issue: USB Matrix Switch

Our cameras connect through a **USB matrix switch** that routes camera USB connections to different computers. If LiveOD cannot connect to the camera, the most likely cause is that the camera USB is routed to a different computer.

**Symptoms:**
- Status light stays on "baby born" but never progresses to "cam ready"
- Output window shows "Can't reach camera" messages
- No images appear even though the experiment is running

**To fix:**

1. Access the USB matrix switch via its web interface: 
   ```
   http://[SWITCH_IP_ADDRESS]
   ```
   (Check your lab's network documentation for the specific IP)

2. Log in to the switch interface

3. Find the camera you need (e.g., "Andor EMCCD" or "Basler XY")

4. Route it to the computer running LiveOD

5. Wait a few seconds for the USB connection to establish

6. Click **Reset** in LiveOD to restart the camera detection

### Camera Types

LiveOD supports multiple camera types through the `CameraNanny` class: 
- **Andor EMCCD** — For high-sensitivity imaging
- **Basler USB** — For fast imaging (2D MOT, xy imaging)

The camera type is determined by the `camera_select` parameter in your experiment. 

---

## Detailed Component Descriptions

### CameraMother (File Watcher)

The `CameraMother` runs as a background thread, continuously checking for new data files. 

```python
class CameraMother(QThread):
    def watch_for_new_file(self, manage_babies=False):
        while True:
            new_file_bool, latest_file, run_id = self. check_files()
            if new_file_bool: 
                file, name = self.new_file(latest_file, run_id)
                self.new_camera_baby. emit(file, name)  # Signal to create CameraBaby
            time.sleep(CHECK_DELAY)  # ~200 ms
```

**How it detects new files:**
1. Calls `get_latest_data_file()` to find the most recent HDF5 file
2. Compares the file's run ID to the current run ID (from `run_id.py`)
3. If they match and it's a new file, emits `new_camera_baby` signal

Each new acquisition gets a randomly generated name (e.g., "Alice", "Bob") for logging purposes.

### CameraBaby (Camera Controller)

When a new file is detected, a `CameraBaby` is created to handle that specific acquisition.

```python
class CameraBaby(QThread):
    def run(self):
        self.data_handler.read_params()  # Read camera_params, params, run_info from HDF5
        self.handshake()                  # Coordinate with experiment
        self.grab_loop()                  # Capture images
        self. death()                      # Cleanup (honorable or dishonorable)
```

**The Handshake Process:**

```python
def handshake(self):
    self.create_camera()  # Open camera based on camera_params from HDF5
    if self.camera. is_opened():
        self.data_handler.mark_camera_ready()      # Set camera_ready = 1 in HDF5
    self.data_handler. check_camera_ready_ack()     # Wait for camera_ready_ack = 1
```

The handshake ensures the camera is ready before the experiment starts sending triggers.

**Honorable vs Dishonorable Death:**

- **Honorable death**: All expected images were captured successfully.  Data is preserved.
- **Dishonorable death**:  Acquisition was interrupted or failed.  Incomplete data is deleted. 

### DataHandler (Image Saver)

The `DataHandler` receives images from the camera queue and writes them to the HDF5 file.

```python
class DataHandler(QThread, Scribe):
    def write_image_to_dataset(self):
        f = self.wait_for_data_available()
        while True:
            img, _, idx = self.queue.get()
            self.got_image_from_queue. emit(img)  # Signal to Analyzer
            f['data']['images'][idx] = img
            f['data']['image_timestamps'][idx] = time.time()
```

It also emits signals that trigger the Analyzer to compute ODs and update the display.

### The Handshake Protocol (Detailed)

The experiment and LiveOD coordinate through two flags in the HDF5 file:

```
┌─────────────────┐                           ┌─────────────────┐
│   Experiment    │                           │    LiveOD       │
└────────┬────────┘                           └────────┬────────┘
         │                                             │
         │  1. Create HDF5 file                        │
         │     camera_ready = 0                        │
         │     camera_ready_ack = 0                    │
         │                                             │
         │                               2. Detect new file
         │                                  Read params
         │                                  Open camera
         │                                             │
         │                               3. Set camera_ready = 1
         │  ◄──────────────────────────────────────────│
         │                                             │
         │  4. wait_for_camera_ready()                 │
         │     sees camera_ready = 1                   │
         │     sets camera_ready_ack = 1               │
         │  ──────────────────────────────────────────►│
         │                                             │
         │                               5. check_camera_ready_ack()
         │                                  sees ack = 1
         │                                  Start grab_loop
         │                                             │
         │  6. Start scan(), send TTL triggers         │
         │  ──────────────────────────────────────────►│
         │                                             │
         │                               7. Camera captures
         │                                  Save to HDF5
         │                                  Display OD
         │                                             │
```

The key code from `waxa/base/scribe.py`:

```python
def wait_for_camera_ready(self, timeout=-1.) -> bool:
    """Called by the experiment to wait for LiveOD to be ready."""
    while waiting:
        with self.wait_for_data_available() as f:
            if f. attrs['camera_ready']: 
                f.attrs['camera_ready_ack'] = 1
                print('Acknowledged camera ready signal.')
                waiting = False

def mark_camera_ready(self, check_interrupt_method=nothing):
    """Called by LiveOD to signal camera is ready."""
    with self.wait_for_data_available() as f:
        f.attrs['camera_ready'] = 1

def check_camera_ready_ack(self, check_interrupt_method=nothing):
    """Called by LiveOD to wait for experiment acknowledgement."""
    while True:
        with self.wait_for_data_available() as f:
            if f.attrs['camera_ready_ack']:
                print('Received ready acknowledgement.')
                break
```

### Abort Detection:  File Existence Check

The experiment checks between shots if the data file still exists. This is how clicking "Reset" in LiveOD aborts a running experiment:

```python
# In waxa/base/scribe.py
def _check_data_file_exists(self, raise_error=True) -> bool:
    """Checks if the data file exists.  Raises error if not found."""
    if path and not os.path.exists(path):
        if raise_error:
            raise RuntimeError(f"Data file for run ID {self.run_info.run_id} not found.")
        return False
    return True
```

When you click Reset:
1. LiveOD sets `interrupted = True` on CameraBaby
2. CameraBaby calls `dishonorable_death()`, which calls `remove_incomplete_data()`
3. The HDF5 file is deleted
4. Next time the experiment checks `_check_data_file_exists()`, it raises an error
5. The experiment stops gracefully

---

## Troubleshooting

### LiveOD not detecting experiments

1. **Check run ID match** — The file's run ID must match `run_id.py`
2. **Check data directory** — Ensure `DATA_DIR` environment variable is set correctly
3. **Check file creation** — Is the experiment actually creating an HDF5 file?

### Camera not connecting

1. **Check USB matrix switch** — Route camera to correct computer
2. **Check camera power** — Is the camera powered on? 
3. **Check USB cable** — Try a different port or cable
4. **Click Reset** — Restart the camera detection process

### Images not displaying

1. **Check ROI** — Is the selected ROI appropriate for the current camera?
2. **Check image count** — Are images being saved?  (Check output window)
3. **Check OD scale** — Adjust the OD min/max sliders

### Experiment hangs at "Waiting for camera ready"

1. **Is LiveOD running?** — It must be started before the experiment
2. **Check camera connection** — Camera must be accessible
3. **Check USB routing** — Via the matrix switch
4. **Click Reset in LiveOD** — Then restart the experiment

---

## Summary

| Component | Role | Location |
|-----------|------|----------|
| **CameraMother** | Watches for new HDF5 files | `kexp/util/live_od/camera_mother.py` |
| **CameraBaby** | Handles single acquisition, controls camera | `kexp/util/live_od/camera_mother.py` |
| **DataHandler** | Saves images to HDF5, signals analyzer | `kexp/util/live_od/camera_mother.py` |
| **CameraNanny** | Manages camera connections | `kexp/util/live_od/camera_nanny. py` |
| **Scribe** | Handshake methods, file existence checks | `waxa/base/scribe. py` |
| **LiveODViewer** | Displays OD images and projections | `kexp/util/live_od/gui/viewer.py` |
| **Analyzer** | Computes OD from raw images | `kexp/util/live_od/gui/analyzer.py` |