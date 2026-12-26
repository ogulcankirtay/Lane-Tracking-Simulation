# Lane Tracking Simulation

A Unity driving simulation steered by a Python/OpenCV script that detects lane lines from live screen captures and sends keyboard input back to the car.

![Unity](https://img.shields.io/badge/Unity-2021.3.11f1-000000?logo=unity&logoColor=white)
![C#](https://img.shields.io/badge/C%23-239120?logo=csharp&logoColor=white)
![Python](https://img.shields.io/badge/Python-3-3776AB?logo=python&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?logo=opencv&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?logo=numpy&logoColor=white)

## Overview

The project has two parts that run side by side on the same Windows machine:

- **Unity scene**: a city road environment with a physics-driven car (`WheelCollider`-based), a chase camera and timed traffic lights. The car is driven with the standard keyboard axes (W/A/S/D or arrow keys).
- **Python controller** (`Assets/Code/main.py`): repeatedly grabs a region of the screen where the game is shown, finds lane lines with classic computer-vision techniques (Canny edges + Hough transform), decides a direction from the lane slopes, and "presses" W, A or D through the Win32 `SendInput` API so the Unity car steers itself.

No machine learning model is involved in the steering loop; it is a purely rule-based, image-processing pipeline.

## How it works

1. **Screen capture**: `PIL.ImageGrab.grab(bbox=(240, 180, 800, 700))` captures a 560x520 region of the screen every frame and converts it to a NumPy array.
2. **Edge detection**: `cv2.Canny` (thresholds 200/300) extracts edges, followed by a 5x5 Gaussian blur.
3. **Region of interest**: a polygon mask (`cv2.fillPoly` + `cv2.bitwise_and`) keeps only the lower, road-shaped part of the frame.
4. **Line detection**: `cv2.HoughLinesP` (rho 1, theta 1°, threshold 180, min length 20, max gap 15) returns line segments.
5. **Lane fitting**: each segment is turned into a line equation `y = m·x + b` with `numpy.linalg.lstsq` and extended across the frame. Lines with similar slope and intercept (within ±20%) are grouped, and the two largest groups are averaged into two lane lines.
6. **Visualisation**: the two lanes are drawn in green on the captured frame and shown in an OpenCV window (`window2`).
7. **Steering decision**: using the two lane slopes `m1`, `m2`:
   - both negative → turn **right** (press D, release W)
   - both positive → turn **left** (press A, release W)
   - otherwise → go **straight** (press W, release A and D)
8. **Input injection**: `directkeys.py` sends DirectInput scan codes via `ctypes.windll.user32.SendInput`, which Unity picks up as regular keyboard input and feeds into `cars.cs` (`Input.GetAxis("Vertical")` / `"Horizontal"`).

```mermaid
flowchart LR
    U["Unity scene (car + camera)"] --> C["Screen capture (ImageGrab)"]
    C --> E["Canny edges + Gaussian blur"]
    E --> R["ROI polygon mask"]
    R --> H["HoughLinesP segments"]
    H --> L["Group and average into 2 lanes"]
    L --> S["Slope-based decision"]
    S --> K["SendInput W/A/D keys"]
    K --> U
```

## Features

- Closed-loop autonomous driving: the vision script reads the game's pixels and controls the car through simulated key presses, with no direct coupling to Unity.
- Classic lane detection pipeline with OpenCV (Canny, ROI masking, probabilistic Hough transform).
- Line clustering and averaging to reduce noisy Hough segments to two lane lines.
- Live debug window showing the detected lanes and the per-frame processing time in the console.
- Unity car controller with configurable motor torque, steering angle and per-axle motor/steering flags.
- Chase camera that follows the car's position and rotation with a configurable offset.
- Traffic lights that cycle between red and green on configurable timers.

## Tech stack

| Area | Technologies |
| --- | --- |
| Simulation | Unity 2021.3.11f1, C#, `WheelCollider` physics |
| Computer vision | Python, OpenCV (`cv2`), NumPy |
| Screen capture | Pillow (`PIL.ImageGrab`) |
| Input injection | Win32 `SendInput` via `ctypes` |

## Project structure

Only the author's own files are listed; asset packs, scenes and Unity-generated folders are omitted.

```text
Assets/
├── Code/
│   ├── main.py                  # Screen capture, lane detection and steering loop
│   ├── directkeys.py            # PressKey/ReleaseKey using Win32 SendInput scan codes
│   └── cars.cs                  # WheelCollider-based car controller
├── CameraFollow.cs              # Camera that follows the car with an offset
└── TrafficLightController.cs    # Red/green traffic light timer
```

## Getting started

### Prerequisites

- Windows (the key injection uses `ctypes.windll.user32`)
- Unity **2021.3.11f1** (or a compatible 2021.3 LTS editor)
- Python 3

### 1. Open the Unity project

1. Clone the repository.
2. Open the folder in Unity Hub with editor version 2021.3.11f1.
3. Open the scene in `Assets/Scenes/` and press **Play**.

### 2. Install the Python dependencies

`main.py` imports the following packages (`pyautogui` and `roboflow` are imported but not used by the active code, yet the script will not start without them):

```bash
pip install numpy opencv-python pillow pyautogui roboflow
```

### 3. Run the lane tracker

```bash
cd Assets/Code
python main.py
```

- The script counts down from 4 so you can focus the Unity window; keep the Game view focused so it receives the simulated key presses.
- It captures the screen region **x 240–800, y 180–700** (560x520 px). Position the Unity Game view so the road ahead is visible in that area of your primary monitor.
- Press **q** in the OpenCV window to stop.

## Screenshots / demo

<!-- Add a GIF here showing the Unity scene next to the OpenCV "window2" output with the detected lanes, e.g. ![Demo](docs/demo.gif) -->

## Limitations and possible improvements

- **Fixed screen coordinates**: the capture box, ROI polygon and lane end (`max_y = 600`) are hard-coded and do not fully match the 560x520 capture size; they depend on where the game window sits on screen.
- **Bang-bang steering**: the car only goes left, right or straight based on slope signs. A proportional or PID controller using the lane centre offset would give smoother driving.
- **No colour preprocessing**: Canny runs directly on the RGB frame; converting to grayscale or filtering lane colours (e.g. HLS thresholds) could make detection more robust.
- **Fragile lane grouping**: when fewer than two lane groups are found, the steering values default to 0 and the car keeps going straight.
- **Traffic lights are not detected**: there is commented-out code for a Roboflow traffic-light model, but the car does not react to lights yet.
- **Windows only**: input injection relies on the Win32 API.

## Credits

The 3D environment uses the following free Unity Asset Store packs, which belong to their respective authors:

- **ARCADE - FREE Racing Car** (car model)
- **KajamansRoads** (road assets)
- **Tarbo CITY Traffic Lights** (traffic light models)

---

Developed by [Oğulcan Kırtay](https://github.com/ogulcankirtay)
