<p align="center">
  <img src="logo.png" alt="Lucid Hub logo" width="140">
</p>

<h1 align="center">Lucid Hub</h1>

<p align="center">
  Your music and your videos, on your phone and your computer, with no ads. With local and cloud backup.
</p>

<p align="center">
  <a href="https://github.com/LibreLabsprojects/lucid-hub-releases/releases/latest"><b>⬇️ Download the latest version</b></a>
</p>

<p align="center">
  <a href="README.md">Español</a> · <b>English</b>
</p>

---

Lucid Hub is a player for the music and videos you already have on your Android phone or your Linux computer.

**Videos:** collections of series and movies, almost any format, subtitles, a small floating window, **casting to your TV** and **sharing videos with nearby phones**.

**Music:** playlists, lyrics with karaoke and translation, covers, equalizer, themes (including retro ones that look like an MP3 player), backups, **sharing music with nearby phones and syncing your phones, without internet**.

**On your computer (Linux, trial version):** your music by folders, videos with large covers, cloud backup, and **sharing and syncing with your phone** over your Wi-Fi.

**Across your devices:** with your Google account (optional), the video you leave half-watched on your phone continues on your computer, and the other way around.

The app is available in **Spanish and English**.

This repository is only for **downloading the app**. Every version is in [Releases](https://github.com/LibreLabsprojects/lucid-hub-releases/releases), with its changes.

## Which file do I download?

Each version has three files:

| File | Who it is for |
|---|---|
| **`LucidHub-x.x.x.apk`** | **Almost every phone.** Start with this one. |
| **`LucidHub-x.x.x-32bits.apk`** | Phones with 32-bit Android: use it **if the other one says "App not installed"** or that the package is invalid. |
| **`LucidHub-x.x.x-x86_64.AppImage`** | **Linux computers** (trial version). |

Signs that your phone is 32-bit:

- It is a **budget phone or several years old** (for example, from 2020 or earlier).
- It has **2 GB of RAM or less**.
- It came with **Android 9 or earlier**, or with an **Android Go** edition.

Note: what matters is the **Android it came with**, not just the processor. Some phones with a 64-bit processor ship with 32-bit Android to save memory. To be sure, an app like **CPU-Z** shows it under *System → Kernel architecture* (`armv7` or `armeabi-v7a` is 32-bit; `aarch64` or `arm64` is 64-bit).

## How to install it

1. Open [the latest version](https://github.com/LibreLabsprojects/lucid-hub-releases/releases/latest) and download the right file for you (preferably on Wi-Fi: it is about 60 MB).
2. Open it from the notifications or from your Downloads folder.
3. If Android asks, allow **installing apps from this source** (the app does not come from the Play Store).
4. Tap **Install**.

**To update:** since version 1.6.0, the app tells you in Home when there is a new version and, if you accept, installs it for you (also in *App settings → Check for updates*). If you have an older version, update by hand one last time: download the new one (the same type: 32-bit if that is what you used) and open it. It installs over the old one and keeps your playlists, names, covers and settings.

Requires **Android 7.0 or later**.

## On a Linux computer (trial version)

1. Download the **`.AppImage`** file from [the latest version](https://github.com/LibreLabsprojects/lucid-hub-releases/releases/latest).
2. Allow it to run: right click → *Properties* → *Permissions* → *Allow executing file as program* (or in a terminal: `chmod +x LucidHub-*.AppImage`).
3. Double-click to open it. There is nothing else to install.
4. The first time, the app asks whether you want to add it to your applications, so that it appears in the menu and in *"Open with…"* for your songs and videos.

Requires a **64-bit Intel or AMD** computer and a recent Linux (**Ubuntu 22.04** or later, Linux Mint 21, Debian 12, Fedora, Arch…). It tells you when there is a new version and, if you accept, updates itself.

- **If it does not open with a double click,** open it from a terminal with `./LucidHub-*.AppImage --appimage-extract-and-run`.
- **If your phone cannot find the computer** when sharing or syncing and you use a firewall (for example `ufw`), open the Lucid Hub ports for your local network:
  ```
  sudo ufw allow from 192.168.0.0/16 to any port 47683:47685 proto tcp
  sudo ufw allow from 192.168.0.0/16 to any port 47683:47684 proto udp
  ```

## Privacy

- Your music and videos stay on your phone or computer: they are never uploaded anywhere.
- On the computer, the app only reads the music and video folders you choose (at first, the ones of your user).
- The app asks for permission to read your **music** and, only when you enter the Videos section, your **videos**. It does not read your photos.
- When you **cast a video to your TV**, it goes from the phone to the TV over your Wi-Fi, without going through the internet.
- When you **share or sync with the computer**, everything goes directly over your Wi-Fi or by cable, without going through the internet.
- When you **share with a nearby phone**, songs and videos go directly from one phone to the other, without going through the internet: if both are on the same Wi-Fi, over that network (with a key only the two of them know); otherwise, over Bluetooth and Wi-Fi Direct. To find phones, Android asks for **"Nearby devices"** and **"Location"**: the app does not use or store your location, and only asks for them when you start sharing.
- It connects to the internet to look up covers, names, lyrics and artist photos in open databases (MusicBrainz, Cover Art Archive, LRCLIB and Wikimedia) and, if you turn it on, in iTunes. It only sends the name of the song or artist.
- If you search for the cover of a series or anime, it sends only the name you type to TVmaze and AniList. To translate lyrics and subtitles it downloads language packs once; the translation happens on the phone.
- Every 6 hours at most, the app asks here, on GitHub, whether there is a new version (you can turn this off). To install updates, Android asks you to let Lucid Hub **install apps**, and always asks before installing. On the computer, it downloads the new version next to the current one and asks you to restart the app.
- The Google account is **optional**: it is used to save your backups and your video progress in the cloud (the file's name, size and duration, and how far you watched; never the video). Only your account can read them from the app. Progress is saved automatically once you sign in, does not include hidden videos, and can be turned off in *Backup*.

## Contact

Suggestions or problems: **librelabsconsultas@proton.me**

Made by **Libre Labs**.
