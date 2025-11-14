# Malpractice-Detection
Here’s a friendly but sharp `README.md` draft for your **Malpractice Detection** project. Feel free to modify it to fit your personal style or specific details.

---

# Malpractice Detection 🎥🔍

An intelligent real-time proctoring system that monitors for exam malpractice using head position, eye tracking, object detection and alerting.

## Table of Contents

* [Overview](#overview)
* [Features](#features)
* [How It Works](#how-it-works)
* [Getting Started](#getting-started)
* [Usage](#usage)
* [Dependencies](#dependencies)
* [Folder Structure](#folder-structure)
* [Future Enhancements](#future-enhancements)
* [Contributing](#contributing)
* [License](#license)

## Overview

This project uses computer‐vision techniques to detect possible malpractice during an online exam. It monitors the candidate’s:

* head orientation (to see if they’re looking away)
* eye state (closed, looking aside)
* presence of suspicious objects (phones, books, other screens)
* sudden gaze shifts or multiple persons in frame

If the system detects abnormal behaviour, an alert (e.g., email) is triggered.

## Features

* Head posture detection via webcam & angle analysis (`Head_Position.py`)
* Eye detection & tracking (`Eye_Detection.py`)
* Face landmarks & face detection (`face_detector.py`, `face_landmarks.py`)
* Object detection in the exam frame for forbidden items (`Object_Detection.py`)
* Real‐time alerting system (`mailalert.py`)
* Web‐based UI layer (`app.py`) for live monitoring
* Modular design for easy extension

## How It Works

1. The webcam feed is captured.
2. Face and eyes are detected; landmarks are used to compute orientation, eye‐state.
3. Simultaneously an object detector scans for prohibited items.
4. Based on thresholds (e.g., head deviation > X degrees, eye closed > Y secs), the system flags an incident.
5. If an incident is flagged, the system triggers an alert (email/timestamp/log).
6. The UI displays live video + incidents log.

## Getting Started

### Prerequisites

* Python 3.x
* A webcam (built-in or external)
* Basic knowledge of running Python scripts
* Enable SMTP or email settings if you want alerting

### Installing

```bash
git clone https://github.com/Nikhilsai270405/Malpractice_Detection.git  
cd Malpractice_Detection  
pip install -r req.txt  
```

### Configuration

* Open `mailalert.py` and set your email credentials / SMTP server.
* If required, calibrate thresholds in `Head_Position.py` or `Eye_Detection.py`.
* Add or remove forbidden object classes in `Object_Detection.py`.

## Usage

```bash
python app.py  
```

In the UI you’ll see the webcam feed. If malpractice is detected, it will log the event (timestamp, type) and send an alert email (if configured).
For quick testing you can run individual modules:

```bash
python Head_Position.py  
python Eye_Detection.py  
python Object_Detection.py  
```

## Dependencies

* OpenCV – real-time video processing
* Dlib / face landmarks – for accurate face pose
* TensorFlow / PyTorch (or whatever detector you’ve used) – for object detection
* SMTP library – for email alerts
  See `req.txt` for full version list.

## Folder Structure

```
├── app.py  
├── Head_Position.py  
├── Eye_Detection.py  
├── Object_Detection.py  
├── face_detector.py  
├── face_landmarks.py  
├── mailalert.py  
├── haarcascade_frontalface_default.xml  
├── haarcascade_eye.xml  
├── req.txt  
└── test.py  
```

## Future Enhancements

* Add support for multi‐camera / multi‐screen setups
* Use deep learning for more subtle gaze detection
* Generate detailed proctoring report after session
* Integrate with LMS (Learning Management Systems)
* Add logging & visual dashboards for proctor review

## Contributing

Contributions are welcome!

* Fork the repo
* Create your feature branch (`git checkout -b my‐feature`)
* Commit your changes (`git commit -am 'Add some feature'`)
* Push to the branch (`git push origin my‐feature`)
* Open a pull request

## License

This project is licensed under the **MIT License** – see the `LICENSE` file for details.

---

If you like, I can also help you generate badges (build status, licence, Python versions) and a project logo/cover image for the README. Would you like me to do that?
