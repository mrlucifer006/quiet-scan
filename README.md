# QuietScan

![Python](https://img.shields.io/badge/Python-3.9%2B-3776AB?logo=python&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-YAMNet-FF6F00?logo=tensorflow&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-web%20UI-000000?logo=flask)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white)

A sound-triggered camera. QuietScan listens to a microphone, classifies what it hears with Google's YAMNet model, and saves a webcam photo when the sound is one it is watching for, such as speech, a dog or breaking glass. A small Flask site shows the latest detection.

## Key features

- **Audio classification with YAMNet:** records 2-second mono clips at 16 kHz and takes the model's top class.
- **Sound-triggered capture:** when the top class contains `Speech`, `Dog` or `Glass`, it saves one timestamped JPEG. A sustained sound produces a new photo about every clip.
- **Background detection:** audio and camera run in separate threads that can be stopped, then restarted at the next login.
- **Camera recovery:** the webcam is reopened if a read fails.
- **Web dashboard:** register, log in, see the latest sound and photo, and stop detection.
- **Docker Compose setup** that passes the Linux microphone and camera into the container.

## Tech stack

| Area | Used |
|---|---|
| Audio | `sounddevice`, TensorFlow, TensorFlow Hub (YAMNet) |
| Camera | OpenCV |
| Web | Flask, Jinja templates |
| Data | CSV user store, pandas for the class map |
| Packaging | Docker, Docker Compose |

## How it works

```mermaid
flowchart LR
    Mic[Microphone] -->|2 s clip| Y[YAMNet]
    Y --> M{Watched sound?}
    M -->|yes| Cam[Webcam photo]
    M -->|no| Mic
    Cam --> UI[Flask dashboard]
    Y --> UI
```

```text
quiet-scan/
├── QuietScan/          # the real application
│   ├── app.py          # Flask routes
│   ├── sound.py        # recording, YAMNet, camera threads
│   ├── Templates/      # HTML pages
│   ├── Dockerfile, compose.yaml, run_linux.sh
│   └── requirements.txt
├── docs/               # static front-end replica (simulated detections)
└── frontend-php/       # PHP front-end replica (simulated detections)
```

`docs/` and `frontend-php/` recreate the interface only. Their detections are simulated: they don't run YAMNet or use the camera.

## Quick start

You need a microphone and a webcam. The YAMNet model is downloaded when the app starts.

```bash
git clone https://github.com/mrlucifer006/quiet-scan.git
cd quiet-scan/QuietScan
pip install -r requirements.txt
python app.py
```

Open http://localhost:5000, register, then log in to start detection.

**Docker (Linux host with `/dev/snd` and `/dev/video0`):**

```bash
cd quiet-scan/QuietScan
docker compose up --build
```

## Limitations

- This is a learning project, not a security product. Accounts are stored as plain text in a CSV file and the dashboard pages don't check for a session, so run it only on a trusted machine and never reuse a real password.
- It uses the default single-channel microphone.
- There are no automated tests yet.

## License

No license file has been added to this repository yet.
