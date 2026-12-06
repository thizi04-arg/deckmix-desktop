[Leer en español](./CHANGELOG.es.md)

# Changelog (DeckMix Player)

Chronological record of versions and improvements implemented in DeckMix Player, ordered from newest to oldest.

## [v1.3.1] - Portable Stream Fix, Rate-Limit-Free Update Checker, and Built-In Official Discord RPC App ID

*(Hotfix release built on `v1.3.0`. Portable build: `DeckMix-Player-Portable-1.3.1-x64.exe`, `SHA-256`: `354583D97D3DF1ACDB88F42F1C544D9B82D850F19A448971D1543C32FED0A1DD`.)*

### Bug Fixes & Out-of-the-Box Improvements
- **Fixed Stream DeckMix loading in packaged portable builds (`electron/main/fsUtils.ts`, `electron/main/ytMusicService.ts`):**
  - Replaced cwd-dependent `new Function('return import("youtubei.js")')` with `importFromMain('youtubei.js')`, resolving `youtubei.js` directly from `app.asar/node_modules` via `createRequire` (with `pathToFileURL` absolute ESM fallback), fixing false connection errors when launching the portable `.exe` from outside the development directory.
- **Fixed `GitHub HTTP 403` rate-limit errors on update checks (`electron/main/updater.ts`):**
  - Switched portable/unpacked update detection to read the official `HEAD https://github.com/thizi04-arg/deckmix-desktop/releases/latest` redirect (`Location: /releases/tag/<tag>`) via `node:https` without consuming `api.github.com` unauthenticated IP quota, keeping the REST API as secondary fallback with a clear localized message on `403`/`429`.
- **Official Discord Rich Presence Client ID out of the box (`electron/main/discordRpc.ts`, `src/i18n/locales/{en,es}/settings.ts`):**
  - Embedded DeckMix Player's official Discord Application ID (`1574576319344156823`) as default whenever the custom Client ID field is empty, so Discord Rich Presence works immediately upon toggling it on while still allowing users to override it with a custom ID in **Settings**.
