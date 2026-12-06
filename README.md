# Gestora AI — Hand Gesture Control System

### Control Beyond Touch

Gestora AI is a Python-based computer vision application that allows users to control their computers using hand gestures captured through a webcam.

The system uses **MediaPipe** for real-time hand tracking, **OpenCV** for video processing, and **PyAutoGUI** for mouse and keyboard automation.

It includes a desktop dashboard built with **Tkinter**, allowing users to launch and manage multiple gesture-based features from one interface.

---

## Application Screenshots

### 1. Main Dashboard

The main dashboard provides access to all gesture-control features through a simple graphical interface.

![Gestora AI Dashboard](dashboard.png)

### 2. Virtual Mouse and Hand Tracking

Control the mouse cursor, perform clicks, and interact with your computer using hand movements.

![Virtual Mouse](virtual_mouse.png)

### 3. Air Drawing

Draw virtually using your index finger and control the drawing canvas through hand gestures.

![Air Drawing](air_drawing.png)

### 4. Presentation Control — Fist Gesture

Use a closed fist gesture to navigate to the previous presentation slide.

![Presentation Fist Gesture](presentation_fist.png)

### 5. Presentation Control — Open Palm

An open palm gesture indicates the ready or reset state.

![Presentation Open Palm](presentation_open_palm.png)

### 6. Presentation Control — Peace Gesture

Use the peace gesture to navigate to the next presentation slide.

![Presentation Peace Gesture](presentation_peace.png)

---

## Features

### 1. Virtual Mouse and Scrolling

- Move the mouse cursor using your index finger.
- Perform left clicks using a thumb-index pinch.
- Scroll webpages using two raised fingers.
- Interact with your computer without a physical mouse.

### 2. Air Drawing

- Draw virtually using your index finger.
- Pause drawing using two fingers.
- Press `C` to clear the canvas.
- Press `S` to save your drawing as a PNG image.
- Press `Q` to exit the drawing window.

### 3. Hand Gesture Recognition

Recognizes five predefined hand gestures:

- Open Palm
- Fist
- Peace
- Thumbs Up
- Pointing

The system identifies gestures using hand landmark positions and rule-based finger detection.

### 4. Presentation Control

Control presentation slides using hand gestures.

| Gesture | Action |
|---|---|
| Peace | Next slide |
| Fist | Previous slide |
| Open Palm | Reset / Ready for next gesture |

The presentation controller includes gesture stability checks and a cooldown mechanism to reduce accidental slide changes.

### 5. Desktop Dashboard

A user-friendly graphical interface developed using Tkinter.

The dashboard provides:

- Virtual Mouse + Scroll
- Air Drawing
- Presentation Control
- Gesture Recognition
- Stop Current Feature
- Real-time feature status

Only one gesture-control feature can run at a time through the dashboard.

---

## Technologies Used

| Technology | Purpose |
|---|---|
| Python 3.11 | Main programming language |
| OpenCV | Webcam capture and image processing |
| MediaPipe | Hand landmark detection |
| PyAutoGUI | Mouse and keyboard automation |
| NumPy | Numerical operations |
| Tkinter | Desktop graphical interface |

---

## How Gestora AI Works

The system follows these steps:

1. The webcam captures live video frames.
2. OpenCV processes the video frames.
3. MediaPipe detects 21 landmarks on the hand.
4. Python analyzes finger positions and movements.
5. Rule-based gesture recognition determines the intended action.
6. PyAutoGUI executes the corresponding mouse or keyboard command.

**Technical Note:** Gestora AI uses MediaPipe's pretrained hand landmark detection model. The gesture classification logic is currently rule-based rather than a separately trained custom machine learning model.

---

## Installation

### Prerequisites

- Python 3.11
- A working webcam
- Windows 10 or Windows 11
- Git (optional, for cloning the repository)

### Step 1: Clone the Repository

```bash
git clone https://github.com/FaseehaAzam/Gestora-AI.git
```

