# Real-Time Object Detection & Tracking

Real-time object detection and multi-object tracking with YOLOv8 (Ultralytics) and a custom centroid tracker (CodeAlpha AI internship, Task 4). Live Streamlit app: https://objecttracker-byshahab.streamlit.app/

**▶ Try it:** https://nexoraailabs.netlify.app/demos/object-tracker/

Built by [Shahab Ullah Khattak](https://github.com/shahabk10) · [Nexora AI](https://nexoraailabs.netlify.app/)

## Features

- YOLOv8 detection on every frame
- Centroid tracker with unique IDs and motion trails
- Live HUD: FPS, object count, frame index
- Controls for confidence, IoU, inference size, frame skip
- Video upload (.mp4/.avi/.mov/.mkv) + webcam input; downloadable tracked output

## Tech stack

- Python 3.10+
- Streamlit (web UI)
- See `requirements.txt` for the full dependency list

## Run locally

```bash
git clone https://github.com/shahabk10/Object_Tracker_Project.git
cd Object_Tracker_Project
python -m venv .venv
# Windows: .venv\Scripts\activate   |   macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
streamlit run object_tracker_app.py
```

## Project structure

```
Object_Tracker_Project/
├── object_tracker_app.py
├── requirements.txt
├── src/
│   └── __init__.py
├── tests/
│   └── test_smoke.py
├── .gitignore
└── README.md
```

## Tests

```bash
pip install pytest
pytest -q
```



## Author

Shahab Ullah Khattak — AI Engineer, Islamabad, Pakistan · [GitHub](https://github.com/shahabk10) · [Nexora AI](https://nexoraailabs.netlify.app/)
