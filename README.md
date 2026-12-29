# AIr guitar

Tabletop drum studio that runs in the browser. Point a webcam at your table and tap to play: hand tracking picks the pad, and the microphone confirms the strike.

**Play it:** https://opendomain.github.io/AIr-guitar/

## Features

- Hybrid, camera-only and mic-only detection, plus mouse, touch and keyboard (`Q W E R` / `A S D F`)
- Acoustic, electronic and percussion kits, with custom sample import
- Recorder with playback and MIDI export
- Metronome and local backing track

## Run locally

Camera and microphone access need HTTPS or localhost:

```
python -m http.server 8000
```

Then open http://localhost:8000/ in Chrome or Edge.

## Privacy

Camera frames and audio stay in the browser. The MediaPipe hand-tracking library and model are downloaded from jsDelivr and Google Cloud Storage when you first start the camera.

## Hosting

The whole app is `index.html`, with no build step. GitHub Pages serves it from the root of the `main` branch.
