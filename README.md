[Leer en español](./README.es.md)

# DeckMix Player Desktop

**DeckMix Player Desktop** is a fast, lightweight hybrid music player for Windows (10/11 64-bit), engineered to stay responsive even on 4 GB RAM PCs. It combines instant offline local audio playback with integrated **Stream DeckMix** online streaming, AI 2-stem separation, synced lyrics, automatic DSP music analysis, a mobile Wi-Fi remote with direct phone playback, a local addons API, and a built-in dual-deck DJ Mix Mode in a desktop app created by **Thizi04**.

> **Hybrid Local + Stream Player:** Play your local music library 100% offline with no accounts required, or switch anytime to **Stream DeckMix** for online search, recommendations, hybrid playlists, and full DSP/Mix support. When offline, DeckMix cleanly falls back to local mode.
>
> **Language:** Bilingual interface in **English** and **Español** (auto-detected on first launch and switchable anytime in **Settings**).

## Download and Quick Start

1. Go to the **Releases** section of this repository and download **`DeckMix.Player_1.4.2_x64-setup.exe`** (`5.91 MB`, [VirusTotal `0/70`](https://www.virustotal.com/gui/file/855a43f8483b991fe61a74c7995b4d2e2da9c680a06f669109ad467748e57b2d)).
2. Run the installer, choose your language (**English** or **Español**), and follow the setup wizard to finish.
3. Link one or more local music folders, or switch directly to **Stream** mode from the top bar (you can also set your preferred startup mode — **Local** or **Stream** — in **Settings -> Library & Files**).

### Data and Migration from Previous Versions

In its standard installation, DeckMix stores your settings, library index, playlists, listening history, and caches in Windows user data. It also preserves portable mode support when used with a `DeckMix-Data` folder.

- **Automatic migration:** On the first launch of `v1.4.x`, DeckMix automatically detects and imports your data from previous versions.
- **Manual import:** If you have an older `DeckMix-Data` folder on another drive or USB stick, you can bring it over anytime from **Settings** using the **Import legacy DeckMix-Data** button (it creates an automatic backup before replacing).

### Windows SmartScreen Notice

Because DeckMix Player Desktop is an independent project distributed without a commercial code-signing certificate, Windows Defender SmartScreen may display a "Windows protected your PC" prompt on the first launch of the installer or app. To continue, click **More info** and then **Run anyway**.

### Requirements

- **Operating system:** Windows 10 or Windows 11 (64-bit / x64).
- **Internet connection (optional):** Not required for local playback, local `.lrc` lyrics, DSP analysis, stems separation (once the model is downloaded), or Mix Mode on local files. Required only for **Stream DeckMix**, online LRCLIB lyrics, online Discord artwork, public link playlist import, and updates.
- **FFmpeg (optional):** Not required for standard playback, DSP analysis, or WAV mix export. Installing FFmpeg (or pointing to its executable in **Settings**) enables automatic lossless playback for **`.m4a` files with embedded FLAC or ALAC**, Mix export to **MP3** or **FLAC**, direct on-disk tag editing, fallback Stream audio extraction, and optional FFmpeg-assisted DSP decoding.

## Key Features

### Hybrid Local + Stream DeckMix Engine
- **Global `Local | Stream` switch and configurable startup mode:** Toggle smoothly between your local library and **Stream DeckMix** from the top bar without interrupting playback, with a unified Home, single global Search (`Ctrl+K`), reactive offline detection, and a **Startup mode** preference in **Settings** (`Local` or `Stream`).
- **Local priority and improved Stream matching:** Whenever a track exists on disk, DeckMix always plays the local file even in Stream mode; matching also preserves Unicode scripts (Japanese, Korean, Chinese, Cyrillic, etc.), favors duration proximity, and avoids unrequested remix or cover variants.
- **Hybrid playlists and link / CSV import:** Mix local files and Stream tracks freely in the same playlists and Liked Songs, with automatic background local-to-stream matching and an importer for **public playlist/album links** (from the Sidebar menu or by pasting the link directly into the global search bar `Ctrl+K`) and **`.csv` exports** (**Hybrid**, **Local only**, or **Stream only**).
- **Verified Stream cache for DSP & Auto-Mix:** Instant streaming startup for normal listening, plus on-demand local caching so Stream tracks get exact waveform/BPM/key analysis and sample-accurate live Auto-Mix transitions.
- **Instant local playback & Master audio controls:** Plays `FLAC`, `MP3`, `WAV`, `OGG`, `M4A`, `MP4`, `AAC`, `OPUS`, and `WEBM` directly from disk with low memory usage; clean output at 100% volume without clipping or saturation; configurable crossfade (`0` to `12 s`, `0 s` gapless) and zero-click micro-fades; **5, 10, or 15-band** Master graphic EQ with presets, adjustable **Q factor** (`0.5`–`4.0`), and true bypass; **L/R stereo balance** and Mono mode; Auto-Gain (`-11 / -14 / -18 LUFS`) with Master safety limiter; and a Sleep Timer with gentle fade-out.

### DJ Mix Mode, Stems, and Hardware Support
- **Dual-deck Mix Mode & Procedural Auto-Mix:** Toggleable per playlist, album, Liked Songs, or library, featuring an unobstructed RGB waveform canvas with a dedicated bottom toolbar, zoomed horizontal panning with minimap scrollbar and **Hand mode (`H`)**, **"Move mix"** (`W`, `[` / `]`), beat/bar grids, live beatmatching with **Key Lock / Master Tempo**, harmonic **Key Shift** (`-4` to `+4` semitones), persistent **Hot Cues (`C1`–`C4`)**, smart automatic transition presets (`Wave`, `Melt`, `Slam`), and dedicated editor shortcuts (`1`–`6`, `Space` / double-tap restart, `?`).
- **AI 2-Stem Separation:** Background separation into **Instrumental (Base)** and **Vocals** with persistent cache, per-deck live stem gains, and stem gain curve editing directly inside the Mix Editor.
- **Quantized Loops, Beatjump, Smart Set Order & Sampler:** Beat-quantized loop controls, Beatjump, keyboard beat sampler (`0`–`9`), and **Smart Set Order** to automatically reorder playlists by Camelot harmonic compatibility, BPM proximity, and energy flow.
- **CUE pre-listening, audio outputs, and MIDI DJ controllers:** Primary output device selector with optional secondary **CUE pre-listening** output, live 60 fps CUE playhead, smart CUE volume, and **MIDI DJ controller** support with **MIDI Learn**.

### Lightweight UI, Personalization, and Mini Player
- **Lightweight native foundation:** Dramatically smaller download (`5.91 MB` vs `108.92 MB` in `v1.3.6`, `-94.6%`), native Stream mode without extra background processes, faster startup, no flashing console windows during background tasks, and automatic low-power mode when unfocused or hidden (without affecting audio or Mix Mode).
- **Dynamic Accent Theme & 60 FPS UI:** Choose a custom accent color, sync automatically with your **Windows system accent color**, or adapt dynamically to the **current track cover**, alongside 60 FPS virtualized track lists, unified scrolling, visual Zoom (`70 %`–`130 %`), a categorized Settings hub with bilingual search, and a tidy playback bar with a contextual 3-dot menu for Loops, Stems, and Sleep Timer.
- **Windows integration:** Custom dark title bar, multi-monitor window memory, `F11` fullscreen, taskbar thumbnail controls (*Previous*, *Play/Pause*, *Next*, *Like*), native taskbar progress bar, **System Tray** icon with quick menu and minimize-to-tray option, and Drag & Drop for folders and loose audio files. *(Note: configurable global shortcuts will return in upcoming `v1.4.x` updates.)*
- **Floating Mini Player:** Always-on-top window with synced local and Stream artwork in 3 adaptive sizes — compact bar (with Previous/Play/Next), large cover with dynamic accent tint and clean hover controls, and an interactive play queue with settings and volume control.

### Smart Library, Synced Lyrics, and Utilities
- **Automatic music analysis (DSP):** Background detection of BPM, musical key and Camelot wheel code, LUFS loudness, song phrases (`Intro`, `Drop`, `Outro`), and RGB waveforms, with smart deferral so rapid track skipping stays instant.
- **Live folder management:** Link multiple local folders with automatic background file watching, safe automatic cleanup of missing individual tracks from connected folders (leaving unplugged drives untouched), manual cleanup in Settings, and direct `"Show in File Explorer"` access.
- **Synced lyrics and expanded stage:** Priority loading of local `.lrc` files and online LRCLIB search with strict duration matching, fine timing offset controls, version picker, smooth compact lyrics preview card, and unified Theater / Fullscreen stage view with a live frequency spectrum visualizer.
- **Discovery and utilities:** Automatic **Deck Mixes**, play-based auto-updating playlists, Song Radio and smart Autoplay, local **Wrapped** listening stats in an editable Profile, smart **Duplicate Detector** with optional send-to-Recycle-Bin cleanup, playlist JSON export/import, and full JSON backup and restore.

### DeckMix Remote (Wi-Fi), Discord RPC, Addons API, and Updates
- **DeckMix Remote:** PIN-protected local-network remote with a modern mobile web interface featuring dynamic cover gradients, synced album artwork, live lyrics with tap-to-seek, Queue / Connect / active Playlist / Track sheets, quick volume control, and **direct Wi-Fi audio playback on your phone** with lockscreen and Bluetooth controls.
- **Local addons API v1:** Loopback-only API at `http://127.0.0.1:38471/api/addon/v1` allowing external addons to read playback state and queue and send basic commands with token-protected pairing, a non-blocking prompt, and linked/blocked management in **Settings**.
- **Discord Rich Presence:** Integration displaying `Listening` status with the active song directly under your profile and automatically fetched online album artwork (silent when Discord is closed or offline).
- **In-app updates:** Check for new releases, track download progress, and install updates directly inside the app.
- **Onboarding, Developer Mode, Mix export & tag editor:** 4-step first-run welcome wizard, optional Developer Mode diagnostic toasts, offline Mix export to **WAV** (built-in) or **MP3 / FLAC** (with optional FFmpeg), and direct on-disk metadata editing.

## Screenshots

The images below are sample screenshots showing DeckMix after loading a music library (no audio files are distributed with the application).

### Home and Deck Mixes
![Home view with library, quick shortcuts, and Deck Mixes](screenshots/english/home.jpg)

### Local Library
![Local Library view with track list, DSP analysis controls, and Mix Mode](screenshots/english/library.jpg)

### Expanded Stage View
![Expanded view with centered cover, Song Radio, and related tracks](screenshots/english/stage-view.jpg)

### Synced Lyrics
![Synced lyrics view with offset adjustment and version selector](screenshots/english/lyrics.jpg)

## Changelog

See [CHANGELOG.md](./CHANGELOG.md) for the full version history and `v1.4.2` release notes.

## License

- **License:** DeckMix Player Desktop is free closed-source software for personal, non-commercial use (**All Rights Reserved**, Copyright (c) 2026 Thizi04). See [LICENSE.md](./LICENSE.md) for full terms.

## Looking for an Android Music Player?

DeckMix Player Desktop is built for Windows PCs. If you want a lightweight, ad-free OLED music player for Android, check out **[Rune](https://github.com/RSDT-s/Rune)** ([website](https://rsdt-s.github.io/Rune/)), a companion community project built with Kotlin and Jetpack Compose.
