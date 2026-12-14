# Audio Studio - استوديو البيانات الصوتية

A two-tab browser app for building a small voice dataset and then testing it: record three speakers, five sentences each, and then let the page tell you which of the three is talking. One HTML file, no build step, no libraries, no server, no uploads. The interface is in Arabic.

Live page: https://atabeeeeee385-code.github.io/audio-studio/

![Tab 1: collecting the clips](docs/data-tab.png)

![Tab 2: identifying a voice](docs/test-tab.png)

**AI assistance disclosure.** This project was built with AI assistance under my direction. I set the scope, the two tabs, the sentences, the interface and the matching method. The code and this README were written together with an AI assistant, line by line, and every function and every number on this page is something I can explain and defend.

## What it is

The audio course project (مشروع الصوتيات): 3 speakers × 5 sentences = 15 clips, live waveform and spectrogram, a dataset download, and a test tab that identifies the speaker of a new recording.

Everything happens inside the page. The microphone stream is never uploaded anywhere, because there is nowhere to upload it to.

## Tab 1 - البيانات (the data)

Pick one of the three voices (`صوت 1` = ali, `صوت 2` = sara, `صوت 3` = omar), read the sentence that appears, and press **سجّل 3 ثواني**. The page records exactly three seconds and shows the waveform live while you speak. Each of the fifteen slots then keeps its own small waveform and its duration, so a bad take is visible before you move on.

Under the grid, the analysis panel shows a spectrogram of one clip per speaker, and the footer line counts what you have (for example `15 من 15 · إجمالي 47.3 ثانية · 16 kHz · mono · 16-bit`).

Three exports:

- **نزّل الداتاسيت (ZIP)** - every recorded clip as `dataset/<speaker>/<speaker>_<n>.wav`, 16 kHz mono 16-bit, ready to load in Python.
- **نزّل الصور (PNG)** - the waveform and spectrogram figures, for a report or slides.
- **نزّل المقطع الحالي (WAV)** - one clip on its own.

**تجربة سريعة** fills all fifteen slots with synthetic voice-like signals, so the whole app can be demonstrated, and the classifier tested, without recording anything.

## Tab 2 - الاختبار (the test)

Record three seconds or upload an audio file, and the page answers with the speaker, a confidence percentage, and the distance to each of the three voices. The model is built from whatever is enrolled in tab 1, and the model line at the top says how many clips and how many speakers it is using.

There is also a built-in check: open the page with `?selftest` in the address and it runs a leave-one-out test over the fifteen clips (each clip is classified by a model built without it) and prints how many were correct.

## How the identification works, in plain words

1. Every clip is resampled to 16 kHz mono, and recordings are cut to exactly three seconds, so clips from different microphones are compared in the same format.
2. The signal is cut into 25 ms frames every 10 ms, each frame is pre-emphasised and windowed, and an FFT gives its spectrum.
3. The spectrum is summarised with 26 mel filters (spaced the way the ear hears), a logarithm, and a DCT that turns them into 13 MFCCs per frame. MFCCs describe the shape of the spectrum, which is what makes a voice recognisable.
4. Frames that are almost silent are dropped (energy below 6% of the loudest frame), because silence carries no voice.
5. Each clip becomes 24 numbers: the mean and the standard deviation of coefficients 1 to 12 over its frames. Coefficient 0 is skipped because it mostly measures loudness.
6. The numbers are standardised using all the enrolled clips, then averaged per speaker to give one centre per voice.
7. A test clip is standardised the same way, and its cosine similarity to each centre is computed: 1 means the same direction, 0 means unrelated. The similarities become percentages with a softmax, which is what the bars on the test tab show.

## What I checked

Run in Chrome against the live page:

| check | result |
|---|---|
| recording a clip from the microphone | 1 clip saved, `2.97 s`, waveform drawn while recording and kept in the tile |
| filling the dataset with the built-in demo | `15 / 15`, three spectrogram panels, footer `15 من 15 · إجمالي 47.3 ثانية` |
| the ZIP export | 15 entries `dataset/ali/ali_1.wav` … `dataset/omar/omar_5.wav`, every entry a valid RIFF WAV, every CRC32 matching |
| identifying a clip (test tab) | `sara`, confidence 100%, distance 1.52 against 5.62 and 8.75 for the other two |
| leave-one-out self test | `15/15 صح` - every one of the fifteen clips classified correctly by a model that never saw it |

The demo data is synthetic, so 15/15 says the pipeline is wired correctly, not that real voices are that easy. With real recordings expect mistakes, especially between similar voices and with a different microphone on the test clip.

## How to open it

- **Live:** https://atabeeeeee385-code.github.io/audio-studio/ . Use this one: browsers only give a page the microphone over https or on localhost.
- **Local:** download `index.html` and open it in Chrome, Edge or Firefox. Everything except recording works from the file directly; the microphone may be refused on `file://`, so for recording serve the folder (`python -m http.server`) and open `http://localhost:8000`.
- Add `?demo` to fill the fifteen slots automatically, and `?selftest` to run the leave-one-out check.

## What is in the folder

```
index.html            the whole app: markup, styles, recording, MFCC, matching, WAV and ZIP
docs/data-tab.png     tab 1 with all fifteen clips and the analysis panels
docs/test-tab.png     tab 2 after identifying a clip
```

## Notes and limits

- Three speakers and five sentences are fixed in the file; more would need a different interface.
- The clips live in memory. Reloading the page loses them, so download the ZIP when the dataset is done.
- The classifier is closed-set: it always answers with the closest of the enrolled voices, even if the person talking is a stranger. The confidence bar is a softmax over three candidates, not a test for "unknown".
- The ZIP is written with the store method (no compression), because WAV files do not compress and the code stays short.
- Recording uses `ScriptProcessorNode`, which browsers have deprecated in favour of `AudioWorklet` but still support everywhere; that keeps the file dependency-free and short.
