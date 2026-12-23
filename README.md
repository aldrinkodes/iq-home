# IQ Home — Ultra-Lightweight Firestick & Android TV Launcher (`0.67 MB`)

<p align="center">
  <strong>PS5 &amp; Apple tvOS frosted-glass launcher + built-in ExoPlayer + DLNA Cast Receiver + Wireless Mouse + File Manager &amp; Junk Cleaner</strong><br />
  Built by <strong>aldrinkodes™</strong> — engineered specifically for low-RAM Fire TV Sticks (900 MB) and Android TV boxes.
</p>

<p align="center">
  <img alt="APK Size" src="https://img.shields.io/badge/APK%20Size-0.67%20MB-2DD4BF?style=flat-square" />
  <img alt="RAM Usage" src="https://img.shields.io/badge/RAM-55%20MB-0EA5E9?style=flat-square" />
  <img alt="Version" src="https://img.shields.io/badge/Version-v4.4.7-6366F1?style=flat-square" />
  <img alt="Android" src="https://img.shields.io/badge/Android%20%2F%20Fire%20OS-8.0%2B%20(SDK%2026--34)-22C55E?style=flat-square" />
  <img alt="No Ads" src="https://img.shields.io/badge/Ads%20%26%20Trackers-ZERO-F59E0B?style=flat-square" />
</p>

---

## Why IQ Home?

Stock **Amazon Fire TV** and **Android TV** launchers are bloated with ads, autoplay promos, and heavy background services. **IQ Home** replaces the clutter with a **fast, ad-free, glassmorphic 60 fps launcher** that packs a full media hub into a **0.67 MB R8-shrunk APK** using **~55 MB RAM** and **~0% idle CPU**.

