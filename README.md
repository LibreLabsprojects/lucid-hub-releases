<p align="center">
  <img src="logo.png" alt="Logo de Lucid Hub" width="140">
</p>

<h1 align="center">Lucid Hub</h1>

<p align="center">
  Tu música y tus videos, en tu teléfono y en tu computador, sin anuncios. Con respaldo local y en la nube.
</p>

<p align="center">
  <a href="https://github.com/LibreLabsprojects/lucid-hub-releases/releases/latest"><b>⬇️ Descargar la última versión</b></a>
</p>

<p align="center">
  <b>Español</b> · <a href="README.en.md">English</a>
</p>

---

Lucid Hub es un reproductor para la música y los videos que ya tienes en tu teléfono Android o en tu computador con Linux.

**Videos:** colecciones de series y películas, casi cualquier formato, subtítulos, ventana pequeña, **enviar a la TV** y **compartir videos con teléfonos cercanos**.

**Música:** playlists, letras con karaoke y traducción, carátulas, ecualizador, temas (incluidos los retro con aspecto de MP3), copias de seguridad, **compartir música con teléfonos cercanos y sincronizar tus teléfonos, sin internet**.

**En el computador (Linux, versión de prueba):** tu música con carpetas, videos con portadas grandes, copia en la nube y **compartir y sincronizar con tu teléfono** por tu Wi-Fi.

**Entre tus aparatos:** con tu cuenta de Google (opcional), el video que dejas a medias en el teléfono sigue en el computador, y al revés.

La app está en **español e inglés**.

Este repositorio es solo para **descargar la app**. Cada versión está en [Releases](https://github.com/LibreLabsprojects/lucid-hub-releases/releases), con sus novedades.

## ¿Cuál descargo?

En cada versión hay tres archivos:

| Archivo | Para quién |
|---|---|
| **`LucidHub-x.x.x.apk`** | **Casi todos los teléfonos.** Empieza por este. |
| **`LucidHub-x.x.x-32bits.apk`** | Teléfonos con Android de 32 bits: úsalo **si el otro dice "App no instalada"** o "El paquete no es válido". |
| **`LucidHub-x.x.x-x86_64.AppImage`** | **Computadores con Linux** (versión de prueba). |

Pistas de que tu teléfono es de 32 bits:

- Es **económico o tiene varios años** (por ejemplo, de 2020 o antes).
- Tiene **2 GB de RAM o menos**.
- Trae **Android 9 o anterior**, o es una edición **Android Go**.

Ojo: lo que cuenta es el **Android que trae**, no solo el procesador. Hay teléfonos con procesador de 64 bits que vienen con Android de 32 bits para ahorrar memoria. Si quieres saberlo con seguridad, una app como **CPU-Z** lo muestra en *Sistema → Arquitectura del kernel* (`armv7` o `armeabi-v7a` es 32 bits; `aarch64` o `arm64` es 64 bits).

## Cómo instalarla

1. Abre [la última versión](https://github.com/LibreLabsprojects/lucid-hub-releases/releases/latest) y descarga el archivo que te corresponde (mejor con Wi-Fi: pesa unos 60 MB).
2. Ábrelo desde las notificaciones o desde la carpeta Descargas.
3. Si Android lo pide, permite **instalar apps de esta fuente** (es una app que no viene de Play Store).
4. Toca **Instalar**.

**Para actualizar:** desde la versión 1.6.0, la app te avisa en Inicio cuando hay una versión nueva y, si aceptas, la instala por ti (también en *Ajustes de la app → Buscar actualizaciones*). Si tienes una versión anterior, actualiza a mano una última vez: descarga la nueva (del mismo tipo: 32 bits si usabas esa) y ábrela. Se instala encima y conserva tus playlists, nombres, carátulas y ajustes.

Necesita **Android 7.0 o más nuevo**.

## En un computador con Linux (versión de prueba)

1. Descarga el archivo **`.AppImage`** de [la última versión](https://github.com/LibreLabsprojects/lucid-hub-releases/releases/latest).
2. Dale permiso para ejecutarse: clic derecho → *Propiedades* → *Permisos* → *Permitir ejecutar como programa* (o en una terminal: `chmod +x LucidHub-*.AppImage`).
3. Ábrelo con doble clic. No hace falta instalar nada más.
4. La primera vez, la app pregunta si quieres agregarla a tus aplicaciones: así aparece en el menú y en *«Abrir con…»* para tus canciones y videos.

Necesita un computador con procesador **Intel o AMD de 64 bits** y un Linux de los últimos años (**Ubuntu 22.04** o más nuevo, Linux Mint 21, Debian 12, Fedora, Arch…). Avisa cuando hay una versión nueva y, si aceptas, se actualiza sola.

- **Si no abre con doble clic,** ábrela desde una terminal con `./LucidHub-*.AppImage --appimage-extract-and-run`.
- **Si el teléfono no encuentra al computador** al compartir o sincronizar y tienes cortafuegos (por ejemplo `ufw`), abre los puertos de Lucid Hub para tu red local:
  ```
  sudo ufw allow from 192.168.0.0/16 to any port 47683:47685 proto tcp
  sudo ufw allow from 192.168.0.0/16 to any port 47683:47684 proto udp
  ```

## Privacidad

- Tu música y tus videos se quedan en tu teléfono o tu computador: nunca se suben a ningún lado.
- En el computador, la app solo lee las carpetas de música y videos que elijas (al principio, las de tu usuario).
- La app pide permiso para leer tu **música** y, solo al entrar a la sección Videos, tus **videos**. No lee tus fotos.
- Al **enviar un video a la TV**, va del teléfono a la TV por tu Wi-Fi, sin pasar por internet.
- Al **compartir o sincronizar con el computador**, todo va directo por tu Wi-Fi o por cable, sin pasar por internet.
- Al **compartir con un teléfono cercano**, las canciones y los videos van directo de un teléfono al otro, sin pasar por internet: si los dos están en el mismo Wi-Fi, por esa red (con una clave que solo conocen los dos); si no, por Bluetooth y Wi-Fi directo. Para buscar teléfonos, Android pide **"Dispositivos cercanos"** y **"Ubicación"**: la app no usa ni guarda tu ubicación, y solo los pide cuando entras a compartir.
- Se conecta a internet para buscar carátulas, nombres, letras y fotos de artistas en bases de datos abiertas (MusicBrainz, Cover Art Archive, LRCLIB y Wikimedia) y, si lo activas, en iTunes. Solo envía el nombre de la canción o del artista.
- Si buscas la portada de una serie o un anime, envía a TVmaze y AniList solo el nombre que escribes. Para traducir letras y subtítulos descarga paquetes de idioma una vez; la traducción se hace dentro del teléfono.
- Cada 6 horas, como máximo, la app pregunta aquí, en GitHub, si hay una versión nueva (se puede desactivar). Para instalar las actualizaciones, Android pide permitir que Lucid Hub **instale apps**, y siempre pregunta antes de instalar. En el computador, descarga la versión nueva junto a la actual y te pide reiniciar la app.
- La cuenta de Google es **opcional**: sirve para guardar en la nube tus copias de seguridad y el progreso de tus videos (el nombre, el tamaño y la duración del archivo, y hasta dónde lo viste; nunca el video). Solo tu cuenta puede leerlos desde la app. El progreso se guarda solo al iniciar sesión, no incluye los videos ocultos y se puede apagar en *Copia de seguridad*.

## Contacto

Sugerencias o problemas: **librelabsconsultas@proton.me**

Hecho por **Libre Labs**.
