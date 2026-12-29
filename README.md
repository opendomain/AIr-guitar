# AIr guitar

Tabletop drum studio that runs in the browser. Point a webcam at your table and tap to play: hand tracking picks the pad, and the microphone confirms the strike.

**Play it:** https://opendomain.github.io/AIr-guitar/

## Features

- Hybrid, camera-only and mic-only detection, plus mouse, touch and keyboard (`Q W E R` / `A S D F`)
- Acoustic, electronic and percussion kits, with custom sample import
- Recorder with playback and MIDI export
- Metronome
- Garage band: play along with a drum track, turn it into cues, and score points by hitting each highlighted pad in time

## Garage band

1. **Load a drum track** (optional). It plays along with the pads and stays in the browser.
2. **Analyze track** finds each drum hit, assigns it to a pad and creates cues. This is an estimate: it works best on drums without other instruments, and a hat played under a snare or crash is usually missed.
3. **Start game** lights the next pad until you hit it. A hit within 60 ms of its cue scores 100, within 120 ms 60, and within 200 ms 30. Every 10 hits in a row raises the multiplier, up to ×4. Late hits score nothing. **Play cues** plays the pads for you, and you can add your own hits on top.

The built-in solos are eight-pad arrangements of public domain works (Ravel, Strauss, Beethoven, Holst, Rossini) and original pieces. To play a commercial recording, load your own copy and analyze it.

### Cue files

Cues export as JSON (`.cues.json`) or as a Standard MIDI File using General MIDI drum notes. Both can be imported.

```json
{
  "format": "air-guitar-cues",
  "version": 1,
  "title": "My solo",
  "bpm": 120,
  "track": { "name": "my-solo.mp3", "duration": 12.5 },
  "cues": [
    { "time": 0.5, "pad": "kick", "velocity": 0.8 },
    { "time": 1.0, "pad": "snare", "velocity": 1 }
  ]
}
```

- `time` is in seconds from the start of the track.
- `pad` is `kick`, `snare`, `closed-hat`, `open-hat`, `high-tom`, `low-tom`, `crash` or `clap`, or a General MIDI drum note number.
- `velocity` is from 0 to 1 and defaults to 0.8.
- `title`, `bpm` and `track` are optional. `track` is `null` when the cues have no recording. Exported files also list `source`, `duration` and `pads` for reference.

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
