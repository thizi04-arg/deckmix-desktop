[Read in English](./README.md)

# DeckMix Player Desktop

**DeckMix Player Desktop** es un reproductor de música híbrido rápido y liviano para Windows (10/11 de 64 bits), optimizado para funcionar con fluidez incluso en PCs de 4 GB de RAM. Reúne reproducción local instantánea sin conexión con **Stream DeckMix** integrado, separación de stems con IA, letras sincronizadas, análisis musical DSP automático, control remoto móvil con reproducción Wi-Fi, API local de complementos y un Modo Mix DJ de doble deck en una aplicación de escritorio creada por **Thizi04**.

> **Reproductor híbrido Local + Stream:** Reproducí tu biblioteca local 100 % offline sin cuentas ni servicios en la nube, o cambiá en cualquier momento a **Stream DeckMix** para buscar online, descubrir recomendaciones, armar playlists híbridas y mezclar con soporte completo de DSP y Modo Mix. Sin internet, DeckMix vuelve de forma limpia al modo local.
>
> **Idioma:** Interfaz bilingüe en **English** y **Español** (se autodetecta al iniciar por primera vez y podés cambiarla cuando quieras desde **Configuración**).

## Descarga e inicio rápido

1. Entrá a la sección **Releases** de este repositorio y descargá **`DeckMix.Player_1.4.2_x64-setup.exe`** (`5.91 MB`, [VirusTotal `0/70`](https://www.virustotal.com/gui/file/855a43f8483b991fe61a74c7995b4d2e2da9c680a06f669109ad467748e57b2d)).
2. Ejecutá el instalador, elegí tu idioma (**Español** o **English**) y seguí el asistente hasta finalizar.
3. Vinculá una o más carpetas de música local, o cambiá directo al modo **Stream** desde la barra superior (también podés elegir si DeckMix arranca siempre en **Local** o **Stream** desde **Configuración -> Biblioteca y Archivos**).

### Datos y migración desde versiones anteriores

En su instalación estándar, DeckMix guarda tu configuración, índice de biblioteca, playlists, historial y cachés en los datos de usuario de Windows. Además, conserva soporte de modo portable si utilizás una carpeta `DeckMix-Data`.

- **Migración automática:** Al iniciar `v1.4.x` por primera vez, DeckMix detecta e importa automáticamente tus datos de versiones anteriores.
- **Importación manual:** Si tenés una carpeta `DeckMix-Data` antigua en otro disco o pendrive, podés traerla cuando quieras desde **Configuración** con el botón **Importar carpeta DeckMix-Data** (genera un respaldo automático antes de reemplazar).

### Aviso de Windows SmartScreen

Al tratarse de un proyecto independiente distribuido sin firma comercial de código, Windows Defender SmartScreen puede mostrar el aviso "Windows protegió tu PC" la primera vez que ejecutes el instalador o la app. Para continuar, hacé clic en **Más información** y luego en **Ejecutar de todas formas**.

### Requisitos

- **Sistema operativo:** Windows 10 o Windows 11 (64 bits / x64).
- **Conexión a internet (opcional):** No hace falta para reproducir música local, leer letras `.lrc` locales, analizar tu biblioteca, separar stems (una vez descargado el modelo) ni usar Modo Mix con archivos locales. Solo se usa para **Stream DeckMix**, letras online vía LRCLIB, portadas online en Discord, importación de playlists por enlace público y actualizaciones.
- **FFmpeg (opcional):** No es necesario para reproducir música estándar, analizar tu biblioteca ni exportar mezclas en WAV. Instalar FFmpeg (o indicar su ruta en **Configuración**) habilita la reproducción automática sin pérdida de archivos **`.m4a` con FLAC o ALAC embebido**, exportación de mezclas a **MP3** o **FLAC**, edición directa de metadatos en disco, extracción auxiliar de audio Stream y análisis DSP asistido por FFmpeg.

## Funcionalidades principales

### Motor híbrido Local + Stream DeckMix
- **Switch global `Local | Stream` y modo de inicio configurable:** Alterná al instante entre tu biblioteca local y **Stream DeckMix** desde la barra superior sin cortar la música, con Inicio unificado, buscador único (`Ctrl+K`), detección reactiva de estado sin conexión y selector de **Modo al abrir DeckMix** (`Local` o **Stream**) en **Configuración**.
- **Prioridad local y matching mejorado en Stream:** Si una canción existe en disco, se reproduce siempre de forma local incluso en modo Stream; además, el emparejamiento respeta alfabetos Unicode (japonés, coreano, chino, cirílico, etc.), prioriza cercanía de duración y evita versiones remix o cover no pedidas.
- **Playlists híbridas e importación desde enlaces y CSV:** Combiná canciones locales y de Stream dentro de las mismas playlists y Tus me gusta, con emparejamiento progresivo en segundo plano para bibliotecas locales e importador compatible con **enlaces públicos de playlists y álbumes** (desde el menú del Sidebar o pegando el enlace directamente en el buscador global `Ctrl+K`) y archivos **`.csv`** (modos **Híbrido**, **Solo Local** o **Solo Stream**).
- **Caché verificada de Stream para DSP y Auto-Mix:** Inicio instantáneo de streaming para escucha normal y caché local bajo demanda para obtener onda, BPM y tonalidad exactos y habilitar Auto-Mix en vivo con temas de Stream.
- **Reproducción local directa y controles Master:** Reproduce `FLAC`, `MP3`, `WAV`, `OGG`, `M4A`, `MP4`, `AAC`, `OPUS` y `WEBM` directo desde disco con bajo consumo de RAM; salida limpia al 100 % de volumen sin saturación; crossfade configurable (`0` a `12 s`, `0 s` gapless) y micro-fades sin clics; ecualizador gráfico Master de **5, 10 o 15 bandas** con presets, **factor Q** (`0.5`–`4.0`) y bypass real; **balance estéreo L/R** y modo Mono; Auto-Gain (`-11 / -14 / -18 LUFS`) con limitador Master de seguridad; y temporizador de apagado (Sleep Timer) con fade-out suave.

### Modo Mix DJ, Stems y soporte de hardware
- **Modo Mix de doble deck y Auto-Mix procedural:** Activable de forma independiente por playlist, álbum, Tus me gusta o biblioteca, con canvas de ondas RGB despejado y barra de controles inferior dedicada, desplazamiento horizontal con zoom, minimapa y **modo Mano (`H`)**, modo **"Mover cruce"** (`W`, `[` / `]`), grilla de beats/compases, beatmatching en vivo con **Key Lock / Master Tempo**, **Key Shift** armónico (`-4` a `+4` semitonos), **Hot Cues (`C1`–`C4`)** persistentes, presets automáticos de transición (`Onda`, `Melt`, `Slam`) y atajos dedicados del editor (`1`–`6`, `Espacio` / reinicio por doble tap, `?`).
- **Separación de Stems con IA:** Separación en segundo plano en **Base / Instrumental** y **Voz** con caché persistente, ganancias en vivo por deck y edición de curvas de stems directamente dentro del Editor Mix.
- **Loops cuantizados, Beatjump, Smart Set Order y Sampler:** Controles de loop cuantizado al compás, saltos Beatjump, sampler de teclado sincronizado al beat (`0`–`9`) y **Smart Set Order** para reordenar playlists automáticamente por compatibilidad armónica Camelot, cercanía de BPM y flujo de energía.
- **Preescucha CUE, salidas de audio y controladoras MIDI DJ:** Selector de dispositivo de salida principal con salida secundaria opcional para **preescucha CUE**, cabezal CUE a 60 fps, volumen CUE inteligente y soporte para **controladoras MIDI DJ** con **MIDI Learn**.

### Interfaz liviana, personalización y Mini reproductor
- **Base de escritorio liviana y nativa:** Descarga mucho más compacta (`5.91 MB` frente a `108.92 MB` en `v1.3.6`, `-94.6 %`), modo Stream nativo sin procesos auxiliares en segundo plano, arranque rápido, sin destellos de consolas y modo de ahorro automático cuando la ventana pierde foco o está oculta (sin afectar el audio ni el Modo Mix).
- **Color de acento dinámico e interfaz a 60 FPS:** Elegí un color personalizado, sincronizalo con el **color de acento de Windows** o adaptalo dinámicamente a la **portada de la canción activa**, junto a listas virtualizadas a 60 FPS, scroll unificado, Nivel de zoom visual (`70 %`–`130 %`), hub de Configuración por categorías con buscador bilingüe y barra de reproducción limpia con menú contextual de 3 puntos para Loops, Stems y Temporizador.
- **Integración con Windows:** Barra de título oscura personalizada, memoria de tamaño/posición entre monitores, pantalla completa con `F11`, botones en la vista previa de la barra de tareas (*Anterior*, *Reproducir / Pausar*, *Siguiente*, *Me gusta*), barra de progreso nativa, **icono en la bandeja del sistema (System Tray)** con menú rápido y opción de minimizar al cerrar, y Drag & Drop de carpetas y archivos de audio sueltos. *(Nota: los atajos globales configurables volverán en próximas actualizaciones `v1.4.x`.)*
- **Mini reproductor flotante:** Ventana siempre visible con portadas locales y de Stream sincronizadas en 3 tamaños adaptativos — barra compacta (con Anterior/Play/Siguiente), portada grande con color dinámico y controles al pasar el mouse, y fila de reproducción interactiva con ajustes y volumen.

### Biblioteca inteligente, letras sincronizadas y utilidades
- **Análisis musical automático (DSP):** Detección en segundo plano de BPM, tonalidad musical y código Camelot, sonoridad LUFS, frases (`Intro`, `Drop`, `Outro`) y ondas RGB, con inicio diferido para que saltar rápido de canción siga siendo instantáneo.
- **Gestión viva de carpetas:** Vinculación de múltiples carpetas locales con detección automática de cambios en tiempo real, limpieza segura de pistas sin archivo dentro de carpetas conectadas (sin tocar discos desconectados), limpieza manual en Configuración y acceso directo `"Mostrar en el Explorador de archivos"`.
- **Letras sincronizadas y vista ampliada:** Lectura prioritaria de archivos `.lrc` locales y búsqueda online en LRCLIB con validación estricta de duración, ajuste fino de sincronización, selector de versiones, tarjeta compacta fluida y vista ampliada / Pantalla completa unificada con visualizador de espectro en vivo.
- **Descubrimiento y utilidades:** **Deck Mixes** automáticos, playlists automáticas por reproducciones, Radio de canción y Autoplay inteligente, estadísticas **Wrapped** locales en un Perfil editable, **Detector de duplicados** con envío opcional a la Papelera, exportación/importación de playlists en JSON y respaldo/restauración completo.

### DeckMix Remote (Wi-Fi), Discord RPC, API de complementos y actualizaciones
- **DeckMix Remote:** Control remoto en red local protegido con PIN con interfaz web móvil moderna, degradados dinámicos extraídos de la portada, portadas sincronizadas, letras en vivo con salto al tocar cada verso, paneles de **Fila**, **Connect**, **Playlist** activa y **Menú de pista**, control rápido de volumen y **reproducción directa de audio Wi-Fi en el teléfono** con controles en pantalla de bloqueo y Bluetooth.
- **API local de complementos v1:** API local accesible únicamente en `http://127.0.0.1:38471/api/addon/v1` para que complementos externos consulten el estado y la cola de reproducción y envíen comandos básicos con vinculación protegida por token, aviso no bloqueante y administración de vinculados/bloqueados desde **Configuración**.
- **Discord Rich Presence:** Integración con estado `Listening` mostrando el tema activo debajo de tu perfil junto a la portada del álbum obtenida online automáticamente (silenciosa cuando Discord está cerrado o sin internet).
- **Actualizaciones integradas:** Permite buscar nuevas versiones, ver el progreso de descarga e instalar actualizaciones directamente desde la propia aplicación.
- **Bienvenida, Modo desarrollador, exportación Mix y editor de tags:** Asistente inicial de 4 pasos, Modo desarrollador opcional con avisos técnicos detallados, exportación offline de mezclas a **WAV** (integrado) o **MP3 / FLAC** (con FFmpeg opcional) y edición directa de metadatos en disco.

## Capturas de pantalla

Las siguientes imágenes son capturas de ejemplo de cómo se ve DeckMix una vez cargada una biblioteca de música (la aplicación no incluye archivos de audio).

### Inicio y Deck Mixes
![Vista de Inicio con biblioteca, accesos rápidos y Deck Mixes](screenshots/español/home.jpg)

### Biblioteca local
![Vista de Biblioteca local con lista de canciones, controles de análisis DSP y Modo Mix](screenshots/español/library.jpg)

### Vista ampliada (escenario de portada)
![Vista ampliada con portada centrada, Radio de canción y temas relacionados](screenshots/español/stage-view.jpg)

### Letras sincronizadas
![Vista de letras sincronizadas con ajuste de offset y selector de versiones](screenshots/español/lyrics.png)

## Historial de cambios

Consultá [CHANGELOG.es.md](./CHANGELOG.es.md) para ver el historial completo de versiones y las novedades de la `v1.4.2`.

## Licencia

- **Licencia:** DeckMix Player Desktop es software gratuito de código cerrado únicamente para uso personal y no comercial (**Todos los derechos reservados**, Copyright (c) 2026 Thizi04). Consultá [LICENSE.es.md](./LICENSE.es.md) para ver los términos completos.

## ¿Buscás un reproductor para Android?

DeckMix Player Desktop está pensado para PCs con Windows. Si querés un reproductor liviano, sin anuncios y con diseño OLED para tu celular, probá **[Rune](https://github.com/RSDT-s/Rune)** ([sitio web](https://rsdt-s.github.io/Rune/)), un proyecto hermano para Android hecho en Kotlin y Jetpack Compose.
