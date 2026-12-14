# Audio Studio

A two-page browser app for voices: enroll three speakers with five clips each, then identify a new recording against them. One HTML file, no build step, no libraries, no server, no uploads.

Live page: https://atabeeeeee385-code.github.io/audio-studio/

![Page 1: enrolling clips](docs/enroll-page.png)

![Page 2: identifying a voice](docs/identify-page.png)

**AI assistance disclosure.** This project was built with AI assistance under my direction. I set the scope, the two pages, the matching method and what the app has to show. The code and this README were written together with an AI assistant, line by line, and every function and every number on this page is something I can explain and defend.

## What it is

The audio course project (مشروع الصوتيات), built as one page that runs in the browser:

- **Page 1** records clips from the microphone, shows a live waveform and a live spectrogram while recording, keeps five clips for each of three speakers, and packs everything into a ZIP file.
- **Page 2** takes a recorded or uploaded clip, compares it with the enrolled clips, and shows which speaker it belongs to and how close the match is.

Everything happens locally in the page. The microphone stream never leaves the browser and there is no backend to send it to.

## Page 1: enrolling

Pick a speaker (A, B or C), press **Record a clip**, speak, and the clip is added to that speaker. Recording stops by itself after four seconds or when you press Stop. The two canvases are live while recording:

- the **waveform** is the raw signal, so you can see how loud it is and whether it clips;
- the **spectrogram** is a thin column per frame, time to the right and frequency up the page, brighter where there is more energy. Vowels show up as horizontal bands at the frequencies the mouth shape boosts (the formants), which is exactly what the matching uses.

Each speaker holds five clips; the grid shows which slots are filled and how long each clip is. **Download ZIP of all clips** writes `speaker-A/clip-1.wav` … `speaker-C/clip-5.wav` plus a `manifest.json` that also carries the 24 numbers computed for each clip.

If there is no microphone, or the clips already exist as files, **Or load audio files** adds them to the selected speaker instead. The `sample-clips/` folder in this repository has three synthetic voices and one test clip each, so the whole app can be tried without recording anything.

## Page 2: identifying

Record a test clip or load a file, press **Identify this voice**, and the page shows:

- the best match and its mean similarity;
- a row per speaker with the mean similarity over that speaker's five clips and the single best clip;
- a row per enrolled clip with its own cosine similarity, sorted.

## How the matching works, in plain words

1. **One format for everything.** Every clip is decoded to 16 kHz mono, so a recorded clip and an uploaded mp3 are compared on the same footing.
2. **Cut into frames.** The signal is cut into 32 ms frames every 10 ms. A voice does not change much in 32 ms, so each frame can be treated as a steady sound.
3. **Describe each frame.** Each frame is windowed and sent through an FFT to get its spectrum. The spectrum is then summarised the way the ear hears it: 26 triangular filters spaced on the mel scale (closer together at low frequencies, further apart at high ones), the energy in each filter, the logarithm, and a DCT that turns the 26 log energies into 13 cepstral coefficients. Those 13 numbers are the MFCCs of the frame, a compact description of the shape of the spectrum rather than its exact frequencies.
4. **Describe the clip.** Over all the frames of a clip, the mean and the standard deviation of coefficients 1 to 12 are kept. Coefficient 0 is dropped because it only measures loudness. That is 24 numbers per clip: where the voice sits and how much it moves.
5. **Make the numbers comparable.** Each of the 24 numbers is standardised using the enrolled clips (subtract their mean, divide by their spread). Without this step the comparison mostly measures how loud and how bright everything is; with it, the comparison is about how this voice differs from the group.
6. **Compare with cosine similarity.** Two clips are two vectors, and cosine similarity is the cosine of the angle between them: 1 means the same direction, 0 means unrelated, negative means pointing away. It ignores length, so a quiet clip and a loud clip of the same voice still score high.
7. **Decide.** The test clip's similarities are averaged per speaker, and the highest average wins.

## What I checked

The numbers below come from running the app in Chrome against the files in `sample-clips/`, and from running the same functions in Node:

| check | result |
|---|---|
| identify `test-A.wav` | Speaker A, mean similarity **0.961** (B -0.394, C -0.643) |
| identify `test-B.wav` | Speaker B, mean similarity **0.964** (A -0.455, C -0.507) |
| identify `test-C.wav` | Speaker C, mean similarity **0.978** (B -0.528, A -0.590) |
| recording path | a recorded clip is decoded, analysed and added as a 3.96 s clip |
| ZIP from the page | 16 entries, every entry's CRC32 matches its data, `unzip -t` reports no errors |
| FFT against a naive DFT | maximum difference 9.19e-07 |

The `sample-clips/` files are synthetic voice-like signals (a harmonic series shaped by two formants), not recordings of people. They exist so the app can be tested without a microphone, and they make the three "speakers" deliberately far apart. Real voices sit closer together, so expect smaller gaps between speakers on real recordings.

## How to open it

- **Live:** https://atabeeeeee385-code.github.io/audio-studio/ . This is the easy one: the page is served over https, which browsers require before they give a page the microphone.
- **Local:** download the repository and open `index.html` in Chrome, Edge or Firefox. Double-clicking the file works and the file-loading path works. The microphone may be refused on `file://`; if so, serve the folder (`python -m http.server`) and open `http://localhost:8000`.

Nothing to install, nothing to build, no dependencies. It needs a browser from the last few years: `MediaRecorder`, `decodeAudioData` and `AudioContext` are the only browser features used.

## What is in the folder

```
index.html                  the whole app: markup, styles, audio, MFCC, ZIP
sample-clips/               15 synthetic clips (3 voices x 5) + 3 test clips
docs/enroll-page.png        page 1 while recording, with all 15 clips enrolled
docs/identify-page.png      page 2 after identifying test-A.wav
```

## Limits

- Three speakers and five clips each are fixed in the page; more would need a different interface.
- It is closed-set: it always answers with the closest enrolled speaker. There is no "unknown speaker" threshold, so a stranger will still be matched to somebody.
- Clips are compared by their average MFCC profile, which is a light speaker model. It is not a trained speaker-recognition system, and background noise, a different microphone or a very different distance from the microphone will pull the scores down.
- The ZIP is written with the store method (no compression), because WAV files do not compress well and the code stays short.
