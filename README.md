# Lip-Reading Web App

Reads speech straight from a silent video of someone's mouth — no audio needed. The point
was transcription in high-noise settings where a microphone is useless, built during my
deep-learning internship at SRM Institute, Chennai, and wrapped in a web interface so it
runs interactively.

## Approach

A hybrid architecture for spatiotemporal features — the model has to understand both what
the mouth looks like and how it moves over time:

- **3D convolutions** extract features across space *and* time from the video frames.
- **LSTM layers** turn that frame sequence into a sequence of characters/words.

The trained model is served with live processing so you can feed it video and get the
transcription back through the browser.

## Repository

```
LipReading-Webapp/
├── lipread.ipynb / lipreader.ipynb   # model training + inference notebooks
├── requirements.txt                  # Python dependencies
├── Dockerfile                        # containerised run
├── app/                              # web app
└── models/                           # trained weights
```

## Running it

```bash
git clone https://github.com/Cyph08/Lip-Reading-Webapp.git
cd Lip-Reading-Webapp/LipReading-Webapp
pip install -r requirements.txt
```

Or with Docker:

```bash
docker build -t lipreading .
docker run -p 8501:8501 lipreading
```

<!-- FILL: two things worth adding here —
     1. the exact command that launches the web app (e.g. `streamlit run app/app.py`),
        since the app/ folder holds the entry point.
     2. a short GIF or screenshot of it transcribing a clip — a live demo of lip-reading is
        genuinely impressive and is the single best thing you can put on this repo. -->

## Context

Deep Learning Intern, SRM Institute of Science and Technology, Chennai (2023–24).
