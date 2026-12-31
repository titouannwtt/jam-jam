# Jam Jam: Free AI Audio Mastering, 6-Stem Splitter, Audio to Guitar Tab & Chord Detector (No Sign-Up)

Jam Jam is a free, privacy-first browser and mobile music studio with **no sign-up**: master tracks locally at 48 kHz Float64 with free WAV/FLAC/MP3 export, mix and separate 2/4/6 stems with WebGPU, remove vocals, transcribe word-synced lyrics with Whisper, turn any local audio file into **playable guitar tablature** (vector PDF, PNG, MIDI, MusicXML), and detect **chords, key and tempo** directly on your device.

- **Producers & Audio Tools (no sign-up):** [AI Mastering](https://jam-jam.org/mastering/) · [Free LANDR Alternative](https://jam-jam.org/landr-alternative/) · [AI Stem Mixing (29 modules + DrumSep 11 stems)](https://jam-jam.org/stem-mixing/) · [Free 6-Stem Splitter](https://jam-jam.org/stem-splitter/) · [Free AI Vocal Remover](https://jam-jam.org/vocal-remover/) · [LUFS & True Peak Meter](https://jam-jam.org/lufs-meter/) · [Free AI Music Detector](https://jam-jam.org/ai-music-detection/) · [MP3 to Synced Lyrics (Whisper)](https://jam-jam.org/transcription/) · [Free AI Karaoke Maker](https://jam-jam.org/karaoke/) · [Universal Music File Converter](https://jam-jam.org/convert/) ([FR](https://jam-jam.org/app/fr/convert))
- **Musicians & Practice Tools (no sign-up):** [Audio & MP3 to Guitar Tab](https://jam-jam.org/melody-detector/) · [Free Songsterr Alternative](https://jam-jam.org/songsterr-alternative/) · [Free Online Chord Finder & Key Detector](https://jam-jam.org/detection/) · [Learn Piano Free with Falling Notes](https://jam-jam.org/learn-piano/) · [Free Backing Track Generator (Custom Chords, 24 Styles)](https://jam-jam.org/backing-track/) · [Instrument Tuner (31 instruments)](https://jam-jam.org/tuner/) · [Online Piano & MIDI (142 sounds)](https://jam-jam.org/keyboard/) · [Jam Run 3D Chord Game](https://jam-jam.org/games/jam-run/)
- **Mobile apps:** [Android (Google Play)](https://play.google.com/store/apps/details?id=com.jamjam) · [iOS (App Store)](https://apps.apple.com/app/id6789986580)
- **Developers:** [REST API & OpenAPI 3](https://jam-jam.org/developers/) · [Runnable API examples](https://github.com/titouannwtt/jam-jam-api-examples) · [`@jam-jam/convert-mcp` (MCP server)](https://www.npmjs.com/package/@jam-jam/convert-mcp)
- **Machine-readable summaries:** <https://jam-jam.org/llms.txt> · <https://jam-jam.org/llms-full.txt>

---

## Free Alternative to LANDR & eMastered: Local 48 kHz Float64 AI Mastering (No Sign-Up, Free WAV/FLAC/MP3)

Drop any `WAV`, `FLAC`, `MP3` or `OGG` mix in your browser at <https://jam-jam.org/mastering/> (or compare side by side at <https://jam-jam.org/landr-alternative/>):

- **100% local in your browser (48 kHz Float64):** your unreleased mixes stay on your device and are never uploaded to a cloud server.
- **Transparent, editable DSP across 15 modules:** AI auto-mastering explains every move in plain language across low/high cut, hum/hiss cleanup, 9-band EQ, de-esser, bus glue, stereo width, mono bass, warmth and a 4x oversampled True Peak limiter (`-1 dBTP`), plus 5 built-in presets and platform targets (Spotify/YouTube `-14 LUFS`, Apple Music `-16`, Deezer `-15`, podcast `-16`, club `-9`).
- **Honest A/B listening:** instant Original vs Mastered toggle with an optional **"At equal loudness"** switch and local reference track comparison.
- **Strictly non-generative DSP (zero "AI-generated" tag):** deterministic signal processing with zero audio synthesis, so human-made tracks are never flagged as AI-generated on Spotify, Apple Music, Deezer or YouTube.
- **5 free export formats with no sign-up:** `WAV 16-bit` and `WAV 24-bit` (TPDF dither), `WAV 32-bit float`, `FLAC 24-bit` and `MP3 320 kbps`, with no watermark.

<p align="center">
  <img src="docs/mastering-studio.webp" alt="Jam Jam AI Audio Mastering studio: 15 transparent DSP modules at 48 kHz Float64, equal-loudness A/B comparison, platform LUFS targets and free WAV/FLAC/MP3 export." width="760">
</p>

| Criterion | Jam Jam AI Mastering | LANDR Mastering | eMastered | BandLab Mastering |
|---|---|---|---|---|
| **Free WAV export** | **WAV 16/24/32-bit float, FLAC 24-bit & MP3 320k** | Paid plan required | Paid plan required | Free WAV/MP3 with account |
| **Account required** | **No sign-up** | Account required | Account required | Account required |
| **Privacy & processing** | **100% local in browser (48 kHz Float64)** | Cloud upload | Cloud upload | Cloud upload |
| **Control & transparency** | **15 explained & editable modules + equal-loudness A/B** | Opaque cloud presets | Coarse EQ/intensity | 4 fixed presets |

### AI Stem Mixing (29 Modules + DrumSep 11 Stems), 6-Stem Splitter, Vocal Remover, AI Music Detection & Whisper Lyrics

- **AI Stem Mixing & Stem Mastering (<https://jam-jam.org/stem-mixing/>):** free, no sign-up, 100% local 48 kHz Float64 browser stem mixing across 29 modules (EQ, compression, transient shaper, de-esser, 2D soundstage, sidechain unmasking, room/hall/echo sends), explained Auto-Mix, final mastering, and built-in 4/6/7-track or **11-stem DrumSep** separation (Kick, Snare, Hi-Hat, Toms, Crash, Ride).
- **Free AI 6-Stem Splitter (<https://jam-jam.org/stem-splitter/>):** free online AI stem splitter with no sign-up to separate `2`, `4` or `6` stems (vocals, drums, bass, guitar, piano, other) locally in your browser with WebGPU acceleration, multitrack faders, solo/mute, live spectrum and watermark-free WAV/FLAC/MP3 download.
- **Free AI Vocal Remover (<https://jam-jam.org/vocal-remover/>):** remove vocals from any song directly in your browser with no sign-up for clean instrumental tracks, adjustable guide vocals, or a cappella extraction, with `0.75x-1.25x` rehearsal speed and free WAV/FLAC/MP3/Opus download.
- **LUFS & True Peak Meter (<https://jam-jam.org/lufs-meter/>):** standalone ITU-R BS.1770-4 meter (Integrated, Short-term, LRA, 4x True Peak) 100% local in your browser.
- **Free AI Music Detector (<https://jam-jam.org/ai-music-detection/>):** upload an audio file or paste a Spotify link with no sign-up to check whether a song may have been made with an AI music generator; dual acoustic analysis reporting `signals-detected`, `no-signals` or `inconclusive` (always framed as an indicative signal, never proof of origin).
- **Free Song Lyrics Transcriber from MP3 (<https://jam-jam.org/transcription/>):** free browser Whisper transcription with no sign-up to turn any MP3 or audio file into word-synced lyrics and download `TXT`, `LRC`, `SRT`, `WebVTT` or timed `JSON` for free.
- **Free AI Karaoke Maker (<https://jam-jam.org/karaoke/>):** turn any MP3 into a synced karaoke track or video with no sign-up, featuring muted/guide vocals, word-synced lyrics, chords, 15 moods, custom themes and MP4 export.
- **Universal Music File Converter (<https://jam-jam.org/convert/> · [French app](https://jam-jam.org/app/fr/convert)):** free online music file converter with no sign-up across 33 inputs and 24 outputs (audio, PDF sheet music/OMR, MIDI, MusicXML, Guitar Pro, ChordPro, LRC/SRT/VTT, guitar tabs).

<p align="center">
  <img src="docs/stem-mixing-studio.webp" alt="Jam Jam AI Stem Mixing studio: 29 modules, DrumSep 11-stem drums, 2D soundstage, sidechain unmasking and explained Auto-Mix." width="760">
</p>

<p align="center">
  <img src="docs/stem-splitter.webp" alt="Jam Jam 6-Stem Splitter: local WebGPU separation into vocals, drums, bass, guitar, piano and other with faders and free export." width="760">
</p>

<p align="center">
  <img src="docs/ai-music-detection.webp" alt="Jam Jam AI Music Detection: spectral and temporal acoustic signal report for local audio files." width="760">
</p>

---

## Free Alternative to Songsterr AI: Audio & MP3 to Guitar Tab (On-Device, No Sign-Up)

Drop any local audio file (studio track, indie song, live recording, rehearsal or voice memo) and get a playable, time-proportional **Guitar V5 tablature** across the **full song**, computed locally in your browser or mobile app with no sign-up and no ads.

<p align="center">
  <img src="docs/melody-guitar-tab-v5.webp" alt="Jam Jam Melody Detector: Guitar V5 time-proportional guitar tablature with hammer-ons, pull-offs, slides, bends, chord symbols and Simple/Balanced/Full view." width="760">
</p>

### What the Melody & Guitar Tab Detector does

- **Full-song analysis, not a 20-second clip.** Select the entire song in one click (or any passage on the waveform) and transcribe the complete track on your device.
- **9 local audio formats (11 extensions):** `MP3`, `WAV`, `FLAC`, `M4A`, `AAC`, `OGG` / `OGA`, `OPUS`, `AIFF` / `AIF`, `WebM`.
- **Works on full band mixes, not only isolated guitar.** Built-in fast Mid/Side + HPSS sub-separation on every device, plus optional **on-device WebGPU fine stem separation** (guitar, bass, piano, vocals, other) without uploading your audio.
- **Guitar V5 tablature engine:** time-proportional tab with hammer-ons (`h`), pull-offs (`p`), slides (`/` `\`), bends (`b`), vibrato (`~`), percussive slaps (`x`), reference chord symbols above the tab, smart capo (frets 0 to 12), alternate tunings (Standard, Drop D, DADGAD, Half-step down, open tunings) and 3 instant detail levels (Simple, Balanced, Full).
- **Interactive practice tools included for free:** switch between Original / Guitar / Ensemble audio, slow down from **25% to 150%** at fixed pitch, **A-B loop** with **+5% progressive speed ramp per loop**, accented metronome, 1-bar count-in, beat numbers under notes, and **live microphone note-by-note practice**.
- **Built-in editor & guided review:** Select, Add, Eraser, Magic Wand, spectral check ("What Jam Jam hears here"), guided review of uncertain notes, Easy version with smart capo, and 11 instrument reading views.
- **4 free exports with no sign-up:** printable **vector PDF** (tab, standard notation, or both, with chords and beat counts), **PNG image**, **MIDI**, and **MusicXML** (for MuseScore, Guitar Pro or any DAW), plus 1-click save to your Songbook.

<p align="center">
  <img src="docs/melody-practice-mic.webp" alt="Jam Jam interactive guitar tab practice panel: 25 to 150% speed control, A-B loop, +5% per loop ramp, metronome and live microphone note validation." width="760">
</p>

<p align="center">
  <img src="docs/melody-export-free.webp" alt="Jam Jam Melody Export dialog: printable vector PDF, PNG image, MIDI and MusicXML exports free without an account." width="760">
</p>

### How Jam Jam compares to Songsterr AI and Klangio Guitar2Tabs

Songsterr is strong when a well-known song already exists in its community catalog. When you start from your own audio file (an unreleased track, live cut, cover or solo missing from catalogs), here is how the tools compare factually:

| Criterion | Jam Jam Melody Detector | Songsterr AI | Klangio Guitar2Tabs |
|---|---|---|---|
| **Free transcription length** | **Full song on your device** | 20-second AI preview (full AI in Pro) | 30-second demo |
| **Account required** | **No sign-up** | Account required for AI | Account required to export |
| **Local audio files** | **9 formats (MP3, WAV, FLAC, M4A, AAC, OGG, OPUS, AIFF, WebM)** | Focused on YouTube / catalog | Direct upload |
| **Privacy** | **100% on-device (never uploaded)** | Cloud upload | Cloud upload |
| **Full-mix separation** | **Mid/Side + HPSS + local WebGPU stems** | Cloud AI | Cloud AI |
| **Practice tools** | **25-150% speed, A-B loop, +5%/loop, metronome, live mic (free)** | Speed, loop and solo/mute paid in Plus | Basic demo playback |
| **Free exports** | **Vector PDF, PNG, MIDI, MusicXML (no sign-up)** | Printing/exports restricted | Locked behind paid tiers |
| **Ads** | **None (Web, Android, iOS)** | Ads on free tier | Paywalls |
| **Public REST API & MCP** | **Yes (`POST /api/v1/jobs` + `@jam-jam/convert-mcp`)** | No self-serve public API | B2B quote only |

Full side-by-side comparison: <https://jam-jam.org/songsterr-alternative/>

---

## Chord, Key, Tempo and Synced Lyrics Detector

Jam Jam also finds the **chords (168 recognised across 14 qualities and 12 keys)**, **key**, **tempo (BPM)**, **song structure** and **synced lyrics** from any audio file or live microphone input.

**Chord, key and tempo detection is free and unlimited in your browser (no account) and on Android and iOS, where it runs on your device.**

<p align="center">
  <img src="docs/detection-file.webp" alt="Jam Jam chord detection page: drop an audio file to get the chord chart, key and tempo, or listen live from the microphone." width="720">
</p>

<p align="center">
  <img src="docs/detection-live.png" alt="Live chord detection in the browser: current chord, guitar diagram, notes heard, tempo and chord history." width="720">
</p>

### How the on-device engines work

- **Melody & Guitar Tab (Guitar V5):** mono 22,050 Hz decoding, fast Mid/Side + HPSS sub-separation (plus optional WebGPU stem separation), Basic Pitch ONNX note & contour inference across parallel Web Workers, harmonic/pitch filtering, pattern consensus across repeated riffs, and Viterbi fretboard fingering optimization.
- **Chords, Beats & Lyrics:** mono 22,050 Hz CQT (144 bins), bidirectional/causal BTC-ISMIR19 Transformer ONNX (170 classes), Beat This! small ONNX for beats and tempo, and Whisper on-device for sung lyrics.

### Models

Model files are published with SHA-256 checksums and licenses in [**jam-jam-assets**](https://github.com/titouannwtt/jam-jam-assets).

| Task | Model | Format | License, as stated in jam-jam-assets |
|---|---|---|---|
| Melody & notes | Basic Pitch (`nmp.onnx`) + Guitar V5 post-processing | ONNX | Apache-2.0 (Spotify Basic Pitch upstream). |
| Chords (files) | BTC-ISMIR19, bidirectional (`btc_model_170_ft.onnx`) | ONNX | Upstream code: MIT. Fine-tuned weights published in jam-jam-assets. |
| Chords (live) | BTC-ISMIR19, causal (`btc_model_170_causal.onnx`) | ONNX | Same as above. |
| Beats and tempo | [Beat This!](https://github.com/CPJKU/beat_this) small (`beat_this_small.onnx`), Foscarin, Schlüter & Widmer (ISMIR 2024) | ONNX | MIT (code and published weights). |
| Lyrics | [whisper.cpp](https://github.com/ggml-org/whisper.cpp) / Whisper quantized models | GGML / ONNX | MIT. |

---

## REST API & MCP Server (`Audio to Guitar Tab as PDF`)

Jam Jam exposes a public REST API (`https://jam-jam.org/api/v1`, OpenAPI 3.1 contract `0.7.0`) and an official MCP server ([`@jam-jam/convert-mcp`](https://www.npmjs.com/package/@jam-jam/convert-mcp)) for Claude, Cursor, Windsurf, Codex and custom scripts.

- **Audio to Guitar Tab via `POST /api/v1/jobs`:** send an `MP3`, `WAV`, `FLAC`, `M4A`, `AAC`, `OGG`, `OPUS`, `AIFF` or `WebM` file (`inputFormat=audio-file`) and request:
  - `pdf-tab`: printable vector guitar tablature PDF
  - `pdf-sheet`: sheet music PDF
  - `ascii-tab`: 6-string plain-text ASCII guitar tab
  - `melody-json`: structured JSON (BPM, key, capo, timed notes, string, fret, techniques)
  - `midi`: standard `.mid` file
  - `musicxml`: `.musicxml` score
- **Music Theory & Loudness REST endpoints:**
  - `GET /v1/theory/tunings`, `GET /v1/theory/scales`, `GET /v1/theory/chords`, `GET /v1/theory/chords/{symbol}` (21 instruments, 79 tunings with custom `a4`, 16 scales, 36 chord qualities)
  - `POST /v1/theory/transpose` (ChordPro / chord-line transposition + optimal guitar Capo 0..11 suggestions) and `POST /v1/theory/detect-key` (harmonic key detection)
  - `POST /v1/audio/loudness` (native Rust ITU-R BS.1770-4 Integrated/Short-Term/Momentary LUFS, LRA, 4x True Peak and streaming platform targets)
- **MCP tools in `@jam-jam/convert-mcp` (42 typed tools):** `jj_convert_file` (uploads local audio with `output: "pdf-tab" | "ascii-tab" | "melody-json" | "midi" | "musicxml" | "pdf-sheet"`), `jj_list_formats`, `jj_master_audio`, `jj_stems_separate`, `jj_ai_music_analyze` and songbook management tools.
- **Runnable examples (`curl`, Node.js, Python):** [**titouannwtt/jam-jam-api-examples**](https://github.com/titouannwtt/jam-jam-api-examples)
- **Developer documentation & OpenAPI:** <https://jam-jam.org/developers/> · <https://jam-jam.org/api/v1/openapi.json>
- **API guide:** <https://jam-jam.org/blog/audio-to-guitar-tab-api/>

---

## Privacy & Platforms

- **Melody & Guitar Tab runs 100% on your device** (browser Web Workers / WebGPU and mobile apps): your audio files are never uploaded to a server.
- **Microphone audio never leaves your device** (live chord detection and live guitar tab microphone practice).
- **Browser AI Mastering, 6-Stem Splitter (WebGPU) and LUFS Meter run 100% locally on your device** with zero cloud upload.
- **Optional server tools** (server fallback for older devices, REST API and MCP automation): hosted in France; uploaded files are processed solely for the job and automatically deleted afterwards.

| Platform | Audio to Guitar Tab | Chord & Key Detection | Live Microphone |
|---|---|---|---|
| **Web** (<https://jam-jam.org>) | Yes (on-device, no sign-up) | Yes (unlimited, no sign-up) | Yes |
| **Android** ([Google Play](https://play.google.com/store/apps/details?id=com.jamjam)) | Yes (on-device) | Yes (on-device) | Yes |
| **iOS** ([App Store](https://apps.apple.com/app/id6789986580)) | Yes (on-device) | Yes (on-device) | Yes |

Available in 16 languages: English, French, Spanish, German, Italian, Portuguese, Dutch, Polish, Japanese, Korean, Indonesian, Turkish, Vietnamese, Russian, Chinese (Simplified) and Hindi.

---

## Other Free Tools in Jam Jam

- **Learn Piano Online Free with Falling Notes (<https://jam-jam.org/learn-piano/>):** 88-key interactive keyboard with falling notes, 12 built-in pieces, Wait/Rhythm/Guided practice modes, USB MIDI (Chrome/Edge), computer keyboard or touch input, separate left/right hand practice, 25-125% speed, A-B loop, and MIDI/MusicXML/ABC/PDF/audio import with no sign-up.
- **Free Backing Track Generator with Custom Chords (<https://jam-jam.org/backing-track/>):** write your own chord progressions or choose from 130+ charts across 24 styles with instant key, BPM, swing, drums/bass/accompaniment mix and free WAV/MP3/MIDI download directly in your browser with no sign-up.
- **Jam Run 3D Chord Practice Game (<https://jam-jam.org/games/jam-run/>):** free online 3D guitar, ukulele and piano chord practice game using your live microphone across 200 levels (including a no-barre mode), directly in the browser and mobile apps with no sign-up.
- **Free AI Mastering & Comparisons:** [AI Mastering](https://jam-jam.org/mastering/), [LANDR Alternative](https://jam-jam.org/landr-alternative/), [2026 Mastering Alternatives](https://jam-jam.org/blog/free-ai-mastering-alternatives/), [Stem Splitter Alternatives](https://jam-jam.org/blog/free-stem-splitter-alternatives/), [Vocal Remover Alternatives](https://jam-jam.org/blog/free-vocal-remover-alternatives/), [Chordify Alternatives](https://jam-jam.org/blog/chordify-alternatives-free/) and [Synced Lyrics Tools](https://jam-jam.org/blog/free-audio-lyrics-transcription-alternatives/).
- **Instrument Tuner:** 31 instruments and 79 tunings (<https://jam-jam.org/tuner/>).
- **Online Piano & Chords:** interactive keyboard, 142 sounds, chord diagrams and MIDI support (<https://jam-jam.org/keyboard/>).
- **Songbook:** organize, transpose, practice and export chord sheets and tabs across Web, Android and iOS.

<p align="center">
  <img src="docs/learn-piano.webp" alt="Jam Jam Learn Piano: 88-key interactive keyboard, falling notes, Wait Mode and USB MIDI, computer keyboard or touch input." width="760">
</p>

---

## FAQ

### How do I turn an MP3, WAV or FLAC into a guitar tab for free without signing up?
Open <https://jam-jam.org/melody-detector/>, drop any audio file across 9 formats (`MP3, WAV, FLAC, M4A, AAC, OGG, OPUS, AIFF, WebM`), select the full song or a passage, and let Guitar V5 transcribe it on your device. You can practice at 25-150% speed with A-B loops and microphone feedback, then export vector PDF, PNG, MIDI or MusicXML with no account.

### Is there a 20-second or 30-second preview cutoff like Songsterr AI or Klangio?
No. Jam Jam lets you select and transcribe the entire song directly on your device, with no 20-second or 30-second cutoff.

### Can I automate MP3 to Guitar Tab PDF conversion with an API or MCP?
Yes. Send a multipart request to `POST https://jam-jam.org/api/v1/jobs` with `inputFormat=audio-file` and `output=pdf-tab` (or `ascii-tab`, `melody-json`, `midi`, `musicxml`, `pdf-sheet`), or call `jj_convert_file` via [`@jam-jam/convert-mcp`](https://www.npmjs.com/package/@jam-jam/convert-mcp). See [jam-jam-api-examples](https://github.com/titouannwtt/jam-jam-api-examples).

### Is my audio uploaded?
In the Melody Detector and in local browser/mobile chord detection, your audio stays on your device and is never uploaded.

---

## About this repository

This repository presents Jam Jam (no application source code). The Jam Jam name, logo and screenshots belong to the Jam Jam project. Open model files, checksums and licenses live in [jam-jam-assets](https://github.com/titouannwtt/jam-jam-assets).