Navigate to the project directory:

```bash
cd Gestora-AI
```

Alternatively, download the repository as a ZIP file and extract it.

### Step 2: Create a Virtual Environment

Open Command Prompt inside the project folder.

```bash
py -3.11 -m venv gestora_env
```

Activate the environment:

```bash
gestora_env\Scripts\activate
```

### Step 3: Install Dependencies

```bash
python -m pip install -r requirements.txt
```

---

## Run the Application

Start the main dashboard:

```bash
python dashboard.py
```

The Gestora AI dashboard will open.

Select a feature to start using hand gestures.

To stop a running feature, click **STOP CURRENT FEATURE**.

---

## Run Individual Features

You can also run individual modules separately.

| Module | Command |
|---|---|
| Hand Tracking | `python hand_tracking.py` |
| Virtual Mouse | `python virtual_mouse.py` |
| Virtual Mouse and Scrolling | `python airctrl_scroll.py` |
| Air Drawing | `python air_drawing.py` |
| Gesture Recognition | `python gesture_recognition.py` |
| Presentation Control | `python gesture_shortcuts.py` |

---

## Project Structure

```text
Gestora-AI/
│
├── dashboard.py
├── camera_test.py
├── hand_tracking.py
├── virtual_mouse.py
├── airctrl_scroll.py
├── air_drawing.py
├── gesture_recognition.py
├── gesture_shortcuts.py
│
├── dashboard.png
├── virtual_mouse.png
├── air_drawing.png
├── presentation_fist.png
├── presentation_open_palm.png
├── presentation_peace.png
│
├── airctrl_drawing.png
├── recording.mp4
│
├── requirements.txt
├── README.md
└── .gitignore
```

---

## Application Controls

| Feature | Gesture / Key | Action |
|---|---|---|
| Virtual Mouse | Index Finger | Move cursor |
| Virtual Mouse | Thumb-Index Pinch | Left click |
| Scrolling | Two Raised Fingers | Scroll |
| Air Drawing | Index Finger | Draw |
| Air Drawing | Index + Middle Fingers | Pause |
| Air Drawing | C | Clear drawing |
| Air Drawing | S | Save drawing |
| Air Drawing | Q | Quit |
| Presentation | Peace | Next slide |
| Presentation | Fist | Previous slide |
| Presentation | Open Palm | Reset / Ready |

---

## System Requirements

- Webcam with adequate lighting.
- Python 3.11.
- Windows 10 or 11.
- Required Python libraries installed.
- Sufficient processing power for real-time video analysis.

Performance may vary depending on webcam quality, lighting conditions, and computer hardware.

---

## Limitations

- Gesture recognition accuracy depends on hand visibility and lighting.
- Rapid hand movements may affect tracking stability.
- Some gestures may be confused due to hand orientation.
- Performance can decrease on lower-powered devices.
- The current gesture recognition system uses predefined rules rather than a custom-trained classifier.

---

## Future Improvements

- Train a custom machine learning gesture classifier.
- Improve gesture recognition accuracy.
- Add customizable gesture shortcuts.
- Introduce adjustable sensitivity settings.
- Improve real-time processing performance.
- Add more accessibility-focused features.
- Enhance the graphical user interface.

---

## Learning Outcomes

This project provided practical experience in:

- Computer Vision
- Real-Time Hand Tracking
- Human-Computer Interaction
- Gesture Recognition
- Python GUI Development
- Mouse and Keyboard Automation
- Integration of Multiple Python Modules
- Git and GitHub Version Control

---

## Author

**Faseeha Azam**

AI Student | Python | Computer Vision | Machine Learning

**GitHub:** [@FaseehaAzam](https://github.com/FaseehaAzam)

**Project Repository:** [Gestora AI — Hand Gesture Control System](https://github.com/FaseehaAzam/Gestora-AI)

---

*Gestora AI — Control Beyond Touch.*
