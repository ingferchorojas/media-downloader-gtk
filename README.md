# Media Downloader GTK

[![Descargar v1.1.0 para Ubuntu 24.04 amd64](https://img.shields.io/badge/Descargar-v1.1.0%20%C2%B7%20Ubuntu%2024.04%20amd64-2563eb?style=for-the-badge)](https://github.com/ingferchorojas/media-downloader-gtk/releases/download/v1.1.0/media-downloader-gtk_1.1.0-1_amd64.deb)

**[Guía de instalación en español](docs/INSTALL.es.md)** · [Notas de la versión](docs/RELEASE_NOTES.md) · [Todas las versiones](https://github.com/ingferchorojas/media-downloader-gtk/releases)

Descarga videos o convierte listas a MP3 desde una interfaz en español. El instalador
publicado está preparado para **Ubuntu 24.04, amd64 (Intel/AMD de 64 bits)**.
Otros sistemas requieren una compilación y pruebas propias.

Interfaz de escritorio nativa para Linux que usa [yt-dlp](https://github.com/yt-dlp/yt-dlp).
Está escrita en C11 con GTK4, GLib y GIO. Permite analizar y descargar video y
audio autorizados sin cuentas, servidor propio, publicidad ni telemetría. La
interfaz está en español y la documentación para colaboradores está en inglés.

## Funciones

- Análisis asíncrono de título, autor, duración, fuente, formatos y miniaturas disponibles.
- Video en MP4, WebM y MKV con selección de códecs compatibles. Solo se ofrecen las
  resoluciones que informa la fuente. La interfaz explica las incompatibilidades.
- Extracción de audio en MP3, M4A, Opus, FLAC y WAV mediante FFmpeg, con comprobación
  de los codificadores instalados.
- Progreso en JSON mediante `--progress-template`. Incluye bytes acumulados,
  tamaño total, velocidad, tiempo restante, fragmentos y etapas de procesamiento.
  Una descarga termina tras verificar el formato, esperar la salida del proceso
  y leer toda su salida, incluido el procesamiento de FFmpeg.
- Cola con dos descargas simultáneas por defecto, configurable de una a ocho.
  Permite cancelar grupos de procesos, reintentar, abrir la carpeta y quitar elementos.
- Análisis de los primeros 100 elementos de una lista, selección individual o
  completa y confirmación antes de añadirlos a la cola.
- Preferencias persistentes en un archivo privado de GLib, temas claro, oscuro y
  del sistema, notificaciones y apertura opcional de la carpeta al finalizar.
- Comprobación al inicio de versiones estables de yt-dlp y de la aplicación en
  GitHub, con un botón para actualizar yt-dlp y un enlace a las versiones nuevas.
- Nombres de archivo con espacios y caracteres Unicode.
- Código e icono originales con licencia MIT. yt-dlp y FFmpeg son dependencias externas.

![Media Downloader GTK 1.1.0 descargando el video oficial de Choosin’ Texas, de Ella Langley, en formato MP4](docs/images/main-window.png)

## Requisitos

Ubuntu 24.04 o una distribución compatible basada en Debian, GTK ≥ 4.6,
GLib/GIO ≥ 2.70, JSON-GLib ≥ 1.6, libsoup ≥ 3.0, yt-dlp ≥ 2023.03.04 y FFmpeg.
Los sitios cambian con el tiempo, por lo que conviene mantener yt-dlp actualizado.
Para extraer contenido de YouTube, las versiones actuales de yt-dlp también
requieren sus componentes EJS y un entorno JavaScript compatible.
Consulta la [guía oficial de configuración de EJS](https://github.com/yt-dlp/yt-dlp/wiki/EJS).

El paquete `.deb` de Ubuntu usa nombres de dependencias correspondientes a la ABI
de Ubuntu. Para Debian, compila el paquete en Debian.

La aplicación usa JSON-GLib para interpretar los metadatos y el progreso. Usa
libsoup para consultar y descargar actualizaciones por HTTPS, con operaciones
cancelables en segundo plano, tiempos de espera y límites de tamaño de respuesta.
Un proceso independiente y cancelable de yt-dlp obtiene las miniaturas y FFmpeg
las convierte a PNG.

## Instalar un paquete .deb

Después de compilar o descargar el paquete correspondiente a tu distribución,
ejecuta estos comandos para instalar, abrir o desinstalar la aplicación.

```sh
sudo apt install ./dist/media-downloader-gtk_1.1.0-1_amd64.deb
media-downloader-gtk
sudo apt remove media-downloader-gtk
```

La aplicación se ejecuta con una cuenta normal. APT instala las dependencias
declaradas, entre ellas yt-dlp y FFmpeg.

## Compilar desde el código fuente

```sh
sudo apt update
sudo apt install build-essential pkg-config meson ninja-build libgtk-4-dev \
  libglib2.0-dev libjson-glib-dev libsoup-3.0-dev yt-dlp ffmpeg dpkg-dev
meson setup build --prefix=/usr/local
meson compile -C build
meson test -C build --print-errorlogs
./build/media-downloader-gtk
```

El código usa las API de GTK 4.6 para mantener la compatibilidad con distribuciones
estables. Los encabezados de GTK se tratan como encabezados del sistema y las
comprobaciones de obsolescencia toman como referencia la versión mínima compatible.
Las advertencias del proyecto (`-Wall -Wextra -Wpedantic`) se tratan como errores.

Para instalar o desinstalar una compilación local, usa el comando correspondiente.

```sh
sudo meson install -C build
sudo ninja -C build uninstall
```

Para instalar solo en tu cuenta, configura un directorio de compilación aparte
con `--prefix="$HOME/.local"` y ejecuta `meson install` sin sudo. Si tienes las
herramientas locales de desarrollo en `.tools/`, puedes usarlas con
`scripts/dev-env.sh meson ...`. Una compilación normal funciona con las dependencias
del sistema.

## Uso

1. Pega una URL HTTP o HTTPS y pulsa **Analizar**. La descarga empieza cuando pulsas **Descargar**.
2. Revisa los metadatos, el formato y la resolución disponible. El botón con
   la nota musical selecciona el formato de audio guardado en las preferencias.
3. Elige una carpeta donde tengas permiso de escritura y pulsa **Descargar**.
4. Configura **Reintentos automáticos** entre 1 y 10. La preferencia se guarda y se
   aplica a la descarga, sus fragmentos y el procesamiento si falla. También se
   reintentan los fallos transitorios de metadatos o conexión. Las esperas son de
   3, 6, 12 y 24 segundos, con un máximo de 30 segundos entre intentos posteriores.
   La cancelación detiene los reintentos pendientes. Los reintentos de
   procesamiento reutilizan los archivos temporales y respetan el límite
   seleccionado. El botón de reintento de la fila usa la configuración vigente.
5. Para listas de reproducción, selecciona los elementos y, si quieres, activa
   **Numerar videos automáticamente** antes de confirmar. Los nombres llevan
   prefijos como `001 -` que conservan la posición original de cada video.
6. Usa los controles de cada fila para cancelar, reintentar, abrir la carpeta
   o quitar una descarga terminada de la lista.
7. **Limpiar descargas** quita de la lista las descargas completadas, canceladas
   o fallidas. Conserva los archivos guardados y los trabajos activos o en cola.
   El botón se habilita cuando hay filas que se pueden quitar.

Al cerrar con descargas pendientes, la aplicación pide confirmación.
**Cancelar todas** aparece cuando quedan dos o más trabajos pendientes,
incluye los que esperan en cola y pide confirmación. Si rechazas alguna de estas
confirmaciones, las descargas siguen en curso. Los archivos terminados se
conservan y puedes añadir descargas nuevas tras cancelar un lote. Al confirmar
el cierre, la aplicación cancela los trabajos activos y espera que sus procesos terminen.

Las descargas individuales activas aparecen primero, en el orden de la cola.
Mientras queden elementos pendientes de una lista de reproducción, sus filas
mantienen el orden original. El orden de visualización es independiente de la
programación de las descargas.

Los temas claro y oscuro usan las variantes de GTK, incluso con un tema de
escritorio exclusivamente oscuro o con `GTK_THEME` forzado. El botón de tema
alterna la apariencia y guarda la elección. **Sistema** restaura el tema del escritorio.

Cada elemento de la cola conserva el formato elegido. Las descargas y
conversiones se realizan en una carpeta temporal privada y oculta, dentro del
destino. Antes de mover el resultado a la carpeta de destino, FFprobe comprueba
la extensión, el contenedor y las pistas. La salida de audio debe usar el códec
solicitado y carecer de pistas de video, con la excepción de la portada. Una
conversión fallida u omitida se marca como error. Si ya existe un archivo válido,
se conserva. Si hay un archivo incompatible con el mismo nombre, la aplicación
avisa y lo conserva. Los trabajos fallidos mantienen los archivos temporales
para reintentar.

El progreso divide los bytes descargados acumulados por el tamaño combinado
de las pistas seleccionadas. Se usa el primer total disponible, sea exacto,
aproximado o calculado a partir de la tasa de bits y la duración. Las
estimaciones se marcan con `≈` y el total se actualiza al tamaño real al terminar
de bajar todas las pistas. Si falta el tamaño de alguna pista, el total aparece
como `—` y la barra muestra el progreso por pista, con recuento de fragmentos
para las transmisiones fragmentadas cuyo tamaño es estimado. El progreso solo
aumenta dentro de cada intento y queda limitado al 99 % hasta que termina el
procesamiento y el descargador sale correctamente.

El tamaño total corresponde a la descarga. El archivo final puede cambiar de
tamaño al combinar pistas o convertir. El tiempo restante se calcula con los
bytes pendientes y la velocidad actual. Los valores desconocidos aparecen
como `—`. Cancelar conserva los archivos parciales para reintentar.

La selección de audio prioriza el idioma original o predeterminado según
yt-dlp y después compara la tasa de bits. Si la fuente informa el idioma, se
muestra junto al selector de formato. Si no hay datos de idioma, se elige por
calidad. Los nombres conservan espacios y Unicode. yt-dlp adapta los caracteres
que el sistema de archivos no admite. Quitar una fila de la lista conserva los archivos.

Las preferencias se guardan en
`$XDG_CONFIG_HOME/media-downloader-gtk/preferences.ini`, por defecto
`~/.config/media-downloader-gtk/preferences.ini`. El historial y las URL se
mantienen durante la sesión. El archivo de preferencias carece de credenciales
y se conserva al desinstalar el paquete.

## Actualizaciones

Al abrir la ventana principal, la aplicación consulta en segundo plano las
últimas versiones estables publicadas en GitHub de yt-dlp y de la propia
aplicación. Las descargas locales siguen disponibles si falla la consulta, si
GitHub limita las solicitudes o si no hay una versión publicada. Puedes repetir
la consulta con el icono de actualización de la barra superior.

Cuando hay una versión más reciente, **Actualizar yt-dlp** descarga el
ejecutable oficial de Unix al pulsar el botón. Comprueba el SHA-256 publicado
por GitHub o en la lista oficial de sumas de verificación y ejecuta `--version`
antes de reemplazar el archivo de forma atómica. Una actualización fallida o
cancelada conserva el ejecutable anterior. La operación se realiza como usuario
normal, es independiente del paquete del sistema y está deshabilitada durante
el análisis o la descarga.

El ejecutable gestionado se guarda en
`$XDG_DATA_HOME/media-downloader-gtk/bin/yt-dlp`, por defecto
`~/.local/share/media-downloader-gtk/bin/yt-dlp`, y tiene prioridad sobre el del
sistema. El ejecutable oficial de Unix requiere Python ≥ 3.10. La extracción
actual de YouTube también requiere los componentes EJS y un entorno JavaScript
compatible. Si yt-dlp admite `--js-runtimes`, la aplicación habilita Deno ≥ 2.3
o Node ≥ 22 cuando los encuentra en `PATH`. Si el Node predeterminado es antiguo,
también busca versiones compatibles ya instaladas mediante NVM. La instalación
de estos entornos corresponde al usuario. La aplicación y la interfaz están escritas en C11.

**Descargar nueva versión** abre la página de la versión publicada para que puedas
descargar el paquete correspondiente. La aplicación comprueba las versiones en
GitHub Releases y delega la instalación en el usuario.

Las consultas a GitHub son anónimas y usan HTTPS. La aplicación carece de
telemetría y no envía las URL ingresadas, el historial, las preferencias ni las
credenciales.

## Pruebas

```sh
meson test -C build --print-errorlogs
python3 tests/run-integration.py
# Integración completa de GTK, opcional, en una pantalla virtual aislada:
sudo apt install xvfb dbus-x11 at-spi2-core
MD_TEST_UI=1 G_DEBUG=fatal-warnings GDK_BACKEND=x11 GSK_RENDERER=cairo \
  dbus-run-session -- xvfb-run -a python3 tests/run-integration.py
```

Las pruebas unitarias cubren la validación de URL, las unidades, el JSON válido y
malformado, la selección de códec y contenedor, las resoluciones ausentes, los
campos de progreso desconocidos, la cancelación y los reintentos de la cola, la
ejecución real de subprocesos y la persistencia de preferencias. También
comprueban el resultado, el fallo y la cancelación de procesos, incluidos los
descendientes tras la salida del proceso padre. Las pruebas de actualizaciones
cubren el orden numérico de versiones, la validación de URL, el rechazo de
borradores, la comprobación del hash, la conservación del ejecutable si falla
o se cancela la instalación y el reemplazo atómico.

Las pruebas de integración generan medios sintéticos originales con FFmpeg,
los sirven en la interfaz local y usan el motor real de la aplicación con
yt-dlp y FFmpeg. Combinan pistas DASH de video y audio en MP4 y MKV, y pistas
VP9/Opus en WebM. Comprueban la concurrencia, la cancelación de descargas
activas y los errores HTTP. Verifican las salidas con ffprobe y comprueban que
los archivos existentes se conserven. Python se usa solo para ejecutar las
pruebas. La integración gráfica acciona los controles reales para analizar,
descargar y cerrar la aplicación.

## Empaquetado

```sh
scripts/build-deb.sh build
```

El script prepara una instalación de Meson, deriva las dependencias de la ABI
con `dpkg-shlibdeps` y genera un `.deb` con propiedad de root mediante
`dpkg-deb`. El paquete contiene el binario, la entrada de escritorio, el icono
vectorial original, la licencia y los datos de derechos de autor. Las
dependencias se obtienen mediante APT. El prefijo de instalación se ajusta a
`/usr` para crear el paquete. Los metadatos de debhelper están en `packaging/debian`.

Puedes usar Docker para validar la instalación y la desinstalación en un contenedor.

```sh
docker run --rm --init -v "$PWD/dist:/packages:ro" \
  -v "$PWD/scripts/verify-package.sh:/verify-package.sh:ro" ubuntu:24.04 \
  sh /verify-package.sh /packages/media-downloader-gtk_1.1.0-1_amd64.deb
```

La prueba comprueba la resolución de dependencias de APT, la entrada de
escritorio, el enlazado dinámico, el inicio gráfico como usuario normal en
Xvfb y la desinstalación con APT.

## Arquitectura y contribuciones

- `window.c` contiene los controles de GTK y la interacción asíncrona.
- `video-info.c` valida los metadatos JSON y los elementos de listas de reproducción.
- `format-selector.c` selecciona contenedores, pistas compatibles y resoluciones reales.
- `downloader.c` gestiona la salida asíncrona de procesos, el progreso JSON y las dependencias.
- `download-manager.c` gestiona los trabajos independientes, el límite de la cola y los estados.
- `preferences.c` guarda las preferencias locales de GLib de forma atómica.
- `updates.c` consulta GitHub con límites y actualiza yt-dlp tras verificar el ejecutable.
- `engine.c` determina qué ejecutable de yt-dlp y qué entorno JavaScript usar.
- `utils.c` valida URL, duraciones, tamaños en bytes y destinos.

Pasa cada argumento del proceso como un elemento individual de `argv` y
termina la lista de opciones antes de las URL. Las entradas del usuario se
tratan como datos. `--ignore-config` evita que la configuración externa de
yt-dlp altere el comportamiento previsto. La interfaz y los estados de los
trabajos se actualizan en el contexto principal de GLib. La comprobación de
dependencias corre en segundo plano. Se lee toda la salida de los procesos
iniciados y se espera su terminación antes de liberar sus datos.

La integración continua de GitHub compila, prueba, empaqueta y verifica la
instalación en Ubuntu 24.04. El flujo de lanzamiento, de inicio manual, crea
un **borrador** a partir de una etiqueta estable existente y autorizada. El
propietario publica la versión en una acción aparte. Consulta la
[preparación de versiones](docs/RELEASE_NOTES.md) y la
[validación](docs/VALIDATION.md).

## Licencia, agradecimientos y uso permitido

Código y arte originales bajo licencia [MIT](LICENSE). Derechos de autor
© 2026 Fernando Rojas. Consulta las licencias del software externo en
[THIRD_PARTY.md](THIRD_PARTY.md). Gracias a los proyectos y colaboradores de
yt-dlp, FFmpeg, GTK, GLib y JSON-GLib.

Descarga únicamente contenido propio, de dominio público, con una licencia
que permita la descarga o para el que tengas autorización. Respeta los
derechos de autor, las condiciones del sitio y las leyes aplicables, también
si la descarga es para uso personal. El proyecto trabaja con el acceso normal de
yt-dlp, sin eludir DRM, extraer cookies del navegador, evadir la autenticación
ni sortear restricciones de acceso.

Repositorio [ingferchorojas/media-downloader-gtk](https://github.com/ingferchorojas/media-downloader-gtk).
Versión publicada [v1.1.0](https://github.com/ingferchorojas/media-downloader-gtk/releases/tag/v1.1.0).