- **Download Latest Release:** [Releases → IQ Home v4.4.7](https://github.com/aldrinkodes/iq-home/releases/latest)

---

## Features

### 1. Apple tvOS & PS5 Glass Launcher
- **Frosted glossy glass focus states** with subtle lift animations (`9 ms` median frame time on Fire TV Stick 3rd Gen).
- **Dynamic ambient color themes:** `Standard`, `Cinema`, `Game`, `Vivid`, and `OLED` — automatically tints the UI and backdrop glow to match focused apps.
- **Adaptive Android & TV app support:** Automatically detects both Leanback TV apps and sideloaded phone/Android apps, generating color-matched gradient cards for non-banner apps.
- **Smooth dock management:** Hold OK to reorder or hide apps; pressing **Right** on the last app wraps smoothly back to the first app. Uninstalled apps disappear immediately.
- **Minimal top bar:** Brand mark, date, theme selector, **Wi-Fi icon + connected network name**, **Bluetooth icon + multi-device connected names**, and **clickable clock with active reminder indicator**.
- **Boot & wake support:** Auto-opens after boot/sleep and returns cleanly to IQ Home when backing out of Fire TV Settings.

### 2. Custom Wallpaper Studio (Web Portal)
- Upload any **JPG, PNG, or WebP** directly from your phone or laptop browser (`http://<TV-IP>:8080`).
- **Live TV preview & 16:9 cropper** with drag-to-pan, zoom, **auto-detection of 16:9 TV format**, and **Fill 16:9 / Fit Full** (blurred backdrop) modes.
- **Rotate (`↺ 90°` / `↻ 90°`), Opacity (`15%–100%`), and Blur (`0px–24px`)** controls baked into a crisp `1920×1080` JPEG on the client side — **zero runtime GPU/RAM cost on the TV**.

### 3. Built-in ExoPlayer Video Hub
- **Tuned for 900 MB Fire TV Sticks:** Hard **`18 MB` buffer cap** prevents memory spikes and crashes.
- **Netflix-style lightweight HUD:** Clean gradient scrims, seek bar scrubbing (`10s / 30s`), **audio language picker**, **embedded subtitle picker**, and **auto-resume** from where you left off.
- **Hardware-smart rotation:** Automatically switches to GPU `TextureView` for videos with rotation metadata (fixes upside-down HDMI playback on MediaTek Fire Sticks).
- **Flaky network recovery:** Custom `ResumingHttpDataSource` automatically resumes dropped HTTP Range requests.
- **Software-decode warning:** Detects `>1080p` software fallback on 3rd Gen Fire Sticks and notifies you cleanly.

### 4. Built-in DLNA / UPnP Cast Receiver (`IQ TV`)
- Cast movies, videos, audio, and photos straight from **phone video apps** without Chromecast, VLC, or third-party casting bloat.
- Fast **`8s` SSDP discovery announcements**, startup double-burst, and **double UDP `M-SEARCH` replies** so `IQ TV` appears quickly on Wi-Fi and hotspots.

### 5. Laptop Screen Mirroring & Local Video Streaming
- Zero-bloat **web portal** (`http://<TV-IP>:8080`) for drag-and-drop media uploads with live `MB/s` speed & ETA readout.
- Compatible with optional Python companion scripts (SSDP auto-discovery + automatic PIN auth support).

### 6. Real-Time BG Apps & RAM Booster
- View **actual running foreground/background apps** using `UsageStatsManager` for the current session.
- Close apps individually or tap **Close All** to instantly reclaim RAM when Fire OS swaps under load.

### 7. Inbuilt File Manager, Junk Cleaner & USB Support
- Browse **Internal Storage**, **IQ Media**, and **auto-detected USB pendrives**.
- Clean cached junk files and install APKs directly with `FileProvider` support.

### 8. On-Screen TV Reminders (Works Over Any App)
- Click the **clock** to open the **Apple tvOS frosted-glass Reminder overlay** with a custom **Hours / Minutes stepper**, live `Fires at HH:mm` readout, quick presets (`10m`–`2h`), preset labels, or a custom message.
- Fires an **audible HDMI chime** (`STREAM_MUSIC`) + sleek top-right glass popup for 12 seconds **over Netflix, Prime, YouTube, or any running app**.

### 9. Wireless Mouse, Phone Touchpad & Remote Compatibility
- Full support for **wireless mice** (hover states, mouse-wheel dock scrolling, right-click = Back, middle-click = Home) and **multi-device Bluetooth** (mouse + headphones simultaneously).
- Built-in **phone touchpad/cursor & keyboard** accessible right from the web portal.

---

## Tech Stack

| Layer | Technology |
|---|---|
| **Language** | Java 17 (zero Kotlin runtime bloat) |
| **Platform** | Android SDK `26`–`34` (Android 8.0+ / Fire OS 7+ / Android TV / Google TV) |
| **Video Engine** | ExoPlayer / Media3 with `DefaultLoadControl` (`18 MB` cap) & custom `ResumingHttpDataSource` |
| **Cast / Discovery** | Custom zero-dependency **HTTP/1.1 REST Server** + **SSDP / UPnP DLNA SOAP Renderer** |
| **Web Portal** | Embedded single-file HTML5 / CSS3 / Canvas 2D cropper (served locally from APK assets) |
| **UI & Rendering** | Native Android Views, hardware-accelerated XML vector/gradient drawables, `RGB_565` bitmap caching |
| **Reminders** | `AlarmManager.setExactAndAllowWhileIdle()` + `BroadcastReceiver` + glass overlay |
| **Optimization** | **R8 full shrinking & obfuscation** (`minifyEnabled true`, `shrinkResources true`) → **`0.67 MB` APK** |
| **Companion Tools** | Python 3 scripts for laptop screen mirroring & video streaming |

---

## Security & Privacy Measures

IQ Home is built **local-first** with **zero analytics, zero ads, zero cloud servers, and zero tracking**:

- **Optional 4-Digit Web Portal PIN Lock:** Protects `/api/*` endpoints via `X-IQ-PIN` header / cookie / query param while keeping DLNA casting smooth.
- **Path Traversal Protection:** All file-serving, playback, and deletion routes sanitize filenames with strict canonical name extraction (`safeFile()`), blocking `../` and `%2e%2e` attacks (`HTTP 404`).
- **Image Magic-Byte Validation:** Wallpaper uploads verify actual **JPEG / PNG / WebP** binary headers before replacing the active wallpaper (`HTTP 400` on invalid/corrupt payloads).
- **Atomic File Writes:** Wallpapers upload to a `.tmp` file first and rename on completion so partial writes never corrupt the launcher.
- **DoS / Thread Exhaustion Protection:** Embedded HTTP server uses a bounded `ThreadPoolExecutor(4, 16, queue=32)` that cleanly closes overflow sockets instead of spawning unbounded threads.
- **Storage Safety Reserve:** Media uploads enforce a **`250 MB` free-space reserve** and wallpaper uploads are capped at **`10 MB`** so your TV never runs out of storage.
- **Strict Error Handling:** Malformed JSON requests return clean `HTTP 400` JSON responses instead of crashing or dropping connections.
- **No Cloud / No Backups:** `android:allowBackup="false"` prevents local data leakage; home-screen IP display is hidden by default for privacy.

---

## Installation (Firestick & Android TV)

1. Download **`IQ-Home-v4.4.7.apk`** from [Releases](https://github.com/aldrinkodes/iq-home/releases/latest).
2. Transfer or install it on your Firestick / Android TV using **Downloader**, **Send Files to TV**, or **ADB**:
   ```bash
   adb connect <TV-IP>:5555
   adb install -r IQ-Home-v4.4.7.apk
   ```
3. Grant the optional permissions for full features:
   - **Storage** (File Manager & USB drives)
   - **Location** (displays real Wi-Fi network name on Android 9+)
   - **Usage Access** (real-time BG Apps RAM Booster)
   - **Display over other apps** & **Accessibility (`IQ Mouse Cursor`)** (mouse cursor, Home/Back return, on-screen reminders over any app)
4. **Tip:** After finishing setup, turn **ADB Debugging OFF** in *Settings → My Fire TV → Developer Options* when on shared or public Wi-Fi.

---

## Compatibility

- ✅ **Amazon Fire TV Stick** (3rd Gen, Lite, 4K, 4K Max, Cube — Fire OS 7+)
- ✅ **Android TV & Google TV** (Nvidia Shield, Chromecast with Google TV, Xiaomi, TCL, Sony, OnePlus, Mi Box, etc.)

---

## Performance Benchmarks (Fire TV Stick 3rd Gen · 900 MB RAM)

| Metric | Result |
|---|---|
| **APK Size** | **`0.67 MB`** |
| **Total RAM (`dumpsys meminfo`)** | **`~55–57 MB`** *(Wallpaper uses only `~4.1 MB`)* |
| **Idle CPU** | **`~0%`** |
| **Frame Time (50th %)** | **`9 ms`** *(well under `16.6 ms` 60 fps budget)* |
| **HTTP Concurrency Test** | **`40/40`** requests OK in `1.77s` |

---

## License & Attribution

Compiled releases are published publicly for personal use. Source code is proprietary/private (**aldrinkodes™**).

Developed with care by **[aldrinkodes](https://github.com/aldrinkodes)**.
