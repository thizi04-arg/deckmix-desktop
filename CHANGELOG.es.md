[Read in English](./CHANGELOG.md)

# Historial de cambios (DeckMix Player)

Registro cronológico de versiones y mejoras implementadas en DeckMix Player, ordenado de la versión más reciente a la más antigua.

## [v1.3.1] - Corrección de Stream en Portable, Avisador de Actualizaciones sin HTTP 403 y Client ID Oficial de Discord

*(Parche hotfix basado en `v1.3.0`. Ejecutable portable: `DeckMix-Player-Portable-1.3.1-x64.exe`, `SHA-256`: `354583D97D3DF1ACDB88F42F1C544D9B82D850F19A448971D1543C32FED0A1DD`.)*

### Correcciones y Mejoras Listas para Usar
- **Corregida la carga de Stream DeckMix en el ejecutable portable (`electron/main/fsUtils.ts`, `electron/main/ytMusicService.ts`):**
  - Reemplazado `new Function('return import("youtubei.js")')` (que dependía de la carpeta actual de ejecución) por `importFromMain('youtubei.js')`, resolviendo `youtubei.js` directamente dentro de `app.asar/node_modules` mediante `createRequire` (con respaldo ESM por URL `file://` absoluta) y eliminando el falso error de conexión al abrir el `.exe` desde cualquier ubicación.
- **Corregido el error `GitHub HTTP 403` al buscar actualizaciones (`electron/main/updater.ts`):**
  - Cambiada la detección de nuevas versiones en portable/desempaquetado para leer el redirect oficial `HEAD https://github.com/thizi04-arg/deckmix-desktop/releases/latest` (`Location: /releases/tag/<tag>`) vía `node:https` sin consumir la cuota de IP de `api.github.com`, dejando la API REST como respaldo secundario con aviso claro ante `403`/`429`.
- **Client ID oficial de Discord Rich Presence integrado por defecto (`electron/main/discordRpc.ts`, `src/i18n/locales/{en,es}/settings.ts`):**
  - Incorporado el Application ID oficial de DeckMix Player (`1574576319344156823`) como valor por defecto cuando el campo está vacío, para que Discord Rich Presence funcione al instante apenas se activa el switch sin necesidad de crear una app propia, manteniendo la opción de sobrescribirlo en **Configuración**.