- **Portable executable security verification (`DeckMix-Player-Portable-1.3.1-x64.exe`):** public [VirusTotal scan report (`0/64` detections)](https://www.virustotal.com/gui/file/354583d97d3df1acdb88f42f1c544d9b82d850f19a448971d1543c32fed0a1dd) (`SHA-256`: `354583D97D3DF1ACDB88F42F1C544D9B82D850F19A448971D1543C32FED0A1DD`).

---

## [v1.3.0] - DeckMix Remote Phase 1 (Redesigned Mobile UI & Wi-Fi Audio), Spotify Link & CSV Import, Verified Stream Disk Cache, Startup Mode, and Stability Pass

*(Includes all features, optimizations, and fixes from internal builds `v1.2.3`, `v1.2.5`, `v1.2.7`, and `v1.2.8`. Portable build: `DeckMix-Player-Portable-1.3.0-x64.exe`, `SHA-256`: `3A4465F0C4A7EF1EE8AF7E3FC9B04FB1ACBFD6D9A50359658CC2E543B597E60A`.)*

### Startup Mode Preference, Mini Player Fixes, and PlayerBar Cleanup
- **Configurable startup mode (`Local` / `Stream`) (`src/state/usePlayer.tsx`, `src/components/SettingsView.tsx`, `src/i18n/locales/{en,es}/settings.ts`):**
  - Added a **Startup mode** selector under **Settings -> Library & Files** (also searchable in Settings) so users can choose whether DeckMix always launches in **Local** or **Stream** mode, persisted synchronously via `deckmix:startupAppMode_v1`.
- **Native Mini Player bug fixes (`electron/main/miniPlayerWindow.ts`, `src/vite-env.d.ts`, `src/components/MiniPlayerButton.tsx`, `src/components/NativeMiniPlayer.tsx`, `src/components/MiniPlayerSurface.tsx`):**
  - Fixed missing artwork on Stream and hybrid local-to-stream tracks by sending remote Stream cover URLs directly, adding `fallbackCoverUrl` failover when local covers fail to load, and setting `referrerPolicy="no-referrer"` on Mini Player `<img>` elements.
  - Fixed medium/large hover controls getting stuck visible after moving the cursor away by replacing sticky `:hover` / `focus-within` rules with explicit `coverHovered` state cleared on `mouseleave` / `blur` plus `has-[:focus-visible]` for keyboard navigation.
  - Updated the compact/small Mini Player layout to hide the Settings button and always keep the Previous (`SkipBack`) button visible.
- **PlayerBar contextual menu and right sidebar toggle (`src/components/PlayerBar.tsx`, `src/i18n/locales/{en,es}/playback.ts`):**
  - Moved Quantized Loops, Stems, and Sleep Timer out of the main playback bar into a single vertical 3-dot (`MoreVertical`) contextual menu with dedicated sub-views.
  - Hid the right sidebar toggle button while the sidebar is open, showing it only when the sidebar is collapsed.
- **Update notifier repository fix (`electron/main/updater.ts`, `electron-builder.yml`):**
  - Pointed GitHub Releases update checks and publish metadata to `thizi04-arg/deckmix-desktop` and enabled GitHub API update notifications (open release page) for both Portable `.exe` and unpacked builds without `app-update.yml`.
- **Lean `app.asar` packaging optimization (`package.json`, `package-lock.json`):**
  - Moved renderer-only packages already bundled by Vite into `out/renderer/` (`onnxruntime-web`, `lucide-react`, `react`, `react-dom`, `@dnd-kit/*`, `idb`) from `dependencies` to `devDependencies`, keeping only Electron `main` runtime dependencies (`electron-updater`, `music-metadata`, `youtubei.js`). Reduced `app.asar` from `183.63 MB` to `41.53 MB` (`-77.4 %`) and `DeckMix-Player-Portable-1.3.0-x64.exe` from `120.97 MB` to `108.91 MB` with zero feature loss.
- **Portable executable security verification (`DeckMix-Player-Portable-1.3.0-x64.exe`):** public [VirusTotal scan report (`0/63` detections)](https://www.virustotal.com/gui/file/3a4465f0c4a7ef1ee8af7e3fc9b04fb1acbfd6d9a50359658cc2e543b597e60a) (`SHA-256`: `3A4465F0C4A7EF1EE8AF7E3FC9B04FB1ACBFD6D9A50359658CC2E543B597E60A`).

### DeckMix Remote Phase 1 (Mobile UI Redesign & Wi-Fi Audio Playback)
- **Modular mobile frontend (`remote.html`, `src/remote/*`, `electron.vite.config.ts`):**
  - Rebuilt DeckMix Remote as a standalone React entry (`remote.html`) with dynamic cover-extracted background gradients (`remoteColor.ts`), clean SVG controls (`remoteIcons.tsx`), synced inline lyric line, sticky compact scroll header, expandable full-screen synced lyrics view with tap-to-seek, bottom sheets for **Queue** (shuffle, repeat, sleep timer), **Connect**, and **Track Menu** (`...`).
  - Added dual Play/Pause button styling: brushed metallic disc with `#1DB954` ring when controlling PC playback in Mix Mode, and solid white circle for standard PC mode or phone playback.
  - Added quick volume popover button in the bottom bar alongside the volume control inside the Connect sheet.
- **Backend Wi-Fi streaming, lyrics & remote artwork (`electron/main/remoteControlServer.ts`, `electron/main/index.ts`, `electron/preload/index.ts`, `src/vite-env.d.ts`, `src/state/usePlayer.tsx`, `src/storage/db.ts`):**
  - Fixed missing artwork in Stream mode by supporting allowlisted HTTPS remote cover proxying (`/api/cover?url=...`) with LRU cache, plus local cover thumbnails in the Queue sheet.
  - Added `GET /api/audio` with HTTP `Range` (`206 Partial Content`) for both local files and `yt:*` Stream tracks, enabling direct **This phone** playback with Media Session API lockscreen/Bluetooth controls via Connect switching.
  - Added `GET /api/lyrics` and `deckmix:remote-push-lyrics`, plus `play`, `pause`, `toggle-shuffle`, and `cycle-repeat` commands.
  - Fixed lyrics not refreshing on track change (`lyricsRevision` + automatic LRCLIB lookup), added hybrid `localToStreamMap` audio/cover fallback, and added the active **Playlist** card below **Up next** (`GET /api/playlist`).

### Bug Fixes, Performance Optimization, and Code Deduplication
- **Electron Main Process (`electron/main/fsUtils.ts`, `stemsStore.ts`, `streamAudioProxy.ts`, `ytMusicService.ts`, `remoteControlServer.ts`, `discordRpc.ts`, `updater.ts`, `libraryBridge.ts`, `mediaTools.ts`, `userDataStore.ts`, `desktopIntegration.ts`, `miniPlayerWindow.ts`, `index.ts`):**
  - Fixed atomic file writes masking errors (`atomicWriteTextSync`), socket/stream/listener teardown leaks in `stemsStore` (`downloadFileWithRedirects`, `inFlightModelDownload`, paired LRU cache pruning) and `streamAudioProxy` (`proxyUpstream`, HTTP 200 continuation overwrite, startup cancel guard), in-flight `forceRefresh` race conditions in `ytMusicService`, read timeouts and SSE client eviction in `remoteControlServer`, `AbortController` timeouts in `updater`, async body cancellation in the external playlist importer, `isDestroyed()` guards on `BrowserWindow`/`webContents`, and IPC/storage error logging.
  - Consolidated shared filesystem, network, LRU, byte-range, and safe dialog helpers into `fsUtils.ts`; switched IPC file pickers to async `fs.promises`, added `inFlightFfmpegDetect` deduplication, and bound search/external-file maps while keeping full V8 bytecode `.cjsc` compatibility.
- **Audio Engine, DSP, Stems, and Mix Logic (`src/audio/*`, `src/analysis/*`, `src/mix/*`, `src/stems/*`):**
  - Fixed `stopMixPreview` async token races and stem switch fade gaps in `AudioEngine`, dual-stem `vocalSourceNode` rate resets and loop-wrap edges in `Deck`, `postMixRampSecB` clamping and `NaN` guards in `offlineMixRenderer` and `dsp`, `findTopOptimalMixPoints` cache key invalidation in `mixMath`, `enqueueJob` flag preservation in `analysisQueue`, ONNX tensor disposal and `stemWorker` error recovery in `stemService`/`stemWorker`, and dev diagnostics via `reportDevError`.
  - Consolidated shared curve/beat/reverb helpers across `mixMath`, `masterEq`, `presets`, `adaptiveMix`, `AudioEngine`, `Deck`, and `offlineMixRenderer`; cached STFT/iSTFT scratch buffers and `smartOrder` RGB means/arrays; kept `public/worklets/pitchShifterProcessor.js`, `lowMemoryDevice` rules, and Auto-Mix buffer protections untouched.
- **Global State, Storage, Lyrics, and Utilities (`src/state/*`, `src/storage/*`, `src/lyrics/*`, `src/utils/*`):**
  - Fixed startup `savedStreamTracks` race condition before `prefsLoaded`, protected `yt:*` and `ext:*` tracks from local-folder cleanup and duration overwrite, eliminated in-place mutation of memoized `Map` refs (`upsertTrackMapsInRefs` / `removeTrackIdsFromMapsInRefs`), guarded stale async stream errors via `playbackRequestEpochRef`, added strict Auto-Mix `useEffect` cancellation and `syncBridgeFolder` coalescing, fixed 10s timeout error reporting in `lrclibClient`/`useTrackLyrics`, and cleaned `playlistJson`/`coverColor` resource handling.
  - Reduced unnecessary `Set`/`Map`/shortcut-object allocations in `usePlayer.tsx` and `useKeyboardShortcuts.ts`, and consolidated shared color, audio fetch, backup sanitization, Blob conversion, and IndexedDB analysis update helpers.
- **UI Components & Render Performance (`src/App.tsx`, `src/components/*.tsx`):**
  - Fixed `requestAnimationFrame` background polling (`visibilitychange`) and pointer drag cleanup in `MasterMeter` and `WaveformCanvas`, CUE preview and stem separation races in `MixTransitionPanel`, passive `wheel` volume listeners in `PlayerBar`, ObjectURL revocation in `EditAnalysisModal`, unmounted accent CSS flush in `SettingsView`, and modal busy/Escape guards while preserving every visual effect, blur, dynamic color, spectrum visualizer, and unified scroll (`relative z-0 isolate`) in `TrackList`.
  - Extracted reusable `HorizontalShelf.tsx`, `SeekSlider.tsx`, and `componentHelpers.tsx`, memoized `StreamHomeSection` / `StreamDetailView` / `PlaylistCover` / spectrum RGB lookups, and decoupled heavy list/preview effects from unrelated `analysesById` updates.

### Spotify Playlist & Album Import (Public Links + CSV)
- **Public Spotify link & CSV importer (`electron/main/spotifyImporter.ts`, `src/utils/spotifyImport.ts`, `src/components/SpotifyImportModal.tsx`, `electron/main/index.ts`, `electron/preload/index.ts`):**
  - Added public Spotify playlist/album metadata extraction in Electron `main` from share links (including `spotify.link` / `spoti.fi` shortlink resolution and offline cover caching), plus a native `.csv` picker/dropzone supporting Exportify, TuneMyMusic, Soundiiz, and generic CSV exports (`;` or `,` delimiters, RFC-4180 quotes, `ms` / `mm:ss` durations).
  - Added selectable **Hybrid (Local + Stream)**, **Local only**, and **Stream only** matching modes with real-time progress, cancellation, and unmatched-track reporting.
- **Entry points (`src/components/Sidebar.tsx`, `src/components/TopBar.tsx`, `src/components/SearchView.tsx`, `src/App.tsx`):**
  - Added **"Import from Spotify..."** to the Sidebar playlist creation menus and automatic Spotify link detection when pasting links directly into the global search bar (`Ctrl+K`).

### Verified Stream Disk Cache, DSP Tempo/Key Sync, and Live Auto-Mix for Stream
- **Audio-only chunked disk cache for Stream DSP & Mix (`electron/main/ytMusicService.ts`, `electron/main/streamAudioProxy.ts`, `electron/main/mediaTools.ts`, `electron/main/index.ts`):**
  - Preserved instant streaming startup for normal `<audio>` playback when a track is not cached yet, while serving full verified downloads on demand (`?full=1`) into `userData/cache/stream-audio/`.
  - Prioritized audio-only adaptive streams (`audio/mp4` / `audio/webm`) downloaded in `1.5 MB` `Range` chunks with strict byte-length verification (`bytesWritten === totalBytes`), atomic `.tmp` + `rename` writes, single-flight deduplication per `videoId`, LRU eviction (`25` tracks / `180 MB`), and clean shutdown abort + FFmpeg/temp cleanup on `before-quit`. Added fallback progressive `itag 18` + FFmpeg stream copy audio extraction (`-vn -c:a copy`).
- **Unified Stream DSP decoding, duration sync, and live Auto-Mix (`src/utils/audioSource.ts`, `src/types/music.ts`, `src/analysis/analysisQueue.ts`, `src/audio/AudioEngine.ts`, `src/state/usePlayer.tsx`, `src/components/MixTransitionPanel.tsx`):**
  - Validated `Content-Length` integrity on `readAudioSourceBuffer` and routed Stream DSP analysis through `AudioEngine.decodeTrackAudio` on the main `AudioContext` so analyzed waveform, BPM, key, and beatgrid match Mix Editor preview and playback sample-for-sample.
  - Added `STREAM_ANALYSIS_VERSION = 3` so previously cached truncated Stream (`yt:*`) analyses automatically re-run on demand, updated `syncTrackDuration` to sync `streamTracksById` with exact decoded durations, auto-triggered missing DSP analysis when opening the Mix Editor, and enabled live sample-accurate `AudioBuffer` Auto-Mix transitions involving Stream tracks.

---

## [v1.2.8] - Global Stream DeckMix Mode, Hybrid Playlists, ONNX Stems, Smart Set Order, Quantized Loops/Sampler, and Discord RPC v2

*(Internal development build based on `v1.2.7`; not yet packaged as a public `.exe` release.)*

### Stream DeckMix, Global `Local | Stream` Switch, and Hybrid Playlists
- **Integrated Electron streaming backend (`electron/main/ytMusicService.ts`, `electron/main/streamAudioProxy.ts`, `electron/main/index.ts`, `electron/preload/index.ts`, `src/audio/AudioEngine.ts`, `src/audio/cuePlayer.ts`):**
  - Integrated `youtubei.js` over Chromium's `net.fetch` instead of Undici (preventing `UND_ERR_HEADERS_OVERFLOW`), isolated `node:vm` evaluator for URL deciphering, and progressive format selection with full `Range` seeking support.
  - Loopback HTTP audio proxy (`127.0.0.1`) secured with a per-session token, full CORS headers (`Access-Control-Allow-Origin: *`), `User-Agent`/`Origin`/`Referer` forwarding, automatic refresh on `403`/`410`, and seamless Web Audio API graph compatibility (EQ, crossfade, and Mix Mode).
- **Global `Local | Stream` switch, unified Home, and single Search (`TopBar.tsx`, `HomeView.tsx`, `StreamHomeSection.tsx`, `StreamDetailView.tsx`, `SearchView.tsx`, `NowPlayingPanel.tsx`, `NowPlayingStageView.tsx`, `src/types/music.ts`, `src/i18n/`):**
  - Added a `Local | Stream` switch to the right of the unified search bar (`Ctrl+K`) in `TopBar` (always booting into `Local` mode), with mode-aware placeholder/results and unified **Stream DeckMix** branding.
  - Home keeps the 4 standard filter pills (`All`, `Music`, `Albums`, `Artists`) across both modes, backed by local Stream play history, recommendations, dedicated Stream album/artist detail views, and clean square artwork normalization without 4:3 black bars (`referrerPolicy="no-referrer"`).
- **Context conversion and hybrid playlists (`usePlayer.tsx`, `streamMatching.ts`, `streamContextMenu.tsx`, `Sidebar.tsx`, `TrackList.tsx`):**
  - Switching between `Local` and `Stream` keeps playback and queues uninterrupted while converting the active context: Search re-runs the current query in the new mode, Albums/Artists resolve matching local/online entries, and local playlists automatically resolve progressively on Stream in the background (concurrency `2`, clean cancellation on navigation, and `localStorage` match cache).
  - Enabled **Add to playlist**, **New playlist...**, and **Liked Songs** for Stream tracks with persistent local track metadata/artwork and `(local)`, `(stream)`, or `(stream & local)` source tags next to each playlist name in the Sidebar.

### ONNX Stems, Smart Set Order, Quantized Loops, and Beat Sampler
- **2-stem separation Base + Vocals (`src/stems/stemService.ts`, `src/stems/stemWorker.ts`, `src/stems/mdxConfig.ts`, `src/stems/stft.ts`, `src/stems/fft.ts`, `electron/main/stemsStore.ts`, `Deck.ts`, `AudioEngine.ts`, `WaveformCanvas.tsx`, `MixTransitionPanel.tsx`):**
  - Off-thread `onnxruntime-web` Web Worker separation into **Instrumental (Base)** and **Vocals** with persistent disk caching, stem gain curve editing in `WaveformCanvas.tsx`, and persistent per-deck stem gains inside the Web Audio graph.
- **Smart Set Order (`src/mix/smartOrder.ts`, `src/components/SmartOrderModal.tsx`, `TrackList.tsx`, `usePlayer.tsx`):**
  - Automatic playlist reordering scored by Camelot harmonic compatibility, BPM proximity, and energy flow.
- **Quantized loops, Beatjump, and beat-synced keyboard sampler (`Deck.ts`, `AudioEngine.ts`, `PlayerBar.tsx`, `useKeyboardShortcuts.ts`):**
  - Added beat-quantized loops and Beatjump controls across decks and `PlayerBar`, and updated keyboard keys `0–9` in `useKeyboardShortcuts.ts` to jump on beat/bar boundaries for live track sampling.

### Discord Rich Presence v2 & Online Artwork
- **Enhanced status display and rate-limit protection (`electron/main/discordRpc.ts`, `electron/main/index.ts`):**
  - Enabled `status_display_type: 2` so the playing song appears directly beneath the user's Discord profile name, alongside fetched online album artwork instead of the generic fallback icon.
  - Improved metadata query cleanup (stripping bracketed tags and edition suffixes) with `artist + title` -> `artist + album` cascade lookup across iTunes and Deezer public search fallback.
  - Added track-change debounce (`450 ms`), artwork wait window (`700 ms`), throttled send queue (`1.5 s`), and incremental `trackEpoch` guards to stay accurate during rapid skips, plus Developer Mode error reporting (`discord-rpc`).

### 100 % Electron Desktop Architecture Migration (Phase 1)
- **Removed `localhost` web mode and duplicate HTTP bridge (`electron.vite.config.ts`, `package.json`, `index.html`):**
  - Removed `vite.config.ts`, `src/storage/libraryScanner.ts`, `public/manifest.webmanifest`, and Chrome `--app` launchers (`scripts/DeckMix.bat`, `scripts/launch-deckmix.vbs`, `scripts/run-deckmix.ps1`), unifying development and builds around Electron (`electron:dev` / `electron:build`) while keeping `scripts/DeckMix-Dev.bat`.
  - Removed all `fetch('/api/local-library/*')` fallbacks, `EventSource('/api/app-session/stream')`, `showDirectoryPicker` / `FileSystemDirectoryHandle` browser paths, and the Document Picture-in-Picture layer in `MiniPlayerButton.tsx` (retaining exclusively the native mini player window).
- **Native Electron Drag & Drop and audio file picker (`electron/preload/index.ts`, `electron/main/index.ts`, `src/storage/localBridge.ts`, `src/App.tsx`, `src/state/usePlayer.tsx`):**
  - Exposed `webUtils.getPathForFile` (`getPathForFile`), `deckmix:bridge-pick-files`, and `deckmix:bridge-resolve-dropped-paths` via `contextBridge` to handle dropped folders and individual audio files directly in `electron/main/libraryBridge.ts`.
  - Cleaned up `isElectron` / web-only branches across `usePlayer.tsx`, `stemService.ts`, `lrclibClient.ts`, `audioSource.ts`, `Deck.ts`, `cuePlayer.ts`, `AudioEngine.ts`, and UI views along with orphaned web-only i18n keys in 1:1 EN/ES parity.

### Offline Connectivity Detection & Graceful Fallbacks
- **Electron main & audio/lyrics guards (`electron/main/discordRpc.ts`, `electron/main/ytMusicService.ts`, `electron/main/streamAudioProxy.ts`, `electron/main/updater.ts`, `src/audio/Deck.ts`, `src/audio/AudioEngine.ts`, `src/lyrics/lrclibClient.ts`, `src/lyrics/useTrackLyrics.ts`):**
  - Added `net.isOnline()` checks and offline DNS/network error detection so Discord RPC artwork lookups (iTunes/Deezer) and LRCLIB remote lyric queries abort cleanly without spamming Developer Mode error toasts during offline local playback (still loading `.lrc` sidecar files and auto-recovering when connectivity returns).
  - Guarded Stream backend calls, local proxy (`503 Offline`), and `Deck.loadStream` (`15 s` timeout + error state reset) so Stream tracks fail fast with a clear offline banner instead of staying stuck in loading.
- **UI offline warnings (`TopBar.tsx`, `StreamHomeSection.tsx`, `SearchView.tsx`, `StreamDetailView.tsx`, `TrackList.tsx`, `usePlayer.tsx`):**
  - Added reactive online/offline state (`navigator.onLine` + `deckmix:desktop-is-online`) with clear offline banners in Stream views, an offline indicator on the `Stream` mode switch, and one-click recovery/Local switch actions.

---

## [v1.2.7] - Dynamic Accent Theme, Categorized Settings Hub, 60 FPS Virtualized Scrolling, and Procedural Auto-Mix

*(Internal development build based on `v1.2.5`; not yet packaged as a public `.exe` release.)*

### UI, Personalization, and Settings
- **Global dynamic accent color and adaptive logo (`src/utils/accentTheme.ts`, `src/utils/coverColor.ts`, `src/index.css`, `src/main.tsx`, `DeckMixLogo.tsx`, `electron/main/index.ts`, `electron/preload/index.ts`, `db.ts`, `backup.ts`, `usePlayer.tsx`, `SettingsView.tsx`, `MiniPlayerButton.tsx`, `NativeMiniPlayer.tsx`):**
  - Added **4 global accent modes** across the interface (`dm-accent` theme tokens): **DeckMix classic green**, **custom color** (native color picker with `140 ms` drag debounce), **Windows system accent** (via `systemPreferences.getAccentColor()` and live `accent-color-changed` events), and **dynamic album-cover accent** (`extractCoverUiAccentFromImageUrl`).
  - Synchronized `DeckMixLogo` background and adaptive stroke ink contrast (`--dm-logo-ink`) across the main shell and web/native mini players, with flicker-free boot initialization in `main.tsx`.
- **Categorized Settings hub (`SettingsView.tsx`, `src/i18n/locales/es/settings.ts`, `src/i18n/locales/en/settings.ts`):**
  - Reorganized Settings behind a clean category index topped by the profile card (button renamed from `Edit profile` to **`View profile`** / **`Ver perfil`**) with **6 desktop categories** (`Visuals & Language`, `Sound & Audio`, `Library & Folders`, `Backups & Data`, `Desktop & Remote`, `Advanced & About`; **5 on web**).
  - Kept cross-category live search, added top-of-page scroll reset on category/index navigation, and guarded `Escape` hub navigation against open confirmation dialogs or focused search inputs.

### Procedural Auto-Mix Engine
- **Adaptive per-pair curve synthesizer (`src/mix/adaptiveMix.ts`, `src/mix/mixMath.ts`, `src/mix/presets.ts`, `usePlayer.tsx`, `offlineMixRenderer.ts`, `MixTransitionPanel.tsx`, `src/i18n/`):**
  - Replaced static preset selection in Auto-Mix with a deterministic curve synthesizer (`synthesizeAdaptiveMixCurves`) that samples 17 points across the exact overlap window for spectral bands, energy trend, drops (`cueDropSec` or energy jumps), vocal presence/clash, BPM delta, and Camelot harmony.
  - Synthesizes bespoke **volume** curves (beat-quantized dynamic pivot and density compensation), **independent 3-band EQ** (audio-locked bass swap timing/depth, vocal mid-carving, and high-frequency de-cluttering), **per-deck filters** (HPF/LPF/Q), and **per-deck FX** (BPM-synced `echo` or `reverb`).
  - Unified across the transition editor, live Auto-Mix playback, and offline mix export, with **4 creative variations** on repeated `Auto` clicks (`Auto · 2/4..4/4`) and live re-synthesis when cycling `Point 1/3..3/3`.

### Performance and Stability
- **60 FPS virtualized scrolling in playlists and Local Library (`TrackList.tsx`, `TrackRow.tsx`):** windowed row virtualization for lists exceeding `40` tracks (`VIRTUAL_OVERSCAN = 10`) using `ResizeObserver` measurements, `requestAnimationFrame`-throttled scroll updates without forced layout reflows, preserved `@dnd-kit` active drag nodes, `decoding="async"`, `contain: layout style`, and bypassed hidden sticky blur.
- **Electron Windows GPU & memory stability (`electron/main/index.ts`):** added `disable-features=SkiaGraphite` and `disable-gpu-shader-disk-cache` on `win32` to prevent `DawnGraphiteCache` (`0x20`) file lock loops and GPU process crashes (`exit_code=34` / `error_code=18`) under memory pressure while keeping D3D11 hardware acceleration, alongside `safeSendToMainWindow`.

---

## [v1.2.5] - Mix Mode Upgrades (WSOLA & Auto-Mix), In-App Dialogs, Playlist JSON, Context Menus, and Search History

*(Internal development build based on `v1.2.3`; not yet packaged as a public `.exe` release.)*

### Audio Engine and Mix Mode
- **Stereo-coupled WSOLA Pitch Shifter (`public/worklets/pitchShifterProcessor.js`, `src/audio/offlineMixRenderer.ts`):** upgraded both the real-time AudioWorklet and offline WAV/FLAC/MP3 renderer from fixed overlap-add to stereo-coupled WSOLA with a smooth `~5.5 ms` bypass crossfade, reducing metallic/flanging artifacts on Key Lock and Key Shift.
- **Natural Auto-Mix timing and live preview resync (`src/mix/mixMath.ts`, `src/mix/presets.ts`, `src/audio/AudioEngine.ts`, `src/components/MixTransitionPanel.tsx`):**
  - Enabled `tempoRampMode: 'post-mix'` by default in automatic presets so Track B smoothly returns to its native BPM after the crossover instead of mid-blend, using proportional `postMixRampSecB` (`3.5–10 s`) and dynamic preview post-roll.
  - Raised the `autoKeyLock` threshold to `3.5 %` and added dynamic auto duration selection (`4` vs `8` bars via `selectOptimalAutoBars`).
  - Added a rotating selector of up to **3 optimal mix points** (`findTopOptimalMixPoints` + `"Point X/3"` button) and live preview resync (`scheduleLivePreviewResync`) when tweaking controls in the Mix panel.
- **Removed experimental Mid/Side Vocal/Stems stage (`MixTransitionPanel.tsx`, `Deck.ts`, `offlineMixRenderer.ts`, `types/mix.ts`, `mixStorage.ts`, `src/i18n/`):** removed the Mid/Side vocal/instrumental attenuator to avoid phase/tonal degradation and pave the way for dedicated stem separation later.

### In-App Dialogs, Playlist JSON, and Right-Click Context Menus
- **DeckMix-styled confirmation modals (`src/utils/confirmDialog.ts`, `src/components/ConfirmDialogHost.tsx`, `App.tsx`, `MixTransitionPanel.tsx`, `EditAnalysisModal.tsx`, `LinkFolderModal.tsx`, `SettingsView.tsx`, `usePlayer.tsx`):** replaced all **18 `window.confirm(...)` prompts** with a native-looking in-app confirmation modal featuring `default` / `warning` / `danger` variants, capture-phase shortcut isolation, keyboard navigation, and safe initial focus on Cancel (while preserving native file pickers).
- **Playlist JSON export and import (`src/storage/playlistJson.ts`, `usePlayer.tsx`, `TrackList.tsx`, `Sidebar.tsx`, `HomeView.tsx`):** added an **Export JSON** button on every playlist and **Import playlist (JSON)** inside the `+ Create` menu (left- or right-click), automatically matching tracks against the local library and restoring associated Mix transitions.
- **Expanded global right-click context menus (`src/utils/contextMenu.ts`, `src/components/ContextMenuHost.tsx`, `App.tsx`, `Sidebar.tsx`, `CatalogGrid.tsx`, `TrackList.tsx`, `HomeView.tsx`, `PlayerBar.tsx`, `NowPlayingPanel.tsx`):** unified viewport-clamped context menus extended across playlists, folders, Home cards, artists, albums, track rows, PlayerBar, and NowPlayingPanel.

### Non-Persistent Search, Recent History, and i18n
- **Decoupled local list filtering (`TrackList.tsx`):** isolated per-view list filtering (`listSearchQuery`, automatically reset on view change) from global `searchQuery`, fixing the bug where an active global search carried over into playlists, Liked Songs, Local Library, Albums, or Artists and hid newly added songs.
- **Auto-clear on Search exit and 3-item recent search history (`usePlayer.tsx`, `TopBar.tsx`, `SearchView.tsx`):** leaving `search` view automatically clears `searchQuery` while saving committed queries (`>= 2` chars, `Enter` in `TopBar`, or result interactions in `SearchView`) into a persisted **3-item history** (`deckmix:recentSearches` in `localStorage`) with clickable chips, per-item remove (`X`), and `Clear` button, plus `Escape` handling in the top search bar.
- **1:1 ES/EN i18n parity (`src/i18n/locales/en/`, `src/i18n/locales/es/`):** added and verified mirrored English and Spanish translations for all new dialog, playlist JSON, context menu, and search history strings.

---

## [v1.2.3] - Maintenance Pass: Bug Fixes, Deduplication, and Internal Optimization

*(Built on top of `v1.2.1`, keeping web `localhost` mode, Electron desktop mode, V8 `.cjsc` bytecode compatibility, and all visual/graphic elements intact.)*

### Bug Fixes and Race-Condition Hardening
- **Electron main process, `.m4a` lossless cache, and bytecode compatibility (`electron/main/index.ts`, `electron/main/mediaTools.ts`, `electron/main/libraryBridge.ts`, `electron/main/updater.ts`, `electron/main/userDataStore.ts`, `electron/main/discordRpc.ts`, `electron/main/remoteControlServer.ts`):**
  - Removed the remaining fallback `import()` calls in `libraryBridge.ts` and `updater.ts` in favor of `requireFromMain` (`createRequire`) for strict V8 bytecode (`.cjsc`) compatibility.
  - Preserved original `cfg.folderPaths` indices in `bridge-scan` when rebuilding watchers/cache (avoiding `f:N/` prefix shifts and `403` errors when one linked folder is offline), ensured `createAbortableWebStream` cleans listeners on `close`, separated DSP child-process tracking (`activeDspFfmpegChildren`) for `media-kill-ffmpeg`, forced cache refresh when detecting/picking FFmpeg, and fixed `userDataStore.ts` `flushAllSync()` so `dirty` flags only clear after successful writes.
  - Hardened `.m4a` lossless handling (`mediaTools.ts`, `AudioEngine.ts`) with `error` listeners on `stdout`/`stderr`, `isKnownLossyM4aCodec` to avoid false rejections on ambiguous MP4 containers, safe byte-accounting in `pruneM4aLosslessCache`, `finalPath` race handling, lighter duration-only metadata reads (`readElectronAudioDuration`) for FFmpeg DSP decoding, automatic `.flac` cache invalidation/re-remux on LRU disk eviction, and error banner propagation.
  - Added `try/catch` error handling in `remoteControlServer.ts` `handleRequest` and reset `lastSentSignature` in `discordRpc.ts` when closing/reconnecting the pipe.
- **Audio Engine, Mix Mode, CUE, and State (`src/audio/Deck.ts`, `src/audio/AudioEngine.ts`, `src/audio/cuePlayer.ts`, `src/audio/offlineMixRenderer.ts`, `src/analysis/analysisQueue.ts`, `src/storage/db.ts`, `src/storage/backup.ts`, `src/state/usePlayer.tsx`, `src/state/useKeyboardShortcuts.ts`):**
  - Fixed Web Audio scheduling and transition edge cases: anchored `endCtx` values on flat curves/Q/Echo/Reverb/Mid-Side resets, cleaned residual FX/Mid-Side state, cleared `scheduledStopTimerId`/`playbackRate` on streaming `seek()`, added `cancelScheduledStopAndRate()` when aborting crossovers, smoothed bypass-to-active transitions in Master EQ and Stereo Balance (plus `balanceNode` cleanup in `dispose()`), fixed late-catch `posAAtStart` and `startOffsetSec` guards, and propagated `autoGainLevel` across Auto-Mix, Mix Preview, and VBR seek promotion.
  - Hardened Track B beat-sync recovery when seeking in Mix mode (`Deck.ts`, `AudioEngine.ts`): waits for `<audio>` seek settling (`seekSettling`/`'seeked'`) before re-evaluating crossovers, warms up both A/B buffers eagerly including on `<= 4 GB` RAM devices (sequential A->B decoding, removing the `lowMemoryDevice` blocker in `preloadNext`, and retaining armed Mix buffers up to `160 MB` PCM / `85 MB` file for tracks up to `7 min`), protects the armed pair from LRU buffer eviction, performs deferred VBR-free buffer promotion once Track A finishes decoding (holding trigger in `tickScheduler()` until ready), aligns `startCtx`/`getRemainingWallSecTo()` with pending `startDelaySec`, ducks overlapping fading sources on re-trigger, and clears rate state on paused seeks.
  - Fixed `cuePlayer.ts` sequential `setSinkId` race guards, `seek()` before `readyState >= 1`, and anti-race token resolution for `.m4a` lossless CUE playback (`startCuePreview`); fixed incoming beatmatch wall-time compensation in `renderPlaylistMixToWavBlob`, batch cancel accounting in `analysisQueue.ts`, in-flight hydration awaits in `deleteTracksByIds`, `hotCues` index validation in `backup.ts`, preservation of `midiMappings` in backups, live `relativePath` priority when writing disk metadata, and added `clearErrorMessage()` so `dismissStatusBanner()` clears `engineState.errorMessage`.
- **UI Components and Utilities (`WaveformCanvas.tsx`, `MixTransitionPanel.tsx`, `SettingsView.tsx`, `OnboardingModal.tsx`, `DevErrorToasts.tsx`, `NativeMiniPlayer.tsx`, `MiniPlayerButton.tsx`, `LyricsView.tsx`, `TrackList.tsx`, `TrackRow.tsx`, `PlayerBar.tsx`, `App.tsx`, `src/utils/`):**
  - Fixed Mix editor edge cases in `WaveformCanvas.tsx` (neighbor-bounded interior nodes, `tab`-scoped `pendingNodeCommitRef` cleanup, ignoring `pointercancel` click-seeks, keyboard support on the pan slider) and `MixTransitionPanel.tsx` (`previewSeqRef`/`mountedRef`/active-pair guards on async actions and ref-stabilized `keydown` handling).
  - Hardened `SettingsView.tsx` IPC loads (with `reportDevError`), Wi-Fi remote port clamping (`1024..65535`), `Escape` search closing, `mountedRef`/timer cleanup in `OnboardingModal.tsx` and `DevErrorToasts.tsx`, `!engineState.mixPreview.active` + `draggingSeek` fixes in mini players, `VersionsPopover` `Escape` closing and ref cleanup in `LyricsView.tsx`, double-click guards in `TrackList.tsx`/`PlaylistModal.tsx`, window `blur`/`dragend` cleanup in `App.tsx`, unified stacking/compositing context in `TrackList.tsx` (`isolate z-0` / `sticky z-20`, removing `z-10` from `MixTransitionGapButton`) so `Auto` / `Custom` mix buttons scroll smoothly in lockstep with track rows beneath the sticky header, and duplicate clustering + cross-realm/LRU safety across `duplicates.ts`, `coverColor.ts`, `audioSource.ts`, and `devErrorBus.ts`.

### Code Deduplication and Internal Cleanup
- **Shared Electron and storage helpers (`electron/main/fsUtils.ts`, `electron/preload/index.ts`, `src/storage/db.ts`, `src/storage/localBridge.ts`, `src/storage/backup.ts`):** consolidated atomic file writes, `safeUnlink`, `requireFromMain`, display bounds checks, and packaged DevTools guards into `fsUtils.ts` across 6 main-process modules; simplified preload event subscriptions (`subscribeIpc`/`subscribeIpcVoid`, `~50` fewer lines); and deduplicated DB/bridge helpers (`~110` fewer lines).
- **Audio and state helpers (`src/audio/masterEq.ts`, `src/audio/AudioEngine.ts`, `src/analysis/analysisQueue.ts`, `src/state/usePlayer.tsx`):** extracted shared crossover/playback helpers (`abortTriggeredCrossover`, `commitCompletedTransition`, `playReadyDeck`) and consolidated playlist/track/EQ update helpers in `usePlayer.tsx` (`~200` lines deduplicated).
- **Shared UI subcomponents (`MiniPlayerSurface.tsx`, `ToggleSwitch.tsx`, `LibraryStatusBanners.tsx`, `MixTransitionPanel.tsx`, `SettingsView.tsx`, `TrackList.tsx`, `HomeView.tsx`, `formatTime.ts`):** unified web and native mini players on `MiniPlayerSurface.tsx` (`~940` net lines reduced) and extracted internal repeated blocks across Mix editor, Settings, Library banners/cards, Lyrics, and modals with zero visual or layout changes.

### Internal Performance Optimization and i18n
- **Lower CPU, RAM, and IPC overhead:** added `30 s` TTL caching on `detectFfmpeg`, deduplicated JSON snapshots and avoided rebuilding unchanged mobile queue DOM in `remoteControlServer.ts`, capped `m4aLosslessSourceCache` (LRU `256`), isolated Auto-Mix arming effects from unrelated DSP batches, debounced Wi-Fi remote volume updates (`65 ms`) with memoized queue payloads, and applied `React.memo` across shell/views (`TopBar`, `PlayerBar`, `TrackList`, `HomeView`, `SearchView`, `ProfileView`, `SettingsView`, `DevErrorToasts`, `OnboardingModal`, `LyricsStageView`, `NowPlayingStageView`, `StageSpectrumVisualizer`) plus `coverColor.ts` `500`-entry LRU caching.
- **UI polish and verified i18n parity (`DeckMixLogo.tsx`, `TopBar.tsx`, `SettingsView.tsx`, `OnboardingModal.tsx`, `src/i18n/`):** aligned the circular logo SVG cleanly with the taskbar icon across header, Settings, and Onboarding, added the subtle `:dev` label next to `DeckMix` in `electron:dev` only, and verified exact 1:1 `1442`-key parity across EN/ES and bilingual Settings search coverage.

---

## [v1.2.1] - Configurable Master EQ, Stereo Balance, Onboarding, Developer Mode, and Lossless `.m4a`

*(Includes all Mix Mode improvements and bug fixes from internal build `v1.1.1`.)*

### Audio Engine and Master Bus Controls
- **Configurable 5 / 10 / 15-band Master Graphic EQ + Q factor (`masterEq.ts`, `AudioEngine.ts`, `SettingsView.tsx`, `usePlayer.tsx`, `backup.ts`):**
  - Added selectable Master EQ resolutions of **5 bands** (`60 Hz`–`14 kHz`), **10 bands** (`32 Hz`–`16 kHz`, ISO octaves), and **15 bands** (`25 Hz`–`16 kHz`, ISO 2/3-octaves), plus an adjustable **Q factor** slider (`0.5`–`4.0`, default `1.0`) applied to peaking bands while preserving stable low-shelf and high-shelf extremes.
  - Added smooth log-frequency curve resampling (`resampleMasterEqBands`) when switching live between 5 / 10 / 15 bands and automatic migration of legacy 6-band profiles from `UserPreferences` or JSON backups without breaking saved configurations.
  - Preserved true audio-graph bypass: `BiquadFilterNode` stages are dynamically rebuilt on band-count changes and fully disconnected from the Master chain whenever the EQ is off or flat (`0 dB`).
- **Left / Right Stereo Balance with true bypass (`AudioEngine.ts`, `SettingsView.tsx`, `db.ts`, `backup.ts`, `usePlayer.tsx`):**
  - Added an **L / R stereo balance** control (`-100%` Left to `+100%` Right, with quick Center button and slider double-click reset) in `Settings -> Audio and playback` alongside Mono mode.
  - Implemented via an on-demand `StereoPannerNode` between `masterGain` and `limiter`, bypassed completely at `0%`, and persisted in `UserPreferences` and JSON backups.

### Onboarding, Public Developer Mode, and Diagnostics
- **First-run Welcome / Onboarding wizard (`OnboardingModal.tsx`, `App.tsx`, `SettingsView.tsx`, `usePlayer.tsx`, `db.ts`):**
  - Added a 4-step dark DeckMix onboarding modal shown only on first launch (`onboardingCompleted` persisted in `UserPreferences`, with a persistent **Skip** button): (1) Language (`Español` / `English`), (2) First music folder linking (native picker in Electron or browser picker on `localhost`), (3) Quick preferences (Auto-Gain LUFS, Autoplay, and Electron desktop toggles), and (4) Mix Mode and essential keyboard shortcuts overview.
  - Automatically marks `onboardingCompleted` for existing profiles upgrading from earlier versions that already have linked folders or library tracks, while exposing a **"View welcome guide again"** button in `Settings -> About DeckMix`.
- **Public Developer Mode with detailed error toasts (`devErrorBus.ts`, `DevErrorToasts.tsx`, `SettingsView.tsx`, `App.tsx`, `usePlayer.tsx`, `AudioEngine.ts`, `lrclibClient.ts`, `midiController.ts`):**
  - Added a **"Developer mode"** toggle in `Settings` (disabled by default for regular users) persisted in `UserPreferences` and JSON backups.
  - When enabled, displays non-blocking bottom-right diagnostic toasts (capped at 4 visible cards with 6-second deduplication and `xN` counter) for real captured failures across audio decoding/streaming, Electron IPC, FFmpeg, LRCLIB, Discord RPC, Web MIDI, folder watcher, Wi-Fi remote, and unhandled runtime errors, complete with collapsible technical details and one-click copy to clipboard.

### Lossless `.m4a` (FLAC / ALAC) Playback in Electron
- **Automatic lossless `.m4a` FLAC / ALAC support via FFmpeg (`electron/main/libraryBridge.ts`, `electron/main/mediaTools.ts`, `electron/main/index.ts`, `electron/preload/index.ts`, `vite-env.d.ts`, `AudioEngine.ts`):**
  - When an `.m4a` track fails in `<audio>` or `decodeAudioData`, Electron detects the embedded codec via `music-metadata` (with an `ffmpeg -i` fallback probe) and losslessly remuxes FLAC (`-c:a copy`) or converts ALAC (`-c:a flac`) using atomic writes into a bounded `512 MB` LRU cache under `userData/cache/m4a-flac/`.
  - Served transparently via `deckmix://local/m4a-cache?key=...` with the same CORS (`Access-Control-Allow-Origin: *`, `Access-Control-Expose-Headers`) and HTTP `Range` (`206 Partial Content`) headers as `deckmix://local/file`, supporting instant `loadStream()` playback as well as Mix Mode `decodeTrackAudio`.
  - Includes single-flight per-file deduplication, automatic FFmpeg child-process cleanup on `before-quit`, and clean localized fallback messages on web `localhost` or when FFmpeg is not installed.

### Internationalization and Settings Search
- **Full 1:1 ES/EN i18n parity and updated Settings search (`src/i18n/locales/en/`, `src/i18n/locales/es/`, `SettingsView.tsx`):** added all Spanish and English translations for Master EQ bands/Q, Stereo Balance, Developer Mode, Onboarding, and lossless `.m4a` notices, plus bilingual search keywords (`balance`, `pan`, `factor q`, `5/10/15`, `developer`, `onboarding`, `welcome`, `m4a`, `alac`, etc.) in `Settings`.
- **Portable executable security verification (`DeckMix-Player-Portable-1.2.1-x64.exe`):** public [VirusTotal scan report (`0/62` detections)](https://www.virustotal.com/gui/file/01aa54de6b620d2fc391ff787f93e81fe0cbab965b26c25d3f0110f41783b3e1) (`SHA-256`: `01AA54DE6B620D2FC391FF787F93E81FE0CBAB965B26C25D3F0110F41783B3E1`).

---

## [v1.1.1] - Mix Mode Update

*(Internal development build; included in `v1.2.1`.)*

### New Mix Mode Features
- **Unobstructed waveform canvas and dedicated bottom control bar (`WaveformCanvas.tsx`):** relocated the preview Play/Pause and Restart buttons (along with `RGB`, `bars` selector, Move mix, Pan mode, and Zoom controls) out of the center of the waveforms into a dedicated toolbar directly beneath the canvas.
- **Zoomed waveform panning and interactive minimap scrollbar (`WaveformCanvas.tsx`):** added horizontal viewport navigation at zoom `> 1.0x` without accidentally shifting Track A or Track B, via a draggable horizontal scrollbar beneath the waveforms (highlighting the transition overlap region), a `Hand` pan-mode toggle (`H`), middle-mouse drag or `Alt + drag`, `Shift + wheel` / horizontal trackpad scroll, cursor-anchored `Ctrl/Alt + wheel` zoom, and one-click zoom reset to `1.0x`.
- **Move transition window with curves anchored to the music (`mixMath.ts`, `WaveformCanvas.tsx`, `MixTransitionPanel.tsx`):** new **"Move mix"** mode (`W`, plus `[` / `]` per bar and `Shift + [` / `]` per beat) that shifts Track A and Track B together in beat sync while automatically counter-shifting Volume, 3-band EQ, Filter, and FX curves (`shiftTransitionCurvesForWindowMove`) so every node stays locked to the exact same beat, vocal, or drop without re-editing.
- **Live CUE playback line (`WaveformCanvas.tsx`, `MixTransitionPanel.tsx`):** draws a 60 fps cyan `CUE` playhead directly inside Track A's or Track B's lane while pre-listening on CUE, plus an off-screen directional edge badge (`<< CUE` / `CUE >>`) when zoomed outside the CUE position.
- **Mix Mode keyboard shortcuts and in-editor shortcuts panel (`MixTransitionPanel.tsx`, `useKeyboardShortcuts.ts`, `SettingsView.tsx`, `usePlayer.tsx`):** shortcuts active automatically while **Edit transition** is open:
  - `1`–`6`: select and focus editable curves over the waveforms (`Volume`, `EQ Lows`, `EQ Mids`, `EQ Highs`, `Filter`, `Effects`).
  - `Space` (single tap): play or pause transition preview.
  - **Quick double-tap `Space`** (`<= 340 ms`): restart transition preview from pre-roll, configurable to **`R`**, **`Backspace`**, or **`0`** in both `Settings -> Keyboard shortcuts` and the Mix shortcuts dialog.
  - `W` (Move mix mode), `[` / `]` (shift 1 bar), `Shift + [` / `]` (shift 1 beat), `H` (Pan mode when zoomed), `+` / `-` (Zoom), `Shift + A` / `Shift + B` (CUE Track A / B), and `?` (or the header keyboard icon button) to open the Mix shortcuts panel.
- **Smooth preview fade-in and fade-out (`Deck.ts`, `AudioEngine.ts`):** added a gentle fade-in on Track A at preview pre-roll start and a smooth fade-out on Track B at the end of post-roll (`fadeOutAtCtxTime` / `fadeOutSec` on `Deck.playScheduled`) to remove abrupt cuts at preview boundaries.
- **Smart CUE volume and stacked dual volume control (`cuePlayer.ts`, `usePlayer.tsx`, `PlayerBar.tsx`):** when CUE shares the same audio output device as normal playback, CUE automatically matches and follows the main volume slider and mute toggle; when CUE uses a separate output device and the transition editor is open, a vertically centered **CUE volume slider** appears stacked right above the main volume slider in `PlayerBar`.
- **Automatic CUE / preview mutual exclusion on shared output (`usePlayer.tsx`, `MixTransitionPanel.tsx`):** when CUE and normal music use the same audio output, starting CUE pauses the transition preview (or normal playback) and starting/resuming preview or playback stops CUE so they never overlap, while keeping simultaneous playback when using a dedicated CUE output.

### Mix Mode and Playback Bug Fixes
- **Exact automation curve paths through every node (`WaveformCanvas.tsx`):** replaced fixed 40/44-step uniform sampling with vertex-exact `buildCurvePolylinePoints` for both Canvas 2D drawing and SVG click targets, fixing curve lines cutting corners or detaching from nodes at high zoom (`3.5x`–`4.0x`) and fixing zoomed left/right boundary rendering.
- **Sample-accurate Track B beat sync after seeking Track A (`Deck.ts`, `AudioEngine.ts`, `usePlayer.tsx`):** fixed Track B occasionally entering slightly early or late when manually seeking near the end of Track A during normal playback by pre-decoding armed Auto-Mix tracks into `AudioBuffer`, upgrading cached Track A from streaming to `AudioBuffer` during seeks (eliminating MP3/M4A VBR seek drift), waiting until `HTMLAudioElement` seeks settle (`isSeeking()`), accounting for post-seek `startDelaySec` (`getRemainingWallSecTo`), and analytically solving exact mid-transition progress `u` (`solveProgressFromConsumedSec`) when seeking onto or past `outPointSecA`.
- **Eliminated end-of-transition micro-cut when switching to Track B (`Deck.ts`, `AudioEngine.ts`):** stopped disconnecting live main-chain Web Audio nodes (`toneStage`, `midSide`, `pitchShifterNode`) while Track B is playing at full volume, replaced 1-sample parameter resets with smooth `40–60 ms` ramps, and added a `60 ms` micro-fade when clearing outgoing Deck A.
- **Playlist progression and Autoplay queue fix (`usePlayer.tsx`, `TrackList.tsx`):** fixed an issue where finishing a song inside a playlist could prematurely jump to a random library Autoplay track before the last song of the playlist unless Shuffle was toggled.

---

## [v1.0.1] - Day-One Portable Build Hotfix

*(Note: The `v1.0.0` portable release currently published on GitHub already ships this `v1.0.1` day-one hotfix build; the release tag remained `v1.0.0` by oversight.)*

### Packaged Portable `.exe` Bug Fixes and Visual Polish
- **V8 bytecode module resolution (`electron/main/libraryBridge.ts`, `electron/main/updater.ts`):** fixed runtime `ERR_VM_DYNAMIC_IMPORT_CALLBACK_MISSING` errors inside the compiled `out/main/index.cjsc` bytecode by loading `music-metadata` and `electron-updater` safely via `createRequire`.
- **Native Electron file pickers (`electron/main/index.ts`, `electron/preload/index.ts`, `PlaylistModal.tsx`, `ProfileView.tsx`, `SettingsView.tsx`):** replaced hidden `<input type="file">` pickers blocked in packaged Electron 45 with native `dialog.showOpenDialog` IPC handlers (`pickImageFile`, `pickJsonFile`) for profile avatars, playlist covers, and JSON backup/transition imports.
- **Native Mini Player and Tray icon fixes (`electron/main/miniPlayerWindow.ts`, `electron/main/desktopIntegration.ts`):** fixed blank/delayed rendering when reopening the frameless native mini player (`backgroundThrottling: false`, `revealWindow` with fallback) and fixed system Tray icon loading inside packaged `.asar` builds (`nativeImage.createFromBuffer`).
- **Packaged renderer and Lyrics Preview fixes (`App.tsx`, `LyricsView.tsx`):** guarded web-only `/api/app-session/stream` `EventSource` connections in Electron builds and resolved compact/expanded `Lyrics Preview` scroll and blanking glitches.

---

## [v1.0.0] - Electron Desktop App and Advanced Audio

### Desktop Architecture, Portable Packaging, and Production Protection
- **Electron migration (`electron.vite.config.ts`, `electron/main/index.ts`, `electron/preload/index.ts`, `src/main.tsx`):** `electron-vite` build pipeline for `main`, `preload`, and `renderer` while keeping web `localhost` mode 100% functional (`npm run dev`, `npm run build`, and `/api/local-library/*` endpoints). Every native API is exposed strictly via `contextBridge` on `window.deckmixElectron`, with zero `electron` or Node imports inside `src/`.
- **Native-style main window and custom window controls (`WindowControls.tsx`, `TopBar.tsx`, `NowPlayingStageView.tsx`, `LyricsView.tsx`, `electron/main/index.ts`):** custom dark title bar using `titleBarStyle: 'hidden'` and custom React window controls (`WindowControls` aligned in `TopBar` and overlaid in stage mode, automatically hidden in fullscreen to reclaim top-bar space), native `F11` fullscreen toggle, and window size, position, and maximized state persistence in `window-state.json`, validated against active displays (`screen.getAllDisplays()`).
- **True portable packaging and optional updates (`electron-builder.yml`, `electron/main/index.ts`, `electron/main/updater.ts`, `package.json`):** Windows x64 build support (`dir`, `nsis` installer, and `portable` executable), with **`DeckMix-Player-Portable-1.0.0-x64.exe`** already compiled and verified live. When `PORTABLE_EXECUTABLE_DIR` is set, the visible **`DeckMix-Data`** folder (and **`DeckMix-Data/session`**) is automatically created alongside the `.exe`, redirecting `app.setPath('userData', ...)` and `app.setPath('sessionData', ...)` without writing to `%APPDATA%`. Includes optional manual update checks via `electron-updater` in `Settings` (no auto-downloads, with clean notices in dev mode or when no feed is published).
- **Production code protection (`electron.vite.config.ts`, `package.json`, `electron-builder.yml`, `index.html`, `electron/main/index.ts`, `electron/main/miniPlayerWindow.ts`):** `main` process compiled to V8 bytecode via `electron-vite` (`build.bytecode: true` emitting `out/main/index.cjsc` + `bytecode-loader.cjs` + `index.cjs` stub with `"main": "./out/main/index.cjs"` in `package.json`), active minification with no sourcemaps in `renderer` (`sourcemap: false`, `minify: true`, `0` `.map` files), clean `app.asar` packaging (`asar: true` excluding `src/`, `electron/`, `docs/`, `scripts/`, and `*.map`), relative `./` asset URLs in `index.html` for direct disk loading, and `DevTools` (`devTools: !app.isPackaged`) plus inspection shortcuts (`F12`, `Ctrl/Cmd+Shift+I/J/C`, `Ctrl/Cmd+U`) disabled when `app.isPackaged` is `true` (while remaining enabled in `electron:dev`).

### Instant Local Streaming and 4 GB RAM Optimization
- **Direct local audio streaming (`src/audio/Deck.ts`, `src/audio/AudioEngine.ts`):** new `loadStream` path using `HTMLAudioElement` -> `MediaElementAudioSourceNode` connected to the same Web Audio `Deck` chain, cutting initial load of large FLAC tracks to `~50–150 ms` and `~2–4 MB` of buffer instead of `200+ MB` in RAM. Preserves micro-fades, EQ, Crossfade, Auto-Mix, MIDI, `AudioBuffer`-backed `startMixPreview`, and automatic fallback to `decodeTrackAudio` whenever full buffer decoding is required.
- **`deckmix://` protocol optimization (`electron/main/index.ts`):** in-memory `folderPaths` cache (`cachedBridgeFolderPaths`) to avoid repeated disk config reads, `512 KB` stream read chunks (`fs.createReadStream` with `highWaterMark: 512 * 1024`), and a `2 MB` byte-based `ReadableStream` `highWaterMark` (`2 * 1024 * 1024`).
- **Deferred and cancellable auto DSP analysis (`src/state/usePlayer.tsx`, `src/analysis/analysisQueue.ts`, `electron/main/desktopIntegration.ts`):** `3.5 s` delay before starting automatic DSP analysis for the active track, immediate cancellation when skipping quickly between songs (`cancelAutoTrackAnalysis`), and `ffmpegDspEnabled` enabled by default in Electron.

### Native Library Bridge and `userData` Storage
- **`deckmix://` protocol and IPC bridge (`electron/main/index.ts`, `electron/main/libraryBridge.ts`):** replaces the Vite dev server bridge in desktop mode with secure IPC and a custom `deckmix://` protocol supporting direct disk streaming, `HTTP Range` (`206`), CORS/ETag headers, and safe `fs.createReadStream` teardown with backpressure handling on cancel/seek.
- **Native folder picker, background watcher, and safe missing-track cleanup (`libraryBridge.ts`, `index.ts`, `vite.config.ts`, `localBridge.ts`, `usePlayer.tsx`, `SettingsView.tsx`):** cross-platform folder picker (`dialog.showOpenDialog` with `openDirectory` and `multiSelections`) without relying on `powershell.exe`, debounced background `fs.watch` (ignoring `.deckmix-*` temp files), and accessible-folder verification (`accessibleFolderIndices` / `configuredFolderCount`) to automatically prune individually missing files from connected folders (`pruneMissingTrackIds` / `deleteTracksByIds`) without wiping tracks on temporarily disconnected drives, plus a manual `"Clean up missing tracks"` button in `Settings`.
- **Atomic `userData` JSON storage (`electron/main/userDataStore.ts`, `src/storage/db.ts`):** browser-profile-independent JSON persistence under `app.getPath('userData')/storage` (`preferences.json`, `listening-stats.json`, `playlists.json`, `mix-transitions.json`, `tracks-index.json`, `analysis-cache.json`) with compact `Uint8Array` serialization, automatic one-time migration from IndexedDB, `flushAllSync()` on shutdown, and synced IndexedDB support in web browsers.
- **Native disk file actions:** `"Show in File Explorer"` (`shell.showItemInFolder`) from any track's context menu and optional `"Move duplicates to Trash"` (`shell.trashItem` with confirmation) from the Duplicate Detector.

### Windows Integrations and Native Frameless Mini Player
- **System tray, taskbar, and power management (`electron/main/desktopIntegration.ts`):** `Tray` icon with dynamic context menu and `"Minimize to tray on close"`; 4 reactive Windows thumbnail buttons (`setThumbarButtons`: Like, Previous, Play/Pause, Next); taskbar progress bar (`setProgressBar`) during scans, batch DSP analysis, and exports; native Windows `Jump List` (`app.setUserTasks` for Library, Liked Songs, Search, and Resume); configurable global shortcuts (`globalShortcut`); sleep prevention (`powerSaveBlocker`); optional launch at Windows login (`app.setLoginItemSettings` with `--start-hidden`); and single-instance lock (`requestSingleInstanceLock` + `second-instance`).
- **File associations and Discord Rich Presence (`index.ts`, `electron/main/discordRpc.ts`):** `"Open with DeckMix"` and CLI file-path support for `.flac`, `.mp3`, `.wav`, `.ogg`, `.m4a`, `.opus`, and `.aac` with session-scoped token authorization; dependency-free native IPC client for **Discord Rich Presence** (`\\?\pipe\discord-ipc-*`, `Listening` activity type, sent only on track changes, play/pause, or seek, failing silently when Discord is closed).
- **Frameless native mini player with instant reopen (`electron/main/miniPlayerWindow.ts`, `electron/main/index.ts`, `src/components/NativeMiniPlayer.tsx`, `src/components/MiniPlayerButton.tsx`):** `alwaysOnTop` frameless window (`skipTaskbar`, native rounded corners, bounds persisted in `mini-player-state.json`, isolated `?mini=1` entry without mounting the audio engine) that reuses its `BrowserWindow` via `hide()` / `show()` (`paintWhenInitiallyHidden: true`, cached icon path, and clean `destroy()` on app quit) for instant reopening. Features a 1:1 port of the web mini player design: compact bar mode (`~58–64 px`), horizontally centered drag grip, large cover with dynamic accent tint, hover controls, interactive play queue, built-in settings panel, and volume control (also added to the web PiP player).

### Advanced Audio, Hardware, Disk Tag Editor, and Remote Control
- **MP3/FLAC export and native disk tag editor via FFmpeg (`electron/main/mediaTools.ts`, `EditAnalysisModal.tsx`, `MixTransitionPanel.tsx`, `TrackList.tsx`):** `ffmpeg` detection from `PATH` or custom path in `Settings`; export of single transitions and full mixed playlists to **MP3** (configurable `128–320 kbps` bitrate) and **FLAC** alongside WAV; direct disk tag editing (title, artist, album, cover art, BPM, and key) for ID3/Vorbis/FLAC via atomic remux (`-map 0 -map_metadata 0 -c copy` preserving `attached_pic`), `music-metadata` pre-verification, clear handling of locked files (`EBUSY`/`EPERM`/`EACCES`), and in-place track updates preserving `trackId` and history.
- **Audio output selector and CUE pre-listening (`AudioEngine.ts`, `cuePlayer.ts`, `MixTransitionPanel.tsx`, `SettingsView.tsx`):** primary output device selection via `setSinkId` (speakers, headphones, HDMI, USB audio interface) with automatic fallback to default on disconnect, plus optional secondary device for on-demand **CUE preview** in Mix Mode without adding permanent nodes to the Master Web Audio graph.
- **MIDI DJ controller support (`src/audio/midiController.ts`, `SettingsView.tsx`, `usePlayer.tsx`):** Web MIDI API (`navigator.requestMIDIAccess`) integration with Electron MIDI permissions enabled and **MIDI Learn** mode for mapping physical buttons/faders to `Play/Pause`, `Crossfader`, 3-band `EQ` (`Low/Mid/High`), `Filter`, and `Hot Cues` (`C1–C4`), keeping audio stages cleanly bypassed when neutral.
- **Wi-Fi remote control with PIN and FFmpeg-assisted DSP (`electron/main/remoteControlServer.ts`, `mediaTools.ts`, `analysisQueue.ts`):** optional local-network HTTP + SSE server (off by default, configurable port with `EADDRINUSE` detection, regenerable PIN verified via SHA-256 + `timingSafeEqual`, rate limiting, and zero-dependency dark mobile web UI) and **FFmpeg-assisted DSP decoding** (`22050 Hz` mono `f32le` with duration/timeout caps and child-process cleanup) to reduce RAM spikes on large Hi-Res FLAC or `.m4a` ALAC/FLAC libraries while retaining the Web Worker pool fallback.

### Final Polish, Internal Audit, and Internationalization
- **UI polish, smooth lyrics preview, and "About DeckMix" (`SettingsView.tsx`, `LyricsView.tsx`, `vite.config.ts`, `electron.vite.config.ts`, `src/vite-env.d.ts`, `src/i18n/locales/`):** new `"About DeckMix"` section at the bottom of `Settings` displaying dynamic version (`__APP_VERSION__` + `app.getVersion()` in Electron), runtime (`Electron Desktop` / `Web (localhost)`), and `"Created by Thizi04"` credit; visible rename of `"Daily Mixes"` to **`"Deck Mixes"`**; and smooth vertical `translate3d` line animation (`useLayoutEffect` + width-scoped `ResizeObserver`) with keyed compact/expanded containers in `Lyrics Preview` to eliminate abrupt jumps and ensure scrolling in expanded mode never blanks the compact card when clicking `"Hide"`.
- **Lifecycle, memory, and Web Audio audit (`electron/main/`, `src/audio/`, `src/analysis/`, `src/state/`):** explicit teardown of SSE sockets, `deckmix://` streams, Discord pipes, `fs.watch`, timers, and `ffmpeg` child processes on cancel or `before-quit`/`will-quit`; true tone-stage bypass in `Deck.ts` during normal playback; zero-copy `Float32Array` worker transfers and strict protection of manual edits (`bpmSource`/`keySource`); IPC deduplication and redundant re-render reductions with zero visual or layout changes.
- **Full ES/EN internationalization (`src/i18n/`, `desktopIntegration.ts`, `SettingsView.tsx`, `remoteControlServer.ts`):** active language synced to Electron main (Tray, Thumbar, Jump List, native dialogs, IPC errors, and Wi-Fi remote UI), exact `1333`-key parity across Spanish and English with spelling fixes, and NFD accent-normalized Settings search covering all sections in both languages.

---

## [v0.9.0-beta] - 4 GB RAM Performance, Utilities, Fullscreen, and Bilingual ES/EN

### DSP Performance and `Out of Memory` Protection
- **Parallel and algorithmic DSP analysis optimization (`dsp.ts`, `analysisQueue.ts`, `AudioEngine.ts`, `usePlayer.tsx`):** adaptive 2–4 Web Worker pool with decode semaphore, 2:1 / 4:1 boxcar decimation, cached FFT tables and Hann windows, O(N) prefix sums, 2-stage phase search, single-pass PCM extraction for peaks/LUFS/RGB/vocals/cues, and batched updates to React.
- **RAM optimization for 4 GB PCs and Hi-Res FLAC (`AudioEngine.ts`, `Deck.ts`, `audioSource.ts`, `analysisQueue.ts`, `PlayerBar.tsx`, `MiniPlayerButton.tsx`):** `navigator.deviceMemory`-aware LRU cache and Worker concurrency, real in-flight download cancellation via `AbortController`, lazy preloading ~22 s before transition instead of `t = 0s`, buffer/fade cleanup before `decodeAudioData`, and `seek` fixes for rapid clicks, mouse release outside the slider, and paused states.

### Expanded Stage View, Adaptive Mini Player, and Live Visualizer
- **Unified Expanded Stage View and Fullscreen (`NowPlayingStageView.tsx`, `LyricsView.tsx`, `NowPlayingPanel.tsx`, `PlayerBar.tsx`, `App.tsx`):** Theater Mode and Fullscreen shared across Cover, About the artist, and Lyrics with a shared top bar, related-tracks carousel, details/credits card, and always-pinned bottom `PlayerBar`.
- **Live frequency spectrum visualizer (`StageSpectrumVisualizer.tsx`, `NowPlayingStageView.tsx`):** real-time `AnalyserNode` spectrum visualizer integrated into Theater Mode and Fullscreen with a persistent top-bar toggle and automatic animation pause when paused or tab-hidden.
- **Resizable floating mini player (`MiniPlayerButton.tsx`):** adaptive 3-mode layout based on window size (`Compact bar`, `Large cover` with hover controls including `Shuffle` and `Repeat`, and interactive `Play queue` when enlarged); integrated `Miniplayer settings` panel with persistent `Background color` (full cover tint) and `Play queue` toggles, plus window dimensions remembered in `localStorage`.

### Backup, Duplicate Detector, Desktop Polish, Portability, and i18n
- **Full profile backup and Duplicate Detector (`backup.ts`, `duplicates.ts`, `db.ts`, `usePlayer.tsx`, `SettingsView.tsx`):**
  - Portable `.json` export and import from `Settings` (playlists, folders, Liked Songs, Wrapped stats, Hot Cues, BPM/Key/LUFS analyses, Mix transitions, Master EQ, and user preferences without copying music files).
  - Smart duplicate song detector (title/artist normalization and automatic ranking by availability, lossless format, and bitrate) with non-destructive hiding, optional restore, and automatic merging of playlists/likes/queues to the chosen copy.
- **Zoom level, session restore, and shortcuts (`AudioEngine.ts`, `usePlayer.tsx`, `useKeyboardShortcuts.ts`, `PlayerBar.tsx`, `TrackRow.tsx`, `SearchView.tsx`, `SettingsView.tsx`, `db.ts`, `backup.ts`):**
  - Visual **Zoom level** selector (`70 %`–`130 %`) in `Settings` with layout previews (`Compact`, `Default`, `Spacious`), local persistence + JSON backup inclusion, and `Ctrl + +` / `Ctrl + -` / `Ctrl + 0` shortcuts.
  - Lightweight restore of the last paused song and timestamp on reopen without decoding audio until Play is pressed, mouse-wheel volume control + percentage tooltip, dynamic `document.title`, unified right-click context menu in `TrackRow` and `SearchView`, and expanded shortcuts (`N`/`P`, `J`/`K`, `0`–`9`, `S`, `R`, `L`, `F`, `G`, `Q`).
- **Cross-platform portability and safety (`vite.config.ts`, `localBridge.ts`, `usePlayer.tsx`, `HomeView.tsx`, `TrackList.tsx`, `SettingsView.tsx`, `LinkFolderModal.tsx`, `README.md`):** `process.platform !== 'win32'` guard on `/api/local-library/pick` and `openWindowsFolderPicker` with `nativePickerAvailable` flag for clean fallback to browser folder picker or manual path entry on macOS/Linux; portable launch scripts with auto-build of `dist/` and clear documentation for cross-platform web mode and optional Windows desktop launcher.
- **Bilingual interface and GitHub documentation (`src/i18n/`, `usePlayer.tsx`, `SettingsView.tsx`, `README.md`, `README.es.md`, `CHANGELOG.md`, `CHANGELOG.es.md`):** strictly typed modular EN/ES internationalization system with browser-language auto-detection on first launch (English fallback), live switching from `Settings -> Language` persisted across `localStorage`, IndexedDB, and JSON backups, dynamic locale formatting, and full EN/ES GitHub documentation parity.

---

## [v0.8.0-beta] - Synced Lyrics, Local Profile, and Web Desktop Experience

### Synced Lyrics and Local Metadata
- **Synced lyrics with strict duration validation (`src/types/lyrics.ts`, `lrcParser.ts`, `lrclibClient.ts`, `useTrackLyrics.ts`, `LyricsView.tsx`, `coverColor.ts`):** priority local `.lrc` sidecar loading, LRCLIB search with `±4.0s` tolerance, manual offset (`-0.5s / +0.5s`), `Versions` selector, IndexedDB v4 cache (`lyrics`), cover-tinted `Lyrics Preview` card, and Theater / Fullscreen modes.
- **Official app icon, fast cover/metadata extraction, and multiple pinned folders (`public/`, `vite.config.ts`, `localBridge.ts`, `libraryScanner.ts`, `SettingsView.tsx`, `LinkFolderModal.tsx`, `camelotColors.ts`, `TrackRow.tsx`):**
  - SVG/PNG favicon and `manifest.webmanifest`; `/api/local-library/metadata` and `/api/local-library/cover` endpoints to read tags and covers directly in Node; automatic background repair and manual `Repair covers`.
  - Support for multiple persistent pinned folders on disk (`folderPaths`) and Spotify-style `BPM · Key` columns visible only when `Mix` is active.

### Profile, Recommendations, and Auto Playlists
- **Editable profile, centralized settings, and local intelligence (`ProfileView.tsx`, `SettingsView.tsx`, `UserAvatar.tsx`, `recommendations.ts`, `HomeView.tsx`, `Sidebar.tsx`, `NowPlayingPanel.tsx`):**
  - Contextual avatar with `Profile` view, photo/initials/color editing, real listening Wrapped stats (`listening-stats`), and automatic Daily Mixes (`Made for you`).
  - Collapsible playlist folders in `Your Library`, custom playlist covers and descriptions (`PlaylistModal.tsx`), dynamic-color view headers, `About the artist` / `File details` cards, smart Autoplay, Song Radio, and recommended suggestions at the bottom of playlists.
- **Auto-creation and updating of playlists from plays (`AutoPlaylistModal.tsx`, `recommendations.ts`, `Sidebar.tsx`, `SettingsView.tsx`, `TrackList.tsx`):** `top-played`, `monthly-top`, `recent-vibe`, and `recently-played` rules with live preview, optional continuous auto-update mode, and per-playlist controls (`Update playlist`, `Auto: ON/OFF`).

### Web Desktop Audio and Chrome `--app` Launcher
- **Desktop-style playback (`AudioEngine.ts`, `masterEq.ts`, `MiniPlayerButton.tsx`, `PlayerBar.tsx`):** Media Session API, floating Mini Player (Document Picture-in-Picture), configurable simple crossfade (`0–12 s`, 4 s default), 6-band Master Graphic EQ, Mono mode, 3 Auto-Gain LUFS levels, and Sleep Timer with smooth fade-out.
- **Fast transport micro-fades (`Deck.ts`, `AudioEngine.ts`, `usePlayer.tsx`):** `sourceGain` stage with `fadingSources` queue and automatic ducking to smooth pause (`0.22 s`), resume (`0.18 s`), track skips (`0.22 s` / `0.16 s`), and `seek` (`0.14 s` / `0.12 s`) without UI freezes.
- **Chrome `--app` launcher with clean auto-shutdown (`scripts/DeckMix.bat`, `scripts/launch-deckmix.vbs`, `scripts/run-deckmix.ps1`, `vite.config.ts`, `App.tsx`):** silent Chrome app-mode launch and automatic server shutdown via SSE (`/api/app-session/stream`) when closing the window.

---

## [v0.7.0-beta] - Pro Audio Engine and Algorithmic Transitions

- **Real-time Key Lock / Master Tempo and harmonic Key Shift (`public/worklets/pitchShifterProcessor.js`, `musicalKey.ts`, `mixMath.ts`, `Deck.ts`, `AudioEngine.ts`, `MixTransitionPanel.tsx`):** `AudioWorkletProcessor` (`deckmix-pitch-shifter`) with Hann-windowed circular buffer to compensate tempo changes up to `±16%` without altering pitch, plus per-deck `Key Shift` selector (`-4` to `+4` semitones).
- **Offline `.wav` audio export (`offlineMixRenderer.ts`, `MixTransitionPanel.tsx`, `TrackList.tsx`):** `OfflineAudioContext` renderer to download 16-bit stereo PCM for both single transitions (`Export WAV`) and full mixed playlists (`Export Mix WAV`).
- **Mid/Side vocal / instrumental isolation (`mix.ts`, `Deck.ts`, `offlineMixRenderer.ts`, `MixTransitionPanel.tsx`):** clickless parallel Web Audio stage per deck with `Normal`, `Instrumental Only`, and `Vocals Only` modes.
- **Per-list `Mix` toggle and Web Audio re-engineering (`Deck.ts`, `AudioEngine.ts`, `TrackList.tsx`, `usePlayer.tsx`):** decoded `AudioBuffer` LRU cache (up to 12 tracks / 320 MB), on-demand connection of heavy subgraphs, precomputed Hann table in `pitchShifterProcessor.js`, visual duration trimming at `outPointSecA`, and per-list `Mix` state (`mixedScopeIds`).
- **Algorithmic transition integration (`dsp.ts`, `mixMath.ts`, `presets.ts`, `MixTransitionPanel.tsx`):** `Lambda(i, j)` cost matrix (`findOptimalMixPoints`) with 128-bin vocal profile, `Wave`, `Melt`, and `Slam` presets, `12` bars, per-track sub-presets, and smart ordering with LUFS and spectral energy continuity.

---

## [v0.6.0-beta] - FX, Musical Intelligence, and Real-Time Precision

*(Previously Phases 2.8 and 2.9)*

- **Direct node editing on top of both waveforms (`WaveformCanvas.tsx`, `MixTransitionPanel.tsx`):** active when selecting `Volume`, `Equalizer`, `Filter`, or `Effects` (click on curve to add a node, drag point to edit, double-click to remove).
- **Parallel FX chain (`Deck.ts`, `AudioEngine.ts`, `presets.ts`, `TrackList.tsx`):** post-EQ/Filter stage independent of `deckGain` to preserve tails when dry drops to `0%`: BPM-synced `DelayNode` (`1/8`, `1/4`, `3/8`, `1/2` beat) with feedback `highpass` for **Echo Out**, and synthetic stereo `ConvolverNode` for **Reverb Wash**, plus the `Effects` card and dedicated presets.
- **Integrated Auto-Gain (-14 LUFS) (`dsp.ts`, `Deck.ts`, `AudioEngine.ts`, `usePlayer.tsx`):** gated BS.1770 LUFS computation in Web Worker (`CURRENT_ANALYSIS_VERSION = 2`), automatic `setInputTrimDb` trim on `inputGain` (`±8 dB` range), and persistent `autoGainEnabled` preference.
- **Phrase detection (`IN`, `DROP`, `OUT`) and Smart Auto-Mix (`dsp.ts`, `mixMath.ts`, `usePlayer.tsx`):** structural detection via low/mid energy in Worker, Outro/Intro-anchored `outPointSecA`/`inPointSecB` calculation, and automatic preset selection (`selectSmartAutoPreset`).
- **RGB frequency waveforms + pinpoint zoom (`WaveformCanvas.tsx`):** `[low, mid, high]` band extraction in Worker (`waveformRgbBands`), spectral rendering with `RGB` toggle, and `1.0x`–`4.0x` zoom (`Ctrl+Wheel` or `- / +` buttons).
- **Hot Cues (`C1`–`C4`) and Master/Limiter VU meter (`db.ts`, `MasterMeter.tsx`, `MixTransitionPanel.tsx`):** IndexedDB persistence (`saveTrackHotCues`), visual markers over waveforms, and real-time RMS/Peak meter + Master limiter reduction (`DynamicsCompressorNode.reduction`).

---

## [v0.5.0-beta] - Web-Player Feature Parity

*(Previously Phase 2.7)*

- **Real interactive queue (`manualQueueIds`, `upNextTrackIds`):** integrated into `usePlayer.tsx` with `Queue` / `Now Playing` tabs in `NowPlayingPanel.tsx` and a dedicated button in `PlayerBar.tsx`.
- **Persistent favorites, pins, and history (`db.ts`):** `Liked Songs` (`likedTrackIds`), pinned playlists (`pinnedPlaylistIds`), and real `Recently Played` history (`recentlyPlayedTrackIds`) stored in IndexedDB `UserPreferences`.
- **Unified navigation and search (`SearchView.tsx`, `HomeView.tsx`, `Sidebar.tsx`):** unified `SearchView.tsx` (`Ctrl+K` / `/`) with local categories by BPM/Camelot/genre, `Top Result`, and entity carousels; `HomeView.tsx` with arrow-scrollable horizontal shelves; and `Sidebar.tsx` collapsible to mini mode (`76px`) with pins and `List | Compact` density.
- **Detailed library views (`TrackList.tsx`, `TrackRow.tsx`):** sticky topbar on scroll, Album view without repeated covers + cover lightbox + `"More by <Artist>"`, Artist view (`Popular`, `Discography`, `Appears On`), sortable column headers, collapsible magnifying-glass filter, `List | Compact` density, unified right-click / `...` context menu, animated `.eq-bars` equalizer, and harmonic `Smart Reorder` by BPM + Camelot.
- **Playback and mix-editor polish (`PlayerBar.tsx`, `MixTransitionPanel.tsx`):** total/remaining duration toggle in `PlayerBar.tsx`, visible harmonic/BPM delta chip, `< Previous | Next >` navigation, and dirty-state confirmation.

---

## [v0.4.0-beta] - Desktop UI Redesign, Local Bridge, and Mix Mode Interface

*(Previously Phases 2.5 and 2.6)*

- **Dark desktop shell (`TopBar.tsx`, `Sidebar.tsx`, `HomeView.tsx`, `TrackList.tsx`, `CatalogGrid.tsx`, `NowPlayingPanel.tsx`, `PlayerBar.tsx`, `App.tsx`):** Spotify-Desktop-inspired dark shell with drag-resizable left and right side panels (persisted in `localStorage`) and responsive cards with `line-clamp-2` to prevent title clipping.
- **Persistent Vite local bridge (`vite.config.ts`, `src/storage/localBridge.ts`, `src/utils/audioSource.ts`, `src/components/LinkFolderModal.tsx`):** loopback-restricted (`127.0.0.1` / `::1`) `/api/local-library/*` endpoints and configuration in `.deckmix-library.json` (Git-ignored) to link folders without copying files and automatically reconnect across page reloads, paired with a native folder picker (`POST /api/local-library/pick`) and `<input webkitdirectory>` / drag & drop fallbacks.
- **Spotify-style Mix Mode panel (`MixTransitionPanel.tsx`, `TrackList.tsx`, `WaveformCanvas.tsx`):** enabling `Mix` and clicking any `Auto` / `Custom` pill between tracks opens the `Edit transition [Beta]` side panel alongside the playlist (with an option to expand to center), featuring a stylized `spotify` dual waveform with overlaid Volume (cyan), EQ (yellow), and Filter (magenta) curves, centered circular preview Play/Pause button, interactive bottom `N bars` pill (`2 / 4 / 8 / 12 / 16`), preset carousel (`Custom`, `Auto`, `Fade`, `Rise`, `Blend`, `Bass Swap`, `Filter Fade`), and color-coded accordion cards for `Volume`, `Equalizer` (Low/Mid/High), `Filter` (LPF/HPF + `Q`), and `Tempo & timing`.

---

## [v0.3.0-beta] - Manual Mix Mode

*(Previously Phase 2)*

- **Visual dual-waveform Canvas 2D editor (`WaveformCanvas.tsx`):** beat/bar grid (2, 4, 8, or 16 bars), horizontal dragging with magnetic snap (`Bar`, `Beat`, `Free`, or `Shift`), fine nudge, and direct seek on the top ruler.
- **Interactive curve editor:** Volume (equal-power), 3-band EQ (`250 Hz`, `1 kHz`, `3.8 kHz`), and logarithmic LPF/HPF filters with configurable `Q` resonance; classic presets (`Fade`, `Blend`, `Bass Swap`, `Rise`, `Filter Fade`) and custom mode.
- **Lookahead engine and Auto-Mix (`AudioEngine.ts`, `Deck.ts`):** soft Master `DynamicsCompressorNode` limiter, sample-accurate lookahead scheduler (`30 ms` / `160 ms` window), coupled-ramp beatmatching (`±6%`, `0.5x/2x` support), exact accumulated position integrator under variable `playbackRate`, analytical curve evaluation for pause/seek mid-transition, and playlist Auto-Mix mode.
- **Transition persistence (`db.ts`, `mixStorage.ts`):** IndexedDB v3 persistence (`mixTransitions`) and portable JSON export/import.

---

## [v0.2.0-alpha] - Music Analysis DSP and Library Navigation

*(Previously Phase 1.5)*

- **Artists and Albums navigation (`CatalogGrid.tsx`):** dedicated views, sorting by title, artist, album, track number, duration, BPM, and Camelot key, plus expanded support for FLAC, M4A, MP4, AAC, OPUS, and WEBM.
- **`analysis` store in IndexedDB v2 (`DB_VERSION = 2`):** stores `waveformPeaks` as `Uint8Array`, `analysisVersion`, `bpmSource` / `keySource`, and strict protection against overwriting manual edits or valid tags.
- **Pure TypeScript DSP engine inside Web Worker (`src/analysis/dsp.ts`, `analysisWorker.ts`, `analysisQueue.ts`):** safe mono copy for Transferables without detaching the active `AudioBuffer`, full-duration `waveformPeaks`, center-window slicing for long tracks, anti-aliasing low-pass filter + downsampling, BPM + `firstBeatOffsetSec` detection, and 36->12 HPCP with logarithmic compression + Krumhansl-Schmuckler and Camelot wheel mapping.
- **Priority queue and manual editing (`analysisQueue.ts`, `EditAnalysisModal.tsx`):** priority FIFO queue favoring the playing/loading track and protected manual editing.

---

## [v0.1.0-alpha] - Initial Local Player

*(Previously Phase 1)*

- **Local file loading:** MP3, WAV, FLAC, and OGG support via File System Access API (`showDirectoryPicker`), `<input webkitdirectory>`, or drag & drop.
- **Indexing and playlists in IndexedDB:** tag and album cover reading with `music-metadata` (`parseBlob`, `selectCover`), incremental scanning in IndexedDB (`idb`) using content fingerprints (`fingerprint.ts`), and local playlist management with drag & drop reordering (`@dnd-kit/sortable`) plus move-up/move-down controls.
- **Dual-Deck engine (`AudioEngine.ts`, `Deck.ts`):** React-decoupled engine with two `Deck` instances (`A` and `B`), on-demand decoding, and background preloading of the next track.
- **Initial dark interface:** Sidebar, central track list with quick search, and a fixed bottom playback bar with keyboard shortcuts.
