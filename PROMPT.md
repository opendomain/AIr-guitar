# AIr guitar: prompts

- [Combined prompt](#combined-prompt): one prompt that describes the finished app, for rebuilding it from scratch.
- [Original prompts](#original-prompts): what was asked, in order and word for word.

The first version of the app (`AIr-guitar.html`) existed before these prompts. Its features are described in the combined prompt, based on the code.

## Combined prompt

Build **AIr guitar**, a tabletop drum studio that runs entirely in the browser. Deliver it as a single `index.html` with inline CSS and JavaScript and no build step, ready for GitHub Pages. Use a dark theme with a lime accent, and make it work on desktop and on phones 360 px wide.

### Pads and sound

- Eight pads with keyboard keys and General MIDI notes: Kick (Q, 36), Snare (W, 38), Closed hat (E, 42), Open hat (R, 46), High tom (A, 50), Low tom (S, 45), Crash (D, 49), Clap (F, 39).
- Play pads by mouse, touch or keyboard. They respond on press, not release.
- Synthesize three kits with Web Audio: acoustic, electronic and percussion. Allow importing a sample for the selected pad and restoring the original sound.
- Include master volume, microphone sensitivity and motion sensitivity.

### Detection modes

- **Hybrid:** MediaPipe hand tracking chooses the pad, and a microphone transient confirms the strike.
- **Camera only:** a downstroke followed by a lift triggers the pad.
- **Mic only:** a tap on the table plays the selected pad.
- **Real drums:** a physical drum kit plays the pads through the microphone, with no camera.
- For the camera modes, draw the drum zones over the video, let the user drag to set the table area, and offer mirroring and a choice of table zones or individual fingers.

### Real drums

- Teach the app the kit one drum at a time: "Hit your kick drum", then move to the snare as soon as a hit is heard, and so on through all eight pads.
- Let any drum, cymbal or sound stand in for any pad. Allow skipping, going back, re-teaching one drum, and going round again to add softer and harder examples.
- Recognize two drums hit together. Ignore voices and other sounds that are not drums. Warn when two taught drums sound alike.
- Remember the kit in the browser as numeric sound profiles, never as recordings, with a button to forget it.
- Play each pad's sound along with the real drum the microphone hears. This is on by default, with an option to turn it off that is remembered.
- Start the pad sound as soon as the drum is clear, about 40 ms after the hit. Ignore the microphone's echo of the app's own sounds so they never set off more hits, and suggest headphones if it keeps hearing them.
- Only say the app is listening once microphone audio is actually arriving.

### Drum tracks and cues

- Load a drum track that plays along with the pads, with its own volume.
- An **Analyze track** button finds each drum hit in the track, assigns it to a pad and records its timing, strength and the estimated tempo.
- Export and import cues in a documented JSON format (`format`, `version`, `title`, `bpm`, `track`, and `cues` with `time`, `pad` and `velocity`) and as a Standard MIDI File.
- **Play cues** drives the pads from a cue file while the user adds their own hits on top.

### Garage band game

- Highlight the next pad in the cue until it is hit, and show upcoming cues on a scrolling timeline after a four-beat count-in.
- Score by timing: 100 points within 60 ms, 60 within 120 ms, 30 within 200 ms, and nothing for late hits. Every 10 hits in a row raises the multiplier, up to ×4.
- Finish with hits in time, best streak and average timing error.
- Offer 50%, 75% and 100% speed, a hit delay adjustment, and optional quiet cue sounds.
- In Real drums mode, leave out cues for drums that have not been taught. When one drum would hide another, count both.
- Include famous drum parts that are in the public domain, arranged for eight pads (Ravel's *Boléro*, Strauss's *Also sprach Zarathustra*, Beethoven's Ninth, Holst's *Mars*, Rossini's *William Tell*), plus original solos with an easy warm-up. Do not include copyrighted solos. Players can load and analyze their own copies.

### Recorder and practice

- Record hits with timing and velocity, play them back, and export MIDI.
- Include a metronome from 40 to 240 BPM with a beat display.

### Permissions and privacy

- If the camera or microphone is blocked, missing, in use, lost while playing or unsupported, show a prominent warning that says how to allow access, explains privacy and suggests another way to play.
- While the browser is asking for permission, remind the user to allow it.
- Process all video and audio in the browser. Never record or upload it. Only the hand-tracking library and model are downloaded.

### Hosting

- Create a public GitHub repository with a README that covers the features, the cue file format and privacy.
- Publish it with GitHub Pages from the root of the `main` branch.

## Original prompts

Short confirmations such as "yes" are left out.

1. > create a new github repository, make this folder ready to br hosted on pages, and check it in

2. > warn the user if the app can not get access to the camera and tell them to allow and privacy

3. > add the same warning for a blocked microphone

4. > allow the ability to use a drum track that is played along with the sound effects.  add a button to anaylze the drum track for each drum pad sound effect and the timing to make a standardized exportable file for cues.  allow the use of a cue file to drive the pads with the use of the user interaction.  also create the ability to do a "garage band" game play - where each next pad in the cue is highlighted until it is hit.  it each is hit in time, add points.  find some famous drum solos to add

5. > allow the use of the microphone so the player can play a real drums - the camera would not hit the pads in this case.  The use could play the game using a phyicical drum kit.  allow someone to set which drum or cymbol sound is the expected pad sound.  ask the user in a series - for example: hit a "kick" - once the sound is heard, it would move to the snare ans so on.

6. > when using a real drum, allow an option to use the sounds of the pads with the captured sounds from the microphone. this is the default behavior
