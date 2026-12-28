<h1 align="center">G-Labs Music Forge: Free stem splitter, MIDI and sheet music</h1>

<p align="center"><b>Turn a song into an instrumental, stems, melody MIDI, chords and sheet music - processed entirely on your computer.</b></p>

<p align="center">
  <b>English</b> ·
  <a href="README.vi.md">Tiếng Việt</a>
</p>

<p align="center">
  <a href="https://github.com/duckmartians/G-Labs-Music-Forge/releases/latest/download/G-Labs-Music-Forge-setup.exe"><img alt="G-Labs Music Forge: Download Windows" src="https://img.shields.io/badge/Download-Windows-0078D6?style=for-the-badge&logo=data:image/svg%2bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0iI2ZmZiI%2BPHBhdGggZD0iTTAgMGgxMS40djExLjRIMHpNMTIuNiAwSDI0djExLjRIMTIuNnpNMCAxMi42aDExLjRWMjRIMHpNMTIuNiAxMi42SDI0VjI0SDEyLjZ6Ii8%2BPC9zdmc%2B&logoColor=white"></a>
  <a href="https://github.com/duckmartians/G-Labs-Music-Forge/releases/latest/download/G-Labs-Music-Forge-mac-arm64.dmg"><img alt="G-Labs Music Forge: Download Mac Apple Silicon" src="https://img.shields.io/badge/Download-Mac%20Apple%20Silicon-111111?style=for-the-badge&logo=apple&logoColor=white"></a>
  <a href="https://github.com/duckmartians/G-Labs-Music-Forge/releases/latest/download/G-Labs-Music-Forge-mac-intel.dmg"><img alt="G-Labs Music Forge: Download Mac Intel" src="https://img.shields.io/badge/Download-Mac%20Intel-111111?style=for-the-badge&logo=apple&logoColor=white"></a>
  <a href="https://duckspace.net/en/music-forge/"><img alt="Website" src="https://img.shields.io/badge/Website-duckspace.net-E8590C?style=for-the-badge"></a>
</p>

<p align="center"><a href="https://duckspace.net/en/music-forge/"><img alt="G-Labs Music Forge - Free stem splitter, MIDI and sheet music" src="docs/screenshots/en/cover.webp" width="860"></a></p>

Free app that turns a song into an instrumental, stems, melody MIDI, chords/key/tempo and playable sheet music. Analysis runs offline on your computer, no account needed.

