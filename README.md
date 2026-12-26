# Real-Time Sign Language to Text & Speech Converter

[![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![OpenCV](https://img.shields.io/badge/OpenCV-Hand%20Tracking-5C3EE8?logo=opencv&logoColor=white)](https://opencv.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](./LICENSE)


Real-time computer vision accessibility application that translates ASL hand-sign gestures into text, spell-checked word suggestions, and offline spoken audio.

## Overview
Enables real-time communication for sign-language users via a standard webcam. Rather than classifying raw noisy webcam frames directly, the system projects **21-point hand skeletons** onto a normalized blank canvas before CNN classification, making recognition robust to background clutter and lighting shifts.

## Key Features & What Makes It Different
- **Background-Invariant Skeleton Projection**: Extracts 21 hand landmarks onto a clean `400x400` white canvas, isolating hand geometry from room backgrounds and lighting variations.
- **Dictionary Word Suggestion & Autocorrect**: Integrates English dictionary lookup (`pyenchant`) to suggest and autocomplete words from recognized character sequences.
- **Offline Text-to-Speech**: Converts constructed sentences into spoken audio in real time with zero cloud latency.
- **GUI & Headless Modes**: Supports both a Tkinter desktop GUI and a lightweight OpenCV inference mode.

## System Pipeline
```mermaid
flowchart LR
  A["Webcam Frame"] --> B["21-Point Hand Landmark Extraction"]
  B --> C["Normalized White Canvas"]
  C --> D["Keras CNN Classifier"]
  D --> E["Dictionary Word Autocorrect"]
  E --> F["Text Output & Offline Speech"]
```

## Results
Accuracy metrics are not logged in a static report file in this repository; live confidence and character/word predictions are displayed in real time during webcam inference.

## Project Structure
```
Sign-Lang-to-text-and-speech-conversation/
├── final_pred.py              # Full Tkinter GUI with live webcam, skeleton canvas & TTS
├── prediction_wo_gui.py       # Lightweight inference without Tkinter GUI
├── data_collection_final.py   # Multi-class skeleton dataset collector
├── data_collection_binary.py  # Binary gesture data collector
├── white.jpg                  # Normalized canvas template for hand landmarks
└── LICENSE                    # MIT License
```

## Tech Stack
Python · OpenCV · `cvzone` (MediaPipe) · TensorFlow / Keras · `pyenchant` · `pyttsx3` · Tkinter

## Installation & Usage
```bash
git clone https://github.com/Abdul-Insighht/Sign-Lang-to-text-and-speech-conversation.git
cd Sign-Lang-to-text-and-speech-conversation
pip install opencv-python cvzone mediapipe tensorflow pyttsx3 pyenchant numpy
python final_pred.py
```

## Author
**Hafiz Abdul Rehman** — [GitHub](https://github.com/Abdul-Insighht) · [LinkedIn](https://www.linkedin.com/in/hafiz-abdul-rehman-9990ab329/)

## License
Licensed under the **MIT License** ([`LICENSE`](./LICENSE)).
