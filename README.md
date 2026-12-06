[Leer en español](./README.es.md)

# DeckMix Player Desktop

**DeckMix Player Desktop** is a fast, lightweight hybrid music player for Windows (10/11 64-bit), engineered to stay responsive even on 4 GB RAM PCs. It combines instant offline local audio playback with integrated **Stream DeckMix** online streaming, native Windows desktop integration, AI 2-stem separation (ONNX), synced lyrics, automatic DSP music analysis, a mobile Wi-Fi remote with direct phone playback, and a built-in dual-deck DJ Mix Mode in a single portable application created by **Thizi04**.

> **Hybrid Local + Stream Player:** Play your local music library 100% offline with no accounts required, or switch anytime to **Stream DeckMix** for online search, recommendations, hybrid playlists, and full DSP/Mix support. When offline, DeckMix cleanly falls back to local mode.
>
> **Language:** Bilingual interface in **English** and **Español** (auto-detected on first launch and switchable anytime in **Settings**).

## Download and Quick Start

1. Go to the **Releases** section of this repository and download **`DeckMix-Player-Portable-1.3.0-x64.exe`** ([VirusTotal `0/63`](https://www.virustotal.com/gui/file/3a4465f0c4a7ef1ee8af7e3fc9b04fb1acbfd6d9a50359658cc2e543b597e60a)).
2. Place the `.exe` wherever you prefer (your Desktop, a dedicated folder, or a USB drive) and double-click to launch it — no installation, Node.js, or Chrome required.
3. Link one or more local music folders, or switch directly to **Stream** mode from the top bar (you can also set your preferred startup mode — **Local** or **Stream** — in **Settings -> Library & Files**).

### 100% Portable Mode (`DeckMix-Data`)

When you run the portable executable, DeckMix automatically creates a visible **`DeckMix-Data`** folder right next to the `.exe`. All your settings, linked library index, playlists, listening history, Stream/stems cache, and session data are stored inside `DeckMix-Data` without writing to `%APPDATA%`. Moving or backing up your setup is as simple as keeping the executable and `DeckMix-Data` together.

### Windows SmartScreen Notice

Because DeckMix Player Desktop is an independent project distributed without a commercial code-signing certificate, Windows Defender SmartScreen may display a "Windows protected your PC" prompt on the first launch. To open the app, click **More info** and then **Run anyway**.

### Requirements

- **Operating system:** Windows 10 or Windows 11 (64-bit / x64).
- **Internet connection (optional):** Not required for local playback, local `.lrc` lyrics, DSP analysis, ONNX stems (once the model is downloaded), or Mix Mode on local files. Required only for **Stream DeckMix**, online LRCLIB lyrics, online Discord artwork, public link playlist import, and update checks.
- **FFmpeg (optional):** Not required for standard playback, DSP analysis, or WAV mix export. Installing FFmpeg (or pointing to its executable in **Settings**) enables automatic lossless playback for **`.m4a` files with embedded FLAC or ALAC** (via a local cache inside `DeckMix-Data`), Mix export to **MP3** or **FLAC**, direct on-disk tag editing, fallback Stream audio extraction, and optional FFmpeg-assisted DSP decoding.

## Key Features

### Hybrid Local + Stream DeckMix Engine
- **Global `Local | Stream` switch and configurable startup mode:** Toggle smoothly between your local library and **Stream DeckMix** from the top bar without interrupting playback, with a unified Home, single global Search (`Ctrl+K`), reactive offline detection, and a **Startup mode** preference in **Settings** (`Local` or `Stream`).
- **Hybrid playlists and Spotify / CSV import:** Mix local files and Stream tracks freely in the same playlists and Liked Songs, with automatic background local-to-stream matching and an importer for **public Spotify playlist/album links** (from the Sidebar menu or by pasting the link directly into the global search bar `Ctrl+K`) and **`.csv` exports** (**Hybrid**, **Local only**, or **Stream only**).
- **Verified Stream disk cache for DSP & Auto-Mix:** Instant streaming startup for normal listening, plus verified on-demand disk caching inside `DeckMix-Data` so Stream tracks get exact waveform/BPM/key analysis and sample-accurate live Auto-Mix transitions.
- **Instant local playback & Master audio controls:** Plays `FLAC`, `MP3`, `WAV`, `OGG`, `M4A`, `MP4`, `AAC`, `OPUS`, and `WEBM` directly from disk with low memory usage; configurable crossfade (`0` to `12 s`, `0 s` gapless) and zero-click micro-fades; **5, 10, or 15-band** Master graphic EQ with presets, adjustable **Q factor** (`0.5`–`4.0`), and true bypass; **L/R stereo balance** and Mono mode; Auto-Gain (`-11 / -14 / -18 LUFS`) with Master safety limiter; and a Sleep Timer with gentle fade-out.

### DJ Mix Mode, ONNX Stems, and Hardware Support
- **Dual-deck Mix Mode & Procedural Auto-Mix:** Toggleable per playlist, album, Liked Songs, or library, featuring an unobstructed RGB waveform canvas with a dedicated bottom toolbar, zoomed horizontal panning with minimap scrollbar and **Hand mode (`H`)**, **"Move mix"** (`W`, `[` / `]`), beat/bar grids, live beatmatching with stereo **WSOLA** pitch-shifting, **Key Lock / Master Tempo**, harmonic **Key Shift** (`-4` to `+4` semitones), **Hot Cues (`C1`–`C4`)**, smart automatic transition presets (`Wave`, `Melt`, `Slam`), and dedicated editor shortcuts (`1`–`6`, `Space` / double-tap restart, `?`).
- **AI 2-Stem Separation (ONNX):** Off-thread `onnxruntime-web` Web Worker separation into **Instrumental (Base)** and **Vocals** with persistent disk cache, per-deck live stem gains, and stem gain curve editing directly inside the Mix Editor.
- **Quantized Loops, Beatjump, Smart Set Order & Sampler:** Beat-quantized loop controls, Beatjump, keyboard beat sampler (`0`–`9`), and **Smart Set Order** to automatically reorder playlists by Camelot harmonic compatibility, BPM proximity, and energy flow.
- **CUE pre-listening, audio outputs, and MIDI DJ controllers:** Primary output device selector with optional secondary **CUE pre-listening** output, live 60 fps CUE playhead, smart CUE volume, and **MIDI DJ controller** support with **MIDI Learn**.

### Native Windows Integration, Personalization, and Frameless Mini Player
- **Dynamic Accent Theme & 60 FPS UI:** Choose a custom accent color, sync automatically with your **Windows system accent color**, or adapt dynamically to the **current track cover**, alongside 60 FPS virtualized track lists, unified scrolling, visual Zoom (`70 %`–`130 %`), a categorized Settings hub with bilingual search, and a tidy playback bar with a contextual 3-dot menu for Loops, Stems, and Sleep Timer.
- **Native desktop shell:** Custom dark title bar, multi-monitor window memory, `F11` fullscreen, native Drag & Drop for folders and audio files, System Tray with optional minimize-to-tray on close, reactive taskbar thumbnail buttons, taskbar progress indicator, Windows Jump List, global keyboard shortcuts, sleep prevention, optional launch at Windows startup, and `"Open with DeckMix"` file associations.
- **Frameless Mini Player:** Always-on-top floating window with local and Stream artwork support and 3 adaptive sizes — compact bar (with Previous/Play/Next), large cover with dynamic accent tint and clean hover controls, and an interactive play queue with settings and volume control.

### Smart Library, Synced Lyrics, and Utilities
- **Automatic music analysis (DSP):** Background detection of BPM, musical key and Camelot wheel code, LUFS loudness, song phrases (`Intro`, `Drop`, `Outro`), and RGB waveforms, with smart deferral so rapid track skipping stays instant.
- **Live folder management:** Link multiple local folders with automatic background file watching, safe automatic cleanup of missing individual tracks from connected folders (leaving unplugged drives untouched), manual cleanup in Settings, and direct `"Show in File Explorer"` access.
- **Synced lyrics and expanded stage:** Priority loading of local `.lrc` files and online LRCLIB search with strict duration matching, fine timing offset controls, version picker, smooth compact lyrics preview card, and unified Theater / Fullscreen stage view with a live frequency spectrum visualizer.
- **Discovery and utilities:** Automatic **Deck Mixes**, play-based auto-updating playlists, Song Radio and smart Autoplay, local **Wrapped** listening stats in an editable Profile, smart **Duplicate Detector** with optional send-to-Recycle-Bin cleanup, playlist JSON export/import, and full portable JSON backup and restore.

### DeckMix Remote (Wi-Fi), Discord RPC v2, and Desktop Extras
- **DeckMix Remote (Phase 1):** PIN-protected local-network remote with a redesigned mobile web interface featuring dynamic cover gradients, live synced lyrics with tap-to-seek, Queue / Connect / active Playlist / Track sheets, quick volume control, and **direct Wi-Fi audio playback on your phone** (`HTTP Range`) with lockscreen and Bluetooth Media Session controls.
- **Discord Rich Presence v2:** Native `Listening` integration showing the active song directly under your profile with automatically fetched online album artwork (silent when Discord is closed or offline).
- **Built-in update notifier:** Checks GitHub Releases automatically on startup (or manually in Settings) and alerts you whenever a newer version is available with a direct link to the release page.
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

See [CHANGELOG.md](./CHANGELOG.md) for the full version history and `v1.3.0` release notes.

## License

- **License:** DeckMix Player Desktop is free closed-source software for personal, non-commercial use (**All Rights Reserved**, Copyright (c) 2026 Thizi04). See [LICENSE.md](./LICENSE.md) for full terms.

## Looking for an Android Music Player?

DeckMix Player Desktop is built for Windows PCs. If you want a lightweight, ad-free OLED music player for Android, check out **[Rune](https://github.com/RSDT-s/Rune)** ([website](https://rsdt-s.github.io/Rune/)), a companion community project built with Kotlin and Jetpack Compose.
