# Real-Time Sign Language to Text & Speech Converter

Real-time computer vision accessibility application that translates ASL hand-sign gestures into text, spell-checked word suggestions, and offline spoken audio (`final_pred.py`, `prediction_wo_gui.py`).

## Overview
Enables real-time communication for sign-language users via a standard webcam. Instead of feeding raw noisy webcam frames directly into a classifier, the pipeline extracts **21-point hand skeletons** onto a clean white canvas (`white.jpg`) before CNN classification.

## Key Features & What Makes It Different
- **Background-Invariant Skeleton Projection**: Uses `cvzone.HandTrackingModule.HandDetector` to draw hand landmarks onto a normalized `400x400` white canvas (`white.jpg`), isolating hand geometry from lighting and background clutter.
- **Dictionary Word Suggestion & Autocorrect**: Integrates `pyenchant` (`enchant.Dict("en-US")`) to suggest and autocomplete words from recognized character sequences.
- **Offline Text-to-Speech (`pyttsx3`)**: Speaks constructed sentences aloud in real time with zero cloud latency.
- **GUI & Headless Modes**: Includes Tkinter GUI (`final_pred.py`) and lightweight OpenCV mode (`prediction_wo_gui.py`), plus binary/final dataset collection scripts (`data_collection_binary.py`, `data_collection_final.py`).

## Pipeline Architecture
```mermaid
flowchart LR
  A["Webcam Frame"] --> B["cvzone HandDetector (21 Landmarks)"]
  B --> C["Normalized White Canvas (white.jpg)"]
  C --> D["Keras CNN Classifier"]
  D --> E["pyenchant Word Autocorrect"]
  E --> F["Tkinter Text Output + pyttsx3 Speech"]
```

## Results
Accuracy metrics are not logged in a static report file in this repository; live confidence and character/word predictions are displayed in real time during webcam inference.

## Project Structure
```
Sign-Lang-to-text-and-speech-conversation/
├── final_pred.py              # Full Tkinter GUI with live webcam, skeleton canvas, suggestions & TTS
├── prediction_wo_gui.py       # Lightweight inference without Tkinter GUI
├── data_collection_final.py   # Multi-class skeleton dataset collector
├── data_collection_binary.py  # Binary gesture data collector
├── white.jpg                  # Normalized canvas template for hand landmarks
└── LICENSE                    # MIT License
```

## Tech Stack
Python · OpenCV · `cvzone` (MediaPipe) · TensorFlow / Keras · `pyenchant` · `pyttsx3` · Tkinter · NumPy

## Installation & Usage
```bash
git clone https://github.com/Abdul-Insighht/Sign-Lang-to-text-and-speech-conversation.git
cd Sign-Lang-to-text-and-speech-conversation
pip install opencv-python cvzone mediapipe tensorflow pyttsx3 pyenchant numpy
# Place your trained Keras model (.h5) in the expected path referenced in final_pred.py
python final_pred.py
```

## Author
**Hafiz Abdul Rehman** — [GitHub](https://github.com/Abdul-Insighht) · [LinkedIn](https://www.linkedin.com/in/hafiz-abdul-rehman-9990ab329/)

## License
Licensed under the **MIT License** ([`LICENSE`](./LICENSE)).
