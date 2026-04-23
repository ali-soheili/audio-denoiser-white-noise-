# Speech Denoising Desktop App

A Jupyter Notebook project that launches a desktop-style Tkinter app for cleaning speech recordings.

The app is focused on **human voice enhancement** and **steady background noise reduction** such as room hiss, fan noise, AC noise, and light environmental white noise. It supports **WAV** and **MP3** input and saves the processed result as **WAV**.

## Features

- Desktop popup app launched from a Jupyter Notebook
- File picker for WAV and MP3 audio files
- Three denoising presets:
  - **Mild**
  - **Balanced**
  - **Strong**
- Voice-focused enhancement controls:
  - **Voice clarity**
  - **Warmth**
  - **Output ceiling**
- Optional **noise-only region** selection for better denoising
- Before/after visualization:
  - waveform
  - spectrogram
- Save processed audio to disk

## Project File

Main notebook:

- `audio_denoiser.ipynb`

## How It Works

The notebook uses a lightweight speech-cleaning pipeline built with:

- **noisereduce** for stationary noise reduction
- **SciPy** filtering for voice-band cleanup and shaping
- **Librosa** for STFT-based processing and visualization
- **SoundFile** for audio writing
- **Tkinter** for the desktop GUI

The pipeline is designed mainly for:

- steady background hiss
- light environmental white noise
- low rumble reduction
- improving spoken voice presence

It is **not** designed for difficult non-stationary problems such as:

- multiple speakers in the background
- strong traffic noise
- wind bursts
- echo / reverb removal

## Installation

Create and activate a virtual environment, then install the requirements.

### Windows

```bash
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
```

### macOS / Linux

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

## Running the App

1. Start Jupyter Notebook or JupyterLab.
2. Open `audio_denoiser.ipynb`.
3. Run the install/import cells if needed.
4. Run the main application cell.
5. A **Tkinter window** should open.

> Note: The popup window requires a local environment with GUI support. If you run the notebook on a headless server or some remote notebook platforms, the Tkinter app may not appear.

## Recommended Settings

A good starting point for speech cleanup:

- **Preset:** Balanced
- **Noise start/end:** a short region where nobody is speaking, for example `0.0` to `0.5`
- **Voice clarity:** `3` to `6 dB`
- **Warmth:** `0` to `2 dB`
- **Output ceiling:** `-3 dB`

If the result sounds harsh:

- lower **Voice clarity**
- switch from **Strong** to **Balanced**

If noise is still too audible:

- provide a cleaner **noise-only region**
- try **Strong**

## Repository Structure

```text
.
├── audio_denoiser.ipynb
├── README.md
├── requirements.txt
└── LICENSE
```

## Dependencies

The notebook uses these Python packages:

- numpy
- scipy
- matplotlib
- soundfile
- librosa
- noisereduce
- ipykernel
- notebook

`tkinter` is used for the GUI and is usually included with standard Python installations.

