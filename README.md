# Real-Time Sign Language to Text & Speech Converter

Real-time computer vision accessibility system translating hand-sign gestures into text, spell-corrected words, and spoken audio.

## Uniqueness & Key Features
- **Landmark-Invariant Recognition**: Extracts 21-point hand skeletons via `cvzone.HandTrackingModule` onto a normalized canvas (`white.jpg`) before feeding the **Keras CNN**, making predictions robust to background clutter and lighting changes.
- **Autocorrect & Offline Speech**: Integrates `pyenchant` dictionary suggestions with `pyttsx3` offline text-to-speech (`final_pred.py`, `prediction_wo_gui.py`) for real-time conversation.

## Quick Start
```bash
git clone https://github.com/Abdul-Insighht/Sign-Lang-to-text-and-speech-conversation.git
cd Sign-Lang-to-text-and-speech-conversation
python final_pred.py
```

## Author
**Hafiz Abdul Rehman** — [GitHub](https://github.com/Abdul-Insighht) · [LinkedIn](https://www.linkedin.com/in/hafiz-abdul-rehman-9990ab329/)