- **Verificación de seguridad del ejecutable portable (`DeckMix-Player-Portable-1.3.1-x64.exe`):** análisis público en [VirusTotal (`0/64` detecciones)](https://www.virustotal.com/gui/file/354583d97d3df1acdb88f42f1c544d9b82d850f19a448971d1543c32fed0a1dd) (`SHA-256`: `354583D97D3DF1ACDB88F42F1C544D9B82D850F19A448971D1543C32FED0A1DD`).

---

## [v1.3.0] - DeckMix Remote Fase 1 (Interfaz Móvil Renovada y Audio Wi-Fi), Importación de Spotify y CSV, Caché Verificada de Stream, Modo de Inicio y Estabilidad

*(Incluye todas las funciones, optimizaciones y correcciones de las compilaciones internas `v1.2.3`, `v1.2.5`, `v1.2.7` y `v1.2.8`. Ejecutable portable: `DeckMix-Player-Portable-1.3.0-x64.exe`, `SHA-256`: `3A4465F0C4A7EF1EE8AF7E3FC9B04FB1ACBFD6D9A50359658CC2E543B597E60A`.)*

### Modo de Inicio Configurable, Correcciones del Mini Reproductor y Limpieza de la Barra
- **Preferencia de modo al abrir DeckMix (`Local` / `Stream`) (`src/state/usePlayer.tsx`, `src/components/SettingsView.tsx`, `src/i18n/locales/{en,es}/settings.ts`):**
  - Agregado el selector **Modo al abrir DeckMix** dentro de **Configuración -> Biblioteca y Archivos** (también indexado en el buscador de Ajustes) para elegir si DeckMix arranca siempre en modo **Local** o **Stream**, persistido de forma síncrona en `deckmix:startupAppMode_v1`.
- **Correcciones en el Mini Reproductor nativo (`electron/main/miniPlayerWindow.ts`, `src/vite-env.d.ts`, `src/components/MiniPlayerButton.tsx`, `src/components/NativeMiniPlayer.tsx`, `src/components/MiniPlayerSurface.tsx`):**
  - Corregida la carga de portadas en temas Stream y pistas híbridas enviando la URL remota directamente, sumando respaldo `fallbackCoverUrl` si falla la carátula local y agregando `referrerPolicy="no-referrer"` en las imágenes.
  - Corregido el atasco de controles visibles al retirar el cursor en tamaño mediano/grande reemplazando `:hover` / `focus-within` pegajosos por estado explícito `coverHovered` con limpieza en `mouseleave` / `blur` y `has-[:focus-visible]` para teclado.
  - En el tamaño pequeño/compacto se ocultó el botón de ajustes y se dejó siempre visible el botón de pista anterior (`SkipBack`).
- **Menú contextual en la barra de reproducción y botón del panel derecho (`src/components/PlayerBar.tsx`, `src/i18n/locales/{en,es}/playback.ts`):**
  - Reagrupados Loops cuantizados, Stems y Temporizador de apagado dentro de un único botón de 3 puntos verticales (`MoreVertical`) con submenús.
  - Ocultado el botón para mostrar/ocultar la barra lateral derecha mientras está abierta, apareciendo únicamente cuando está oculta.
- **Corrección del repositorio de avisos de actualización (`electron/main/updater.ts`, `electron-builder.yml`):**
  - Apuntada la comprobación de GitHub Releases y la configuración de publicación a `thizi04-arg/deckmix-desktop`, habilitando el aviso de nuevas versiones vía API de GitHub (abrir página de descarga) tanto en el `.exe` Portable como en builds desempaquetados sin `app-update.yml`.
- **Optimización de empaquetado liviano de `app.asar` (`package.json`, `package-lock.json`):**
  - Movidas a `devDependencies` las dependencias exclusivas del frontend que Vite ya empaqueta en `out/renderer/` (`onnxruntime-web`, `lucide-react`, `react`, `react-dom`, `@dnd-kit/*`, `idb`), conservando en `dependencies` únicamente lo que usa `electron/main/` en runtime (`electron-updater`, `music-metadata`, `youtubei.js`). Redujo `app.asar` de `183.63 MB` a `41.53 MB` (`-77.4 %`) y `DeckMix-Player-Portable-1.3.0-x64.exe` de `120.97 MB` a `108.91 MB` sin perder ninguna función.
- **Verificación de seguridad del ejecutable portable (`DeckMix-Player-Portable-1.3.0-x64.exe`):** análisis público en [VirusTotal (`0/63` detecciones)](https://www.virustotal.com/gui/file/3a4465f0c4a7ef1ee8af7e3fc9b04fb1acbfd6d9a50359658cc2e543b597e60a) (`SHA-256`: `3A4465F0C4A7EF1EE8AF7E3FC9B04FB1ACBFD6D9A50359658CC2E543B597E60A`).

### DeckMix Remote Fase 1 (Interfaz Móvil Renovada y Reproducción Wi-Fi)
- **Frontend móvil modular renovado (`remote.html`, `src/remote/*`, `electron.vite.config.ts`):**
  - Reescrito DeckMix Remote como aplicación React independiente (`remote.html`) con degradado dinámico extraído de la portada (`remoteColor.ts`), íconos SVG vectoriales (`remoteIcons.tsx`), línea de letra en vivo bajo la portada, barra superior compacta al hacer scroll, vista completa de letras sincronizadas con salto al tocar cada verso y hojas inferiores para **Fila de reproducción** (aleatorio, repetir y temporizador), **Connect** y **Menú de pista** (`...`).
  - Botón central dual de Play/Pausa: disco metálico cepillado con anillo `#1DB954` cuando la PC reproduce en **Modo Mix**, y círculo blanco sólido en modo normal o cuando el audio suena en el teléfono.
  - Botón rápido de volumen en la barra inferior del reproductor además del control de volumen dentro del panel **Connect**.
- **Backend HTTP para audio Wi-Fi, letras y portadas Stream (`electron/main/remoteControlServer.ts`, `electron/main/index.ts`, `electron/preload/index.ts`, `src/vite-env.d.ts`, `src/state/usePlayer.tsx`, `src/storage/db.ts`):**
  - Corregida la falta de portadas en temas Stream mediante proxy seguro por URL (`GET /api/cover?url=...`) con lista de dominios permitidos y caché LRU, más miniaturas de portada en la fila.
  - Agregado `GET /api/audio` con soporte HTTP `Range` (`206 Partial Content`) para archivos locales y pistas Stream `yt:*`, habilitando reproducción real en **Este teléfono** con controles Media Session en pantalla de bloqueo y Bluetooth desde **Connect**.
  - Agregado `GET /api/lyrics` y `deckmix:remote-push-lyrics`, junto a los comandos `play`, `pause`, `toggle-shuffle` y `cycle-repeat`.
  - Corregida la recarga de letras al cambiar de canción (`lyricsRevision` + búsqueda automática en LRCLIB), añadido respaldo híbrido de audio/portadas vía `localToStreamMap` y nueva tarjeta de **Playlist** activa debajo de **A continuación** (`GET /api/playlist`).

### Corrección de Errores, Optimización de Rendimiento y Limpieza de Código Duplicado
- **Proceso Principal de Electron (`electron/main/fsUtils.ts`, `stemsStore.ts`, `streamAudioProxy.ts`, `ytMusicService.ts`, `remoteControlServer.ts`, `discordRpc.ts`, `updater.ts`, `libraryBridge.ts`, `mediaTools.ts`, `userDataStore.ts`, `desktopIntegration.ts`, `miniPlayerWindow.ts`, `index.ts`):**
  - Corregido el enmascaramiento de errores en `atomicWriteTextSync`, fugas de sockets/streams/listeners en `stemsStore` (`downloadFileWithRedirects`, deduplicación de descarga de modelo, podado por pares LRU) y `streamAudioProxy` (`proxyUpstream`, sobrescritura HTTP 200 y cancelación en arranque), condiciones de carrera con `forceRefresh` en `ytMusicService`, timeouts y limpieza de clientes SSE en `remoteControlServer`, `AbortController` en `updater`, cancelación de respuestas en el importador externo de playlists, chequeos `isDestroyed()` en `BrowserWindow`/`webContents` y registro de errores IPC/almacenamiento.
  - Centralizados helpers comunes de sistema de archivos, red, LRU, rangos HTTP y diálogos seguros en `fsUtils.ts`; selectores IPC pasados a `fs.promises`, detección única de FFmpeg (`inFlightFfmpegDetect`) y límites en cachés de búsqueda/archivos externos preservando compatibilidad estricta con bytecode V8 (`.cjsc`).
- **Motor de Audio, DSP, Stems y Lógica Mix (`src/audio/*`, `src/analysis/*`, `src/mix/*`, `src/stems/*`):**
  - Corregidas carreras por token en `stopMixPreview` y saltos de silencio en cambio a stems duales en `AudioEngine`, reinicio de `playbackRate` en `vocalSourceNode` y bordes de loop en `Deck`, validación de `postMixRampSecB` y protecciones contra `NaN` en `offlineMixRenderer` y `dsp`, clave completa de caché en `findTopOptimalMixPoints` (`mixMath`), preservación de flags en `analysisQueue`, liberación de tensores ONNX y manejo de errores del worker en `stemService`/`stemWorker`, además de diagnóstico vía `reportDevError`.
  - Unificados helpers de curvas, compases y reverb entre `mixMath`, `masterEq`, `presets`, `adaptiveMix`, `AudioEngine`, `Deck` y `offlineMixRenderer`; reutilización de buffers `Float64Array` STFT/iSTFT y cachés en `smartOrder`; preservando intactos `public/worklets/pitchShifterProcessor.js`, las reglas de `lowMemoryDevice` y la protección de buffers de Auto-Mix.
- **Estado Global, Almacenamiento, Letras y Utilidades (`src/state/*`, `src/storage/*`, `src/lyrics/*`, `src/utils/*`):**
  - Corregida la limpieza prematura de `savedStreamTracks` antes de `prefsLoaded`, protegidas las pistas `yt:*` y `ext:*` frente al podado local y sobrescritura de duración, eliminada la mutación in-place de `Map` memoizados (`upsertTrackMapsInRefs` / `removeTrackIdsFromMapsInRefs`), aislados errores asíncronos con `playbackRequestEpochRef`, añadida cancelación limpia en Auto-Mix y coalescencia en `syncBridgeFolder`, corregidos timeouts de 10 s en `lrclibClient`/`useTrackLyrics` y limpieza de recursos en `playlistJson`/`coverColor`.
  - Reducidas asignaciones innecesarias de `Set`/`Map` en `usePlayer.tsx` y objetos por render en `useKeyboardShortcuts.ts`, junto con consolidación de helpers de color, fetch de audio, saneamiento de respaldos JSON, conversión a `Blob` y actualización de análisis en IndexedDB.
- **Componentes UI y Rendimiento de Render (`src/App.tsx`, `src/components/*.tsx`):**
  - Corregido el bucle `requestAnimationFrame` en segundo plano (`visibilitychange`) y limpieza de arrastre en `MasterMeter` y `WaveformCanvas`, carreras en vista previa CUE/stems en `MixTransitionPanel`, listeners `wheel` pasivos en `PlayerBar`, revocación segura de ObjectURLs en `EditAnalysisModal`, volcado pendiente de acento personalizado al desmontar `SettingsView` y bloqueos de cierre/Escape en modales, manteniendo intactos todos los efectos visuales, blurs, colores dinámicos, visualizador de espectro y scroll unificado (`relative z-0 isolate`) en `TrackList`.
  - Extraídos componentes y utilidades compartidas (`HorizontalShelf.tsx`, `SeekSlider.tsx`, `componentHelpers.tsx`), memoizados `StreamHomeSection`, `StreamDetailView`, `PlaylistCover` y cálculos de espectro, y desacoplados efectos pesados de actualizaciones no relacionadas de `analysesById`.

### Importación de Playlists y Álbumes de Spotify (Enlace Público + CSV)
- **Importador por enlace público de Spotify y archivo `.csv` (`electron/main/spotifyImporter.ts`, `src/utils/spotifyImport.ts`, `src/components/SpotifyImportModal.tsx`, `electron/main/index.ts`, `electron/preload/index.ts`):**
  - Extracción en Electron `main` de playlists y álbumes públicos de Spotify a partir de enlaces compartidos (con resolución de enlaces cortos `spotify.link` / `spoti.fi` y guardado local de portada), junto a selector/drag-and-drop nativo de archivos `.csv` compatible con Exportify, TuneMyMusic, Soundiiz y CSV genéricos (delimitador `,` o `;`, comillas RFC-4180 y duraciones en `ms` o `mm:ss`).
  - Modos seleccionables **Híbrido (Local + Stream)**, **Solo Local** y **Solo Stream** con barra de progreso, cancelación segura y detalle de temas sin coincidencia.
- **Puntos de acceso rápidos (`src/components/Sidebar.tsx`, `src/components/TopBar.tsx`, `src/components/SearchView.tsx`, `src/App.tsx`):**
  - Incorporada la opción **"Importar desde Spotify..."** en los menús de creación del Sidebar y detección automática al pegar enlaces de Spotify directamente en el buscador global (`Ctrl+K`).

### Caché Verificada de Stream, Sincronización DSP de Tempo/Armonía y Auto-Mix en Vivo con Stream
- **Caché de disco verificada por chunks para DSP y Modo Mix (`electron/main/ytMusicService.ts`, `electron/main/streamAudioProxy.ts`, `electron/main/mediaTools.ts`, `electron/main/index.ts`):**
  - Conservado el inicio instantáneo de streaming para reproducción normal en `<audio>` cuando la pista aún no está cacheada, reservando la descarga completa verificada bajo demanda (`?full=1`) en `userData/cache/stream-audio/`.
  - Priorizados streams adaptativos de solo audio (`audio/mp4` / `audio/webm`) descargados en chunks `Range` de `1.5 MB` con validación estricta de bytes completos (`bytesWritten === totalBytes`), escritura atómica `.tmp` + `rename`, deduplicación single-flight por `videoId`, política LRU (`25` temas / `180 MB`) y limpieza/aborto seguro en `before-quit` (incluyendo procesos FFmpeg). Mantiene respaldo en `itag 18` con extracción rápida de audio vía FFmpeg (`-vn -c:a copy`).
- **Decodificación unificada DSP, duración exacta y Auto-Mix en vivo con Stream (`src/utils/audioSource.ts`, `src/types/music.ts`, `src/analysis/analysisQueue.ts`, `src/audio/AudioEngine.ts`, `src/state/usePlayer.tsx`, `src/components/MixTransitionPanel.tsx`):**
  - Validación de `Content-Length` en `readAudioSourceBuffer` y unificación de `decodeFileForAnalysis` en pistas `stream` usando `AudioEngine.decodeTrackAudio` sobre el `AudioContext` principal para que la onda, BPM, armonía y beatgrid coincidan exactamente con el audio reproducido.
  - Incorporado `STREAM_ANALYSIS_VERSION = 3` para re-analizar automáticamente análisis previos incompletos de pistas `yt:*`, sincronización de duración real decodificada en `syncTrackDuration` para `streamTracksById`, auto-análisis DSP al abrir el Editor Mix y habilitación de Auto-Mix en vivo con `AudioBuffer` en transiciones con pistas de Stream.

---

## [v1.2.8] - Modo Global Stream DeckMix, Playlists Híbridas, Stems ONNX, Smart Set Order, Loops/Sampler y Discord RPC v2

*(Compilación interna basada en `v1.2.7`; no compilada aún como `.exe` en la repo pública.)*

### Stream DeckMix, Modo Global `Local | Stream` y Playlists Híbridas
- **Motor de streaming integrado en Electron (`electron/main/ytMusicService.ts`, `electron/main/streamAudioProxy.ts`, `electron/main/index.ts`, `electron/preload/index.ts`, `src/audio/AudioEngine.ts`, `src/audio/cuePlayer.ts`):**
  - Integración de `youtubei.js` usando `net.fetch` de Chromium en lugar de Undici (evitando `UND_ERR_HEADERS_OVERFLOW`), evaluador JS aislado en `node:vm` para descifrado de URLs y selección de formato progresivo con soporte completo de cabeceras `Range` y salto libre en la barra de progreso.
  - Proxy HTTP local en `127.0.0.1` protegido por token de sesión con CORS completo (`Access-Control-Allow-Origin: *`), envío de `User-Agent`/`Origin`/`Referer`, renovación automática ante `403`/`410` y compatibilidad directa con Web Audio API (EQ, crossfade y Modo Mix).
- **Switch global `Local | Stream`, Inicio unificado y Buscador único (`TopBar.tsx`, `HomeView.tsx`, `StreamHomeSection.tsx`, `StreamDetailView.tsx`, `SearchView.tsx`, `NowPlayingPanel.tsx`, `NowPlayingStageView.tsx`, `src/types/music.ts`, `src/i18n/`):**
  - Nuevo selector `Local | Stream` a la derecha del buscador global (`Ctrl+K`) en `TopBar` (arrancando siempre en `Local`), con placeholder y resultados adaptados al modo activo y marca unificada **Stream DeckMix**.
  - Inicio mantiene las 4 píldoras estándar (`Todo`, `Música`, `Álbumes`, `Artistas`) en ambos modos, junto con historial local de reproducción reciente, recomendaciones, vistas dedicadas de detalle de álbum/artista y mejora automática de portadas cuadradas sin franjas negras 4:3 (`referrerPolicy="no-referrer"`).
- **Conversión de contexto y playlists híbridas (`usePlayer.tsx`, `streamMatching.ts`, `streamContextMenu.tsx`, `Sidebar.tsx`, `TrackList.tsx`):**
  - Al cambiar entre `Local` y `Stream` se preserva la reproducción y la cola activa, convirtiendo el contexto abierto: el buscador relanza la consulta en el nuevo modo, álbumes y artistas buscan su equivalente local/online y las playlists locales se resuelven progresivamente en segundo plano en Stream (concurrencia `2`, cancelación limpia al cambiar de vista y caché persistente en `localStorage`).
  - Habilitado **Agregar a playlist**, **Nueva playlist...** y **Tus me gusta** para pistas de Stream con persistencia local de metadatos/portadas y etiquetas de origen `(local)`, `(stream)` o `(stream y local)` junto al nombre de cada playlist en el Sidebar.

### Stems ONNX, Smart Set Order, Loops Cuantizados y Sampler por Beats
- **Separación de Stems Base + Voz (`src/stems/stemService.ts`, `src/stems/stemWorker.ts`, `src/stems/mdxConfig.ts`, `src/stems/stft.ts`, `src/stems/fft.ts`, `electron/main/stemsStore.ts`, `Deck.ts`, `AudioEngine.ts`, `WaveformCanvas.tsx`, `MixTransitionPanel.tsx`):**
  - Procesamiento en Web Worker con `onnxruntime-web` para separar **Base / Instrumental** y **Voz** con caché persistente en disco, edición de curvas de stems sobre `WaveformCanvas.tsx` y ganancias de stems persistentes por deck dentro del grafo Web Audio.
- **Smart Set Order (`src/mix/smartOrder.ts`, `src/components/SmartOrderModal.tsx`, `TrackList.tsx`, `usePlayer.tsx`):**
  - Reordenamiento inteligente de playlists priorizando compatibilidad armónica Camelot, cercanía de BPM y progresión de energía.
- **Loops cuantizados, Beatjump y Sampler de teclado por beats (`Deck.ts`, `AudioEngine.ts`, `PlayerBar.tsx`, `useKeyboardShortcuts.ts`):**
  - Controles de loop cuantizado al compás y saltos Beatjump integrados en los decks y la barra inferior, junto al mapeo de teclas `0–9` en `useKeyboardShortcuts.ts` como saltos cuantizados al beat para samplear la canción en vivo.

### Discord Rich Presence v2 y Portadas Online
- **Presencia mejorada y anti-rate-limit (`electron/main/discordRpc.ts`, `electron/main/index.ts`):**
  - Activación de `status_display_type: 2` para mostrar la canción directamente debajo del perfil de Discord y reemplazo del icono genérico por la portada real de la pista en reproducción.
  - Limpieza avanzada de consultas (remoción de tags entre paréntesis/corchetes y sufijos), búsqueda en cascada `artista + título` -> `artista + álbum` en iTunes con fallback automático a la API pública de Deezer.
  - Debounce al cambiar de pista (`450 ms`), espera de portada (`700 ms`), cola de salida con throttle (`1.5 s`) y epoch incremental (`trackEpoch`) para garantizar sincronización exacta al saltar múltiples temas seguidos, más reporte al Modo Desarrollador (`discord-rpc`).

### Migración a Arquitectura 100 % Electron Desktop (Fase 1)
- **Eliminación del modo web `localhost` y servidor HTTP duplicado (`electron.vite.config.ts`, `package.json`, `index.html`):**
  - Eliminados `vite.config.ts`, `src/storage/libraryScanner.ts`, `public/manifest.webmanifest` y los lanzadores Chrome (`scripts/DeckMix.bat`, `scripts/launch-deckmix.vbs`, `scripts/run-deckmix.ps1`), unificando el flujo en Electron (`electron:dev` / `electron:build`) y conservando `scripts/DeckMix-Dev.bat`.
  - Removidos todos los fallbacks `fetch('/api/local-library/*')`, `EventSource('/api/app-session/stream')`, `showDirectoryPicker` / `FileSystemDirectoryHandle` y la capa Document Picture-in-Picture de `MiniPlayerButton.tsx` (dejando exclusivamente el mini reproductor nativo).
- **Drag & Drop y selector de archivos nativos en Electron (`electron/preload/index.ts`, `electron/main/index.ts`, `src/storage/localBridge.ts`, `src/App.tsx`, `src/state/usePlayer.tsx`):**
  - Agregados `webUtils.getPathForFile` (`getPathForFile`), `deckmix:bridge-pick-files` y `deckmix:bridge-resolve-dropped-paths` vía `contextBridge` para importar carpetas y archivos sueltos directamente contra `electron/main/libraryBridge.ts`.
  - Limpiadas las bifurcaciones `isElectron` / web-only en `usePlayer.tsx`, `stemService.ts`, `lrclibClient.ts`, `audioSource.ts`, `Deck.ts`, `cuePlayer.ts`, `AudioEngine.ts` y vistas UI junto con las claves i18n huérfanas en paridad ES/EN.

### Detección de Estado Offline y Respuesta Segura Sin Internet
- **Guardas en Electron main, motor de audio y letras (`electron/main/discordRpc.ts`, `electron/main/ytMusicService.ts`, `electron/main/streamAudioProxy.ts`, `electron/main/updater.ts`, `src/audio/Deck.ts`, `src/audio/AudioEngine.ts`, `src/lyrics/lrclibClient.ts`, `src/lyrics/useTrackLyrics.ts`):**
  - Incorporadas validaciones con `net.isOnline()` y detección de errores DNS/red offline para que Discord RPC (iTunes/Deezer) y LRCLIB omitan consultas remotas sin spammear avisos de Modo Desarrollador al escuchar música local sin internet (manteniendo archivos `.lrc` locales y reintento automático al recuperar conexión).
  - Protegido el backend de Stream, el proxy HTTP local (`503 Offline`) y `Deck.loadStream` (timeout de `15 s` y reinicio de estado a `error`) para evitar que las canciones de Stream queden cargando indefinidamente sin internet.
- **Avisos visibles sin conexión en la UI (`TopBar.tsx`, `StreamHomeSection.tsx`, `SearchView.tsx`, `StreamDetailView.tsx`, `TrackList.tsx`, `usePlayer.tsx`):**
  - Estado reactivo `isOnline` (`navigator.onLine` + `deckmix:desktop-is-online`) con banners claros de sin conexión en las vistas de Stream, indicador en el botón `Stream` de la barra superior y accesos rápidos para volver a modo Local o reintentar.

---

## [v1.2.7] - Acento Dinámico, Ajustes por Categorías, Scroll Virtualizado a 60 FPS y Auto-Mix Procedural

*(Compilación interna basada en `v1.2.5`; no compilada aún como `.exe` en la repo pública.)*

### Interfaz, Personalización y Ajustes
- **Color de acento dinámico global y logo adaptable (`src/utils/accentTheme.ts`, `src/utils/coverColor.ts`, `src/index.css`, `src/main.tsx`, `DeckMixLogo.tsx`, `electron/main/index.ts`, `electron/preload/index.ts`, `db.ts`, `backup.ts`, `usePlayer.tsx`, `SettingsView.tsx`, `MiniPlayerButton.tsx`, `NativeMiniPlayer.tsx`):**
  - Incorporados **4 modos de acento** en toda la interfaz (`dm-accent`): **clásico DeckMix**, **color personalizado** (con selector nativo debounced a `140 ms` para arrastre fluido), **color del sistema en Windows** (vía `systemPreferences.getAccentColor()` y evento en vivo `accent-color-changed`), y **color dinámico de la portada** en reproducción (`extractCoverUiAccentFromImageUrl`).
  - El fondo del isotipo `DeckMixLogo` y el contraste automático del trazo (`--dm-logo-ink`) se adaptan en tiempo real junto con la ventana principal y los mini reproductores web/nativo, con arranque sin parpadeo desde `main.tsx`.
- **Reorganización de Ajustes en hub por categorías (`SettingsView.tsx`, `src/i18n/locales/es/settings.ts`, `src/i18n/locales/en/settings.ts`):**
  - Vista principal estructurada con tarjeta superior de perfil (botón renombrado de `Editar perfil` a **`Ver perfil`** / **`View profile`**) y menú por secciones (**6 categorías** en escritorio: `Visuales e Idioma`, `Sonido y Audio`, `Biblioteca y Carpetas`, `Respaldos y Datos`, `Escritorio y Remoto`, `Avanzado y Acerca de`; **5 categorías** en web).
  - Buscador global transversal entre categorías, reinicio automático del scroll (`scrollTop = 0`) al entrar o volver al índice y soporte de tecla `Escape` protegido cuando hay un diálogo abierto o el buscador está enfocado.

### Motor Auto-Mix Procedural
- **Sintetizador adaptativo de curvas por par de canciones (`src/mix/adaptiveMix.ts`, `src/mix/mixMath.ts`, `src/mix/presets.ts`, `usePlayer.tsx`, `offlineMixRenderer.ts`, `MixTransitionPanel.tsx`, `src/i18n/`):**
  - Reemplazo de la selección estática de presets en Auto-Mix por un sintetizador determinista (`synthesizeAdaptiveMixCurves`) que muestrea 17 puntos del perfil espectral, graves/medios/agudos, energía, drops (`cueDropSec` o saltos de energía), presencia vocal, choque vocal, BPM y compatibilidad Camelot en la ventana exacta de cruce.
  - Genera curvas propias de **volumen** (pivote cuantizado al compás y compensación de densidad central), **EQ 3 bandas** (swap de graves anclado al audio, recorte vocal dinámico en medios y limpieza complementaria de agudos), **filtros independientes por deck** (HPF/LPF/Q) y **efectos por deck** (`echo` sincronizado al BPM o `reverb`).
  - Unificado entre editor Mix, reproducción automática en vivo y exportación offline, con ciclo de **4 variantes creativas** al volver a pulsar `Auto` (`Auto · 2/4..4/4`) y resíntesis automática al cambiar entre los candidatos de `Punto 1/3..3/3`.

### Rendimiento y Estabilidad
- **Scroll fluido a 60 fps en playlists y Biblioteca local (`TrackList.tsx`, `TrackRow.tsx`):** virtualización por ventana para listas de más de `40` pistas (`VIRTUAL_OVERSCAN = 10`) con medición por `ResizeObserver`, throttling con `requestAnimationFrame` sin reflows forzados, preservación del ítem arrastrado (`@dnd-kit`), `decoding="async"`, `contain: layout style` en filas y omisión de `backdrop-blur` cuando la cabecera fija está oculta.
- **Estabilidad GPU y memoria en Electron Windows (`electron/main/index.ts`):** agregados `disable-features=SkiaGraphite` y `disable-gpu-shader-disk-cache` en `win32` para evitar bloqueos sobre `DawnGraphiteCache` (`0x20`) y reinicios/caídas del proceso GPU (`exit_code=34` / `error_code=18`) bajo presión de memoria manteniendo aceleración D3D11, junto al guard `safeSendToMainWindow`.

---

## [v1.2.5] - Mejoras del Modo Mix (WSOLA y Auto-Mix), Modales Propios, Playlists JSON, Menús Contextuales y Buscador

*(Compilación interna basada en `v1.2.3`; no compilada aún como `.exe` en la repo pública.)*

### Motor de Audio y Modo Mix
- **Pitch Shifter WSOLA acoplado en estéreo (`public/worklets/pitchShifterProcessor.js`, `src/audio/offlineMixRenderer.ts`):** reemplazo del escalado fijo por overlap-add (WSOLA) acoplado entre canales izquierdo y derecho tanto en el AudioWorklet en tiempo real como en la exportación offline WAV/FLAC/MP3, con crossfade suave de bypass (`~5.5 ms`) para reducir el artefacto metálico/flanging al activar Key Lock o Key Shift.
- **Algoritmo Auto-Mix y pre-escucha más naturales (`src/mix/mixMath.ts`, `src/mix/presets.ts`, `src/audio/AudioEngine.ts`, `src/components/MixTransitionPanel.tsx`):**
  - Activación de `tempoRampMode: 'post-mix'` por defecto en presets automáticos para estabilizar el BPM de Track B suavemente después del cruce (en lugar de hacerlo durante la mezcla), con rampa proporcional `postMixRampSecB` (`3.5–10 s`) y post-roll dinámico en pre-escucha.
  - Ajuste del umbral `autoKeyLock` a `3.5 %` y duración automática dinámica (`4` vs `8` compases mediante `selectOptimalAutoBars`).
  - Selector rotativo de hasta **3 puntos óptimos** de mezcla (`findTopOptimalMixPoints` + botón `"Punto X/3"`) y resincronización en vivo de la pre-escucha (`scheduleLivePreviewResync`) al modificar controles del panel Mix.
- **Retiro del módulo experimental Vocal/Stems Mid/Side (`MixTransitionPanel.tsx`, `Deck.ts`, `offlineMixRenderer.ts`, `types/mix.ts`, `mixStorage.ts`, `src/i18n/`):** eliminado el atenuador Mid/Side de voces/base para evitar degradación tonal y preparar una futura integración dedicada de separación por stems.

### Interfaz Nativa, Playlists JSON y Menús Contextuales
- **Diálogos de confirmación nativos de la interfaz (`src/utils/confirmDialog.ts`, `src/components/ConfirmDialogHost.tsx`, `App.tsx`, `MixTransitionPanel.tsx`, `EditAnalysisModal.tsx`, `LinkFolderModal.tsx`, `SettingsView.tsx`, `usePlayer.tsx`):** reemplazo de los **18 `window.confirm(...)`** de escritorio/navegador por un modal propio integrado con la estética de DeckMix, variantes `default` / `warning` / `danger`, bloqueo de atajos en fase de captura, navegación por teclado y foco seguro inicial en Cancelar (conservando los selectores nativos de archivos).
- **Exportación e importación de playlists en JSON (`src/storage/playlistJson.ts`, `usePlayer.tsx`, `TrackList.tsx`, `Sidebar.tsx`, `HomeView.tsx`):** botón **Exportar JSON** en cada playlist y entrada **Importar playlist (JSON)** en el menú `+ Crear` (clic izquierdo o derecho), con emparejamiento automático frente a la biblioteca local y restauración de sus transiciones Mix asociadas.
- **Menús contextuales globales con clic derecho (`src/utils/contextMenu.ts`, `src/components/ContextMenuHost.tsx`, `App.tsx`, `Sidebar.tsx`, `CatalogGrid.tsx`, `TrackList.tsx`, `HomeView.tsx`, `PlayerBar.tsx`, `NowPlayingPanel.tsx`):** sistema unificado de menú contextual posicionado dentro de la ventana y extendido a playlists, carpetas, tarjetas de inicio, artistas, álbumes, filas de pista, barra inferior y panel de reproducción actual.

### Buscador No Persistente, Historial e Internacionalización
- **Aislamiento del filtro local en listas (`TrackList.tsx`):** desacoplamiento total entre el `searchQuery` global y el filtro interno de listas (`listSearchQuery`, reseteado automáticamente al cambiar de vista), evitando que una búsqueda activa en el buscador superior siga filtrando playlists, Tus me gusta, Biblioteca local, Álbumes o Artistas.
- **Limpieza automática al salir de Buscar + historial de 3 búsquedas recientes (`usePlayer.tsx`, `TopBar.tsx`, `SearchView.tsx`):** al salir de la vista `Buscar`, el campo superior se vacía automáticamente y registra la consulta (si tiene al menos 2 caracteres, al pulsar `Enter` o al interactuar con un resultado) en un historial persistente (`deckmix:recentSearches`, máximo **3 entradas** únicas), con píldoras clicables, borrado individual (`X`) y botón `Borrar` al abrir Buscar, más `Escape` para limpiar o desenfocar la barra superior.
- **Paridad i18n ES/EN (`src/i18n/locales/en/`, `src/i18n/locales/es/`):** agregadas y verificadas 1:1 en español e inglés todas las claves nuevas de diálogos, JSON de playlists, menús contextuales y buscador.

---

## [v1.2.3] - Mantenimiento: Corrección de Bugs, Deduplicación y Optimización Interna

*(Basada en `v1.2.1`, manteniendo intactos el modo web en `localhost`, el modo escritorio Electron, la compatibilidad con bytecode V8 `.cjsc` y todos los elementos visuales y gráficos.)*

### Corrección de Bugs y Condiciones de Carrera
- **Proceso main de Electron, caché `.m4a` lossless y compatibilidad bytecode (`electron/main/index.ts`, `electron/main/mediaTools.ts`, `electron/main/libraryBridge.ts`, `electron/main/updater.ts`, `electron/main/userDataStore.ts`, `electron/main/discordRpc.ts`, `electron/main/remoteControlServer.ts`):**
  - Eliminados los `import()` de fallback restantes en `libraryBridge.ts` y `updater.ts` usando `requireFromMain` (`createRequire`) para compatibilidad estricta con bytecode V8 (`.cjsc`).
  - Preservados los índices originales de `cfg.folderPaths` en `bridge-scan` al reconstruir watchers/caché (evitando corrimiento de prefijos `f:N/` y errores `403` si una carpeta está offline), limpieza de listeners en `close` dentro de `createAbortableWebStream`, registro separado de hijos DSP (`activeDspFfmpegChildren`) para `media-kill-ffmpeg`, refresco forzado de caché al detectar/elegir FFmpeg y corrección de `flushAllSync()` en `userDataStore.ts` para limpiar `dirty` solo tras escritura exitosa.
  - Endurecimiento de `.m4a` sin pérdida (`mediaTools.ts`, `AudioEngine.ts`) con listeners de `error` en `stdout`/`stderr`, `isKnownLossyM4aCodec` para evitar falsos rechazos en contenedores MP4 ambiguos, conteo exacto de bytes al podar `pruneM4aLosslessCache`, control de carrera sobre `finalPath`, lectura ligera solo de duración (`readElectronAudioDuration`) para DSP con FFmpeg, re-remux automático si la caché LRU en disco evicta un `.flac` y propagación del error al banner.
  - Agregado `try/catch` en `handleRequest` de `remoteControlServer.ts` y reseteo de `lastSentSignature` en `discordRpc.ts` al cerrar o reconectar el pipe.
- **Motor de Audio, Modo Mix, CUE y Estado (`src/audio/Deck.ts`, `src/audio/AudioEngine.ts`, `src/audio/cuePlayer.ts`, `src/audio/offlineMixRenderer.ts`, `src/analysis/analysisQueue.ts`, `src/storage/db.ts`, `src/storage/backup.ts`, `src/state/usePlayer.tsx`, `src/state/useKeyboardShortcuts.ts`):**
  - Corrección de automatizaciones y bordes de transición en Web Audio: anclaje en `endCtx` en curvas planas/Q/Echo/Reverb/Mid-Side, limpieza residual de FX/Mid-Side, limpieza de `scheduledStopTimerId`/`playbackRate` al hacer `seek()` en streaming, `cancelScheduledStopAndRate()` para no cortar Track A al abortar un cruce, transición sin saltos bypass->activo en EQ Master y Balance L/R (con limpieza de `balanceNode` en `dispose()`), ajuste de `posAAtStart`/`startOffsetSec` y propagación de `autoGainLevel` en Auto-Mix, Mix Preview y promoción VBR.
  - Endurecimiento de sincronización de Track B al hacer `seek()` en Modo Mix (`Deck.ts`, `AudioEngine.ts`): espera de asentamiento real de `<audio>` (`seekSettling`/`'seeked'`) antes de reevaluar el cruce, precarga temprana de ambos buffers A/B incluso en equipos `<= 4 GB` RAM (decodificación secuencial A->B sin bloqueo en `preloadNext` y retención en caché hasta `160 MB` PCM / `85 MB` archivo para pistas de hasta `7 min`), protección contra desalojo LRU del par armado, promoción diferida tras terminar `decodeTrackAudio()` de Track A (esperando antes de disparar Track B en `tickScheduler()`), ajuste de `startCtx`/`getRemainingWallSecTo()` frente a `startDelaySec`, ducking de fades previos al redisparar y limpieza de rampas en seeks pausados.
  - Guard secuencial en `cuePlayer.ts` para `setSinkId`, `seek()` seguro antes de `readyState >= 1` y resolución `.m4a` lossless con token anti-carrera en CUE (`startCuePreview`); compensación exacta de tiempo reloj en `renderPlaylistMixToWavBlob`, conteo correcto al cancelar lotes en `analysisQueue.ts`, espera de hidratación en `deleteTracksByIds`, validación de índices `hotCues` y conservación de `midiMappings` en `backup.ts`, prioridad de `relativePath` vivo al editar tags en disco y método `clearErrorMessage()` para que `dismissStatusBanner()` descarte también `engineState.errorMessage`.
- **Componentes de Interfaz y Utilidades (`WaveformCanvas.tsx`, `MixTransitionPanel.tsx`, `SettingsView.tsx`, `OnboardingModal.tsx`, `DevErrorToasts.tsx`, `NativeMiniPlayer.tsx`, `MiniPlayerButton.tsx`, `LyricsView.tsx`, `TrackList.tsx`, `TrackRow.tsx`, `PlayerBar.tsx`, `App.tsx`, `src/utils/`):**
  - Corrección de casos límite en `WaveformCanvas.tsx` (nodos interiores acotados entre vecinos, `pendingNodeCommitRef` con limpieza por pestaña, `pointercancel` sin seek falso, navegación por teclado en el slider de paneo) y `MixTransitionPanel.tsx` (`previewSeqRef`/`mountedRef`/par activo en operaciones asíncronas y listener `keydown` estabilizado sin reinstalarse a 60 fps).
  - `.catch` con `reportDevError` y validación de puerto remoto (`1024..65535`) en `SettingsView.tsx`, cierre con `Escape` en buscador de Ajustes y `VersionsPopover` en `LyricsView.tsx`, guards `mountedRef` y limpieza de timers en `OnboardingModal.tsx`/`DevErrorToasts.tsx`, corrección de `hasCut` (`!engineState.mixPreview.active`) y `draggingSeek` en mini reproductores, guards anti-doble-clic en listas/modales, limpieza de arrastre en `blur`/`dragend` en `App.tsx`, corrección de apilamiento y composición de scroll en `TrackList.tsx` para que los botones `Automático` / `Personalizado` del modo Mix se desplacen unidos a la lista bajo la cabecera fija (`isolate z-0` / `sticky z-20`), y mejoras de seguridad/LRU/sub-clustering en `duplicates.ts`, `coverColor.ts`, `audioSource.ts` y `devErrorBus.ts`.

### Simplificación y Reducción de Código Duplicado
- **Helpers compartidos en Electron y Almacenamiento (`electron/main/fsUtils.ts`, `electron/preload/index.ts`, `src/storage/db.ts`, `src/storage/localBridge.ts`, `src/storage/backup.ts`):** unificación en `fsUtils.ts` de escritura atómica, `safeUnlink`, `requireFromMain`, validación de pantallas y bloqueo de DevTools en producción para 6 archivos de `electron/main/`; helpers `subscribeIpc`/`subscribeIpcVoid` en `electron/preload/index.ts` (`~50` líneas menos); y deduplicación en `db.ts`/`localBridge.ts` (`~110` líneas menos).
- **Motor de Audio y Estado (`src/audio/masterEq.ts`, `src/audio/AudioEngine.ts`, `src/analysis/analysisQueue.ts`, `src/state/usePlayer.tsx`):** extracción de `abortTriggeredCrossover`, `commitCompletedTransition` y `playReadyDeck` en `AudioEngine.ts`, y helpers compartidos de playlists/pistas/EQ en `usePlayer.tsx` (`~200` líneas deduplicadas).
- **Subcomponentes UI compartidos (`MiniPlayerSurface.tsx`, `ToggleSwitch.tsx`, `LibraryStatusBanners.tsx`, `MixTransitionPanel.tsx`, `SettingsView.tsx`, `TrackList.tsx`, `HomeView.tsx`, `formatTime.ts`):** unificación de ambos mini reproductores sobre `MiniPlayerSurface.tsx` (`~940` líneas netas reducidas) y extracción de tarjetas/switches repetidos en Mix, Ajustes, Biblioteca, Letras y modales manteniendo exactamente el mismo aspecto y layout.

### Optimización Interna e Internacionalización
- **Menor consumo de CPU, RAM e IPC:** caché TTL de `30 s` en `detectFfmpeg`, deduplicación de payloads SSE y sin reconstrucción innecesaria del DOM de cola en la UI móvil (`remoteControlServer.ts`), tope LRU de `256` entradas en `m4aLosslessSourceCache`, aislamiento del armado Auto-Mix frente a lotes DSP de otras pistas, debounce de `65 ms` para volumen remoto con cola memoizada, caché LRU de `500` portadas en `coverColor.ts` y `React.memo` en vistas/shell principales (`TopBar`, `PlayerBar`, `TrackList`, `HomeView`, `SearchView`, `ProfileView`, `SettingsView`, `DevErrorToasts`, `OnboardingModal`, `LyricsStageView`, `NowPlayingStageView`, `StageSpectrumVisualizer`).
- **Pulido de marca y paridad i18n (`DeckMixLogo.tsx`, `TopBar.tsx`, `SettingsView.tsx`, `OnboardingModal.tsx`, `src/i18n/`):** isotipo SVG centrado al igual que el icono de la barra de tareas en barra superior, Ajustes y Bienvenida, etiqueta sutil `:dev` solo en `electron:dev`, paridad 1:1 verificada de `1442` claves ES/EN y cobertura completa del buscador de Ajustes.

---

## [v1.2.1] - EQ Master Configurable, Balance Estéreo, Bienvenida, Modo Desarrollador y `.m4a` Sin Pérdida

*(Incluye todas las mejoras y correcciones del Modo Mix de la compilación interna `v1.1.1`.)*

### Motor de Audio y Controles del Bus Master
- **Ecualizador gráfico Master de 5 / 10 / 15 bandas + factor Q configurable (`masterEq.ts`, `AudioEngine.ts`, `SettingsView.tsx`, `usePlayer.tsx`, `backup.ts`):**
  - Nuevo selector de resolución de bandas del EQ Master entre **5 bandas** (`60 Hz`–`14 kHz`), **10 bandas** (`32 Hz`–`16 kHz`, octavas ISO) y **15 bandas** (`25 Hz`–`16 kHz`, 2/3 de octava ISO), más control deslizante de **factor Q** (`0.5`–`4.0`, defecto `1.0`) aplicado a las bandas `peaking` manteniendo estables los filtros `lowshelf` y `highshelf` en los extremos.
  - Remuestreo suave en escala logarítmica de frecuencias (`resampleMasterEqBands`) al alternar en vivo entre 5 / 10 / 15 bandas y migración automática de perfiles previos de 6 bandas guardados en `UserPreferences` o respaldos JSON sin romper configuraciones existentes.
  - Se mantiene el **bypass real** en el grafo Web Audio: los `BiquadFilterNode` se reconstruyen dinámicamente al cambiar la cantidad de bandas y se desconectan completamente de la cadena Master cuando el EQ está desactivado o en `0 dB`.
- **Balance estéreo Izquierda / Derecha (L/R) con bypass real (`AudioEngine.ts`, `SettingsView.tsx`, `db.ts`, `backup.ts`, `usePlayer.tsx`):**
  - Nuevo control deslizante de **balance L/R** (`-100%` Izquierda a `+100%` Derecha, con botón rápido **Centrar** y doble clic en el slider para volver a `0`) junto al modo Mono en `Configuración -> Audio y reproducción`.
  - Implementado mediante un `StereoPannerNode` conectado bajo demanda entre `masterGain` y `limiter`, con bypass directo real en `0%` y persistencia en `UserPreferences` y respaldos JSON.

### Asistente de Bienvenida y Modo Desarrollador Público
- **Asistente de bienvenida / Onboarding (`OnboardingModal.tsx`, `App.tsx`, `SettingsView.tsx`, `usePlayer.tsx`, `db.ts`):**
  - Nuevo flujo oscuro de 4 pasos que aparece únicamente en el primer inicio (`onboardingCompleted` en `UserPreferences`, con botón **Omitir** siempre visible): (1) Idioma (`Español` / `English`), (2) Vinculación de la primera carpeta de música (selector nativo en Electron o selector web en `localhost`), (3) Preferencias rápidas (Auto-Gain LUFS, Autoplay y opciones de escritorio si corre en Electron) y (4) Resumen breve de Modo Mix y atajos clave.
  - Autodetección para perfiles existentes que actualizan desde versiones anteriores (si ya tienen carpetas vinculadas o canciones en biblioteca, se marca completado automáticamente sin interrumpirlos), manteniendo siempre el botón **"Volver a ver la bienvenida"** en `Configuración -> Acerca de DeckMix`.
- **Modo desarrollador público con pop-ups de error detallados (`devErrorBus.ts`, `DevErrorToasts.tsx`, `SettingsView.tsx`, `App.tsx`, `usePlayer.tsx`, `AudioEngine.ts`, `lrclibClient.ts`, `midiController.ts`):**
  - Nuevo toggle **"Modo desarrollador"** en `Configuración` (desactivado por defecto para el usuario común) persistido en preferencias y respaldos JSON.
  - Al activarlo, muestra toasts no bloqueantes (máximo 4 visibles, con deduplicación breve de 6 s y contador `xN`) ante errores reales capturados en audio/decodificación, IPC de Electron, FFmpeg, LRCLIB, Discord RPC, Web MIDI, watcher de carpetas, control remoto Wi-Fi y errores de ejecución, con detalle técnico desplegable y copiado rápido al portapapeles sin cortar la reproducción.

### Soporte Automático `.m4a` Sin Pérdida (FLAC / ALAC) en Electron
- **Desempaquetado / conversión automática sin pérdida para `.m4a` con FLAC o ALAC (`electron/main/libraryBridge.ts`, `electron/main/mediaTools.ts`, `electron/main/index.ts`, `electron/preload/index.ts`, `vite-env.d.ts`, `AudioEngine.ts`):**
  - Cuando una pista `.m4a` falla en `<audio>` o `decodeAudioData`, Electron detecta el códec real con `music-metadata` (y sonda de respaldo `ffmpeg -i`) y desempaqueta FLAC sin recodificar (`-c:a copy`) o convierte ALAC sin pérdida a FLAC (`-c:a flac`) con escritura atómica hacia una caché local LRU acotada (`512 MB`) en `userData/cache/m4a-flac/`.
  - Se sirve de forma transparente mediante `deckmix://local/m4a-cache?key=...` compartiendo los mismos headers CORS (`Access-Control-Allow-Origin: *`, `Access-Control-Expose-Headers`) y soporte `HTTP Range` (`206 Partial Content`) que `deckmix://local/file`, funcionando tanto con `loadStream()` como con `decodeTrackAudio` en Modo Mix.
  - Incluye deduplicación single-flight por pista, cierre automático de procesos FFmpeg hijos en `before-quit` y degradación limpia con aviso claro en modo web (`localhost`) o si falta FFmpeg.

### Internacionalización y Buscador de Configuración
- **Paridad total ES/EN y palabras clave actualizadas (`src/i18n/locales/en/`, `src/i18n/locales/es/`, `SettingsView.tsx`):** traducciones 1:1 en español e inglés para bandas/factor Q del EQ, Balance L/R, Modo desarrollador, Asistente de bienvenida y avisos de `.m4a` lossless, junto con palabras clave nuevas (`balance`, `pan`, `factor q`, `5/10/15`, `desarrollador`, `onboarding`, `bienvenida`, `m4a`, `alac`, etc.) en el buscador de `Configuración`.
- **Verificación de seguridad del ejecutable portable (`DeckMix-Player-Portable-1.2.1-x64.exe`):** análisis público en [VirusTotal (`0/62` detecciones)](https://www.virustotal.com/gui/file/01aa54de6b620d2fc391ff787f93e81fe0cbab965b26c25d3f0110f41783b3e1) (`SHA-256`: `01AA54DE6B620D2FC391FF787F93E81FE0CBAB965B26C25D3F0110F41783B3E1`).

---

## [v1.1.1] - Actualización del Modo Mix

*(Compilación interna de desarrollo; incluida en `v1.2.1`.)*

### Novedades del Modo Mix
- **Canvas de ondas despejado y barra de controles inferior dedicada (`WaveformCanvas.tsx`):** se reubicaron los botones de Reproducir/Pausar y Reiniciar la pre-escucha (junto con `RGB`, selector de compases `bars`, Mover cruce, modo Mano y Zoom) fuera del centro de las ondas hacia una barra inferior dedicada debajo del canvas.
- **Desplazamiento horizontal con zoom y barra minimapa interactiva (`WaveformCanvas.tsx`):** se agregó navegación horizontal cuando el zoom es `> 1.0x` sin mover por accidente Track A ni Track B, mediante una barra horizontal arrastrable debajo de las ondas (con referencia visual de la zona de cruce), botón de modo **Mano** (`H`), arrastre con botón central del mouse o `Alt + arrastrar`, `Shift + rueda` / desplazamiento horizontal del trackpad, zoom con `Ctrl/Alt + rueda` anclado al cursor y clic en el nivel de zoom para volver directo a `1.0x`.
- **Mover la zona de transición manteniendo las curvas ancladas a la música (`mixMath.ts`, `WaveformCanvas.tsx`, `MixTransitionPanel.tsx`):** nuevo modo **"Mover cruce"** (atajo `W`, más `[` / `]` por compás y `Shift + [` / `]` por beat) que desplaza Track A y Track B juntos manteniendo la sincronía y contradesplaza automáticamente las curvas de Volumen, EQ 3 bandas, Filtro y Efectos (`shiftTransitionCurvesForWindowMove`) para que cada nodo siga clavado en el mismo beat, voz o drop sin tener que rehacer las líneas.
- **Línea de reproducción CUE en vivo (`WaveformCanvas.tsx`, `MixTransitionPanel.tsx`):** dibuja un cabezal cian `CUE` a 60 fps exclusivamente sobre el carril de Track A o Track B mientras suena la pre-escucha CUE, más un indicador lateral (`<< CUE` / `CUE >>`) cuando la posición queda fuera del área visible por zoom.
- **Atajos de teclado del Modo Mix y panel de atajos en la interfaz (`MixTransitionPanel.tsx`, `useKeyboardShortcuts.ts`, `SettingsView.tsx`, `usePlayer.tsx`):** atajos activos automáticamente mientras el editor **Editar transición** está abierto:
  - `1`–`6`: seleccionar y enfocar la curva editable sobre las ondas (`Volumen`, `EQ Bajos`, `EQ Medios`, `EQ Agudos`, `Filtro`, `Efectos`).
  - `Espacio` (1 tap): reproducir o pausar la pre-escucha de la transición.
  - **Doble tap rápido en `Espacio`** (`<= 340 ms`): reinicia la pre-escucha desde el inicio (pre-roll), configurable a **`Tecla R`**, **`Retroceso (Backspace)`** o **`Tecla 0`** tanto desde `Configuración -> Atajos de teclado` como desde el propio panel de atajos del Modo Mix.
  - `W` (modo Mover cruce), `[` / `]` (mover 1 compás), `Shift + [` / `]` (mover 1 beat), `H` (modo Mano con zoom), `+` / `-` (Zoom), `Shift + A` / `Shift + B` (CUE Track A / B) y `?` (o el botón de teclado en la cabecera) para abrir el cuadro de atajos del Modo Mix.
- **Fade-in y fade-out suaves en la pre-escucha (`Deck.ts`, `AudioEngine.ts`):** se incorporó un fade-in suave al inicio de Track A en pre-roll y un fade-out suave al final del post-roll de Track B (`fadeOutAtCtxTime` / `fadeOutSec` en `Deck.playScheduled`) para eliminar cortes abruptos al iniciar o finalizar la pre-escucha.
- **Volumen CUE inteligente y doble nivelador apilado (`cuePlayer.ts`, `usePlayer.tsx`, `PlayerBar.tsx`):** si CUE usa la misma salida de audio que la música normal, hereda y sigue automáticamente el volumen y silencio del reproductor principal; si CUE usa un dispositivo de salida distinto y el editor de transición está abierto, aparece un **2do control de volumen `CUE`** apilado arriba del normal y centrado verticalmente en `PlayerBar`.
- **Exclusión mutua entre CUE y pre-escucha en salida compartida (`usePlayer.tsx`, `MixTransitionPanel.tsx`):** cuando CUE y la música normal comparten dispositivo de salida, activar CUE pausa automáticamente la pre-escucha (o la reproducción normal) y reproducir/reanudar la pre-escucha o música detiene CUE para que nunca se superpongan (manteniendo reproducción simultánea cuando CUE usa una salida independiente).

### Correcciones de Errores del Modo Mix y Reproducción
- **Trazado exacto de curvas sobre todos los nodos (`WaveformCanvas.tsx`):** se reemplazó el muestreo uniforme de 40/44 pasos por `buildCurvePolylinePoints` pasando por las coordenadas exactas de cada nodo tanto en el dibujo Canvas 2D como en el área interactiva SVG, corrigiendo líneas que recortaban esquinas o se separaban de los puntos con zoom (`3.5x`–`4.0x`) y artefactos en bordes con zoom activo.
- **Sincronización exacta de Track B tras adelantar/retrasar Track A (`Deck.ts`, `AudioEngine.ts`, `usePlayer.tsx`):** se corrigió el desfase ocasional (entrada un toque temprana o tardía de Track B) al adelantar manualmente Track A cerca del final durante reproducción normal: ahora se pre-decodifican Track A y Track B a `AudioBuffer` al armar Auto-Mix, se promueve Track A en caché a `AudioBuffer` durante el `seek` (eliminando el drift de seek VBR en MP3/M4A), se espera a que termine el `seek` de `HTMLAudioElement` (`isSeeking()`), se contempla el `startDelaySec` (`getRemainingWallSecTo`) y se calcula analíticamente el progreso exacto `u` (`solveProgressFromConsumedSec`) al adelantar sobre o después de `outPointSecA`.
- **Eliminación del microcorte al finalizar la transición y pasar a Track B (`Deck.ts`, `AudioEngine.ts`):** se dejó de desconectar nodos de la cadena principal en vivo (`toneStage`, `midSide`, `pitchShifterNode`) mientras Track B ya suena a volumen completo, se reemplazaron resets instantáneos de 1 muestra por rampas suaves de `40–60 ms` y se agregó un micro-fade de `60 ms` al limpiar el Deck A saliente.
- **Corrección de cola y Autoplay en playlists (`usePlayer.tsx`, `TrackList.tsx`):** se corrigió un error donde al terminar una canción dentro de una playlist podía saltar a una canción aleatoria de la biblioteca antes de llegar al último tema salvo que se activara y desactivara el modo aleatorio.

---

## [v1.0.1] - Parche Día Uno de la Compilación Portable

*(Nota: La versión `v1.0.0` publicada en GitHub ya corresponde a esta compilación con el parche `v1.0.1` incluido; al subirla se mantuvo el tag `v1.0.0`.)*

### Correcciones Funcionales y Visuales del Primer `.exe` Portable
- **Carga de módulos en bytecode V8 (`electron/main/libraryBridge.ts`, `electron/main/updater.ts`):** corrección de fallos `ERR_VM_DYNAMIC_IMPORT_CALLBACK_MISSING` dentro de `out/main/index.cjsc` cargando `music-metadata` y `electron-updater` de forma segura mediante `createRequire`.
- **Selectores nativos de archivos en Electron empaquetado (`electron/main/index.ts`, `electron/preload/index.ts`, `PlaylistModal.tsx`, `ProfileView.tsx`, `SettingsView.tsx`):** reemplazo de `<input type="file">` ocultos bloqueados en Electron 45 empaquetado por diálogos nativos `dialog.showOpenDialog` vía IPC (`pickImageFile`, `pickJsonFile`) para fotos de perfil, portadas de playlists e importación JSON.
- **Mini reproductor nativo e icono de bandeja (`electron/main/miniPlayerWindow.ts`, `electron/main/desktopIntegration.ts`):** corrección de pantalla en blanco o demora al reabrir el mini reproductor nativo (`backgroundThrottling: false`, `revealWindow` con fallback) y carga confiable del icono `Tray` dentro de `app.asar` (`nativeImage.createFromBuffer`).
- **Ajustes de renderer empaquetado y Muestra de la letra (`App.tsx`, `LyricsView.tsx`):** protección de `EventSource` de `/api/app-session/stream` en modo Electron y corrección de glitches de scroll y vaciado al alternar la vista compacta/expandida en `Muestra de la letra`.

---

## [v1.0.0] - Aplicación de Escritorio Electron y Audio Avanzado

### Arquitectura Desktop, Empaquetado Portable y Protección de Producción
- **Migración a Electron (`electron.vite.config.ts`, `electron/main/index.ts`, `electron/preload/index.ts`, `src/main.tsx`):** compilación de procesos `main`, `preload` y `renderer` mediante `electron-vite` manteniendo 100 % operativo el modo web en `localhost` (`npm run dev`, `npm run build` y endpoints `/api/local-library/*`). Toda API nativa se expone exclusivamente por `contextBridge` en `window.deckmixElectron`, con cero imports de `electron` o módulos de Node en `src/`.
- **Ventana principal estilo app nativa y controles propios (`WindowControls.tsx`, `TopBar.tsx`, `NowPlayingStageView.tsx`, `LyricsView.tsx`, `electron/main/index.ts`):** barra de título oscura personalizada con `titleBarStyle: 'hidden'` y botones de ventana propios (`WindowControls` alineados en `TopBar` y superpuestos en modo ampliado, ocultos automáticamente en pantalla completa para aprovechar todo el espacio), atajo nativo `F11` y persistencia de tamaño, posición y estado maximizado en `window-state.json` validada contra los monitores activos (`screen.getAllDisplays()`).
- **Empaquetado portable real y actualizaciones opcionales (`electron-builder.yml`, `electron/main/index.ts`, `electron/main/updater.ts`, `package.json`):** soporte para builds Windows x64 (`dir`, instalador `nsis` y ejecutable `portable`), con el ejecutable **`DeckMix-Player-Portable-1.0.0-x64.exe`** ya compilado y verificado en vivo. Cuando `PORTABLE_EXECUTABLE_DIR` está presente, se crea automáticamente la carpeta visible **`DeckMix-Data`** (y **`DeckMix-Data/session`**) junto al `.exe` redirigiendo `app.setPath('userData', ...)` y `app.setPath('sessionData', ...)` sin escribir en `%APPDATA%`. Incluye verificación manual opcional con `electron-updater` desde `Configuración` (sin descargas automáticas y con avisos limpios en modo desarrollo o sin feed publicado).
- **Protección de código en producción (`electron.vite.config.ts`, `package.json`, `electron-builder.yml`, `index.html`, `electron/main/index.ts`, `electron/main/miniPlayerWindow.ts`):** compilación del proceso `main` a bytecode V8 con `electron-vite` (`build.bytecode: true` generando `out/main/index.cjsc` + `bytecode-loader.cjs` + stub `index.cjs` con entrada `"main": "./out/main/index.cjs"`), minificación activa sin sourcemaps en `renderer` (`sourcemap: false`, `minify: true`, `0` archivos `.map`), empaquetado limpio en `app.asar` (`asar: true` excluyendo `src/`, `electron/`, `docs/`, `scripts/` y `*.map`), rutas relativas `./` en `index.html` para carga directa desde disco, y bloqueo de `DevTools` (`devTools: !app.isPackaged`) y atajos de inspección (`F12`, `Ctrl/Cmd+Shift+I/J/C`, `Ctrl/Cmd+U`) cuando `app.isPackaged` es `true` (manteniéndolos habilitados en `electron:dev`).

### Streaming Local Instantáneo y Optimización para 4 GB RAM
- **Reproducción por streaming directo (`src/audio/Deck.ts`, `src/audio/AudioEngine.ts`):** nuevo método `loadStream` basado en `HTMLAudioElement` -> `MediaElementAudioSourceNode` conectado a la misma cadena Web Audio del `Deck`, reduciendo la carga inicial de archivos FLAC pesados a `~50–150 ms` y `~2–4 MB` de buffer en lugar de `200+ MB` en RAM. Mantiene micro-fades, EQ, Crossfade, Auto-Mix, MIDI, `startMixPreview` en `AudioBuffer` y fallback automático a `decodeTrackAudio` si la pista requiere decodificación completa.
- **Optimización del protocolo `deckmix://` (`electron/main/index.ts`):** caché en memoria de `folderPaths` (`cachedBridgeFolderPaths`) para evitar lecturas repetidas de configuración en disco, lectura en bloques de `512 KB` (`fs.createReadStream` con `highWaterMark: 512 * 1024`) y `ReadableStream` con `highWaterMark` por bytes de `2 MB` (`2 * 1024 * 1024`).
- **Análisis DSP diferido y cancelable (`src/state/usePlayer.tsx`, `src/analysis/analysisQueue.ts`, `electron/main/desktopIntegration.ts`):** espera de `3.5 s` antes de lanzar el análisis DSP automático de la pista en curso, cancelación inmediata al saltar rápido entre canciones (`cancelAutoTrackAnalysis`) y `ffmpegDspEnabled` activado por defecto en Electron.

### Biblioteca Nativa y Almacenamiento Persistente en `userData`
- **Protocolo `deckmix://` y puente IPC (`electron/main/index.ts`, `electron/main/libraryBridge.ts`):** reemplazo del servidor Vite en modo escritorio por IPC seguro y protocolo custom `deckmix://` con streaming directo desde disco, soporte `HTTP Range` (`206`), headers CORS/ETag y destrucción segura de `fs.createReadStream` con control de backpressure al cancelar o hacer `seek`.
- **Selector nativo, watcher en tiempo real y limpieza segura de pistas sin archivo (`libraryBridge.ts`, `index.ts`, `vite.config.ts`, `localBridge.ts`, `usePlayer.tsx`, `SettingsView.tsx`):** selector multiplataforma de carpetas (`dialog.showOpenDialog` con `openDirectory` y `multiSelections`) sin depender de `powershell.exe`, `fs.watch` en segundo plano con debounce (ignorando temporales `.deckmix-*`) y detección de carpetas accesibles (`accessibleFolderIndices` / `configuredFolderCount`) para eliminar automáticamente archivos individuales faltantes de carpetas conectadas (`pruneMissingTrackIds` / `deleteTracksByIds`) sin borrar temas de unidades desconectadas, más botón manual `"Limpiar pistas sin archivo"` en `Configuración`.
- **Almacenamiento atómico en `userData` (`electron/main/userDataStore.ts`, `src/storage/db.ts`):** persistencia JSON independiente del perfil del navegador en `app.getPath('userData')/storage` (`preferences.json`, `listening-stats.json`, `playlists.json`, `mix-transitions.json`, `tracks-index.json`, `analysis-cache.json`) con serialización compacta de `Uint8Array`, migración automática inicial desde IndexedDB, `flushAllSync()` al cerrar y respaldo sincronizado en IndexedDB para navegador web.
- **Acciones reales sobre archivos en disco:** acceso directo `"Mostrar en el Explorador de archivos"` (`shell.showItemInFolder`) desde el menú contextual de cualquier canción y opción de mover copias repetidas a la Papelera (`shell.trashItem` con confirmación previa) desde el Detector de duplicados.

### Integraciones de Windows y Mini Reproductor Nativo
- **Bandeja del sistema, barra de tareas y energía (`electron/main/desktopIntegration.ts`):** icono en `Tray` con menú contextual dinámico y opción `"Minimizar a la bandeja al cerrar"`; 4 botones reactivos en la vista previa de Windows (`setThumbarButtons`: Me gusta, Anterior, Reproducir/Pausar, Siguiente); barra de progreso en el icono (`setProgressBar`) durante escaneos, análisis DSP por lotes y exportaciones; `Jump List` nativa (`app.setUserTasks` para Biblioteca, Tus me gusta, Buscar y Reanudar); atajos globales configurables (`globalShortcut`); prevención de suspensión (`powerSaveBlocker`); inicio automático con Windows (`app.setLoginItemSettings` con `--start-hidden`); y lock de instancia única (`requestSingleInstanceLock` + `second-instance`).
- **Asociación de archivos y Discord Rich Presence (`index.ts`, `electron/main/discordRpc.ts`):** soporte para `"Abrir con DeckMix"` y rutas CLI en `.flac`, `.mp3`, `.wav`, `.ogg`, `.m4a`, `.opus` y `.aac` con tokens de acceso por sesión; cliente IPC nativo sin dependencias para **Discord Rich Presence** (`\\?\pipe\discord-ipc-*`, actividad tipo `Listening`, enviado solo al cambiar de pista, play/pause o `seek` y fallo silencioso si Discord está cerrado).
- **Mini reproductor flotante nativo sin marco con apertura rápida (`electron/main/miniPlayerWindow.ts`, `electron/main/index.ts`, `src/components/NativeMiniPlayer.tsx`, `src/components/MiniPlayerButton.tsx`):** ventana `alwaysOnTop` frameless (`skipTaskbar`, esquinas redondeadas nativas, dimensiones persistentes en `mini-player-state.json`, carga aislada por `?mini=1` sin montar el motor de audio) que reutiliza la `BrowserWindow` mediante `hide()` / `show()` (`paintWhenInitiallyHidden: true`, icono cacheado y `destroy()` limpio al cerrar la app) para reabrir de forma instantánea. Incluye el diseño portado 1:1 desde el mini reproductor web: modo barra compacta (`~58–64 px`), grip de arrastre centrado horizontalmente, portada grande con tinte dinámico, controles hover, fila de reproducción interactiva, ajustes integrados y control de volumen (añadido también al PiP web).

### Audio Avanzado, Hardware, Metadatos en Disco y Control Remoto
- **Exportación MP3/FLAC y editor nativo de tags con FFmpeg (`electron/main/mediaTools.ts`, `EditAnalysisModal.tsx`, `MixTransitionPanel.tsx`, `TrackList.tsx`):** detección de `ffmpeg` en `PATH` o ruta personalizada en `Configuración`; exportación de transiciones y playlists mixeadas a **MP3** (bitrate configurable `128–320 kbps`) y **FLAC** además de WAV; edición directa de título, artista, álbum, portada, BPM y tonalidad sobre el archivo real (ID3/Vorbis/FLAC) mediante remux atómico (`-map 0 -map_metadata 0 -c copy` preservando `attached_pic`), verificación previa con `music-metadata`, manejo claro de archivos bloqueados (`EBUSY`/`EPERM`/`EACCES`) y actualización in-place que conserva el `trackId` y el historial.
- **Selector de salida de audio y preescucha CUE (`AudioEngine.ts`, `cuePlayer.ts`, `MixTransitionPanel.tsx`, `SettingsView.tsx`):** selección del dispositivo de salida principal mediante `setSinkId` (parlantes, auriculares, HDMI, interfaz USB) con fallback automático al dispositivo por defecto si se desconecta, y salida secundaria opcional para **preescucha CUE** bajo demanda en Modo Mix sin sumar nodos permanentes al grafo Master.
- **Soporte para controladoras MIDI DJ (`src/audio/midiController.ts`, `SettingsView.tsx`, `usePlayer.tsx`):** integración de Web MIDI API (`navigator.requestMIDIAccess`) con permisos habilitados en Electron y modo **MIDI Learn** para asignar botones/faders físicos a `Play/Pause`, `Crossfader`, `EQ` de 3 bandas (`Low/Mid/High`), `Filtro` y `Hot Cues` (`C1–C4`), manteniendo el grafo en bypass neutro cuando los controles no se usan.
- **Control remoto Wi-Fi con PIN y análisis DSP asistido por FFmpeg (`electron/main/remoteControlServer.ts`, `mediaTools.ts`, `analysisQueue.ts`):** servidor HTTP + SSE opcional en red local (desactivado por defecto, puerto configurable con detección de `EADDRINUSE`, PIN regenerable verificado con SHA-256 + `timingSafeEqual`, rate limit y UI móvil oscura sin dependencias externas) y decodificación **DSP asistida por FFmpeg** (`22050 Hz` mono `f32le` con tope de duración/timeout y cierre de procesos hijos) para reducir picos de RAM en bibliotecas FLAC Hi-Res o `.m4a` ALAC/FLAC manteniendo intacto el pool de Web Workers como fallback.

### Pulido Final, Auditoría Interna e Internacionalización
- **Pulido de interfaz, letras y "Acerca de DeckMix" (`SettingsView.tsx`, `LyricsView.tsx`, `vite.config.ts`, `electron.vite.config.ts`, `src/vite-env.d.ts`, `src/i18n/locales/`):** nueva sección `"Acerca de DeckMix"` al final de `Configuración` con versión dinámica (`__APP_VERSION__` + `app.getVersion()` en Electron), entorno (`Electron Desktop` / `Web (localhost)`) y crédito `"Creado por Thizi04"`; renombre visible de `"Daily Mixes"` a **`"Deck Mixes"`**; y desplazamiento vertical fluido (`translate3d` sincronizado en `useLayoutEffect` con `ResizeObserver` dedicado) más nodos separados por `key` en `"Muestra de la letra"` para evitar saltos bruscos y asegurar que el scroll en modo expandido no vacíe la vista compacta al pulsar `"Ocultar"`.
- **Auditoría de ciclo de vida, memoria y Web Audio (`electron/main/`, `src/audio/`, `src/analysis/`, `src/state/`):** cierre explícito de sockets SSE, streams `deckmix://`, pipes Discord, `fs.watch`, timers y procesos `ffmpeg` al cancelar o en `before-quit`/`will-quit`; bypass real de etapas de tono en `Deck.ts` durante reproducción normal; transferencia zero-copy de `Float32Array` a Workers DSP y protección estricta de ediciones manuales (`bpmSource`/`keySource`); deduplicación IPC y reducción de re-renders redundantes sin alterar diseño ni efectos visuales.
- **Internacionalización completa ES/EN (`src/i18n/`, `desktopIntegration.ts`, `SettingsView.tsx`, `remoteControlServer.ts`):** sincronización del idioma activo hacia Electron main (Tray, Thumbar, Jump List, diálogos nativos, errores IPC y cliente remoto Wi-Fi), paridad exacta de `1333` claves entre español e inglés con corrección ortográfica y buscador interno de `Configuración` con normalización NFD para encontrar todas las secciones en ambos idiomas.

---

## [v0.9.0-beta] - Rendimiento 4 GB RAM, Utilidades, Pantalla Completa y Bilingüe ES/EN

### Rendimiento DSP y Protección contra `Out of Memory`
- **Optimización paralela y algorítmica del análisis DSP (`dsp.ts`, `analysisQueue.ts`, `AudioEngine.ts`, `usePlayer.tsx`):** pool adaptativo de 2 a 4 Web Workers con semáforo de decodificación, decimación boxcar `2:1` / `4:1`, tablas FFT y ventanas Hann cacheadas, suma prefija `O(N)`, búsqueda de fase en 2 etapas, pasado único PCM para picos/LUFS/RGB/voz/cues y batching de resultados hacia React.
- **Gestión de RAM para equipos de 4 GB y FLAC Hi-Res (`AudioEngine.ts`, `Deck.ts`, `audioSource.ts`, `analysisQueue.ts`, `PlayerBar.tsx`, `MiniPlayerButton.tsx`):** caché LRU y concurrencia de Workers adaptadas a `navigator.deviceMemory`, cancelación real de descargas en curso mediante `AbortController`, precarga perezosa ~22 s antes de la transición en lugar de `t = 0s`, liberación previa de buffers/fades antes de `decodeAudioData` y corrección del `seek` ante clics rápidos, suelta fuera del slider y estado pausado.

### Vista Ampliada, Mini Reproductor Adaptativo y Visualizador
- **Vista ampliada y Pantalla Completa unificada (`NowPlayingStageView.tsx`, `LyricsView.tsx`, `NowPlayingPanel.tsx`, `PlayerBar.tsx`, `App.tsx`):** Modo Cine y Pantalla completa compartidos entre Portada, Acerca del artista y Letras con barra superior compartida, carrusel de temas relacionados, tarjeta de detalles/créditos y `PlayerBar` siempre fija abajo.
- **Visualizador de espectro en vivo (`StageSpectrumVisualizer.tsx`, `NowPlayingStageView.tsx`):** visualizador de espectro de frecuencias en tiempo real mediante `AnalyserNode` integrado en Modo Cine y Pantalla completa, con toggle persistente en la barra superior y pausa automática de animación al pausar o cambiar de pestaña.
- **Mini reproductor flotante redimensionable (`MiniPlayerButton.tsx`):** diseño adaptativo en 3 modos según tamaño de ventana (`Barra compacta`, `Portada grande` con controles en hover incluyendo `Aleatorio` y `Repetir`, y `Fila de reproducción` interactiva al agrandar); panel integrado `Configuración del minirreproductor` con toggles persistentes `Color de fondo` (tinte completo por carátula) y `Fila de reproducción`, más memoria de dimensiones en `localStorage`.

### Respaldo, Duplicados, Pulido Desktop, Portabilidad e i18n
- **Respaldo completo del perfil y Detector de duplicados (`backup.ts`, `duplicates.ts`, `db.ts`, `usePlayer.tsx`, `SettingsView.tsx`):**
  - Exportación e importación portátil en `.json` desde `Configuración` (playlists, carpetas, Me gusta, estadísticas Wrapped, Hot Cues, análisis BPM/Tono/LUFS, transiciones Mix, EQ Master y preferencias de usuario sin copiar archivos de audio).
  - Detector inteligente de canciones duplicadas (normalización de título/artista y ranking automático por disponibilidad, formato lossless y bitrate) con ocultamiento no destructivo, restauración opcional y unificación automática de playlists/Me gusta/colas hacia la copia elegida.
- **Nivel de zoom, restauración de sesión y atajos (`AudioEngine.ts`, `usePlayer.tsx`, `useKeyboardShortcuts.ts`, `PlayerBar.tsx`, `TrackRow.tsx`, `SearchView.tsx`, `SettingsView.tsx`, `db.ts`, `backup.ts`):**
  - Selector visual **Nivel de zoom** (`70 %`–`130 %`) en `Configuración` con vistas previas (`Compacto`, `Predeterminado`, `Espaciado`), persistencia local + inclusión en respaldos JSON y atajos `Ctrl + +` / `Ctrl + -` / `Ctrl + 0`.
  - Restauración ligera de la última canción y segundo pausado al reabrir DeckMix sin decodificar audio hasta presionar Play, rueda del mouse + tooltip de porcentaje en el volumen, título dinámico de ventana (`document.title`), clic derecho contextual unificado en `TrackRow` y `SearchView`, y atajos ampliados (`N`/`P`, `J`/`K`, `0`–`9`, `S`, `R`, `L`, `F`, `G`, `Q`).
- **Portabilidad y seguridad multiplataforma (`vite.config.ts`, `localBridge.ts`, `usePlayer.tsx`, `HomeView.tsx`, `TrackList.tsx`, `SettingsView.tsx`, `LinkFolderModal.tsx`, `README.md`):** guard `process.platform !== 'win32'` en `/api/local-library/pick` y `openWindowsFolderPicker` con bandera `nativePickerAvailable` para hacer fallback limpio al selector del navegador o ruta manual en macOS/Linux; scripts de lanzamiento portables con auto-build de `dist/` y documentación clara de modo web multiplataforma y extra opcional para Windows.
- **Interfaz Bilingüe y Documentación para GitHub (`src/i18n/`, `usePlayer.tsx`, `SettingsView.tsx`, `README.md`, `README.es.md`, `CHANGELOG.md`, `CHANGELOG.es.md`):** sistema i18n modular y tipado (`EN` / `ES`) con autodetección por idioma del navegador al iniciar por primera vez (Inglés por defecto), cambio en vivo desde `Configuración -> Idioma` persistido en `localStorage`, IndexedDB y respaldos JSON, formateo por locale y documentación bilingüe enlazada (`README` y `CHANGELOG`).

---

## [v0.8.0-beta] - Letras Sincronizadas, Perfil Local y Experiencia de Escritorio Web

### Letras Sincronizadas y Metadata Local
- **Letras sincronizadas con validación estricta de duración (`src/types/lyrics.ts`, `lrcParser.ts`, `lrclibClient.ts`, `useTrackLyrics.ts`, `LyricsView.tsx`, `coverColor.ts`):** soporte prioritario de sidecars `.lrc` locales, búsqueda en LRCLIB con tolerancia `±4.0s`, offset manual (`-0.5s / +0.5s`), selector de `Versiones`, caché en IndexedDB v4 (`lyrics`), tarjeta `Muestra de la letra` teñida con el color de carátula y modos Cine / Pantalla completa.
- **Ícono oficial, extracción rápida y múltiples carpetas fijas (`public/`, `vite.config.ts`, `localBridge.ts`, `libraryScanner.ts`, `SettingsView.tsx`, `LinkFolderModal.tsx`, `camelotColors.ts`, `TrackRow.tsx`):**
  - Favicon SVG/PNG y `manifest.webmanifest`; endpoints `/api/local-library/metadata` y `/api/local-library/cover` para leer tags y carátulas directamente en Node; reparación automática en segundo plano y manual (`Reparar portadas`).
  - Soporte para múltiples carpetas fijas persistentes en disco (`folderPaths`) y columnas `BPM · Tono` estilo Spotify visibles únicamente cuando `Mixear` está activo.

### Perfil, Recomendaciones y Playlists Automáticas
- **Perfil editable, Configuración centralizada e Inteligencia Local (`ProfileView.tsx`, `SettingsView.tsx`, `UserAvatar.tsx`, `recommendations.ts`, `HomeView.tsx`, `Sidebar.tsx`, `NowPlayingPanel.tsx`):**
  - Avatar contextual con vista `Perfil`, edición de foto/iniciales/colores, estadísticas Wrapped reales de escucha (`listening-stats`) y Daily Mixes automáticos (`Hecho para vos`).
  - Carpetas de playlists desplegables en `Tu biblioteca`, portadas y descripciones personalizadas en playlists (`PlaylistModal.tsx`), header con color dinámico en vistas, tarjetas `Acerca del artista` / `Detalles del archivo`, Autoplay inteligente, Radio de canción y sugerencias recomendadas al final de cada playlist.
- **Auto-creación y actualización de playlists por reproducciones (`AutoPlaylistModal.tsx`, `recommendations.ts`, `Sidebar.tsx`, `SettingsView.tsx`, `TrackList.tsx`):** reglas `top-played`, `monthly-top`, `recent-vibe` y `recently-played` con vista previa en vivo, modo automático continuo opcional y controles por playlist (`Actualizar lista`, `Auto: ON/OFF`).

### Audio Web de Escritorio y Lanzador Chrome `--app`
- **Reproducción estilo escritorio (`AudioEngine.ts`, `masterEq.ts`, `MiniPlayerButton.tsx`, `PlayerBar.tsx`):** Media Session API, Mini reproductor flotante (Document Picture-in-Picture), crossfade simple configurable (`0–12 s`, 4 s por defecto), EQ gráfico Master de 6 bandas, modo Mono, 3 niveles de Auto-Gain LUFS y Sleep Timer con fade-out suave.
- **Micro-fades rápidos de transporte (`Deck.ts`, `AudioEngine.ts`, `usePlayer.tsx`):** etapa `sourceGain` con cola `fadingSources` y ducking automático para suavizar pausa (`0.22 s`), reanudación (`0.18 s`), saltos de canción (`0.22 s` / `0.16 s`) y `seek` (`0.14 s` / `0.12 s`) sin congelar la UI.
- **Lanzador Chrome `--app` con auto-apagado limpio (`scripts/DeckMix.bat`, `scripts/launch-deckmix.vbs`, `scripts/run-deckmix.ps1`, `vite.config.ts`, `App.tsx`):** apertura silenciosa en modo aplicación Chrome y cierre automático del servidor vía SSE (`/api/app-session/stream`) tras cerrar la ventana.

---

## [v0.7.0-beta] - Motor Audio Pro y Transiciones Algoritmicas

- **Key Lock / Master Tempo real y Key Shift armónico (`public/worklets/pitchShifterProcessor.js`, `musicalKey.ts`, `mixMath.ts`, `Deck.ts`, `AudioEngine.ts`, `MixTransitionPanel.tsx`):** procesador `AudioWorkletProcessor` (`deckmix-pitch-shifter`) con buffer circular en ventana Hann para compensar cambios de tempo hasta `±16%` sin alterar el tono, además de selector `Key Shift` por deck (`-4` a `+4` semitonos).
- **Exportación offline a audio `.wav` (`offlineMixRenderer.ts`, `MixTransitionPanel.tsx`, `TrackList.tsx`):** renderizador en `OfflineAudioContext` para descargar en PCM estéreo de 16 bits tanto una transición individual (`Exportar WAV`) como una playlist mixeada completa (`Exportar Mix WAV`).
- **Aislamiento vocal / instrumental Mid/Side (`mix.ts`, `Deck.ts`, `offlineMixRenderer.ts`, `MixTransitionPanel.tsx`):** etapa Web Audio paralela sin clics por deck con modos `Normal`, `Solo base` y `Solo voz`.
- **Botón único `Mixear` independiente por lista y reingeniería Web Audio (`Deck.ts`, `AudioEngine.ts`, `TrackList.tsx`, `usePlayer.tsx`):** caché LRU de `AudioBuffer` decodificados (hasta 12 pistas / 320 MB), conexión bajo demanda de subgrafos pesados, tabla Hann precalculada en `pitchShifterProcessor.js`, recorte visual de duración al `outPointSecA` y estado `Mixear` independiente por lista (`mixedScopeIds`).
- **Integración algorítmica de transiciones (`dsp.ts`, `mixMath.ts`, `presets.ts`, `MixTransitionPanel.tsx`):** matriz de costo `Lambda(i, j)` (`findOptimalMixPoints`) con perfil vocal de 128 bins, presets `Onda`, `Melt` y `Slam`, `12` compases, sub-presets por pista y orden inteligente con continuidad energética LUFS y espectral.

---

## [v0.6.0-beta] - Efectos FX, Inteligencia Musical y Precisión en Tiempo Real

*(Antes Fases 2.8 y 2.9)*

- **Edición directa de nodos encima de ambas ondas (`WaveformCanvas.tsx`, `MixTransitionPanel.tsx`):** al seleccionar `Volumen`, `Ecualizador`, `Filtro` o `Efectos` (clic en línea para agregar nodo, arrastrar punto para editar, doble clic para eliminar).
- **Cadena FX paralela (`Deck.ts`, `AudioEngine.ts`, `presets.ts`, `TrackList.tsx`):** etapa post-EQ/Filter independiente de `deckGain` para preservar colas cuando el dry baja a `0%`: `DelayNode` sincronizado al BPM (`1/8`, `1/4`, `3/8`, `1/2` beat) con `highpass` en feedback para **Echo Out**, y `ConvolverNode` estéreo sintético para **Reverb Wash**, junto con la tarjeta `Efectos` y presets dedicados.
- **Auto-Gain (-14 LUFS) integrado (`dsp.ts`, `Deck.ts`, `AudioEngine.ts`, `usePlayer.tsx`):** cálculo LUFS BS.1770 con gating en Web Worker (`CURRENT_ANALYSIS_VERSION = 2`), trim automático `setInputTrimDb` sobre `inputGain` (rango `±8 dB`) y preferencia persistente `autoGainEnabled`.
- **Detección de Frases (`IN`, `DROP`, `OUT`) y Auto-Mix inteligente (`dsp.ts`, `mixMath.ts`, `usePlayer.tsx`):** detección estructural por energía de graves/medios en Worker, cálculo de puntos `outPointSecA`/`inPointSecB` anclados a Outro/Intro y selección automática de preset (`selectSmartAutoPreset`).
- **Ondas RGB por frecuencias + Zoom milimétrico (`WaveformCanvas.tsx`):** extracción de bandas `[low, mid, high]` en Worker (`waveformRgbBands`), render espectral con toggle `RGB` y zoom `1.0x`–`4.0x` (`Ctrl+Rueda` o botones `- / +`).
- **Hot Cues (`C1`–`C4`) y Vúmetro Master/Limiter (`db.ts`, `MasterMeter.tsx`, `MixTransitionPanel.tsx`):** persistencia en IndexedDB (`saveTrackHotCues`), marcadores visuales sobre las ondas y medidor en tiempo real de nivel RMS/Peak + reducción del limitador Master (`DynamicsCompressorNode.reduction`).

---

## [v0.5.0-beta] - Paridad Funcional estilo Reproductor Web

*(Antes Fase 2.7)*

- **Cola interactiva real (`manualQueueIds`, `upNextTrackIds`):** integrada en `usePlayer.tsx` con pestañas `Cola` / `En reproducción` en `NowPlayingPanel.tsx` y botón dedicado en `PlayerBar.tsx`.
- **Favoritos, pines e historial real (`db.ts`):** `"Tus me gusta"` (`likedTrackIds`), playlists fijadas (`pinnedPlaylistIds`) e historial `"Escuchado recientemente"` (`recentlyPlayedTrackIds`) almacenados en `UserPreferences` de IndexedDB.
- **Navegación unificada y búsqueda (`SearchView.tsx`, `HomeView.tsx`, `Sidebar.tsx`):** búsqueda unificada (`Ctrl+K` / `/`) con categorías locales por BPM/Camelot/género, `Resultado principal` y carruseles por entidad; `HomeView.tsx` con carruseles horizontales con flechas; `Sidebar.tsx` colapsable a modo mini (`76px`), pines y densidad `Lista | Compacta`.
- **Vistas detalladas de Biblioteca (`TrackList.tsx`, `TrackRow.tsx`):** Sticky Topbar al scrollear, vista de Álbum sin carátula repetida + lightbox de portada + `"Más de <Artista>"`, vista de Artista (`Populares`, `Discografía`, `Aparece en`), cabeceras ordenables, buscador colapsable tras lupa, densidad `Lista | Compacta`, menú contextual unificado por clic derecho / `...`, ecualizador animado `.eq-bars`, y `Smart Reorder` armónico por BPM + Camelot.
- **Mejoras en reproducción y edición de mezcla (`PlayerBar.tsx`, `MixTransitionPanel.tsx`):** toggle de duración total/restante en `PlayerBar.tsx`, chip armónico/delta BPM visible, navegación `< Anterior | Siguiente >` y confirmación `dirty`.

---

## [v0.4.0-beta] - Rediseño UI Desktop, Puente Local e Interfaz Modo Mix

*(Antes Fases 2.5 y 2.6)*

- **Shell visual oscuro estilo escritorio (`TopBar.tsx`, `Sidebar.tsx`, `HomeView.tsx`, `TrackList.tsx`, `CatalogGrid.tsx`, `NowPlayingPanel.tsx`, `PlayerBar.tsx`, `App.tsx`):** diseño desktop con paneles laterales izquierdo y derecho redimensionables por arrastre (persistidos en `localStorage`) y tarjetas responsivas con `line-clamp-2` para evitar recortes de títulos.
- **Puente local persistente en Vite (`vite.config.ts`, `src/storage/localBridge.ts`, `src/utils/audioSource.ts`, `src/components/LinkFolderModal.tsx`):** endpoints `/api/local-library/*` restringidos a loopback (`127.0.0.1` / `::1`) con configuración en `.deckmix-library.json` (ignorado por Git) para vincular carpetas sin copiar archivos y reconectar automáticamente tras recargar (`F5`), junto con selector nativo (`POST /api/local-library/pick`) y fallback `<input webkitdirectory>` / drag & drop.
- **Interfaz Modo Mix en panel derecho (`MixTransitionPanel.tsx`, `TrackList.tsx`, `WaveformCanvas.tsx`):** al activar `Mixear` y pulsar cualquier píldora `Auto` / `Personalizada` entre canciones, se abre el panel lateral `Editar transición [Beta]` (con opción de expandir al centro), doble onda variante `spotify` con curvas superpuestas de Volumen (cian), EQ (amarillo) y Filtro (magenta), botón circular central de pre-escucha, píldora inferior `N bars` (`2 / 4 / 8 / 12 / 16`), carrusel de presets (`Personalizada`, `Auto`, `Fade`, `Crescendo`, `Blend`, `Bass Swap`, `Filter Fade`) y tarjetas acordeón para `Volumen`, `Ecualizador` (Bajos/Medios/Agudos), `Filtro` (LPF/HPF + `Q`) y `Tempo y ajuste`.

---

## [v0.3.0-beta] - Modo Mix Manual

*(Antes Fase 2)*

- **Editor visual de doble onda en Canvas 2D (`WaveformCanvas.tsx`):** grilla de beats/compases (2, 4, 8 o 16 compases), arrastre horizontal con snap magnético (`Compás`, `Beat`, `Libre` o `Shift`), nudge fino y seek directo en la regla superior.
- **Editor interactivo de curvas:** Volumen (equal-power), EQ de 3 bandas (`250 Hz`, `1 kHz`, `3.8 kHz`) y filtros LPF/HPF logarítmicos con resonancia `Q` configurable; presets clásicos (`Fade`, `Blend`, `Bass Swap`, `Rise`, `Filter Fade`) y modo personalizado.
- **Motor lookahead y Auto-Mix (`AudioEngine.ts`, `Deck.ts`):** limitador suave `DynamicsCompressorNode` en Master, scheduler lookahead sample-accurate (`30 ms` / ventana `160 ms`), beatmatching con rampa acoplada (`±6%`, soporte `0.5x/2x`), integrador exacto de posición acumulada bajo `playbackRate` variable, evaluación analítica de curvas para pausa/seek en medio de una transición y modo Auto-Mix en playlists.
- **Persistencia de transiciones (`db.ts`, `mixStorage.ts`):** almacenamiento en IndexedDB v3 (`mixTransitions`) y exportación/importación portable en JSON.

---

## [v0.2.0-alpha] - Análisis Musical DSP y Navegación de Biblioteca

*(Antes Fase 1.5)*

- **Navegación por Artistas y Álbumes (`CatalogGrid.tsx`):** vistas dedicadas, ordenamiento por título, artista, álbum, pista, duración, BPM y tonalidad Camelot, y soporte ampliado para FLAC, M4A, MP4, AAC, OPUS y WEBM.
- **Store `analysis` en IndexedDB v2 (`DB_VERSION = 2`):** guardado de `waveformPeaks` como `Uint8Array`, `analysisVersion`, `bpmSource` / `keySource` y protección estricta contra sobrescritura de ediciones manuales y tags válidos.
- **Motor DSP en TypeScript puro sobre Web Worker (`src/analysis/dsp.ts`, `analysisWorker.ts`, `analysisQueue.ts`):** copia mono segura para Transferables sin invalidar el `AudioBuffer` activo, `waveformPeaks` al 100 % de duración, ventana central para tracks largos, pasa-bajos anti-aliasing + downsampling, detección de BPM + `firstBeatOffsetSec`, y HPCP 36->12 con compresión logarítmica + Krumhansl-Schmuckler y rueda Camelot.
- **Cola prioritaria y edición manual (`analysisQueue.ts`, `EditAnalysisModal.tsx`):** cola FIFO con prioridad para el track en reproducción/carga y edición manual protegida.

---

## [v0.1.0-alpha] - Reproductor Local Inicial

*(Antes Fase 1)*

- **Carga de archivos locales:** soporte para MP3, WAV, FLAC y OGG mediante File System Access API (`showDirectoryPicker`), `<input webkitdirectory>` o drag & drop.
- **Indexación y playlists en IndexedDB:** lectura de tags y carátulas con `music-metadata` (`parseBlob`, `selectCover`), escaneo incremental en IndexedDB (`idb`) con huella por contenido (`fingerprint.ts`) y gestión de playlists locales con reordenamiento drag & drop (`@dnd-kit/sortable`) + botones subir/bajar.
- **Motor de doble Deck (`AudioEngine.ts`, `Deck.ts`):** motor desacoplado de React con dos instancias `Deck` (`A` y `B`), decodificación bajo demanda y precarga en background del siguiente track.
- **Interfaz oscura inicial:** Sidebar, lista central con búsqueda rápida y barra de reproducción fija inferior con atajos de teclado.
