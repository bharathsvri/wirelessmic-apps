# B47 Wireless Microphone — Complete Application & User Guide

**Developer:** B47 Tech  
**Version:** `1.0.0` (Protocol `B47M v1`)  
**Source Code:** [github.com/bharathsvri/B47WirelessMicrophone](https://github.com/bharathsvri/B47WirelessMicrophone)  
**Downloads Repo:** [github.com/bharathsvri/wirelessmic-apps](https://github.com/bharathsvri/wirelessmic-apps)

---

## Table of Contents

1. [Overview](#1-overview)
2. [System Requirements & Build Details](#2-system-requirements--build-details)
3. [Download & Installation](#3-download--installation)
4. [First-Time Pairing & Streaming](#4-first-time-pairing--streaming)
5. [Desktop App Features (Receiver, Screen Recorder & Library)](#5-desktop-app-features-receiver-screen-recorder--library)
6. [Virtual Microphone Setup (OBS, Zoom, Meet, Teams)](#6-virtual-microphone-setup-obs-zoom-meet-teams)
7. [Windows Firewall Rules](#7-windows-firewall-rules)
8. [Protocol, Ports & Audio Specifications](#8-protocol-ports--audio-specifications)
9. [Bluetooth Limitations & USB Tethering Alternative](#9-bluetooth-limitations--usb-tethering-alternative)
10. [Android Permissions, Security & Privacy](#10-android-permissions-security--privacy)
11. [Troubleshooting](#11-troubleshooting)

---

## 1. Overview

**B47 Wireless Microphone** turns an Android smartphone into a low-latency wireless external microphone for a Windows PC over your local Wi-Fi network (or USB tethering LAN).

The suite consists of two companion applications:

- **Android Transmitter App** (`android/B47WirelessMicrophone-v1.0.0-debug.apk`)
  - Built with Kotlin, Jetpack Compose (Material 3), Hilt, Coroutines/Flow, and a foreground streaming service.
  - Real-time waveform and dBFS level meters, microphone gain, noise gate, mute toggle, clipping indicator, sample rate & buffer tuning, and saved paired PCs.
  - Themes: B47 Obsidian Dark, AMOLED, and Crisp Light.
  - Visible persistent notification with one-tap **Mute/Unmute** and **Stop** controls during streaming.
- **Windows Desktop Receiver & Screen Recorder Studio** (`desktop/B47WirelessMicrophoneReceiver.exe`)
  - Standalone Windows x64 executable (PyInstaller `--onefile`, no Python install required) with **FFmpeg bundled**.
  - **Wireless Mic Receiver**: LAN discovery responder, 6-digit pairing PIN, live level meter, selectable output device (speakers/headphones or virtual audio cable), and optional WAV recording.
  - **Screen Recorder Studio**: Full-screen or drag-to-select region recording to MP4/MKV (H.264 + AAC) with direct wireless mic + optional PC audio muxing, pause/resume without A/V drift, PNG screenshots, global hotkeys, and a floating control bar hidden from recordings.
  - **Recordings Library**: Browse saved recordings and screenshots directly in the app.

---

## 2. System Requirements & Build Details

### Android Build
| Property | Value |
| :--- | :--- |
| File | `android/B47WirelessMicrophone-v1.0.0-debug.apk` |
| Application ID | `com.b47tech.wirelessmic.debug` |
| Version Name / Code | `1.0.0-debug` / `1` |
| Minimum OS | Android 8.0 (API 26) |
| Target / Compile SDK | API 36 |
| File Size | 17.36 MiB (`18,208,301` bytes) |
| SHA-256 | `8EAA654A11EDD9FB3A527A75E40C12F9A143F7DF3E78A543C44BC87E5F9FF376` |

> **Note:** This APK is a **debug** build signed with the Android debug key for direct sideloading and testing. It can be installed alongside a future Play Store release (`com.b47tech.wirelessmic`).

### Windows Desktop Build
| Property | Value |
| :--- | :--- |
| File | `desktop/B47WirelessMicrophoneReceiver.exe` |
| Version | `1.0.0` |
| OS / Architecture | Windows 10 (2004+ recommended) / Windows 11, x64 |
| Packaging | Standalone single-file executable (bundles Python runtime + FFmpeg) |
| File Size | 102.94 MiB (`107,943,188` bytes) |
| Storage | Git LFS (required because bundled FFmpeg puts the EXE just over GitHub's 100 MiB normal Git limit) |
| SHA-256 | `7AD77E204C4300FA20977260CA1985FD2CAC18FA9D1C6C1358C5F3335456BFE8` |

### Network Requirements
- Both Android phone and Windows PC must be on the **same private local Wi-Fi network** (5 GHz recommended for lowest latency and jitter) — or connected via **Android USB Tethering**.
- No internet connection or cloud account is required.

---

## 3. Download & Installation

### Option A: Download Directly from GitHub (Browser)
1. **Android:** Open [`android/B47WirelessMicrophone-v1.0.0-debug.apk`](android/B47WirelessMicrophone-v1.0.0-debug.apk) and click **Download raw file**.
2. **Windows:** Open [`desktop/B47WirelessMicrophoneReceiver.exe`](desktop/B47WirelessMicrophoneReceiver.exe) and click **Download raw file**.

### Option B: Clone with Git LFS
Because the Windows executable is stored in Git LFS, make sure [Git LFS](https://git-lfs.com/) is installed before cloning:

```powershell
git lfs install
git clone https://github.com/bharathsvri/wirelessmic-apps.git
cd wirelessmic-apps
git lfs pull
```

### Verify File Integrity (Recommended)
Run in PowerShell inside the repo folder (or compare against `SHA256SUMS.txt`):

```powershell
Get-FileHash .\android\B47WirelessMicrophone-v1.0.0-debug.apk -Algorithm SHA256
Get-FileHash .\desktop\B47WirelessMicrophoneReceiver.exe -Algorithm SHA256
```

### Installing on Android
1. Copy or download `B47WirelessMicrophone-v1.0.0-debug.apk` to your phone.
2. Tap the APK file in your Files app or browser Downloads.
3. If prompted, enable **Install unknown apps** for that app and confirm installation.
4. Open **B47 Wireless Microphone**, complete onboarding, and grant **Microphone** (and **Notifications** on Android 13+) when prompted.

*(Optional via ADB from PC):*
```powershell
adb install -r android\B47WirelessMicrophone-v1.0.0-debug.apk
```

### Running on Windows
1. Place `B47WirelessMicrophoneReceiver.exe` anywhere convenient (e.g., `%LOCALAPPDATA%\Programs\B47WirelessMicrophone\`).
2. Double-click to launch—no installer or Python setup is required.
3. If Windows Defender SmartScreen displays **"Windows protected your PC"** (because the executable is not Authenticode code-signed), click **More info → Run anyway** after verifying the SHA-256 checksum matches `SHA256SUMS.txt`.
4. If Windows Firewall asks for access, allow it on **Private networks** only (keep **Public networks** unchecked).

> The app's floating recorder control bar uses Windows `SetWindowDisplayAffinity(WDA_EXCLUDEFROMCAPTURE)` so it stays visible to you while remaining invisible in recordings and screenshots (supported on Windows 10 2004+ and Windows 11).

---

## 4. First-Time Pairing & Streaming

1. Ensure your Android phone and Windows PC are connected to the **same Wi-Fi network** (avoid guest Wi-Fi with client isolation).
2. On Windows, launch **`B47WirelessMicrophoneReceiver.exe`**.
3. On the **Wireless Mic** tab, click **Start Receiver**.
   - Note your **Local IP address** (e.g., `192.168.1.42`), **TCP Port** (`47470`), and the **6-digit Pairing PIN** shown in amber.
4. On Android, open **Connect**:
   - Tap **Scan** to discover your PC automatically on UDP `47471`—or enter the PC's IP address and port manually.
   - Enter the **6-digit Pairing PIN** displayed on the desktop receiver.
5. Tap **Start Streaming** on the Home dashboard or Streaming screen.
6. Confirm:
   - The persistent **B47 Wireless Microphone** notification is visible on Android (with **Mute/Unmute** and **Stop** actions).
   - Live waveform and dBFS meters react to your voice on both Android and Windows.

---

## 5. Desktop App Features (Receiver, Screen Recorder & Library)

### Tab 1: Wireless Mic Receiver
- Displays **Local LAN IP**, **TCP/UDP ports**, **client connection status**, and **6-digit Pairing PIN**.
- Supports **PIN rotation** (invalidates old pairings; forget the saved PC on Android and re-pair after rotating).
- Real-time incoming audio level meter and event log.
- Output audio device dropdown (choose your headphones to monitor, or **`CABLE Input (VB-Audio Virtual Cable)`** to feed OBS/Zoom/Meet).
- Optional user-initiated WAV recording of incoming microphone audio.

### Tab 2: Screen Recorder Studio
Record your screen with your wireless phone microphone **directly inside the desktop app—no OBS required**.

- **Capture Area:** Full screen or interactive drag-to-select region overlay (`ESC` cancels selection).
- **Audio Sources:** Mix your **B47 Wireless Mic** (with adjustable gain) and/or an optional **Windows audio input device** (with adjustable gain).
- **Video Options:**
  - Resolution: `Native`, `1080p`, or `720p`
  - Quality (CRF): `High` (18), `Balanced` (23), `Compact` (28)
  - Container: `MP4` or `MKV` (H.264 + AAC via bundled FFmpeg)
  - Toggle cursor visibility and optional countdown timer
- **Segmented Pause / Resume:** Pauses cleanly without A/V drift.
- **Floating Recorder Bar:** Stays visible on screen during recording while excluded from the captured video and screenshots.
- **Global Hotkeys (Windows):**

| Hotkey | Action |
| :--- | :--- |
| **`F9`** | Start / Stop Screen Recording |
| **`F10`** | Pause / Resume Recording |
| **`F11`** | Take PNG Screenshot (full screen or selected region) |

Default save folder: `Videos\B47 Recordings` inside your Windows user folder (configurable in the app).

### Tab 3: Recordings Library
- Lists saved video recordings and PNG screenshots with file sizes and timestamps.
- Quick access to open recordings or the output folder.

---

## 6. Virtual Microphone Setup (OBS, Zoom, Meet, Teams)

Simply receiving audio in a Windows app does **not** automatically register a system microphone device. To use your phone mic inside third-party apps (OBS Studio, Zoom, Google Meet, Discord, Teams), route the desktop receiver's output into a **virtual audio cable**.

### Install VB-CABLE (Recommended, Free / Donationware)
1. Download **VB-CABLE Virtual Audio Device** from `https://vb-audio.com/Cable/`.
2. Extract the archive, right-click **`VBCABLE_Setup_x64.exe`**, and choose **Run as administrator**.
3. Click **Install Driver**, then **reboot Windows**.
4. In Windows **Settings → System → Sound**, verify both exist:
   - Output device: **`CABLE Input (VB-Audio Virtual Cable)`**
   - Input device: **`CABLE Output (VB-Audio Virtual Cable)`**
5. In the B47 Desktop Receiver's output dropdown, select **`CABLE Input (VB-Audio Virtual Cable)`**.
6. Set sample rate to **48000 Hz** on both Android (**Audio Settings**) and Windows (`CABLE Input` and `CABLE Output` → Advanced Properties → 16-bit/24-bit, **48000 Hz**) to prevent pitch/resampling issues.

*(Alternatives: **VoiceMeeter** by VB-Audio if you also want live headphone monitoring while routing to OBS/Zoom, or **Virtual Audio Cable (VAC)**.)*

### OBS Studio
1. Open **Settings → Audio**.
2. Under **Global Audio Devices → Mic/Auxiliary Audio**, select **`CABLE Output (VB-Audio Virtual Cable)`**.
3. Click **Apply → OK** and verify the meter responds when you speak into your phone.
4. *(Tip)* Add OBS filters **Noise Suppression (RNNoise)** and **Limiter (-1.5 dB)** for clean broadcast audio.

### Zoom / Google Meet / Microsoft Teams
1. Open the app's **Audio / Microphone** settings.
2. Set **Microphone** to **`CABLE Output (VB-Audio Virtual Cable)`**.
3. Keep **Speakers / Headphones** set to your normal headphones/speakers — **do not** select `CABLE Input` as your speakers, or callers will hear their own echo!

---

## 7. Windows Firewall Rules

If Android discovery finds no PCs or connection times out, open PowerShell as **Administrator** and add inbound rules restricted to your **Private** network profile only:

```powershell
New-NetFirewallRule -DisplayName "B47 Wireless Mic TCP" -Direction Inbound -Protocol TCP -LocalPort 47470 -Profile Private -Action Allow
New-NetFirewallRule -DisplayName "B47 Wireless Mic Discovery" -Direction Inbound -Protocol UDP -LocalPort 47471 -Profile Private -Action Allow
New-NetFirewallRule -DisplayName "B47 Wireless Mic UDP Audio" -Direction Inbound -Protocol UDP -LocalPort 47472 -Profile Private -Action Allow
```

> Always keep these rules scoped to `-Profile Private` — never expose these ports on Public networks.

---

## 8. Protocol, Ports & Audio Specifications

**Protocol:** `B47M v1` (24-byte big-endian binary header, little-endian PCM payloads)

| Channel | Transport | Default Port | Purpose |
| :--- | :--- | :--- | :--- |
| Discovery | UDP Broadcast / Unicast | `47471` | Local LAN receiver discovery (`B47DISC1`) |
| Control + Primary Audio | TCP | `47470` | Mutual auth handshake, ping/pong, config, reliable audio |
| Low-Latency Audio | UDP | `47472` | Optional authenticated UDP audio frames (HMAC-SHA256 truncated 16-byte tag) |

### Audio Formats
- **Default Encoding:** `PCM_16LE` (mono, signed 16-bit integer, little-endian)
- **Supported Sample Rates:** `16000 Hz`, `44100 Hz`, `48000 Hz` (recommended)
- **Frame / Buffer Duration:** `10 ms`, `20 ms` (default), or `40 ms`
- **Bandwidth (48 kHz mono 16-bit):** `768 kbps` (~96 KB/s)
- **Opus Status:** Framing and negotiation hooks exist (`AUDIO_OPUS`), but Android falls back cleanly to `PCM_16LE` without native `libopus`.

---

## 9. Bluetooth Limitations & USB Tethering Alternative

**Wi-Fi (TCP/UDP) is the primary and recommended transport.** Ordinary phone-to-Windows Bluetooth is not universally reliable as a wireless microphone:

- **HFP:** Android acts as an Audio Gateway, not a Bluetooth headset peripheral for Windows PCs.
- **A2DP:** Unidirectional music profile (no microphone channel).
- **SPP / RFCOMM:** Inconsistent virtual COM port support and driver latency across Windows laptops.
- **LE Audio:** Still limited by OS/controller/virtual-mic exposure.

The Android app inspects paired Bluetooth devices honestly (`BLUETOOTH_CONNECT` with `neverForLocation` — zero location permissions requested) and explains these constraints in-app.

### Zero-Wi-Fi Wired Alternative: USB Tethering LAN
If you have no Wi-Fi router or want minimum latency with zero wireless interference:
1. Connect your Android phone to your Windows PC with a USB cable.
2. Enable **USB Tethering** in Android **Settings → Network & internet → Hotspot & tethering**.
3. Start the desktop receiver—it detects the tethered interface's private IPv4 address.
4. Connect to that IP from the Android app for rock-solid, low-latency, offline wired streaming.

---

## 10. Android Permissions, Security & Privacy

### Permissions Used by the Android App
| Permission | Purpose |
| :--- | :--- |
| `RECORD_AUDIO` | Live microphone capture during user-initiated streaming only |
| `INTERNET`, `ACCESS_NETWORK_STATE`, `ACCESS_WIFI_STATE` | Local LAN receiver discovery and streaming |
| `FOREGROUND_SERVICE`, `FOREGROUND_SERVICE_MICROPHONE`, `POST_NOTIFICATIONS` | Reliable background/screen-off streaming with a visible notification and Stop action |
| `WAKE_LOCK` | Prevents CPU sleep during active user-initiated streaming |
| `BLUETOOTH` (API ≤ 30), `BLUETOOTH_CONNECT` (`neverForLocation`) | Optional inspection of paired Bluetooth computers (never derives location) |

### Security & Privacy Highlights
- **100% local & offline:** No cloud servers, no ads, no analytics, no telemetry, and no third-party tracking SDKs.
- **Explicit user consent:** Audio capture never starts automatically on boot or app launch.
- **Mutual challenge-response authentication:** Derived `psk = SHA256("B47M-v1|" + pin)` with CSPRNG nonces and constant-time HMAC-SHA256 verification. The 6-digit pairing PIN is **never sent in plaintext**.
- **Brute-force rate limiting:** Receiver locks out repeated invalid auth attempts (5 failures / 30s per IP).
- **Keystore-encrypted storage:** Saved pairing keys are encrypted at rest with **Android Keystore AES-256-GCM**; Android cloud backup is disabled (`android:allowBackup="false"`).
- **Private-network-only guard:** Both apps restrict discovery and connections to private/loopback/link-local IPv4 ranges by default.
- **Network encryption note:** In `B47M v1`, pairing and UDP tags are HMAC-authenticated, while PCM audio bytes are **not TLS-encrypted** by default. Always use trusted private Wi-Fi networks (**WPA2/WPA3**) rather than untrusted public hotspots.

---

## 11. Troubleshooting

| Problem | Likely Cause | Fix |
| :--- | :--- | :--- |
| **Android Scan finds no PCs** | Windows Firewall blocking UDP `47471`, or Guest Wi-Fi client isolation | Add the Private-profile firewall rules in Section 7; confirm same non-guest Wi-Fi; or enter PC IP manually. |
| **Connection refused / times out** | Receiver not started, wrong IP/port, or Wi-Fi set to Public profile | Click **Start Receiver**, verify PC IPv4 with `ipconfig`, and switch Windows Wi-Fi profile to **Private**. |
| **Authentication failed** | Wrong 6-digit PIN or PIN was rotated | Check the current amber PIN in the desktop GUI; if rotated, forget the saved PC on Android and pair again. |
| **Audio crackling / dropouts** | Congested 2.4 GHz Wi-Fi or buffer too small | Switch to 5 GHz Wi-Fi, raise **Buffer Duration** from `10 ms` to `20 ms` or `40 ms`, or switch from UDP to **TCP Reliable**. |
| **OBS / Zoom doesn't hear phone mic** | Desktop output not routed to virtual cable | Install **VB-CABLE**, reboot, pick `CABLE Input` in B47 Receiver, and pick `CABLE Output` in OBS/Zoom/Meet. |
| **Audio sounds sped up / wrong pitch** | Sample rate mismatch | Set Windows `CABLE Input` & `CABLE Output` Advanced Properties to **48000 Hz** to match Android Audio Settings. |
| **Red CLIPPING indicator stays lit** | Mic gain too high or speaking too close | Lower **Microphone Gain** on Android (try `0 dB` or `-3 dB`). |
| **Stream stops when screen locks** | OEM battery optimization | Set B47 Wireless Microphone battery usage to **Unrestricted** in Android Settings → Apps. |
| **SmartScreen warns about `.exe`** | Executable is unsigned | Verify SHA-256 against `SHA256SUMS.txt`, then click **More info → Run anyway**. |
| **"Microphone busy" on Android** | Call, voice assistant, or recorder holds mic | Close the competing app and tap **Start Streaming** again. |
| **Downloaded `.exe` is only ~130 bytes** | Cloned repo without Git LFS | Install [Git LFS](https://git-lfs.com/), run `git lfs pull`, or use **Download raw file** on GitHub. |

---

## Support & Source

- **Source & Issue Tracking:** [github.com/bharathsvri/B47WirelessMicrophone](https://github.com/bharathsvri/B47WirelessMicrophone)
- **Contact:** `support@b47tech.com`
