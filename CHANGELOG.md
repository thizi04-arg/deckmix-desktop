[Leer en español](./CHANGELOG.es.md)

# Changelog (DeckMix Player)

Chronological record of versions and improvements implemented in DeckMix Player, ordered from newest to oldest.

## [v1.4.5] - Native Rust Engine, SQLite Storage, Multi-Core ONNX Stems, and Mix Editor Upgrades

*(Windows x64 installer: `DeckMix.Player_1.4.5_x64-setup.exe`, `8.25 MB`, `SHA-256`: `A8CC4093CAF2FB052B33045498989C724CFBE3F5412B3F1588B47D8494E8E975`.)*

### New Features & Improvements
- **Native Rust audio analysis engine:** Migrated BPM, musical key/Camelot, waveform, RGB frequency bands, vocal profile, loudness/Auto-Gain, and automatic cue detection from JavaScript to a native Rust engine with streaming decoding and instant cancellation, lifting the 38 MB file-size skip limit on low-RAM PCs.
- **Unified SQLite database storage:** Migrated local library metadata, analyses, playlists, mix transitions, artwork thumbnails, and cached lyrics from separate JSON files and browser IndexedDB into a single SQLite database (WAL mode) with automatic one-time migration and safe backups.
- **Native online lyrics & cover accent colors in Rust:** Moved online lyrics lookups and cover dominant-color extraction to Rust with multi-level caching and zero external helper processes.
- **Native Windows HTTPS networking:** Replaced external download helpers across app updates, Stems model downloads, Remote Control artwork, Discord Rich Presence, and external link imports with native Windows HTTPS streaming, live progress, and clean cancellation.
- **Single-track Spotify link import:** Extended the public Spotify link importer to support individual tracks in addition to playlists and albums.
- **Strict axis locking on scroll areas:** Locked accidental horizontal scrolling on vertical views (main views, side panels, modals, Mini Player, and Remote Control) and accidental vertical scrolling on horizontal carousels for cleaner multi-touch touchpad navigation.
- **Live folder watching & USB drive detection:** Added native Windows folder monitoring with zero idle CPU usage and live USB connect/disconnect detection so libraries update without restarting the app, support safe USB ejection without locking the drive, and automatically follow removable-drive letter changes.
- **Native Windows global shortcuts & launch at startup:** Added native global media shortcuts (Play/Pause, Previous, Next) and automatic Windows startup (including silent launch minimized to the System Tray).
- **Extended Mix bar lengths, high-precision curves & multiple transition variants:** Expanded Mix overlap lengths up to `24` and `32` bars (`2 / 4 / 8 / 12 / 16 / 24 / 32`), upgraded curve editing to ultra-fine horizontal precision for near-vertical cuts, `8.0x` waveform zoom, and smoother live/export automation (~20 ms sampling), and added support for saving, naming, switching, and deleting multiple transition variants for the same pair of tracks (preserving each variant's tempo, curves, CUEs, and ONNX Stems).
- **Quick Radio / Autoplay toggle in Queue:** Added a visible Radio / Autoplay switch directly inside the Queue panel to toggle automatic continuation at the end of a playlist in one click.
- **ONNX Stems model catalog, 4 quality levels, live progress & optional multi-core native Rust engine:** Added a 5-model catalog (`Inst HQ 3` default, `Inst HQ 4`, `KARA 2`, `Voc FT`, and `Kim Vocal 2`), four quality presets (**Fast**, **Balanced**, **High precision**, and **Studio 2-pass**), low-RAM WASM optimization on `<= 4 GB` PCs to prevent disk swapping, instant **Cancel** controls with live per-block progress in both the Mix Editor and live Stems, and an optional on-demand multi-core native Rust ONNX Runtime engine (with automatic WASM fallback) for much faster separation and lower RAM usage.
- **Faster startup, Electron cleanup & lower idle resource usage:** Deferred loading of secondary views and modals on demand (cutting initial startup load by over `30%`), removed obsolete legacy Electron code left over from the Tauri migration, and eliminated background polling loops for lower idle CPU and RAM usage.
- **Refreshed Windows installer:** Cleaned up the NSIS installer sidebar artwork so it no longer shows a hardcoded version number, and refined automatic in-app update installation.
- **Installer security verification (`DeckMix.Player_1.4.5_x64-setup.exe`):** public [VirusTotal scan report (`1/70` detections)](https://www.virustotal.com/gui/file/a8cc4093caf2fb052b33045498989c724cfbe3f5412b3f1588b47d8494e8e975) (1 heuristic Microsoft flag `Trojan:Win32/Wacatac.B!ml` common on new unsigned installers).

### Fixes
- **Windows integration & startup:** Fixed minimize-to-tray on close, taskbar integration freezes and resource leaks, USB change notifications and folder-watcher cleanup, automatic startup and port-switch sync for the Wi-Fi Remote Control server, non-blocking ONNX model/runtime switching while Stems are running, and updater reliability (automatic installer execution, duplicate launch prevention, and accurate version detection).
- **Persistence & SQLite migration:** Fixed analyzed waveforms and vocal profiles being lost on restart, kept playlists and custom transitions intact when clearing the library, strengthened SQLite recovery and backup checks during legacy imports, and prevented incomplete IndexedDB migrations from being skipped on retry.
- **Playback, Loops & Stems:** Fixed quantized DJ Loops during streaming playback without an armed transition, fixed Stems cancellation edge cases (including cancelling live Stems after switching tracks and preventing analysis cancellation from interrupting exports or tag edits), fixed ONNX Stems not applying to incoming Track B and intermediate tracks plus Key Lock / Key Shift when exporting full mixed playlists (`WAV`/`MP3`/`FLAC`), fixed incoming Track B ending early or popping during/after live Mix transitions and long post-roll previews, fixed Stream playlists with more than 30 tracks being truncated in the queue, expanded adaptive transition analysis for 24/32-bar mixes, and preserved standalone external audio files across folder rescans.
- **Mix Editor UX, Undo/Redo, snap persistence & Stem cache resilience:** Hid the **Save** button when there are no unsaved changes, allowed expanding/collapsing the transition editor without prompting to save or losing zoom/view/edits in progress (and prevented collapsing mid-Stem separation), added full **Undo / Redo** history (`Ctrl+Z`, `Ctrl+Y` / `Ctrl+Shift+Z`, `Ctrl+S` save + header buttons), persisted the drag-snap mode (**Bar / Beat / Free**) per transition and globally along with RGB waveform and export format preferences, preserved ONNX Stem curves on transition JSON import/export, indexed cached Stems on disk by time range so nudging a point or undoing never discards already-separated stems, and prevented Auto-Mix transitions from firing prematurely right after an incoming track starts.
- **Drag & Drop & UI reliability:** Fixed false errors on native Drag & Drop and conflicts with CSV drop zones, improved Stream track navigation and artist/album views, fixed Mini Player dragging on Windows, and fixed Remote Control logout cleanup, sleep timer, playback position handoff from phone to PC, seek/volume sliders, and synced lyrics offset.

---

## [v1.4.2] - Native Stream Mode, Windows Integration, Lower Resource Usage, and Fixes

*(Windows x64 installer: `DeckMix.Player_1.4.2_x64-setup.exe`, `5.91 MB`, `SHA-256`: `855A43F8483B991FE61A74C7995B4D2E2DA9C680A06F669109AD467748E57B2D`.)*

### New Features & Improvements
- **Native Stream mode without background helper process:** Stream DeckMix now runs directly inside the app on demand, with zero extra processes in Local mode, automatic memory release after inactivity, and a drastically smaller installer (`5.91 MB` vs `31.81 MB` in `v1.4.0`, `-81.4%` — `-94.6%` vs `v1.3.6` `108.92 MB`).
- **RAM & CPU optimizations (especially on 4 GB RAM PCs):** Chunked audio and model loading, incremental offline mix rendering, stricter caching limits, and optimized artwork thumbnails in the main UI.
- **Restored Windows integration:**
  - **Taskbar thumbnail buttons** (*Previous*, *Play/Pause*, *Next*, *Like*) and **native taskbar progress bar**.
  - **System Tray icon** with quick menu (Show/Hide, Play/Pause, Previous, Next, Quit) and **minimize to tray on close**.
  - **Native Drag & Drop for loose audio files**, native Recycle Bin deletion, and power-saving prevention while playing.
- **Improved search & artist profiles:**
  - Better album and artist discovery with exact/prefix ranking in **All** results and clickable suggestions when a filtered tab has no direct matches.
  - Added **Songs** and **Albums / Singles** pills on Stream artist pages.
- **Installer security verification (`DeckMix.Player_1.4.2_x64-setup.exe`):** public [VirusTotal scan report (`0/70` detections)](https://www.virustotal.com/gui/file/855a43f8483b991fe61a74c7995b4d2e2da9c680a06f669109ad467748e57b2d).

### Fixes
- **Wi-Fi Remote Control (`v1.4.0`):** Fixed the error preventing the remote web interface from loading in installed and portable builds.
- **Mobile audio via Remote Control:** Fixed Stream track playback from the phone browser.
- **Stream mode:** Fixed albums showing up as playable songs inside artist pages, fixed *Unknown Artist* on albums and tracks, fixed request headers causing `403` errors on alternate audio sources, increased startup timeout to prevent `502` errors on mixed playlists, and automatic retry when stream URLs expire.
- **Player & sidebar navigation:** Fixed title and artist links in the bottom bar, *Now Playing*, *About the artist*, *Queue*, and *Recents* so Stream tracks open their Stream album/artist instead of an empty local view.
- **Mini Player & stability:** Fixed cover artwork disappearing between Mini Player updates, fixed legacy data import, fixed timing sync for the Local Addons API v1, accurate physical RAM detection, and updater integrity verification.
- **Note:** Configurable global shortcuts will return in upcoming `v1.4.x` updates.

---

## [v1.4.0] - Rebuilt Desktop Foundation, Windows Installer, In-App Updates, and Automatic Migration

*(Windows x64 installer: `DeckMix.Player_1.4.0_x64-setup.exe`, `31.81 MB`, `SHA-256`: `9C1114BF7BD0F4063688B6378D7633C05B1DC05249AC39D0402E18A41EC3DF76`.)*

### New Features & Improvements
- **Rebuilt, much lighter desktop foundation:** Overhauled the desktop foundation for a `70.8%` smaller download (`31.81 MB` vs `108.92 MB` in `v1.3.6`), faster startup, and smoother responsiveness while preserving Local & Stream playback, Mix Mode, Lyrics, Stems, Mini Player, Wi-Fi Remote Control, Discord Rich Presence, and the Local Addons API v1.
- **New Windows installer:** Branded setup wizard with **English** and **Spanish** language selection.
- **In-app updates:** Check for new releases, track download progress, and install updates directly inside the application.
- **Automatic migration & manual legacy import:** Automatically detects and carries over data from previous versions on first launch, and adds a manual **Import legacy DeckMix-Data** button in **Settings** (with automatic backup before replacing).
- **Installer security verification (`DeckMix.Player_1.4.0_x64-setup.exe`):** public [VirusTotal scan report (`1/65` detections)](https://www.virustotal.com/gui/file/9c1114bf7bd0f4063688b6378d7633c05b1dc05249ac39d0402e18a41ec3df76) (1 heuristic Microsoft flag `Program:Win32/Wacapew.C!ml` common on new unsigned installers).

### Fixes
- **Clean 100% volume output:** Adjusted Master headroom to avoid clipping or saturation at maximum volume.
- **No flashing console windows:** Removed brief terminal window flashes during background tasks.
- **Synced Mini Player & Wi-Fi Remote artwork:** Fixed artwork matching between the main panel and Mini Player, and restored album covers in mobile Remote Control.
- **Settings touchpad scrolling:** Fixed unintended horizontal scrolling when navigating Settings with a touchpad.
- **Local Addons API v1:** Fixed output field ordering so the currently playing track is reported accurately.
- **About DeckMix:** Updated runtime info in Settings.
- **Note:** A few minor Windows desktop integration items (taskbar thumbnail buttons, system tray icon, and global shortcuts) will return in upcoming `v1.4.x` updates.

---

## [v1.3.6] - Local Addons API v1, Low-Power Mode, and Local Priority in Stream

*(Portable build: `DeckMix-Player-Portable-1.3.6-x64.exe`, `108.92 MB`, `SHA-256`: `62A2787BBD7F75A4267BE84502B6B6427CEE6C34C435A31AEE219C9CD763632C`.)*

### New Features
- **Local addons API v1 (`http://127.0.0.1:38471/api/addon/v1`):**
  - Loopback-only API exposing playback state, read-only queue (up to 100 items), and basic commands (playback, volume, mute, seek, shuffle, repeat, and queue selection) protected by session tokens.
  - Persistent linked/blocked lists, non-blocking pairing prompt (**Link** / **Ignore**), and a **Local addons (API)** section in **Settings** with an enable/disable switch and unlink/unblock controls.

### Optimizations & Fixes
- **Audio tuning:** Perceptive volume curve, refined Master limiter, and adaptive latency based on system memory.
- **Unfocused & hidden low-power mode:** Pauses animations, transitions, blurs, meters, spectrum visualizer, and background visual refreshes when unfocused or hidden while keeping audio and Mix Mode active.
- **Local priority & improved Stream matching:** Always plays local files when present on disk even in Stream mode; preserves Unicode scripts (Japanese, Korean, Chinese, Cyrillic, etc.), penalizes unrequested remixes or covers, and favors duration proximity.
- **Security verification:** public [VirusTotal scan report](https://www.virustotal.com/gui/file/62a2787bbd7f75a4267be84502b6b6427cee6c34c435a31aee219c9cd763632c).

---

## [v1.3.1] - Portable Stream Fix, Rate-Limit-Free Updates, and Official Discord ID

*(Hotfix based on `v1.3.0`. Portable build: `DeckMix-Player-Portable-1.3.1-x64.exe`, `SHA-256`: `354583D97D3DF1ACDB88F42F1C544D9B82D850F19A448971D1543C32FED0A1DD`.)*

### Fixes & Improvements
- **Fixed Stream DeckMix loading in portable builds:** Eliminated false connection errors when launching the executable from any folder.
- **Rate-limit-free update checks:** Updated release checking to avoid GitHub API quota errors (`HTTP 403`).
- **Official Discord Rich Presence out of the box:** Built-in official DeckMix Player identifier works immediately when toggled on (custom ID override remains optional in **Settings**).
- **Security verification:** public [VirusTotal scan report (`0/64` detections)](https://www.virustotal.com/gui/file/354583d97d3df1acdb88f42f1c544d9b82d850f19a448971d1543c32fed0a1dd).

---

## [v1.3.0] - DeckMix Remote Phase 1, Playlist Import, Stream Cache, and Stability

*(Includes all features, optimizations, and fixes from internal builds `v1.2.3`, `v1.2.5`, `v1.2.7`, and `v1.2.8`. Portable build: `DeckMix-Player-Portable-1.3.0-x64.exe`, `SHA-256`: `3A4465F0C4A7EF1EE8AF7E3FC9B04FB1ACBFD6D9A50359658CC2E543B597E60A`.)*

### Startup Mode, Mini Player, and Playback Bar
- **Startup mode (`Local` / `Stream`):** New selector under **Settings -> Library & Files** to choose which mode DeckMix launches into.
- **Mini Player fixes:** Improved cover loading for Stream and hybrid tracks, fixed medium/large hover controls, and refined compact mode (keeping the Previous button always visible).
- **Cleaner playback bar:** Grouped Quantized Loops, Stems, and Sleep Timer under a single 3-dot contextual menu; right sidebar toggle only appears when collapsed.
- **Leaner packaging & update notifier fix:** Pointed update checks to the official repository and significantly reduced the portable build size with zero feature loss.
- **Security verification:** public [VirusTotal scan report (`0/63` detections)](https://www.virustotal.com/gui/file/3a4465f0c4a7ef1ee8af7e3fc9b04fb1acbfd6d9a50359658cc2e543b597e60a).

### DeckMix Remote Phase 1 (Mobile UI Redesign & Wi-Fi Audio)
- **Redesigned mobile UI:** Dynamic cover-extracted gradients, live inline lyric line, compact scroll header, full-screen synced lyrics with tap-to-seek, bottom sheets for **Queue**, **Connect**, active **Playlist**, and **Track Menu**, plus quick volume control.
- **Wi-Fi audio playback on phone:** Direct streaming to your phone with seeking and lockscreen/Bluetooth controls, plus Stream cover support and Queue thumbnails.
- **Better sync:** Automatic lyrics refresh on track changes and new remote commands (play, pause, shuffle, repeat).

### Playlist & Album Import (Public Links and CSV)
- **Built-in importer:** Import public playlists and albums via link or `.csv` files (supporting common exports), with **Hybrid (Local + Stream)**, **Local only**, and **Stream only** modes, progress bar, cancellation, and unmatched-track reporting.
- **Quick entry points:** Available from the sidebar menu and by pasting links directly into global search (`Ctrl+K`).

### Stream Cache and Live Auto-Mix
- **On-demand local cache:** Preserves instant streaming startup for normal listening while caching complete verified tracks when needed for exact DSP analysis and live Auto-Mix transitions on Stream tracks.
- **Tempo, key & duration sync:** Automatic re-analysis of incomplete legacy analyses and exact alignment between decoded duration and Mix Editor waveforms.

### General Stability & Performance
- Timing and cleanup fixes across streaming, model downloads, remote control, Discord, audio, lyrics, and Mix Mode.
- Improved responsiveness and lower memory usage across large track lists, Stream views, artwork, and spectrum visualizer.

---

## [v1.2.8] - Global Stream DeckMix Mode, Hybrid Playlists, Stems, and Discord RPC v2

*(Internal build based on `v1.2.7`.)*

### Stream DeckMix & Hybrid Playlists
- **Global `Local | Stream` switch:** Seamless switching between local library and streaming without interrupting playback, with unified Home, single Search (`Ctrl+K`), album/artist detail views, and square artwork without black bars.
- **Hybrid playlists:** Add Stream tracks to playlists and Liked Songs, with progressive background matching for local libraries and `(local)`, `(stream)`, or `(stream & local)` source labels.

### Stems, Smart Set Order, Loops, and Sampler
- **AI 2-Stem Separation:** Separates **Instrumental (Base)** and **Vocals** with persistent cache, independent per-deck gains, and curve editing in the Mix Editor.
- **Smart Set Order:** Automatic playlist reordering by Camelot harmonic compatibility, BPM proximity, and energy flow.
- **Quantized loops, Beatjump & sampler:** Beat-quantized loops, quick Beatjump, and keyboard beat sampler (`0`–`9`).

### Discord Rich Presence v2, Safe Offline Mode, and Desktop
- **Improved Discord presence:** Displays the active track under your profile with automatically fetched online album artwork and protection against excessive updates during rapid skips.
- **Offline detection:** Clear offline notices and clean fallback to local mode without spamming errors or getting stuck loading.
- **Native drag & drop:** Direct import of folders and standalone audio files into the window.

---

## [v1.2.7] - Dynamic Accent, Categorized Settings, Smooth Scrolling, and Adaptive Auto-Mix

*(Internal build based on `v1.2.5`.)*

- **Dynamic accent color:** 4 modes (classic, custom, Windows system accent, and active cover color) synced with the logo and mini player.
- **Categorized Settings:** Organized hub with profile card, clear categories, cross-category search, and scroll reset on navigation.
- **Adaptive Auto-Mix:** Intelligent generation of volume, EQ, filter, and FX curves tailored to each track pair, with 4 creative variations on repeated `Auto` clicks.
- **60 FPS virtualized scrolling & graphics stability:** Smooth scrolling for large playlists and libraries plus improved memory stability on Windows.

---

## [v1.2.5] - Mix Mode Upgrades, Built-In Dialogs, JSON Playlists, and Search

*(Internal build based on `v1.2.3`.)*

- **Mix Mode audio upgrades:** More natural transitions when changing tempo or pitch, gradual post-mix BPM stabilization, up to 3 optimal mix points selector, and live preview resync while editing controls.
- **Integrated dialogs & context menus:** Native DeckMix-styled confirmations (replacing generic browser alerts) and unified right-click menus across the app.
- **Playlist JSON export/import:** Preserves tracks and associated Mix transitions with automatic local library matching.
- **Improved search:** Independent per-list filter, automatic clear when leaving Search, and history of the last 3 recent searches.

---

## [v1.2.3] - Maintenance, Fixes, and Internal Optimization

*(Based on `v1.2.1`.)*

- Seeking and sync fixes in Mix Mode and CUE pre-listening, especially for long or variable-bitrate files.
- Reliability improvements for lossless `.m4a` handling, backups, duplicate detection, and overall UI stability.
- Lower CPU and memory usage through rendering optimizations and bounded caches.
- Complete English/Spanish translation parity and visual brand polish.

---

## [v1.2.1] - Configurable Master EQ, Stereo Balance, Welcome Wizard, and Lossless `.m4a`

*(Includes Mix Mode upgrades from `v1.1.1`.)*

- **5 / 10 / 15-band Master graphic EQ & Q factor:** Band selector with smooth resampling, automatic legacy profile migration, and true bypass.
- **L/R stereo balance:** Left/right control (`-100%` to `+100%`) with quick center reset and true bypass alongside Mono mode.
- **4-step welcome wizard:** First-run setup for language, folder, preferences, and Mix Mode summary (reopenable from **About DeckMix**).
- **Optional Developer Mode:** Non-blocking diagnostic notices with expandable details and quick copy (disabled by default).
- **Automatic lossless `.m4a` playback (FLAC / ALAC):** Transparent support with optional FFmpeg and bounded local cache.
- **Security verification:** public [VirusTotal scan report (`0/62` detections)](https://www.virustotal.com/gui/file/01aa54de6b620d2fc391ff787f93e81fe0cbab965b26c25d3f0110f41783b3e1) (`SHA-256`: `01AA54DE6B620D2FC391FF787F93E81FE0CBAB965B26C25D3F0110F41783B3E1`).

---

## [v1.1.1] - Mix Mode Update

*(Internal build included in `v1.2.1`.)*

- **Unobstructed canvas & bottom toolbar:** Relocated controls away from the center of the waveforms.
- **Zoom & horizontal panning with minimap:** Draggable scrollbar, **Hand mode (`H`)**, wheel/trackpad scrolling, and cursor-anchored zoom.
- **"Move mix" mode (`W`, `[` / `]`):** Shifts both tracks together while keeping curves locked to the music.
- **Live CUE playhead, editor shortcuts & smart CUE volume:** Shortcuts `1`–`6`, `Space` / double-tap restart (configurable), `?` shortcut sheet, smooth fades, and dual volume slider when CUE uses a separate output device.
- **Fixes:** Exact curve paths while zoomed, tight seeking sync, seamless transition handovers, and correct playlist progression.

---

## [v1.0.1] - Day-One Portable Patch

*(Included in the published `v1.0.0` GitHub release.)*

- Fixes for file pickers, reliable tray icon loading, fast mini player reopening, and visual polish in the lyrics view.

---

## [v1.0.0] - First Windows Desktop Release

- **Portable desktop app with self-contained storage:** Visible `DeckMix-Data` folder next to the executable without writing to `%APPDATA%`.
- **Instant local playback optimized for 4 GB RAM:** Low memory usage with deferred/cancelable DSP analysis while skipping tracks.
- **Windows integration:** Dark title bar, multi-monitor window memory, `F11`, system tray, taskbar buttons, taskbar progress, Jump List, global shortcuts, sleep prevention, launch at startup, and `"Open with DeckMix"` file associations.
- **Floating Mini Player:** Frameless always-on-top window in 3 adaptive sizes with dynamic cover tint, interactive queue, and volume control.
- **Advanced audio & extras:** Offline mix export to WAV, MP3, and FLAC (optional FFmpeg), direct on-disk tag editor, primary output and CUE pre-listening selector, MIDI DJ controllers with MIDI Learn, PIN-protected Wi-Fi Remote Control, and Discord Rich Presence.
- **Bilingual EN/ES interface:** Complete translations and searchable Settings in both languages.

---

## [v0.9.0-beta] - Performance, Utilities, Fullscreen, and Bilingual EN/ES

- Parallel DSP analysis optimizations and better memory handling for 4 GB RAM PCs.
- Unified expanded stage and fullscreen views with a live spectrum visualizer.
- Resizable floating Mini Player in 3 adaptive modes.
- Portable JSON backup/restore, duplicate detector, visual zoom (`70%`–`130%`), last paused session restore, and bilingual English/Spanish support.

---

## [v0.8.0-beta] - Synced Lyrics, Local Profile, and Auto Playlists

- Synced lyrics with local `.lrc` support, online lookup, manual timing offset, and version picker.
- Editable local profile with **Wrapped** stats, automatic **Deck Mixes**, Song Radio, smart Autoplay, and play-based auto-updating playlists.
- Configurable crossfade (`0`–`12 s`), Master EQ, Mono mode, Auto-Gain LUFS, Sleep Timer, and smooth micro-fades.

---

## [v0.7.0-beta] - Advanced Audio Engine & Algorithmic Transitions

- **Key Lock / Master Tempo** and harmonic **Key Shift** (`-4` to `+4` semitones).
- Offline mix export to `.wav`.
- Independent per-list Mix Mode toggle and smart transition point selection with `Wave`, `Melt`, and `Slam` presets.

---

## [v0.6.0-beta] - FX, Phrases, and RGB Waveforms

- Direct node editing on both waveforms for Volume, EQ, Filter, and FX.
- BPM-synced **Echo Out** and **Reverb Wash** effects.
- Automatic loudness detection (Auto-Gain), musical phrases (`IN`, `DROP`, `OUT`), zoomable RGB waveforms, Hot Cues (`C1`–`C4`), and Master level meter.

---

## [v0.5.0-beta] - Interactive Queue and Unified Navigation

- Interactive play queue, favorites (`Liked Songs`), pinned playlists, and recent history.
- Unified search (`Ctrl+K` / `/`), Home carousels, collapsible sidebar, Album and Artist views, and harmonic smart reordering.

---

## [v0.4.0-beta] - Desktop Redesign & Mix Mode UI

- New dark desktop layout with resizable side panels.
- Local folder linking without copying files and transition editing panel with Volume, EQ, and Filter curves.

---

## [v0.3.0-beta] - Manual Mix Mode

- Visual dual-waveform editor with beat/bar grid, curve editing, classic presets, automatic beatmatching, and transition saving/export.

---

## [v0.2.0-alpha] - Musical Analysis & Library Navigation

- Artist and Album browsing with BPM and Camelot key sorting.
- Background analysis (waveforms, BPM, key) with protected manual edits.

---

## [v0.1.0-alpha] - Initial Local Player

- Local folder and file loading (`MP3`, `WAV`, `FLAC`, `OGG`).
- Metadata and cover indexing, playlists with manual reordering, dual-deck engine, and initial dark UI.
