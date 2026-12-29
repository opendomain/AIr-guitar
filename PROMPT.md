# AIr guitar: prompts

- [Combined prompt](#combined-prompt): one prompt that describes the finished app, for rebuilding it from scratch.
- [Original prompts](#original-prompts): what was asked, in order and word for word.

The first version of the app (`AIr-guitar.html`) existed before these prompts. Its features are described in the combined prompt, based on the code.

## Combined prompt

Build **AIr guitar**, a tabletop drum studio that runs entirely in the browser. Deliver it as a single `index.html` with inline CSS and JavaScript and no build step, ready for GitHub Pages.

### Layout

- Use a dark theme with a lime accent. It must work on desktop and on phones 360 px wide.
- Show a Hand tracking panel beside a Drum rack panel, then a Garage band panel, then Recorder and Practice.
- Show the current status in the header, with a dot that lights up while the sensors are live.
- Add a collapsible section with setup, privacy and playing tips. Recommend Chrome or Edge, and headphones to prevent feedback.
- Label controls for screen readers, announce status messages and warnings, and keep keyboard focus visible.

### Pads and sound

- Eight colored pads with keyboard keys and General MIDI notes: Kick (Q, 36), Snare (W, 38), Closed hat (E, 42), Open hat (R, 46), High tom (A, 50), Low tom (S, 45), Crash (D, 49), Clap (F, 39). Each pad shows its key, name and note number.
- Play pads by mouse, touch or keyboard. They respond on press, not release, flash when hit, and the last one clicked, tapped or keyed becomes the selected pad. Ignore keyboard shortcuts and typing in number fields.
- Synthesize three kits with Web Audio: acoustic, electronic and percussion. Limit the output so loud hits don't distort.
- Import an audio file as the sound for the selected pad, and restore the original sound.
- Sliders: master volume (70% by default), mic sensitivity (55%) with a live microphone level meter, and motion sensitivity (55%).

### Detection modes

**Start sensors** and **Stop** control the camera and microphone. Changing mode stops them. Pads and keys work in every mode.

- **Hybrid (default):** hand tracking chooses the pad, and a tap heard by the microphone confirms the strike. Two hands striking together can play two pads.
- **Camera only:** a distinct downstroke plays the pad. The finger must lift or come to rest before it can play again.
- **Mic only:** a tap on the table plays the selected pad, or the lit pad during a game.
- **Real drums:** a physical drum kit plays the pads through the microphone, with no camera.

Hand tracking:

- Use MediaPipe Hand Landmarker for up to two hands, on the GPU with a CPU fallback.
- Draw the hands and the eight pad zones over the video, light up zones when hit, and show the number of hands and frames per second.
- **Set table area** lets the user drag a rectangle over the table for the pads, and **Reset area** restores the default. Reject areas that are too small.
- **Mirror** flips the view and is on by default.
- Assign hits by table zone, or by individual finger. Left thumb to pinky plays kick, snare, closed hat, high tom, clap. Right thumb to pinky plays kick, open hat, low tom, crash, clap.

Microphone:

- Turn off the browser's echo cancellation, noise suppression and automatic gain.
- Detect hits in an AudioWorklet. For table taps, fall back to a simpler method when it is missing.

### Real drums

- **Teach my drums** asks for one drum at a time: "Hit your kick drum", then moves to the snare as soon as a hit is heard, and so on through all eight pads. Light up the pad being taught and show progress, such as "1 of 8". Start teaching automatically if the sensors start with no kit saved.
- Let any drum, cymbal or sound stand in for any pad. Allow skipping a drum the player doesn't have, going back, stopping, re-teaching one drum, and going round again to add softer and harder examples (up to five per drum).
- If nothing is heard for eight seconds, suggest hitting harder, moving the microphone closer or raising the sensitivity.
- Recognize each drum by its sound, including two hit together. Ignore voices and other sounds that are not drums. Warn when two taught drums sound alike.
- Remember the kit in the browser as numeric sound profiles, never as recordings. **Forget my drums** deletes it.
- Play each pad's sound along with the real drum the microphone hears. This is on by default, with an option to turn it off that is remembered.
- Start the pad sound as soon as the drum is clear: about 40 ms after a clear kick, snare or tom, and about 80 ms for cymbals and two drums together.
- Ignore the microphone's echo of the app's own sounds so they never set off a chain of hits, and suggest headphones if it keeps hearing them.
- Turn off the game's quiet cue sounds when entering this mode, and restore the setting on leaving.
- Only say the app is listening once microphone audio is actually arriving. If the browser can't support this mode, say so.

### Drum tracks

- **Load drum track** plays the user's own audio file along with the pads, with player controls and its own volume (80% by default).
- **Analyze track** finds each drum hit, assigns it to a pad, and records its timing and strength. Show progress, then the number of hits found for each pad, and estimate the tempo.
- Say that analysis is an estimate: it works best on drums without other instruments, and usually misses a hat played under a snare or crash.
- Turn on **Play the drum track** automatically for cues that came from the loaded track. The user can switch it on or off.

### Cues

- Choose a built-in solo or import cues, and show the number of cues, the tempo and the length.
- Export and import cues in a documented JSON format: `format`, `version`, `title`, `bpm`, `source`, `track`, `duration`, `pads`, and `cues` with `time` in seconds, `pad` as a name or General MIDI note, and `velocity`.
- Also export and import Standard MIDI Files, mapping General MIDI drum notes to the nearest pad, ignoring other percussion, and following tempo changes.
- Reject files that are damaged, empty, too large or from an unsupported version, say why, and keep the current cues.
- **Play cues** plays the pads from the cues while the user adds their own hits on top.
- Include five famous drum parts in the public domain, arranged for eight pads: Ravel's *Boléro* (snare), Strauss's *Also sprach Zarathustra* (timpani), Beethoven's Ninth Symphony scherzo (timpani), Holst's *Mars* (ostinato) and Rossini's *William Tell* (gallop).
- Include four original solos: an easy warm-up, a rock solo, a swing tom solo and a funk break.
- Do not include copyrighted solos. Players can load and analyze their own copies.

### Garage band game

- Start with a four-beat count-in. Keep the next pad lit until it is hit, or until the player hits a later cue in time. Light pads together when their cues fall together.
- Fill a bar on the lit pad as its moment approaches, and brighten the pad when it is time to hit. Light the matching zone on the camera view too.
- Show upcoming cues on a scrolling timeline, one row per pad, and scroll the pads into view when the game starts.
- Score by timing: 100 points within 60 ms (Perfect), 60 within 120 ms (Good) and 30 within 200 ms (OK). Every 10 hits in a row raises the multiplier, up to ×4.
- A late hit scores nothing, resets the streak and lets the player catch up. A wrong or too-early hit scores nothing, says so, and leaves the pad lit without a penalty.
- Show the score, streak and last result during play. Finish with hits in time, best streak and average timing error.
- Offer 50%, 75% and 100% speed, a hit delay adjustment in milliseconds, and optional quiet cue sounds (on by default). Allow for audio output delay when scoring, and follow the drum track's clock when it is playing.
- In Real drums mode, start the microphone if needed, leave out cues for drums that have not been taught and say how many. When one lit drum would hide another, count both.

### Recorder and practice

- Record the player's hits with timing and velocity, whether they come from the pads, keyboard, camera, microphone or real drums. Cues the app plays itself are not recorded. Play the take back, export it as MIDI or clear it. Show a running hit count and the take's length.
- Include a metronome from 40 to 240 BPM (100 by default) with an accented first beat and a four-beat display.

### Permissions and privacy

- If the camera or microphone is blocked, missing, in use, lost while playing or unsupported, show a prominent warning that says how to allow or fix it, explains privacy and suggests another way to play.
- While the browser is asking for permission, remind the user to allow it and say that nothing is uploaded.
- Turn off the camera and microphone when the user presses Stop, changes mode or leaves the page.
- Process all video and audio in the browser. Never record or upload it, and require no account. Only the hand-tracking library and model are downloaded.

### Hosting

- Create a public GitHub repository with a README that covers the features, Real drums, Garage band, the cue file format, running locally and privacy.
- Publish it with GitHub Pages from the root of the `main` branch.

## Original prompts

Short confirmations such as "yes", and requests about this file itself, are left out.

1. > create a new github repository, make this folder ready to br hosted on pages, and check it in

2. > warn the user if the app can not get access to the camera and tell them to allow and privacy

3. > add the same warning for a blocked microphone

4. > allow the ability to use a drum track that is played along with the sound effects.  add a button to anaylze the drum track for each drum pad sound effect and the timing to make a standardized exportable file for cues.  allow the use of a cue file to drive the pads with the use of the user interaction.  also create the ability to do a "garage band" game play - where each next pad in the cue is highlighted until it is hit.  it each is hit in time, add points.  find some famous drum solos to add

5. > allow the use of the microphone so the player can play a real drums - the camera would not hit the pads in this case.  The use could play the game using a phyicical drum kit.  allow someone to set which drum or cymbol sound is the expected pad sound.  ask the user in a series - for example: hit a "kick" - once the sound is heard, it would move to the snare ans so on.

6. > when using a real drum, allow an option to use the sounds of the pads with the captured sounds from the microphone. this is the default behavior