**Full guide, screenshots and videos: [duckspace.net/en/music-forge](https://duckspace.net/en/music-forge/)**

---

## Get started

### Download

Download the latest build from **[Releases](https://github.com/duckmartians/G-Labs-Music-Forge/releases/latest)**, then choose the file that matches your machine:

| Your machine | Download | Notes |
|---|---|---|
| 🪟 **Windows 10/11 (64-bit)** | [`G-Labs-Music-Forge-setup.exe`](https://github.com/duckmartians/G-Labs-Music-Forge/releases/latest/download/G-Labs-Music-Forge-setup.exe) | Installer. The engine runs on the CPU, no graphics card needed |
| 🍎 **Mac with Apple chip (M1/M2/M3/M4)** | [`G-Labs-Music-Forge-mac-arm64.dmg`](https://github.com/duckmartians/G-Labs-Music-Forge/releases/latest/download/G-Labs-Music-Forge-mac-arm64.dmg) | Stem splitting is GPU-accelerated |
| 🍎 **Mac with Intel chip** | [`G-Labs-Music-Forge-mac-intel.dmg`](https://github.com/duckmartians/G-Labs-Music-Forge/releases/latest/download/G-Labs-Music-Forge-mac-intel.dmg) | Older Macs (before 2020), splits on the CPU |

> Not sure which Mac you have? Open the Apple menu → **About This Mac**: a **Chip** line saying "Apple M…" means **arm64**, a **Processor** line saying "Intel…" means **intel**. The arm64 build will not open on an Intel Mac.

### Install

<details open>
<summary><b>🪟 On Windows</b></summary>

1. Open the downloaded **`G-Labs-Music-Forge-setup.exe`**.
2. The installer is digitally signed by **DUCKMARTIANS**. If **"Windows protected your PC"** (SmartScreen) still appears for a brand-new version, check that the publisher shows DUCKMARTIANS, then click **More info** → **Run anyway**.
3. Follow the installer. You can change the install folder if you want.
4. Launch it from the **Start Menu** or the **Desktop** shortcut.

</details>

<details open>
<summary><b>🍎 On macOS</b></summary>

1. Open the downloaded **`.dmg`**, then **drag G-Labs Music Forge into the Applications folder**.
2. Go to **Applications**, **right-click** (or Control-click) **G-Labs Music Forge** → **Open** → click **Open** again in the dialog. *(The app isn't signed by Apple, so you must open it this way the **first time**; afterwards it opens normally.)*
3. If macOS says the app is **"damaged / can't be opened"**, or there's no Open button, open **Terminal** and paste:
   ```bash
   xattr -dr com.apple.quarantine "/Applications/G-Labs Music Forge.app"
   ```
   Then open the app again.

</details>

### First steps

1. **Drop your tracks in** - Drag and drop or browse for one or more files: MP3, WAV, M4A, FLAC… or MIDI.
2. **Pick what to extract** - Turn on what you need: instrumental &amp; vocals, melody → MIDI, chords/key/tempo and sheet music; choose the sheet source and note detail, then press Start queue.
3. **Open the results** - Listen to each stem, follow the chords along with the music, play the sheet, or open the results folder and drag files into your DAW.

---

## Features

Built for AI music workflows: keep the music you like, drop the lyrics you don't, and take the song's "musical DNA" to keep writing.

### Stem split &amp; instrumental

Separates vocals, drums, bass and other instruments with Demucs. The instrumental is made by subtracting the vocals from the original, so the music keeps its original quality; turn on "Keep every stem" to also get drums, bass and other instruments.

<img alt="G-Labs Music Forge: Stem split &amp; instrumental" src="docs/screenshots/en/listen.webp" width="760">

### Melody → MIDI

Transcribes the sung melody into a single lead line (`melody.mid`) with basic-pitch. A vocal-energy gate stops leftover instrument bleed from creating "ghost" notes where nobody is singing.

<img alt="G-Labs Music Forge: Melody → MIDI" src="docs/screenshots/en/midi.webp" width="760">

### Sheet source &amp; note detail

Transcribe the sheet from Auto, Vocals, Instrumental or Full mix, and set note detail to Clean / Balanced / Detailed to balance ornaments against readability.

<img alt="G-Labs Music Forge: Sheet source &amp; note detail" src="docs/screenshots/en/main.webp" width="760">

### Chords, key &amp; tempo

A beat-aligned chord progression plus key and tempo. Play it along with the instrumental: the current chord lights up, and clicking any chord jumps to that part of the song.

<img alt="G-Labs Music Forge: Chords, key &amp; tempo" src="docs/screenshots/en/chords.webp" width="760">

### Sheet music that plays itself

MusicXML is engraved right in the app. Press play and a piano performs exactly the notes on the sheet, the current note lights up and the page follows along; change the speed from 0.5× to 1.5× without changing the pitch, and zoom in or out.

<img alt="G-Labs Music Forge: Sheet music that plays itself" src="docs/screenshots/en/sheet.webp" width="760">

### Multi-track queue

Add many files at once, then Start queue / Pause (the current track finishes) / Stop. You can tick more extractions and re-run a finished track, or drag a box over several rows to re-run them all.

<img alt="G-Labs Music Forge: Multi-track queue" src="docs/screenshots/en/queue.webp" width="760">

### DAW-ready results

One folder per song: MP3 instrumental and stems, `melody.mid`, a quantized `sheet.mid`, `sheet.musicxml`, `chords.json` and a piano preview. Saved to `Documents/G-Labs Music Forge` by default.

<img alt="G-Labs Music Forge: DAW-ready results" src="docs/screenshots/en/files.webp" width="760">

### Bring your own MIDI

Drop in a `.mid` file and the app builds the sheet music and piano preview straight from it, no stem split needed.

<img alt="G-Labs Music Forge: Bring your own MIDI" src="docs/screenshots/en/own-midi.webp" width="760">

---

## Free

No plans, no license key, no sign-in. The stem-separation and melody-transcription models ship inside the installer together with FFmpeg, so analysis works even without an internet connection.

- Unlimited songs
- Offline analysis on your computer
- No Python or FFmpeg to install
- Checks for and installs new versions from GitHub inside the app

---

## Requirements and details

| | |
|---|---|
| **Operating system** | Windows 64-bit (x64) · macOS Apple Silicon · macOS Intel |
| **Bundled** | AI models (Demucs, basic-pitch) and FFmpeg - nothing else to install |
| **Acceleration** | Apple Silicon Macs split stems on the GPU (MPS); Windows and Intel Macs run on the CPU |
| **Network** | Not needed for analysis; only used to check for updates |
| **Languages** | English, Tiếng Việt, 简体中文, Español, Русский, العربية |
| **Version** | [See the latest release on GitHub](https://github.com/duckmartians/G-Labs-Music-Forge/releases/latest) · the app updates itself |
| **Install note** | The macOS build is unsigned: the first time, right-click the app → *Open*, or run `xattr -dr com.apple.quarantine "/Applications/G-Labs Music Forge.app"`. |

---

## Where your data lives

| What | macOS | Windows |
|---|---|---|
| Results (one `<song>_<time>` folder per track) | `~/Documents/G-Labs Music Forge` | `%USERPROFILE%\Documents\G-Labs Music Forge` |
| Settings (`settings.json`) | `~/Library/Application Support/G-Labs Music Forge` | `%APPDATA%\G-Labs Music Forge` |

You can change the results folder in **Settings → Results folder**.

---

## Troubleshooting

**"Analysis engine not found - reinstall the app"** - the bundled engine is missing or broken. Download the latest build from [Releases](https://github.com/duckmartians/G-Labs-Music-Forge/releases/latest) and reinstall.

**The sheet has too many notes / looks messy** - pick **Clean** note detail, or try another sheet source (e.g. **Vocals**), then press ↻ to re-run the track.

**Stem splitting is slow on Windows** - on Windows the engine runs on the CPU; only Apple Silicon Macs get GPU acceleration.

**Windows shows "Windows protected your PC"** - the installer is digitally signed by DUCKMARTIANS, but SmartScreen can still warn about a version that was just released. Check that the publisher is DUCKMARTIANS, then click **More info → Run anyway**.

**macOS says the app is damaged / can't be opened** - it isn't signed by Apple. Right-click → **Open** the first time, or run `xattr -dr com.apple.quarantine "/Applications/G-Labs Music Forge.app"`.

**An update didn't install** - download the latest build manually from [Releases](https://github.com/duckmartians/G-Labs-Music-Forge/releases/latest).

> You are responsible for the rights to any song you process and for how you use the results.

---

## FAQ

**Is it really free?**<br>
Yes. Music Forge is free, with no paid plan, no account and no license key.

**Do I need an internet connection?**<br>
Not for analysis - the AI models and FFmpeg are inside the installer. The app only goes online to check GitHub for new versions.

**Are my songs uploaded anywhere?**<br>
No. Decoding, stem separation, melody transcription and chord detection all run on your computer; results are saved to `Documents/G-Labs Music Forge` (changeable in Settings). See our [Privacy Policy](https://duckspace.net/privacy.html#en).

**Is the sheet music 100% accurate?**<br>
No. The transcription is intentionally a sketch - treat it as a draft to refine. Rap sections tend to come out very dense; the "Clean" note detail works best there.

**Which formats does it export?**<br>
MP3 (instrumental, vocals, stems), MIDI (`melody.mid`, `sheet.mid`), MusicXML (`sheet.musicxml`) and `chords.json`.

**Does it run on Intel Macs?**<br>
Yes, since version 1.0.5. Pick the **intel** file when downloading; stem splitting is slower than on Apple Silicon because it runs on the CPU.

**Do I need a graphics card on Windows?**<br>
No. On Windows the engine runs on the CPU; only Apple Silicon Macs get GPU acceleration.

**Can I use the separated music in my videos?**<br>
Music Forge only processes the files you give it. Rights to the original song and anything extracted from it stay with the copyright holder - only use music you have the rights to.

---

## Documentation

- [Detailed guide](docs/GUIDE.md): every page, option and tip

---

## More tools

- [G-Labs Voice Studio](https://duckspace.net/en/voice-studio/)
- [G-Labs Video Downloader](https://duckspace.net/en/video-downloader/)
- [Suno Downloader](https://duckspace.net/en/suno-downloader/)
- [G-Labs Story Machine](https://duckspace.net/en/story-machine/)
- [See every app](https://duckspace.net/en/apps/)

---

<p align="center"><a href="https://duckspace.net/en/">duckspace.net</a> · <a href="https://www.youtube.com/@duckmartians">YouTube</a> · <a href="https://t.me/+eXFkN4vi1Tg3Zjg9">Telegram</a></p>

<sub>You are responsible for the rights to any song you process and for how you use the results. Demucs (Meta) and basic-pitch (Spotify) are open-source projects of their respective owners; G-Labs Music Forge is not affiliated with or endorsed by them.</sub>
