# Browser-Local Audio-to-MIDI Benchmarks (Spotify Basic Pitch + Ghost-Note Filtering)

Reproducible audio inputs, raw vs. filtered `.mid` outputs, SVG piano roll plots, and timing logs for browser-side audio-to-MIDI conversion using `@spotify/basic-pitch` (`1.0.1`) on TensorFlow.js (`4.22.0`).

Live browser tool (runs 100% locally, zero uploads, no sign-up): **[Audio-to-MIDI.net](https://audio-to-midi.net/)**

---

## Reproducible Test Results

- **Environment:** Intel Core i7-1260U, Windows, Chrome 157
- **Method:** Decode each WAV file to 22,050 Hz mono via Web Audio `OfflineAudioContext`, run the self-hosted Basic Pitch GraphModel (~917 KB) once in the browser, cache the raw `{ frames, onsets, contours }` matrices, and compare default preset extraction against live ghost-note filtering (`minNoteLenMs: 180`, `minAmplitude: 0.35`).
- **Note:** Single run per clip for reproducibility (not a formal academic accuracy benchmark). Full note-level JSON and SHA-256 hashes are in [`examples/evidence.json`](examples/evidence.json).

| Case | Input Audio | Preset | Duration | Inference Time | Default Notes | Filtered Notes | Files |
| --- | --- | --- | ---: | ---: | ---: | ---: | --- |
| **piano-chords** | Synthesized piano-style chords | [Piano](https://audio-to-midi.net/piano-to-midi) (`28–4186 Hz`, polyphonic) | 8.70 s | 10.55 s *(cold model load)* | 36 | **32** | [WAV](examples/piano-chords.wav) · [Default MID](examples/piano-chords.mid) · [Filtered MID](examples/piano-chords-filtered.mid) |
| **vocal-da** | Recorded vocal (`da` syllables, Apache-2.0 Spotify fixture) | [Voice](https://audio-to-midi.net/voice-to-midi) (`80–1100 Hz`, monophonic) | 12.01 s | 2.48 s *(warm model)* | 24 | **18** | [WAV](examples/vocal-da.wav) · [Default MID](examples/vocal-da.mid) · [Filtered MID](examples/vocal-da-filtered.mid) |
| **vocal-melody** | Synthesized single-note melody | [General](https://audio-to-midi.net/) (`50–3000 Hz`) | 8.10 s | 0.93 s *(warm model)* | 18 | **13** | [WAV](examples/vocal-melody.wav) · [Default MID](examples/vocal-melody.mid) · [Filtered MID](examples/vocal-melody-filtered.mid) |

---

## Before vs. After Piano Roll Plots

### 1. Recorded Vocal (`vocal-da.wav`, 24 notes -> 18 notes)

**Default extraction:**
![Vocal default piano roll](examples/vocal-da-default.svg)

**After ghost-note filter (`minNoteLenMs: 180`, `minAmplitude: 0.35`, Monophonic Lock):**
![Vocal filtered piano roll](examples/vocal-da-filtered.svg)

### 2. Polyphonic Piano Chords (`piano-chords.wav`, 36 notes -> 32 notes)

**Default extraction:**
![Piano default piano roll](examples/piano-chords-default.svg)

**After ghost-note filter:**
![Piano filtered piano roll](examples/piano-chords-filtered.svg)

---

## Preset Pages & Guides

- [Audio to MIDI Converter (General)](https://audio-to-midi.net/)
- [Piano to MIDI (88-Key Polyphonic)](https://audio-to-midi.net/piano-to-midi)
- [MP3 to MIDI (Lossy Artifact Preset)](https://audio-to-midi.net/mp3-to-midi)
- [WAV to MIDI (Lossless DAW Stems)](https://audio-to-midi.net/wav-to-midi)
- [Voice & Hum to MIDI (Monophonic Lock)](https://audio-to-midi.net/voice-to-midi)
- [Comparison vs. Spotify Basic Pitch Web Demo](https://audio-to-midi.net/alternatives/basic-pitch-alternative)
- [FL Studio Import Guide](https://audio-to-midi.net/guides/audio-to-midi-fl-studio) | [Logic Pro Import Guide](https://audio-to-midi.net/guides/audio-to-midi-logic-pro)

---

## Attribution & License

See [`NOTICE.txt`](examples/NOTICE.txt) and [`LICENSE-basic-pitch.txt`](examples/LICENSE-basic-pitch.txt).

- `vocal-da.wav` is the unmodified `vocal-da-80bpm.22050.wav` test fixture from [`spotify/basic-pitch-ts`](https://github.com/spotify/basic-pitch-ts) (Copyright 2022 Spotify AB, Apache License 2.0).
- `piano-chords.wav` and `vocal-melody.wav` are synthetic Web Audio signals generated for reproducible testing.
- All MIDI outputs and SVG plots were generated locally by Audio-to-MIDI.net; no endorsement by Spotify AB is implied.
