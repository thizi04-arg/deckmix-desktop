[Read in English](./CHANGELOG.md)

# Historial de cambios (DeckMix Player)

Registro cronológico de versiones y mejoras implementadas en DeckMix Player, ordenado de la versión más reciente a la más antigua.

## [v1.4.5] - Motor Nativo en Rust, Base de Datos SQLite, Stems ONNX Multi-Núcleo y Mejoras del Editor Mix

*(Instalador Windows x64: `DeckMix.Player_1.4.5_x64-setup.exe`, `8.25 MB`, `SHA-256`: `A8CC4093CAF2FB052B33045498989C724CFBE3F5412B3F1588B47D8494E8E975`.)*

### Novedades y Mejoras
- **Motor nativo de análisis de audio en Rust:** Migrado el cálculo de BPM, tonalidad/Camelot, forma de onda, bandas RGB, perfil vocal, volumen/Auto-Gain y puntos CUE automáticos desde JavaScript a un motor nativo en Rust con decodificación progresiva y cancelación instantánea, levantando el límite de 38 MB en equipos con poca RAM.
- **Base de datos unificada en SQLite:** Migrados los metadatos de biblioteca, análisis, playlists, transiciones Mix, portadas y letras en caché desde archivos JSON separados e IndexedDB hacia una única base de datos SQLite (modo WAL) con migración automática única y respaldos seguros.
- **Letras online y color dominante nativos en Rust:** Movidas las búsquedas de letras online y la extracción del color dominante de portadas a Rust con caché multinivel y sin procesos auxiliares externos.
- **Red HTTPS nativa de Windows:** Reemplazadas las herramientas externas de descarga en actualizaciones, modelos de Stems, portadas del Control Remoto, Discord Rich Presence e importación de enlaces por transferencias HTTPS nativas de Windows con progreso en vivo y cancelación limpia.
- **Importación de canciones sueltas desde Spotify:** Ampliado el importador de enlaces públicos de Spotify para admitir canciones individuales además de playlists y álbumes.
- **Bloqueo estricto de ejes en todos los scrolls:** Bloqueado el desplazamiento horizontal accidental en vistas verticales (vistas principales, paneles laterales, modales, Mini Reproductor y Control Remoto) y el micro-scroll vertical en carruseles horizontales para una navegación limpia con touchpad multitouch.
- **Vigilancia de carpetas y detección de USB en vivo:** Añadida monitorización nativa de carpetas en Windows con 0 % de CPU en reposo y detección en vivo de conexión/desconexión de pendrives USB para actualizar la biblioteca sin reiniciar la app, permitir expulsión segura sin bloquear la unidad y seguir automáticamente los cambios de letra de unidad.
- **Atajos globales de teclado e inicio automático con Windows:** Añadidos atajos multimedia globales nativos (Reproducir/Pausar, Anterior, Siguiente) e inicio automático con Windows (incluyendo arranque silencioso minimizado en la bandeja del sistema).
- **Más barras, curvas de alta precisión y múltiples variantes de transición:** Ampliadas las opciones de solapamiento en Modo Mix hasta `24` y `32` compases (`2 / 4 / 8 / 12 / 16 / 24 / 32`), mejorada la precisión horizontal de los nodos de curva para cortes casi verticales, zoom de forma de onda hasta `8.0x` y automatización más fluida en vivo y exportación (~20 ms), y añadido soporte para guardar, nombrar, alternar y eliminar múltiples versiones de transición para las mismas dos canciones (conservando tempo, curvas, CUEs y Stems ONNX de cada variante).
- **Switch rápido de Modo Radio / Autoplay en la Cola:** Añadido un interruptor visible de Modo Radio / Autoplay directamente en el panel de Cola para activar o desactivar la continuación automática al terminar una lista en un clic.
- **Catálogo de modelos ONNX, 4 niveles de calidad, progreso en vivo y motor nativo multi-núcleo en Rust:** Añadido un catálogo de 5 modelos (`Inst HQ 3` por defecto, `Inst HQ 4`, `KARA 2`, `Voc FT` y `Kim Vocal 2`), cuatro niveles de calidad (**Rápida**, **Equilibrada**, **Alta precisión** y **Estudio 2 pasadas**), optimización de memoria WASM en equipos `<= 4 GB` de RAM para evitar saturación del disco, botón **Cancelar** instantáneo con progreso por bloque en vivo en el Editor Mix y Stems en tiempo real, y un motor nativo multi-núcleo opcional de ONNX Runtime en Rust (descargable bajo demanda, con respaldo automático a WASM) para separar mucho más rápido y con menor consumo de RAM.
- **Arranque más rápido, limpieza de herencia de Electron y menor consumo en reposo:** Aplicada carga bajo demanda a vistas y modales secundarios (reduciendo en más de un `30 %` la carga inicial al abrir la app), limpiado el código obsoleto heredado de Electron tras la migración a Tauri y eliminados bucles de espera en segundo plano para bajar el uso de CPU y RAM.
- **Instalador de Windows pulido:** Limpiada la imagen lateral del instalador NSIS para no mostrar una versión fija y refinada la instalación automática desde el actualizador integrado.
- **Verificación de seguridad del instalador (`DeckMix.Player_1.4.5_x64-setup.exe`):** análisis público en [VirusTotal (`1/70` detecciones)](https://www.virustotal.com/gui/file/a8cc4093caf2fb052b33045498989c724cfbe3f5412b3f1588b47d8494e8e975) (1 falso positivo heurístico de Microsoft `Trojan:Win32/Wacatac.B!ml` común en instaladores nuevos sin firma).

### Correcciones
- **Integración con Windows y arranque:** Corregido el minimizado a la bandeja al cerrar, bloqueos y fugas de recursos en la barra de tareas, notificaciones de USB y limpieza de vigilancia de carpetas, inicio automático y cambio de puerto del servidor de Control Remoto Wi-Fi, cambio sin bloqueos de modelos/motor ONNX mientras corren Stems y fiabilidad del actualizador (instalación automática, prevención de doble apertura y detección precisa de versiones).
- **Persistencia y migración a SQLite:** Corregida la pérdida de formas de onda y perfiles vocales al reiniciar, mantenidas intactas las playlists y transiciones personalizadas al limpiar la biblioteca, reforzada la recuperación de SQLite y verificación de respaldos al importar datos antiguos, y evitado que migraciones incompletas de IndexedDB queden marcadas como finalizadas.
- **Reproducción, Loops y Stems:** Corregidos los Loops cuantizados en modo streaming sin transición armada, corregidos casos borde al cancelar Stems (incluyendo cancelar Stems en vivo tras cambiar de tema y evitar que cancelar un análisis interrumpa exportaciones o edición de etiquetas), corregida la aplicación de Stems ONNX en la pista B entrante y pistas intermedias junto a Key Lock / Key Shift al exportar playlists mixeadas completas (`WAV`/`MP3`/`FLAC`), corregidos cortes prematuros o chasquidos al terminar ventanas de Stems en vivo y vistas previas largas, corregido el recorte de playlists Stream de más de 30 canciones en la cola, ampliado el análisis adaptativo para cruces de 24 y 32 compases y protegidos los archivos de audio externos sueltos ante reescaneos de carpetas.
- **Editor de Mix, Deshacer/Rehacer, persistencia del imán y caché de Stems:** Ocultado el botón **Guardar** cuando no hay cambios pendientes, permitida la expansión/contracción del editor sin pedir guardar ni perder zoom/vista/edición en curso (y bloqueada durante una separación activa de Stems), añadido historial completo de **Deshacer / Rehacer** (`Ctrl+Z`, `Ctrl+Y` / `Ctrl+Shift+Z`, `Ctrl+S` guardar y botones en cabecera), persistido el **imán de arrastre** (**Compás / Beat / Libre**) por transición y de forma global junto al modo RGB y formato de exportación, preservadas las curvas de Stems ONNX al importar/exportar JSON, indexado el caché de Stems en disco por rango temporal para que mover un punto o deshacer nunca pierda stems ya separados, y evitado el disparo prematuro de transiciones automáticas recién comenzada la pista entrante.
- **Drag & Drop y estabilidad de interfaz:** Corregidos falsos errores en Drag & Drop nativo y conflictos con zonas CSV, mejorada la navegación de pistas Stream y vistas de álbum/artista, corregido el arrastre de ventana del Mini Reproductor en Windows y corregidos el cierre de sesión, temporizador, conservación de posición al pasar del celular a la PC, controles deslizantes y desfase de letras sincronizadas en Control Remoto.

---

## [v1.4.2] - Integración Nativa de Stream, Controles de Windows, Menor Consumo y Correcciones

*(Instalador Windows x64: `DeckMix.Player_1.4.2_x64-setup.exe`, `5.91 MB`, `SHA-256`: `855A43F8483B991FE61A74C7995B4D2E2DA9C680A06F669109AD467748E57B2D`.)*

### Novedades y Mejoras
- **Modo Stream nativo sin proceso auxiliar en segundo plano:** Stream DeckMix ahora funciona de forma integrada y bajo demanda, sin procesos extra en Modo Local, liberando memoria automáticamente tras inactividad y reduciendo drásticamente el tamaño del instalador (`5.91 MB` frente a `31.81 MB` en `v1.4.0`, `-81.4 %` — `-94.6 %` frente a `v1.3.6` `108.92 MB`).
- **Optimización de RAM y CPU (especialmente en PCs de 4 GB):** Lectura de audio y modelos por bloques, renderizado incremental al exportar mezclas, gestión más estricta de caché y portadas en miniaturas optimizadas para la interfaz principal.
- **Integración con Windows restaurada:**
  - **Botones en la miniatura de la barra de tareas** (*Anterior*, *Reproducir / Pausar*, *Siguiente* y *Me gusta*) y **barra de progreso** sobre el icono de la app.
  - **Icono en la bandeja del sistema (System Tray)** con menú rápido (Mostrar/Ocultar, Reproducir/Pausar, Anterior, Siguiente, Salir) y soporte de **minimizar a la bandeja al cerrar**.
  - **Drag & Drop nativo de archivos sueltos**, borrado directo a la Papelera de reciclaje y control de energía nativo.
- **Búsqueda y perfiles de artista mejorados:**
  - Mejor detección y priorización de coincidencias exactas o por prefijo para **Álbumes** y **Artistas** en la vista **Todo**, junto a sugerencias clicables cuando un filtro no tiene resultados directos.
  - Nuevas píldoras **Canciones** y **Álbumes / Singles** dentro del perfil de artista en Stream.
- **Verificación de seguridad del instalador (`DeckMix.Player_1.4.2_x64-setup.exe`):** análisis público en [VirusTotal (`0/70` detecciones)](https://www.virustotal.com/gui/file/855a43f8483b991fe61a74c7995b4d2e2da9c680a06f669109ad467748e57b2d).

### Correcciones
- **Control Remoto Wi-Fi (`v1.4.0`):** Corregido el error que impedía cargar la interfaz web del control remoto en instalaciones reales y portables.
- **Audio en el celular vía Control Remoto:** Corregida la reproducción de pistas de Stream desde el navegador móvil.
- **Modo Stream:** Corregido el error que mostraba álbumes como si fueran canciones en perfiles de artistas, el problema de *Artista desconocido* en álbumes y sus pistas, las cabeceras que causaban `403` en fuentes alternativas, el margen de espera inicial para evitar errores `502` / timeout al abrir playlists mixeadas y el reintento automático cuando expira una URL.
- **Navegación en reproductor y barra lateral:** Corregidos los enlaces de título y artista en la barra inferior, *En reproducción*, *Acerca del artista*, *Cola* y *Recientes* para que las pistas de Stream abran su álbum o artista correspondiente y no una vista local vacía.
- **Mini Reproductor y estabilidad:** Corregida la pérdida de portada entre actualizaciones del Mini Reproductor, la importación de datos heredados, la sincronización de tiempo para la API local de complementos v1, la detección real de RAM del equipo y la verificación de integridad del actualizador.
- **Nota:** Los atajos globales configurables regresarán en próximas actualizaciones `v1.4.x`.

---

## [v1.4.0] - Nueva Base de Escritorio, Instalador de Windows, Actualizaciones Integradas y Migración Automática

*(Instalador Windows x64: `DeckMix.Player_1.4.0_x64-setup.exe`, `31.81 MB`, `SHA-256`: `9C1114BF7BD0F4063688B6378D7633C05B1DC05249AC39D0402E18A41EC3DF76`.)*

### Novedades y Mejoras
- **Base de escritorio renovada y mucho más liviana:** Reconstrucción de la base de escritorio logrando una descarga `70.8 %` más compacta (`31.81 MB` frente a `108.92 MB` en `v1.3.6`), arranque más rápido y mejor fluidez general, manteniendo reproducción Local y Stream, Modo Mix, Letras, Stems, Mini Reproductor, Control Remoto Wi-Fi, Discord Rich Presence y la API local de complementos v1.
- **Nuevo instalador de Windows:** Asistente de instalación renovado con selector de idioma (**Español** / **English**).
- **Actualizaciones integradas:** Permite buscar nuevas versiones, ver el progreso de descarga e instalar actualizaciones directamente desde la propia aplicación.
- **Migración automática e importación manual de datos anteriores:** Detecta e importa automáticamente tus datos de versiones previas al iniciar por primera vez e incluye el botón manual **Importar carpeta DeckMix-Data** en **Configuración** (con respaldo automático antes de reemplazar).
- **Verificación de seguridad del instalador (`DeckMix.Player_1.4.0_x64-setup.exe`):** análisis público en [VirusTotal (`1/65` detecciones)](https://www.virustotal.com/gui/file/9c1114bf7bd0f4063688b6378d7633c05b1dc05249ac39d0402e18a41ec3df76) (1 falso positivo heurístico de Microsoft `Program:Win32/Wacapew.C!ml` común en instaladores nuevos sin firma).

### Correcciones
- **Audio al 100 % sin saturación:** Ajuste de margen en la salida Master para evitar distorsión o clipping con el volumen al máximo.
- **Sin destellos de consolas en segundo plano:** Eliminada la aparición momentánea de ventanas de terminal al ejecutar tareas auxiliares.
- **Portadas sincronizadas en Mini Reproductor y Control Remoto Wi-Fi:** Corregida la coincidencia de portadas entre el panel principal y el Mini Reproductor, y restaurada la carga de carátulas en el Control Remoto móvil.
- **Configuración con touchpad:** Corregido el desplazamiento horizontal involuntario al navegar los ajustes con touchpad.
- **API local de complementos v1:** Corregido el orden de los datos enviados para que la pista actual se reporte con precisión.
- **Acerca de DeckMix:** Actualizada la información del entorno de ejecución en Configuración.
- **Nota:** Algunas integraciones menores con Windows (botones en la vista previa de la barra de tareas, icono en la bandeja del sistema y atajos globales) volverán en próximas actualizaciones `v1.4.x`.

---

## [v1.3.6] - API Local de Complementos v1, Ahorro de Recursos y Prioridad Local en Stream

*(Ejecutable portable: `DeckMix-Player-Portable-1.3.6-x64.exe`, `108.92 MB`, `SHA-256`: `62A2787BBD7F75A4267BE84502B6B6427CEE6C34C435A31AEE219C9CD763632C`.)*

### Novedades
- **API local de complementos v1 (`http://127.0.0.1:38471/api/addon/v1`):**
  - API local accesible únicamente desde el mismo equipo con estado de reproducción, cola de solo lectura (hasta 100 temas) y comandos básicos (reproducción, volumen, silencio, salto, aleatorio, repetir y selección de pista en cola) protegidos por token de sesión.
  - Listas persistentes de complementos vinculados y bloqueados, aviso de vinculación no bloqueante (**Vincular** / **Ignorar**) y sección **Complementos locales (API)** en **Configuración** con interruptor de activación y botones para desvincular o desbloquear.

### Optimizaciones y Correcciones
- **Ajuste de audio:** Curva perceptiva de volumen, limitador Master refinado y latencia adaptada según la memoria del equipo.
- **Modo ahorro sin foco y con ventana oculta:** Pausa animaciones, transiciones, desenfoques, medidores, visualizador de espectro y refrescos visuales en segundo plano cuando la ventana no tiene foco o está oculta, manteniendo activos el audio y el Modo Mix.
- **Prioridad local y mejor coincidencia en Stream:** Siempre reproduce el archivo local cuando existe en disco incluso en modo Stream; preserva alfabetos Unicode (japonés, coreano, chino, cirílico, etc.), penaliza remixes o covers no pedidos y prioriza cercanía de duración.
- **Verificación de seguridad:** análisis público en [VirusTotal](https://www.virustotal.com/gui/file/62a2787bbd7f75a4267be84502b6b6427cee6c34c435a31aee219c9cd763632c).

---

## [v1.3.1] - Corrección de Stream en Portable, Actualizaciones sin Límite y Discord Oficial

*(Parche basado en `v1.3.0`. Ejecutable portable: `DeckMix-Player-Portable-1.3.1-x64.exe`, `SHA-256`: `354583D97D3DF1ACDB88F42F1C544D9B82D850F19A448971D1543C32FED0A1DD`.)*

### Correcciones y Mejoras
- **Corregida la carga de Stream DeckMix en la versión portable:** Eliminado el falso error de conexión al abrir el ejecutable desde cualquier carpeta.
- **Comprobación de actualizaciones sin errores de cuota:** Ajustada la verificación de nuevas versiones para evitar límites de consultas (`HTTP 403`) al buscar actualizaciones desde GitHub.
- **Discord Rich Presence listo para usar:** Incluido el identificador oficial de DeckMix Player por defecto para funcionar al activar la opción sin configuraciones manuales previas (manteniendo la opción de usar un ID personalizado en **Configuración**).
- **Verificación de seguridad:** análisis público en [VirusTotal (`0/64` detecciones)](https://www.virustotal.com/gui/file/354583d97d3df1acdb88f42f1c544d9b82d850f19a448971d1543c32fed0a1dd).

---

## [v1.3.0] - DeckMix Remote Fase 1, Importación de Playlists, Caché de Stream y Estabilidad

*(Incluye las funciones, optimizaciones y correcciones de las compilaciones internas `v1.2.3`, `v1.2.5`, `v1.2.7` y `v1.2.8`. Ejecutable portable: `DeckMix-Player-Portable-1.3.0-x64.exe`, `SHA-256`: `3A4465F0C4A7EF1EE8AF7E3FC9B04FB1ACBFD6D9A50359658CC2E543B597E60A`.)*

### Modo de Inicio, Mini Reproductor y Barra de Reproducción
- **Modo al abrir DeckMix (`Local` / `Stream`):** Nuevo selector en **Configuración -> Biblioteca y Archivos** para elegir con qué modo arranca la aplicación.
- **Correcciones en el Mini Reproductor:** Mejorada la carga de portadas en temas Stream y pistas híbridas, corregidos los controles al pasar el mouse en tamaño mediano/grande y optimizada la distribución en modo compacto (botón de pista anterior siempre visible).
- **Barra de reproducción más limpia:** Agrupados Loops cuantizados, Stems y Temporizador en un menú contextual de 3 puntos; el botón para abrir el panel derecho solo aparece cuando está oculto.
- **Empaquetado más liviano y avisos de actualización corregidos:** Actualizaciones apuntadas al repositorio oficial y reducción considerable del tamaño de la versión portable sin perder funciones.
- **Verificación de seguridad:** análisis público en [VirusTotal (`0/63` detecciones)](https://www.virustotal.com/gui/file/3a4465f0c4a7ef1ee8af7e3fc9b04fb1acbfd6d9a50359658cc2e543b597e60a).

### DeckMix Remote Fase 1 (Interfaz Móvil Renovada y Audio Wi-Fi)
- **Interfaz móvil rediseñada:** Degradados dinámicos según la portada, letra en vivo bajo la carátula, barra compacta al scrollear, vista completa de letras sincronizadas con salto al tocar cada verso, paneles de **Fila**, **Connect**, **Playlist** activa y **Menú de pista**, además de control rápido de volumen.
- **Audio Wi-Fi en el teléfono:** Reproducción directa en el celular con soporte para búsqueda dentro de la canción y controles en pantalla de bloqueo y Bluetooth, además de portadas en temas Stream y miniaturas en la fila.
- **Sincronización mejorada:** Actualización automática de letras al cambiar de canción y nuevos comandos remotos (reproducir, pausar, aleatorio y repetir).

### Importación de Playlists y Álbumes (Enlace Público y CSV)
- **Importador integrado:** Permite importar playlists y álbumes públicos mediante enlace o desde archivos `.csv` (compatible con exportaciones comunes), con modos **Híbrido (Local + Stream)**, **Solo Local** y **Solo Stream**, barra de progreso, cancelación y reporte de temas sin coincidencia.
- **Accesos rápidos:** Disponible desde el menú del panel lateral y pegando enlaces directamente en el buscador global (`Ctrl+K`).

### Caché de Stream y Auto-Mix en Vivo
- **Caché local bajo demanda:** Mantiene el inicio instantáneo en escucha normal y guarda pistas completas verificadas cuando se necesitan para análisis DSP exacto y transiciones de Auto-Mix en vivo con temas de Stream.
- **Sincronización de tempo, tonalidad y duración:** Reanálisis automático de análisis previos incompletos y alineación entre la duración real y las ondas mostradas en el Editor Mix.

### Estabilidad y Rendimiento General
- Correcciones de sincronización y cierre limpio en streaming, descargas de modelos, control remoto, Discord, audio, letras y modo Mix.
- Mejoras de fluidez y reducción de uso de memoria en listas grandes, vistas de Stream, portadas y visualizador de espectro.

---

## [v1.2.8] - Modo Global Stream DeckMix, Playlists Híbridas, Stems y Discord RPC v2

*(Compilación interna basada en `v1.2.7`.)*

### Stream DeckMix y Playlists Híbridas
- **Switch global `Local | Stream`:** Cambio fluido entre biblioteca local y streaming sin cortar la música, con Inicio unificado, buscador único (`Ctrl+K`), vistas de álbum/artista y portadas cuadradas sin franjas negras.
- **Playlists híbridas:** Soporte para agregar temas de Stream a playlists y Tus me gusta, con emparejamiento progresivo en segundo plano para bibliotecas locales y etiquetas de origen `(local)`, `(stream)` o `(stream y local)`.

### Stems, Smart Set Order, Loops y Sampler
- **Separación de Stems con IA:** Separación en **Base / Instrumental** y **Voz** con caché persistente, ganancias independientes por deck y edición de curvas en el Editor Mix.
- **Smart Set Order:** Reordenamiento automático de playlists según compatibilidad armónica Camelot, cercanía de BPM y energía.
- **Loops cuantizados, Beatjump y sampler:** Controles de loop al compás, saltos rápidos y sampler por teclado (`0`–`9`).

### Discord Rich Presence v2, Offline Seguro y Escritorio
- **Discord mejorado:** Muestra la canción bajo el perfil junto a la portada online obtenida automáticamente, con protección contra envíos excesivos al saltar pistas rápido.
- **Detección offline:** Avisos claros sin conexión y vuelta limpia al modo local sin generar errores ni dejar canciones cargando indefinidamente.
- **Arrastrar y soltar nativo:** Importación directa de carpetas y archivos de audio sueltos en la ventana.

---

## [v1.2.7] - Acento Dinámico, Ajustes por Categorías, Scroll Fluido y Auto-Mix Adaptativo

*(Compilación interna basada en `v1.2.5`.)*

- **Color de acento dinámico:** 4 modos (clásico, personalizado, color de Windows y color extraído de la portada activa), sincronizados con el logo y el mini reproductor.
- **Configuración por categorías:** Hub ordenado con tarjeta de perfil, categorías claras, buscador global entre secciones y reinicio de scroll al navegar.
- **Auto-Mix adaptativo:** Generación inteligente de curvas de volumen, ecualización, filtros y efectos según cada par de canciones, con 4 variantes creativas al volver a pulsar `Auto`.
- **Scroll virtualizado a 60 fps y estabilidad gráfica:** Navegación fluida en playlists y bibliotecas grandes y mayor estabilidad de memoria en Windows.

---

## [v1.2.5] - Mejoras del Modo Mix, Modales Propios, Playlists JSON y Buscador

*(Compilación interna basada en `v1.2.3`.)*

- **Mejoras de audio en Modo Mix:** Transiciones más naturales al cambiar tempo o tono, estabilización gradual de BPM tras el cruce, selector de hasta 3 puntos óptimos de mezcla y vista previa resincronizada al editar controles.
- **Diálogos integrados y menús contextuales:** Confirmaciones con estética propia de DeckMix (reemplazando alertas genéricas) y menús clic derecho unificados en toda la app.
- **Exportación e importación de playlists en JSON:** Conserva pistas y transiciones Mix asociadas con emparejamiento automático contra la biblioteca local.
- **Buscador mejorado:** Filtro independiente por lista, limpieza automática al salir de Buscar e historial de las últimas 3 búsquedas recientes.

---

## [v1.2.3] - Mantenimiento, Correcciones y Optimización Interna

*(Basada en `v1.2.1`.)*

- Correcciones de sincronización al adelantar o retroceder pistas en Modo Mix y pre-escucha CUE, especialmente con archivos de alta duración o bitrate variable.
- Mejoras en el manejo de archivos `.m4a` sin pérdida, respaldos, detección de duplicados y estabilidad general de la interfaz.
- Menor uso de CPU y memoria mediante optimizaciones de renderizado y cachés acotadas.
- Paridad completa de traducciones español/inglés y refinamiento de la marca visual.

---

## [v1.2.1] - EQ Master Configurable, Balance Estéreo, Bienvenida y `.m4a` Sin Pérdida

*(Incluye las mejoras de Modo Mix de `v1.1.1`.)*

- **Ecualizador gráfico Master de 5 / 10 / 15 bandas y factor Q:** Selector de bandas con remuestreo suave, migración automática de perfiles previos y bypass real.
- **Balance estéreo L/R:** Control izquierdo/derecho (`-100 %` a `+100 %`) con centrado rápido y bypass real junto al modo Mono.
- **Asistente de bienvenida (4 pasos):** Configuración inicial de idioma, carpeta, preferencias y resumen de Modo Mix (reabrible desde **Acerca de DeckMix**).
- **Modo desarrollador opcional:** Avisos técnicos no bloqueantes con detalle desplegable y copiado rápido (desactivado por defecto).
- **Reproducción automática `.m4a` sin pérdida (FLAC / ALAC):** Soporte transparente usando FFmpeg opcional con caché local acotada.
- **Verificación de seguridad:** análisis público en [VirusTotal (`0/62` detecciones)](https://www.virustotal.com/gui/file/01aa54de6b620d2fc391ff787f93e81fe0cbab965b26c25d3f0110f41783b3e1) (`SHA-256`: `01AA54DE6B620D2FC391FF787F93E81FE0CBAB965B26C25D3F0110F41783B3E1`).

---

## [v1.1.1] - Actualización del Modo Mix

*(Compilación interna incluida en `v1.2.1`.)*

- **Canvas despejado y barra de controles inferior:** Reubicación de botones fuera del centro de las ondas.
- **Zoom y navegación horizontal con minimapa:** Barra arrastrable, modo **Mano (`H`)**, desplazamiento con rueda/trackpad y zoom anclado al cursor.
- **Modo "Mover cruce" (`W`, `[` / `]`):** Desplaza ambas pistas manteniendo las curvas ancladas a la música.
- **Cabezal CUE en vivo, atajos del editor y volumen CUE inteligente:** Atajos `1`–`6`, `Espacio` / doble tap para reiniciar (configurable), `?` para ver ayuda, fades suaves y doble control de volumen cuando CUE usa salida independiente.
- **Correcciones:** Trazado exacto de curvas al hacer zoom, sincronización precisa tras buscar dentro de la canción, transiciones sin microcortes y avance correcto de playlists.

---

## [v1.0.1] - Parche Día Uno de la Compilación Portable

*(Incluida en la publicación `v1.0.0` de GitHub.)*

- Correcciones de selectores de archivos, carga confiable del icono de bandeja, reapertura rápida del mini reproductor y ajustes visuales en la vista de letra.

---

## [v1.0.0] - Primera Versión de Escritorio para Windows

- **Aplicación de escritorio portable con almacenamiento propio:** Carpeta `DeckMix-Data` junto al ejecutable sin escribir en `%APPDATA%`.
- **Reproducción local instantánea y optimizada para 4 GB RAM:** Bajo consumo de memoria y análisis DSP diferido/cancelable al saltar canciones.
- **Integración con Windows:** Barra de título oscura, memoria de ventana entre monitores, `F11`, bandeja del sistema, botones en barra de tareas, progreso en el icono, Jump List, atajos globales, prevención de suspensión, inicio con Windows y asociación `"Abrir con DeckMix"`.
- **Mini reproductor flotante:** Ventana sin marco siempre visible con 3 tamaños adaptativos, portada dinámica, cola interactiva y volumen.
- **Audio avanzado y extras:** Exportación offline a WAV, MP3 y FLAC (con FFmpeg opcional), editor directo de metadatos en disco, selector de salida principal y preescucha CUE, controladoras MIDI DJ con MIDI Learn, Control Remoto Wi-Fi con PIN y Discord Rich Presence.
- **Interfaz bilingüe ES/EN:** Traducción completa y buscador de Configuración en ambos idiomas.

---

## [v0.9.0-beta] - Rendimiento, Utilidades, Pantalla Completa y Bilingüe ES/EN

- Optimización del análisis DSP en paralelo y mejor gestión de memoria para equipos de 4 GB de RAM.
- Vista ampliada y Pantalla Completa unificadas con visualizador de espectro en vivo.
- Mini reproductor flotante redimensionable en 3 modos.
- Respaldo/restauración portátil en JSON, detector de duplicados, nivel de zoom (`70 %`–`130 %`), restauración de última sesión pausada y soporte bilingüe inglés/español.

---

## [v0.8.0-beta] - Letras Sincronizadas, Perfil Local y Playlists Automáticas

- Letras sincronizadas con soporte `.lrc` local, búsqueda online, ajuste manual de sincronización y selector de versiones.
- Perfil local editable con estadísticas **Wrapped**, **Deck Mixes** automáticos, Radio de canción, Autoplay inteligente y playlists automáticas por reproducciones.
- Crossfade configurable (`0`–`12 s`), ecualizador Master, modo Mono, Auto-Gain LUFS, Sleep Timer y micro-fades suaves.

---

## [v0.7.0-beta] - Motor de Audio Avanzado y Transiciones Algorítmicas

- **Key Lock / Master Tempo** y **Key Shift** armónico (`-4` a `+4` semitonos).
- Exportación offline de mezclas a `.wav`.
- Activación independiente de Modo Mix por lista y cálculo inteligente de puntos de transición con presets `Onda`, `Melt` y `Slam`.

---

## [v0.6.0-beta] - Efectos FX, Frases y Ondas RGB

- Edición directa de nodos sobre ambas ondas para Volumen, Ecualizador, Filtro y Efectos.
- Efectos **Echo Out** sincronizado al BPM y **Reverb Wash**.
- Detección automática de volumen (Auto-Gain), frases musicales (`IN`, `DROP`, `OUT`), ondas RGB con zoom, Hot Cues (`C1`–`C4`) y medidor de nivel Master.

---

## [v0.5.0-beta] - Cola Interactiva y Navegación Unificada

- Cola de reproducción interactiva, favoritos (`Tus me gusta`), playlists fijadas e historial reciente.
- Buscador unificado (`Ctrl+K` / `/`), carruseles en Inicio, barra lateral colapsable, vistas de Álbum y Artista y reordenamiento armónico.

---

## [v0.4.0-beta] - Rediseño de Escritorio e Interfaz de Modo Mix

- Nuevo diseño oscuro con paneles laterales redimensionables.
- Vinculación de carpetas locales sin copiar archivos y panel de edición de transiciones con curvas de Volumen, EQ y Filtro.

---

## [v0.3.0-beta] - Modo Mix Manual

- Editor visual de doble onda con grilla de beats/compases, edición de curvas, presets clásicos, beatmatching automático y guardado/exportación de transiciones.

---

## [v0.2.0-alpha] - Análisis Musical y Navegación de Biblioteca

- Navegación por Artistas y Álbumes con ordenamiento por BPM y tonalidad Camelot.
- Análisis automático en segundo plano (ondas, BPM, tonalidad) y edición manual protegida.

---

## [v0.1.0-alpha] - Reproductor Local Inicial

- Carga de carpetas y archivos locales (`MP3`, `WAV`, `FLAC`, `OGG`).
- Indexación de metadatos y carátulas, playlists con reordenamiento manual, motor de doble deck e interfaz oscura inicial.
