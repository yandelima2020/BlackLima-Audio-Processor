# BlackLima Audio Processor

Estudio de audio en español para Windows y Android. Convierte vídeos en pistas AAC, MP3, WAV, FLAC o M4A, añade carátulas cuadradas y sincroniza letras. También incluye separación de voces, detección de tempo y herramientas de producción para Suno.

## Novedades de la versión 4.5.0

En **Vídeo a audio**, elige **Enlace de YouTube, Instagram o TikTok**, pega la URL de una publicación pública, elige el nombre, formato y bitrate y pulsa **Descargar audio**. Al actualizar, las novedades de la versión aparecen al abrir el estudio. Pulsa **Entendido** para guardar la lectura en ese dispositivo.

El motor de enlaces se ejecuta en el dispositivo. Las descargas dependen de que la plataforma permita acceder a esa publicación. Algunas requieren inicio de sesión o restringen las peticiones.

## Descargar e instalar

Abre la [última versión estable](https://github.com/yandelima2020/BlackLima-Audio-Processor/releases/latest).

| Dispositivo | Descarga | Instalación |
| --- | --- | --- |
| Windows de 64 bits | Archivo terminado en `-Windows.zip` | Extrae el ZIP completo y abre `Windows/BlackLima Audio Processor.cmd`. |
| Android | Archivo terminado en `-Android.apk` | Abre la APK en el móvil y pulsa **Instalar** o **Actualizar**. |

A partir de la 4.4.1, cada vez que abres la aplicación se comprueba si hay una versión estable más reciente para tu dispositivo. Pulsa **Actualizar** para descargarla desde la aplicación. En Windows se verifica el paquete y se abre la nueva versión. En Android se verifica la APK y aparece la confirmación de instalación del sistema. También puedes elegir **Ahora no**. El estudio funciona sin conexión.

## Código

La aplicación para PC está en `Windows/app` y la interfaz nativa de Android en `Codigo_Android/app/src/main`. Las instrucciones de uso y compilación se encuentran en [Windows](Windows/LEEME.md) y [Android](Codigo_Android/README.md).

Para ejecutar el código de Windows con Python 3.12 de 64 bits, instala Pillow y Mutagen en ese intérprete y ejecuta `python Windows/app/app.py`. Para convertir vídeo, coloca FFmpeg en `Windows/tools/ffmpeg.exe`. La descarga oficial de BlackLima para Windows incluye Python, las dos bibliotecas y FFmpeg.

## Publicar una actualización

1. Actualiza las versiones de la aplicación, el lanzador y la compilación de Android. Incrementa también `versionCode` y firma la APK con el certificado de la entrega anterior.
2. Publica el código de esa versión y crea una release estable con una etiqueta como `v4.5.0`.
3. Adjunta `BlackLima-Audio-4.5.0-Windows.zip` y `BlackLima-Audio-4.5.0-Android.apk` antes de publicar la release. Sustituye `4.5.0` por la versión de la etiqueta, respetando mayúsculas y extensiones. Márcala como la última versión.

Cada dispositivo ofrece únicamente la descarga correspondiente a su plataforma.

Para reproducir el motor de enlaces de la 4.5.0, descarga el zipapp yt-dlp de la [versión 2026.11.23](https://github.com/yt-dlp/yt-dlp/releases/tag/2026.11.23) y los APK de referencia arm64-v8a y x86_64 de [youtubedl-android 0.18.1](https://github.com/yausername/youtubedl-android/releases/tag/0.18.1). Con Node.js para Windows v24.22.3 ejecuta `python prepare_link_engine.py CARPETA_APK RUTA_YT_DLP RUTA_NODE_EXE`. Luego compila Android o empaqueta la carpeta Windows con su runtime y FFmpeg. El script verifica los APK y extrae las bibliotecas que corresponden a cada arquitectura.

Con cada actualización edita `Windows/app/release-notes.json` y copia el mismo contenido a `Codigo_Android/app/src/main/assets/release-notes.json`. El campo `version` debe coincidir con la versión instalada. El campo `items` contiene las novedades y correcciones que se muestran al usuario.
