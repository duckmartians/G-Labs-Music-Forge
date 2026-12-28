# G-Labs Music Forge: detailed guide

[Back to the README](../README.md) · [duckspace.net/en/music-forge](https://duckspace.net/en/music-forge/)

---

## No account needed

Music Forge is **free**: no plans, no license key, no sign-in. The AI models (Demucs, basic-pitch) and FFmpeg ship inside the installer, so there is no Python or FFmpeg to install and analysis works without an internet connection.

The app **updates itself**: on launch it checks GitHub Releases, and the version badge lets you download the new version from inside the app. On Windows the installer runs and relaunches the app; on macOS the app closes and opens the new `.dmg` - drag the app into Applications to replace the old one, then reopen it.

---

## First run

1. **Open the app.** The engine dot in the title bar turns green when the analysis engine is ready.
2. **Add tracks** - drag and drop or **Browse files**: audio (MP3, WAV, M4A, AAC, FLAC, OGG, OPUS, WEBM, AIFF, WMA) or MIDI (`.mid`, `.midi`). You can add many at once.
3. **Pick what to extract** - Instrumental & vocals, Melody → MIDI, Chords, key & tempo, Sheet music; choose the sheet source and note detail.
4. Press **Start queue** and watch each track's progress in **Analyses**.
5. When a track is **Done**, click **Open results** to listen, play along with the chords, play the sheet, or open the folder and drag the files into your DAW.

---

## Features

![G-Labs Music Forge](screenshots/en/cover.webp)

- **Stem split & instrumental** - Demucs separates vocals / drums / bass / other. The instrumental is made by subtracting the vocals from the original, so the backing track keeps full quality. Turn on **Keep every stem** to also get drums, bass and other.
- **Melody → MIDI** - basic-pitch transcribes the sung melody into a single lead line (`melody.mid`). A vocal-energy gate stops separation bleed from creating phantom notes where nobody sings.
- **Sheet source & note detail** - transcribe the sheet from **Auto · Vocals · Instrumental · Full mix**, with a **Clean / Balanced / Detailed** note-detail setting that trades ornaments for readability.
- **Chords, key & tempo** - a beat-aligned chord progression with a play-along view: the instrumental plays underneath, the sounding chord lights up, click any chord to jump there.
- **Sheet music that plays** - MusicXML engraved in the app; a piano performs exactly the engraved notes while the current note lights up and the page follows. Playback speed 0.5-1.5× (pitch preserved) and zoom.
- **Sevenths, transpose & capo** - the chord view names 7th, maj7 and sus chords when they are really played, and can show the progression in another key or as capo shapes (names only; the audio keeps its key).
- **Excerpt only** - switch on **Only process an excerpt** and give a start and end time to analyze just one part of a song.
- **Sheet to PDF** - **Export PDF** saves the engraved sheet as A4 pages.
- **Results stay in the list** - finished analyses are listed again the next time you open the app, so you can reopen or re-run them. Re-running replaces the earlier result folder.
- **Multi-track queue** - add many files, then **Start queue / Pause** (the current track finishes) **/ Stop** (cancels it).
- **Re-run with current options** - tick more extractions and press ↻ on a finished track, or drag a box over several rows (Shift adds, Alt removes) and **Re-run selected**.
- **Bring your own MIDI** - drop in a `.mid` file and the app builds the sheet and piano preview straight from it, no stem split needed.
- **DAW-ready results** - one folder per song with MP3 instrumental/stems, `melody.mid`, quantized `sheet.mid`, `sheet.musicxml`, `chords.json` and a piano preview MP3.
- **Local & private** - everything runs on your computer; nothing is uploaded. The network is only used to check for updates.
- **6 languages** - English, Tiếng Việt, 简体中文, Español, العربية (right-to-left), Русский.

---

## Pages

### 🎛 Main window - add tracks &amp; the queue

![Queue running](screenshots/en/queue.webp)

Add tracks on the left, set **What to extract**, and the tracks land in **Analyses**. Each row shows its stage (decoding, splitting stems, transcribing melody, engraving the sheet…) and progress. From a row you can open results, open its folder, re-run it with the current options, cancel or remove it. The **Activity log** can be copied or exported, and **Settings** holds the results folder.

### 🎧 Listen

![Listen](screenshots/en/listen.webp)

Play the instrumental, vocals and (if kept) drums, bass and other instruments, with a download button for each file and the melody piano preview.

### 🎸 Chords

![Chords](screenshots/en/chords.webp)

Key, tempo and the beat-aligned chord progression. Press **Play along**: the instrumental plays, the chord being played lights up, and clicking any chord jumps to that part of the song.

### 🎼 Sheet music

![Sheet music](screenshots/en/sheet.webp)

The engraved MusicXML score. **Play this sheet** has a piano perform exactly what's written, with speed (0.5×-1.5×) and zoom controls. The transcription is a sketch by design - treat it as a draft to refine, not a finished score.

### 📁 Files

Every output file for the track (MP3s, `melody.mid`, `sheet.mid`, `sheet.musicxml`, `chords.json`) with **Download** and **Show in folder**.

### 🌐 Languages

![Arabic (RTL)](screenshots/06-rtl-arabic.png)

Switch the interface language at any time; Arabic uses a full right-to-left layout.

---

## How it works

```
song.mp3 ──► decode ──► chords/key/tempo (chroma + Viterbi)
                 │
                 ├──► Demucs stem split ──► instrumental = original − vocals
                 │
                 └──► basic-pitch (ONNX) ──► melody.mid ──► quantize ──► sheet.musicxml
                                                     └──► piano preview (renders the QUANTIZED
                                                          score, so what you hear is what's engraved)
```

Rap sections transcribe dense by nature; the **Clean** note detail works best there.
