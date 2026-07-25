# DigitDetox 🧠📱💻

A real-time digital wellness dashboard that tracks screen time, notifications, and app usage across your laptop and phone — and layers in **live facial emotion detection** to flag cognitive drift (stress, fatigue, mood shifts) while you work. Built to help users understand and reduce unhealthy screen habits, with an ML model estimating digital addiction risk from behavioral signals.

## ✨ Features

- **Cross-device usage tracking** — pulls live screen time, notifications, app opens, and session length from both Windows laptops and Android phones (via ADB)
- **ML-based addiction risk scoring** — a Random Forest classifier trained on usage patterns predicts Low / Moderate / High addiction risk with a confidence score
- **Live emotion & cognitive drift detection** — uses webcam + MediaPipe face landmarks to detect happy/sad/angry/neutral states in real time
- **Auto dark mode** — scheduled theme switching based on time of day
- **Pomodoro timer** — built into the dashboard for focus sessions
- **Top apps breakdown** — see exactly where your time (laptop + phone) is going
- **Live dashboard** — single-page frontend polling all backend data in real time

## 🏗️ Architecture

The project runs as multiple cooperating services:

```
┌─────────────────┐     ┌──────────────────┐
│  laptop_bridge   │────▶│                  │
│  (Windows stats) │     │                  │
└─────────────────┘     │                  │
                         │   Flask Backend  │──▶  Frontend Dashboard
┌─────────────────┐     │   (app.py)       │     (index.html, served
│  phone_bridge    │────▶│   Port 5000      │      via serve.py :8080)
│  (ADB/USB stats) │     │                  │
└─────────────────┘     └──────────────────┘
                                  ▲
┌─────────────────┐              │
│ emotion_tracker  │──────────────┘
│ (webcam + MediaPipe)
│ Port 5001
└─────────────────┘
```

- **`app.py`** — Central Flask API. Trains/serves the ML model, aggregates laptop + phone + emotion data, exposes `/api/status`, `/api/predict`, `/api/darkmode-schedule`, etc.
- **`model.py`** — Random Forest classifier (scikit-learn) trained on synthetic usage-pattern samples to classify addiction risk.
- **`laptop_bridge.py`** — Windows-side collector. Reads Event Logs (screen on/off, session length), running processes (via `psutil`) for app usage, and notification counts. Posts to the backend every 30s.
- **`phone_bridge.py`** — Android-side collector via `adb shell dumpsys usagestats`. Extracts screen time, unlocks, notifications, and app launches. Posts every 60s.
- **`emotion_tracker.py`** — Standalone Flask service (port 5001) that captures webcam frames, runs MediaPipe's Face Landmarker model, and classifies expression (happy/sad/angry/neutral) using geometric heuristics on facial landmarks (mouth curvature, eyebrow position, etc.). Posts results to the main backend and also serves them directly on `/emotion`.
- **`serve.py`** — Lightweight static file server for the frontend dashboard.
- **`index.html`** — Single-page dashboard (vanilla JS) that polls the backend and renders live charts, risk scores, top apps, and the emotion feed.

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| Backend API | Python, Flask, Flask-CORS |
| Machine Learning | scikit-learn (Random Forest), NumPy |
| Computer Vision | OpenCV, MediaPipe Tasks API (Face Landmarker) |
| System Monitoring | psutil, Windows PowerShell / Event Log queries, Android `adb`/`dumpsys` |
| Frontend | HTML, CSS, vanilla JavaScript (no framework) |
| Networking | REST over HTTP, polling-based sync between services |

## 📁 Project Structure

```
DigitDetox/
├── backend/
│   ├── app.py                 # Main Flask API + ML integration
│   ├── model.py                # Random Forest training/prediction
│   ├── laptop_bridge.py        # Windows usage collector
│   ├── phone_bridge.py         # Android usage collector (ADB)
│   ├── emotion_tracker.py      # Webcam emotion detection service
│   └── face_landmarker.task    # MediaPipe face landmark model
├── frontend/
│   └── index.html              # Dashboard UI
├── serve.py                    # Static file server for frontend
├── requirements.txt
└── README.md
```

## 🚀 Getting Started

### Prerequisites
- Python 3.11 or 3.12 (3.14 has dependency compatibility issues with scikit-learn/MediaPipe)
- Windows (for `laptop_bridge.py` — uses PowerShell/Event Log queries)
- ADB installed + USB debugging enabled (optional, for phone tracking)
- A webcam (optional, for emotion detection)

### Installation

```bash
git clone https://github.com/<your-username>/DigitDetox.git
cd DigitDetox

python -m venv venv
venv\Scripts\activate        # Windows
# source venv/bin/activate   # macOS/Linux

pip install -r requirements.txt
pip install opencv-python mediapipe
```

### Running

Start each service in its own terminal (all with the virtual environment activated):

```bash
# Terminal 1 — Backend API
cd backend
python app.py

# Terminal 2 — Emotion detection (optional)
cd backend
python emotion_tracker.py

# Terminal 3 — Laptop usage tracking
cd backend
python laptop_bridge.py

# Terminal 4 — Phone usage tracking (optional, requires ADB)
cd backend
python phone_bridge.py

# Terminal 5 — Dashboard
python serve.py
```

The dashboard opens automatically at `http://localhost:8080`.

## 🧩 Known Limitations / Notes

- Addiction risk model is trained on **synthetic sample data**, not real longitudinal usage — intended as a proof-of-concept, not a clinical tool.
- `laptop_bridge.py` may need to run with Administrator privileges to reliably read Windows Event Logs.
- Emotion classification is geometry-based (landmark distances/ratios), not a trained deep-learning classifier — accuracy varies with lighting and camera angle.
- Phone tracking requires a physically connected Android device with USB debugging; no iOS support currently.

## 📌 Roadmap Ideas

- [ ] Persist historical usage data (currently in-memory only)
- [ ] Replace synthetic training data with real anonymized usage datasets
- [ ] Add user accounts / multi-device profiles
- [ ] iOS support for phone bridge
- [ ] Package emotion detection as a trained CNN model instead of heuristic rules

## 📄 License

Add your preferred license here (e.g. MIT).

---

Built as part of ongoing exploration into digital wellness tooling and applied ML for behavioral tracking.
