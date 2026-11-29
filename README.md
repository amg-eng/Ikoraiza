[![Review Assignment Due Date](https://classroom.github.com/assets/deadline-readme-button-24ddc0f5d75046c5622901739e7c5dd533143b0c8e959d652212380cedb1ea36.svg)](https://classroom.github.com/a/a_mqmw0Y)

# Ikoraiza: Signal Equalizer

A desktop audio equalizer built with PyQt5 that lets you adjust the frequency content of a WAV signal with per-band sliders and see the effect in both time and frequency domains.

## Overview

Equalizing a signal means scaling selected frequency bands up or down. This application loads a WAV file, computes its Fourier transform, and lets the user scale predefined frequency bands with sliders. Each band is shaped by a selectable window function. The modified spectrum is converted back to a time-domain signal with the inverse Fourier transform, which can be played, compared against the input, and saved.

## Key features

- Four modes: ECG abnormalities, animal sounds, musical instruments, and a uniform range that splits the spectrum into 10 equal bands.
- One slider per band (for example Owl, Horse, Bat, Goat and Dolphin in Animal mode; Guitar, Piccolo, Xylophone and trianglemod in Musical mode; RBBB, Sinus and ventricular fibrillation in ECG mode).
- Selectable window per band: Rectangular, Hamming, Hann, or Gaussian (with an adjustable standard deviation).
- Linked input and output time-domain graphs with play/pause, speed up/slow down, zoom in/out, reset and clear controls.
- Spectrograms of the input and output signals and a frequency-domain graph.
- Separate mute controls for input and output audio, a global volume slider, and saving of the output as a WAV file.

## Tech stack

Python 3.10 or newer (the code uses `match` statements), PyQt5, pyqtgraph, matplotlib, NumPy, SciPy, pygame (audio playback), pydub.

## Repository structure

```
main.py                   Main window, slider logic and application entry point
Dialog.py                 "Open signal" dialog (file browser and mode selection)
mainWindow.ui, dialog.ui  Qt Designer layouts
classes/
  FrequencyDomain.py      Spectrum, spectrogram and frequency graph handling
  TimeGraph.py            Time-domain graph, playback and speed control
  functions.py            FFT/IFFT, window functions, spectrogram and UI helpers
Data/                     Sample signals (ECG, animal, musical)
icons/                    UI icons
played_audio/             Working audio files written and read at runtime
freq.txt                  Notes file in the repository
```

## Installation

```bash
git clone https://github.com/Ziyad-HF/Ikoraiza.git
cd Ikoraiza
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

pydub may also need FFmpeg installed on your system.

## Usage

Run the application from the repository root, since file paths such as `played_audio/` and `icons/` are relative:

```bash
python main.py
```

1. Click **Add File**, browse to a `.wav` file (the dialog opens in `Data/`), choose a mode, and confirm.
2. Move the band sliders (range 0 to 50, default 10, where 10 means unchanged gain) to change the output.
3. Choose a window type from the window combo box. For Gaussian, set the standard deviation (50 to 1000) in the dialog.
4. Use play/pause and the mute buttons to compare input and output; save the result with the save button.

## Data

The repository includes sample files in `Data/`: ECG recordings (`.csv` and `.wav`), animal sound mixtures, and musical signals. Their original sources and licenses are not documented in the repository.

## Team/credits

- Ziyad ElFayoumy ([@Ziyad-HF](https://github.com/Ziyad-HF), formerly Zoz-HF)

## License

The code is released under the MIT License. See [LICENSE](LICENSE). The sample files in `Data/` are not covered by this license, since their original sources are not documented.

## Contact

LinkedIn: https://www.linkedin.com/in/ziyad-el-fayoumy
