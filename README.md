# Voice Recorder

Records audio from your microphone and saves two WAV files.

## Setup

```bash
pip install -r requirements.txt
```

## Run

```bash
python voice.py
```

Records for 7 seconds and creates:

- `recording0.wav` (via scipy)
- `recording1.wav` (via wavio)
