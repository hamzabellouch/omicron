# Omicron
<h3 align="center">One Link. Infinite Media. Maximum Speed.</h3>
<p align="center">
An open-source Android media downloader built with Jetpack Compose, powered by yt-dlp, gallery-dl, FFmpeg, QuickJS, and aria2c.
</p>

> [!NOTE]
> The project is largely stable with core features in place, while active development continues for stability improvements.
>
> ![Project Progress](https://img.shields.io/badge/Progress-82%25-brightgreen?style=for-the-badge)

> [!IMPORTANT]
> Omicron will be always free for everyone and (open source in the future!)

<div align="center">
  <img src="Images/Omicron.png" alt="Omicron" width="800"/>
</div>

## Overview

**Omicron** is a powerful, user-friendly, and beautifully designed media downloader for Android.  
Powered by `yt-dlp` and `gallery-dl`, it allows users to download videos, audio files, images, and entire playlists from 1,000+ supported platforms while offering complete control over formats, subtitles, metadata, and custom commands.

Omicron is built using modern Android technologies and follows the principles of **Modern Android Development (MAD)** to ensure high performance, stability, and a seamless user experience.

The application focuses on simplicity, speed, and flexibility, making it suitable for both casual users and advanced users who need full control over media downloading workflows.

## Screenshots

Omicron UI & Features :

<div align="center">
  <img src="Images/Home.jpg" width="30%" />
  <img src="Images/Downloads.jpg" width="30%" />
  <img src="Images/Status.jpg" width="30%" />
  <img src="Images/Profile.jpg" width="30%" />
  <img src="Images/Running%20tasks.jpg" width="30%" />
  <img src="Images/Settings.jpg" width="30%" />
  <img src="Images/General.jpg" width="30%" />
  <img src="Images/Download%20directory.jpg" width="30%" />
  <img src="Images/Format.jpg" width="30%" />
  <img src="Images/Network.jpg" width="30%" />
  <img src="Images/Custom%20command.jpg" width="30%" />
  <img src="Images/Look%20%26%20feel.jpg" width="30%" />
  <img src="Images/Interface%20%26%20interaction.jpg" width="30%" />
  <img src="Images/Sponsors.jpg" width="30%" />
  <img src="Images/Troubleshooting.jpg" width="30%" />
  <img src="Images/About.jpg" width="30%" />
  <img src="Images/Auto%20update.jpg" width="30%" />
</div>

<br>

## ⭐ Features - 1,000+ Supported Platforms

Examples of popular platforms :

| Platform | Engine Used | Video & Media Support | Audio Extraction | Subtitles & Metadata | Download Speed & Acceleration |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **YouTube** | `yt-dlp` | Full (up to 8K, HDR, 60fps) | Full (Extracted & encoded via FFmpeg) | Automatic / Manual subtitles, embedded thumbnails & tags | **High-Speed** (Accelerated via multi-connection `aria2c`) |
| **Instagram** | `yt-dlp` & `gallery-dl` | Full (Reels, Stories, Videos, Image Posts) | Supported (from video posts/reels) | Post captions, cover extraction | **High-Speed** (Supports custom cookies for private content) |
| **Facebook** | `yt-dlp` | Full (Watch, Reels, Page videos) | Supported | Basic metadata extraction | **High-Speed** (Multi-quality stream selection) |
| **TikTok** | `yt-dlp` | Full (Watermark-free download option) | Supported | Creator tags, audio metadata | **High-Speed** |
| **X (Twitter)** | `yt-dlp` & `gallery-dl` | Full (Public video posts, GIFs & images) | Supported | Tweet text, thumbnail | **High-Speed** |
| **Reddit** | `yt-dlp` & `gallery-dl` | Full (Muxed video + audio via FFmpeg & image galleries) | Supported | Post metadata | **High-Speed** |

### <a name="TechStack"></a> 🛠 Tech Stack & Architecture

Omicron follows modern Android architecture principles for better maintainability and performance.

* `100% Kotlin & Coroutines / Flow` (Asynchronous programming & reactive state management)
* `Jetpack Compose` (Declarative UI Toolkit)
* `Single-Activity Main UI` with Compose Navigation (plus dedicated share-sheet & crash-report activities)
* `Material Design 3` & `Dynamic Colors` (Material You theming)
* `Koin` (Dependency Injection)
* `Room Database` (Local download history, command templates, option shortcuts & cookie profiles storage)
* `MMKV` (High-performance key-value storage)
* `Kotlinx Serialization` (JSON parsing & backup/export serialization)
* `AndroidX WorkManager` & `Foreground Service` (Reliable background download execution and progress notifications)
* `AndroidX DocumentFile` (Storage Access Framework / SAF integration)
* Core Engines:
  - `yt-dlp` (Core video, audio & playlist extractor and downloader)
  - `gallery-dl` (Image & gallery extractor and downloader)
  - `aria2c` (Multi-connection download accelerator)
  - `FFmpeg` (Post-processing, audio extraction, muxing & format conversion)
  - `QuickJS` (Embedded JavaScript engine for extractor challenges)
  - `Embedded Python Runtime` (Isolated Termux-based Python environment on Android — no external Termux app required)
* `Coil` (Image & Thumbnail loading)
* `OkHttp` (Resilient HTTP networking & API communication)

## 🔥 Installation

Requires **Android 7.0 (API 24)** or higher.

1. Go to the Releases page:
   https://github.com/hamzabellouch/omicron/releases

2. Download the latest `.apk` file for your device architecture (`arm64-v8a`, `armeabi-v7a`, `x86_64`, `x86`, or `universal`).

3. Install the application on your Android device.

4. Make sure that `Install from unknown sources` is enabled in your Android settings.

## 🔨 Building from Source - Not available yet

>To build Omicron locally, make sure you have the latest version of Android Studio and **JDK 21** installed.
>1. Clone the repository: `git clone https://github.com/hamzabellouch/omicron.git`
>2. Open the project in Android Studio.
>3. Sync Gradle dependencies.
>4. Build and run the `generic` debug variant on your device or emulator (or run `./gradlew assembleGenericDebug`).

> [!WARNING]
> There is always a possibility of error, so we assume no responsibility for any inaccuracies.

### <a name="Copyright©2027"></a> Copyright © 2026

Thank you for checking out Omicron. If you have any feedback or suggestions, feel free to contact us:
hamzabellouchcontact@gmail.com

Stay connected and follow us on:  
[WhatsApp](https://whatsapp.com/channel/0029Vb7MArw0LKZMpjjqOk2P) | [Facebook](https://facebook.com/hamzabellouch0) | [Instagram](https://instagram.com/hamzabellouch0) | [Twitter](https://twitter.com/hamzabellouch0) | [Telegram](https://t.me/hammzabellouch) | [LinkedIn](https://www.linkedin.com/in/hamzabellouch)
