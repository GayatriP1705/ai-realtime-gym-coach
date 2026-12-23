# AI Realtime Gym Coach

A web app that watches your workout through the webcam, counts your reps and gives voice feedback on your form.

**Live App:** https://ai-realtime-gym-coach-project.streamlit.app/


## Features
- Supports squats, push-ups, biceps curls, shoulder press and lunges
- Real-time pose detection and rep and set counting
- Voice coaching with form correction
- Username login and workout history

## Tech Stack
Python, Streamlit, MediaPipe, OpenCV, WebRTC, Groq LLM, gTTS, SQLite

## Run Locally
1. Install Python 3.11
2. `pip install -r requirements.txt`
3. Create `.streamlit/secrets.toml` with `GROQ_API_KEY`, `TURN_USERNAME` and `TURN_CREDENTIAL`
4. `streamlit run main.py`

## Architecture

```mermaid
flowchart TD
    A[Webcam in browser] -->|WebRTC| B[Streamlit app]
    B --> C[MediaPipe pose detection]
    C --> D[Exercise detectors: angles, reps, form]
    D --> E[Metrics on screen]
    D --> F[Groq LLM: coaching text]
    F --> G[gTTS: voice]
    G --> H[Audio feedback to user]
    D --> I[(SQLite: workout history)]
```

## Project Structure

```
ai-realtime-gym-coach/
├── main.py                  # Streamlit app (start here)
├── core/                    # Base exercise logic
├── detectors/               # Squat, push-up, curl, press, lunge
├── ml_models/               # MediaPipe pose model
├── services/
│   ├── auth/                # Login screen
│   ├── coaching/            # Groq LLM and voice
│   ├── config/              # Workout settings and prompt
│   ├── persistence/         # Workout history (SQLite)
│   ├── state/               # Session defaults
│   ├── tracking/            # Workout metrics
│   ├── ui/                  # Styling
│   └── vision/              # Webcam video processing
├── .streamlit/config.toml   # Theme settings
├── requirements.txt         # Python libraries
└── packages.txt             # System libraries
```

## Run Locally

```bash
uv venv --python 3.11
uv pip install -r requirements.txt
uv run streamlit run main.py
```

Add your Groq and TURN keys in `.streamlit/secrets.toml` first.
