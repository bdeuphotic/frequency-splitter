# Frequency Splitter

A single-file web app (`index.html`, no dependencies or build step) that plays an audio file or live microphone input and splits it into adjustable frequency bands using the Web Audio API. Bands can be muted, crossover points can be dragged, and the audio can be resynthesized as sine waves for sinewave-speech style experiments.

## Features

- Split audio into 2 to 21 bands (1 to 20 split points) across 20 Hz – 20 kHz on a logarithmic scale.
- Click any band to mute or unmute it.
- Drag crossover handles (mouse or touch) to move the split frequencies.
- Real-time spectrum analyzer behind the bands. Each band label shows its current peak frequency.
- Three playback modes: filtered file audio, one sine per band, or global spectral peaks.
- Speech preset tuned for vowel formants and speech harmonics.
- Microphone input as an alternative audio source.

## How to run

1. Open `index.html` in a modern browser (Chrome, Edge, Firefox, Safari).
2. If you run into `file://` restrictions (for example, the microphone needs a secure context), serve the folder locally:

   ```bash
   # From this folder
   python -m http.server 8000
   ```

   Then open <http://localhost:8000>.

## Controls

| Control | What it does |
| --- | --- |
| **Choose File** | Load any audio file the browser can decode (MP3, WAV, OGG, etc.). |
| **Use Mic** | Use your microphone as the source instead of a file. Click again to switch back. |
| **Play / Stop** | Start or stop playback. Switching modes while playing keeps your position in the file. |
| **Mode** | Cycles through **File**, **Band Sines** and **Global Sines** (see below). |
| **Speech Preset** | Sets 20 splits with formant-friendly boundaries and switches to Band Sines mode. |
| **Splits** slider | Sets 1 to 20 split points. Changing it resets bands to evenly spaced logarithmic frequencies. |
| **Click a band** | Toggle mute for that frequency range. |
| **Drag a handle** | Move the crossover point between two adjacent bands. Hover to see the frequency. |

## Playback modes

- **File**: hear the source through the band filters (lowpass for the lowest band, highpass for the highest, bandpass in between). Muted bands are silenced.
- **Band Sines**: the source is analyzed silently and each band plays one sine wave that follows the band's peak frequency. Its amplitude follows the band's RMS level, so loudness tracks the original. Muting a band silences its sine.
- **Global Sines**: plays sine waves at the most prominent spectral peaks across the whole spectrum, one sine per band. Each sine's level follows its peak's magnitude. Muted bands are excluded from the peak search, so they act as frequency filters.

In both sine modes, a dynamics compressor on the sine output prevents clipping when many sines are loud at the same time.

### Speech Preset boundaries

20 Hz, 80, 160, 250, 340, 430, 520, 620, 730, 850, 1000, 1200, 1450, 1750, 2100, 2500, 3000, 3600, 4300, 5200, 6500 Hz, 20 kHz.

Most boundaries are in the formant zone (~250 Hz – 4 kHz), with wider bands above and below.

## Microphone tips

- Use **headphones** to avoid feedback when monitoring the mic through speakers.
- If you hear dropouts or skipping, reduce the number of splits. Each band runs a real-time filter, and many bands can overload the browser's audio thread.
- The mic is requested with auto-gain control disabled (echo cancellation and noise suppression stay on), so the level shouldn't pump up and down.
