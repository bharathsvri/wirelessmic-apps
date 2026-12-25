# B47 Wireless Microphone — App Downloads (`wirelessmic-apps`)

Official downloadable builds and user guide for **B47 Wireless Microphone** by **B47 Tech**.

Turn your Android smartphone (Android 8.0+ / API 26+) into a low-latency wireless microphone for your Windows 10/11 PC over local Wi-Fi—paired with a standalone Windows Desktop Receiver & Screen Recorder Studio (bundled FFmpeg, zero Python install required).

> For full application details, installation instructions, Screen Recorder hotkeys, VB-CABLE / OBS / Zoom setup, firewall rules, security details, and troubleshooting, read **[GUIDE.md](GUIDE.md)**.

---

## Downloads (v1.0.0)

| Platform | File | Version | Size | Storage |
| :--- | :--- | :--- | :--- | :--- |
| **Android** (Android 8.0+ / API 26+) | [B47WirelessMicrophone-v1.0.0-debug.apk](android/B47WirelessMicrophone-v1.0.0-debug.apk) | `1.0.0-debug` (`versionCode: 1`) | 17.36 MiB | Standard Git |
| **Windows 10/11** (x64 standalone EXE) | [B47WirelessMicrophoneReceiver.exe](desktop/B47WirelessMicrophoneReceiver.exe) | `1.0.0` | 102.94 MiB | Git LFS |

> **Downloading the Windows `.exe`:**
> - **In your browser:** Click the file link above, then click **Download raw file** to download the full executable.
> - **Via `git clone`:** Install [Git LFS](https://git-lfs.com/) first (`git lfs install`), then clone this repository (or run `git lfs pull` inside the cloned folder) so the real `.exe` is downloaded instead of a small text pointer.

### SHA-256 Checksums

See [SHA256SUMS.txt](SHA256SUMS.txt) or verify locally in PowerShell:

```powershell
Get-FileHash .\android\B47WirelessMicrophone-v1.0.0-debug.apk -Algorithm SHA256
Get-FileHash .\desktop\B47WirelessMicrophoneReceiver.exe -Algorithm SHA256
```

| File | SHA-256 |
| :--- | :--- |
| `android/B47WirelessMicrophone-v1.0.0-debug.apk` | `8EAA654A11EDD9FB3A527A75E40C12F9A143F7DF3E78A543C44BC87E5F9FF376` |
| `desktop/B47WirelessMicrophoneReceiver.exe` | `7AD77E204C4300FA20977260CA1985FD2CAC18FA9D1C6C1358C5F3335456BFE8` |

---

## Quick Start

1. **Run the Windows Desktop App:** Launch `B47WirelessMicrophoneReceiver.exe` and click **Start Receiver**. Note the displayed **Local IP** and **6-digit Pairing PIN**.
2. **Install & Open the Android App:** Install `B47WirelessMicrophone-v1.0.0-debug.apk` on your Android phone (allow installing from unknown sources if prompted).
3. **Connect on the Same Wi-Fi:** On Android, open **Connect**, pick your PC (or enter IP & port `47470`), and enter the **6-digit Pairing PIN**.
4. **Stream Audio:** Tap **Start Streaming** on Android. A persistent notification with **Mute/Unmute** and **Stop** controls appears while streaming.
5. **Use in OBS, Zoom, or Meet (Optional):** Install **VB-CABLE**, select `CABLE Input` in the desktop receiver, and select `CABLE Output` as your microphone in OBS / Zoom / Google Meet. See [GUIDE.md](GUIDE.md#6-virtual-microphone-setup-obs-zoom-meet-teams).
6. **Record Screen + Wireless Mic (Built-In):** Switch to the **Screen Recorder** tab on Windows—no OBS required! Press `F9` (Start/Stop), `F10` (Pause/Resume), or `F11` (Screenshot).

---

## Documentation & Source

- **[GUIDE.md](GUIDE.md)** — Complete application details, setup, hotkeys, virtual mic routing, firewall rules, security, privacy, and troubleshooting.
- **Source Repository:** [github.com/bharathsvri/B47WirelessMicrophone](https://github.com/bharathsvri/B47WirelessMicrophone)
- **Developer:** B47 Tech (`com.b47tech.wirelessmic.debug` for debug builds / `com.b47tech.wirelessmic` for release)
