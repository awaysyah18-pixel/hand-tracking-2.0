# 💗 Hand Tracking Filter

A real-time webcam filter built with **Python, OpenCV, NumPy, and MediaPipe Tasks**. It detects hand gestures asynchronously and applies animated visual effects.

## Features

| Gesture | Effect |
|---|---|
| Make a fist | 🌩️ Extreme Thunderstorm (rain and lightning) |
| Form a heart with two hands | 💗 Flying Love Stream |
| Show two open palms | 🌈 Cyberpunk Laser Club |
| Any other gesture | 🖐️ Hand skeleton tracking |

## Controls

| Key | Action |
|---|---|
| `M` | Toggle mirror |
| `0` | Return to automatic gesture mode |
| `1` | Force Thunderstorm |
| `2` | Force Flying Love |
| `3` | Force Cyberpunk |
| `Q` or `ESC` | Exit |

## Requirements

- Python 3.10 or 3.11 recommended
- A webcam
- Internet connection for the first model download

## Installation

1. Clone this repository:

   ```bash
   git clone https://github.com/YOUR_USERNAME/Hand-Tracking-Filter.git
   cd Hand-Tracking-Filter
   ```

2. (Recommended) Create and activate a virtual environment:

   ```bash
   python -m venv .venv
   ```

   Windows:

   ```bash
   .venv\\Scripts\\activate
   ```

   macOS / Linux:

   ```bash
   source .venv/bin/activate
   ```

3. Install dependencies:

   ```bash
   pip install -r requirements.txt
   ```

4. Run the filter:

   ```bash
   python main.py
   ```

The MediaPipe `hand_landmarker.task` model is downloaded automatically when the program starts if the file is not present.

## Project Structure

```text
Hand-Tracking-Filter/
├── main.py
├── requirements.txt
├── README.md
├── .gitignore
└── assets/
    └── .gitkeep
```

## Notes

- This is a desktop Python application, not a GitHub Pages website.
- Camera availability and performance depend on the computer.
- If the webcam does not open, check camera permissions or change `CAM_INDEX` in `main.py`.
- The first run requires internet access to download the MediaPipe model.

## Technologies

- Python
- OpenCV
- NumPy
- MediaPipe Tasks Hand Landmarker
- Threading

## Author

Created as a computer vision project.
