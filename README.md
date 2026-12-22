<div align="center">
  <img src="assets/shobdo%20logo%20108.svg" alt="শব্দ Logo" width="92" />
  <h1>শব্দ — Shobdo Audio Engine</h1>
  <p><strong>Native, Zero-Latency System-Wide Audio Equalizer &amp; 5-Stage DSP Studio for Windows</strong></p>
  <p>Engineered by <strong>ZULFIQAR AI LAB</strong> · <code>V1.0.0</code></p>

  <p>
    <a href="https://github.com/mdamran914me-ops/shobdo/releases/latest">Download Latest Release</a> ·
    <a href="#quick-install-terminal">PowerShell / CMD Install</a> ·
    <a href="#features">Features</a> ·
    <a href="#build-from-source">Build from Source</a>
  </p>
</div>

---

## Overview

**শব্দ (Shobdo Audio Engine)** is a lightweight, self-contained Windows desktop system equalizer built with a **native C++ Win32 CoreAudio APO engine (`ShobdoApo.dll`)** and a pure AMOLED obsidian Flutter studio interface.

Unlike wrappers that rely on third-party Equalizer APO installations, **শব্দ bundles and registers its own lock-free shared-memory DSP engine directly inside the installer**—giving you install-and-play control over headphones, USB DACs, Bluetooth audio, and desktop speakers.

---

## Platform Availability

| Platform | Architecture | Status | Notes |
| --- | --- | --- | --- |
| **Windows 10 / 11** | `x64` | **Available** | Native `ShobdoApo.dll`, Installer & CLI setup |
| **Linux** | `x86_64` | *Coming Soon* | PipeWire / PulseAudio native DSP backend |
| **Android** | `ARM64` | *Coming Soon* | System-wide DynamicsProcessing & `.shobdo` import |

---

## Quick Install

### Option 1: Windows Installer (GUI)
Download the latest `ShobdoSetup-*-x64.exe` from [GitHub Releases](https://github.com/mdamran914me-ops/shobdo/releases/latest) and run it. The setup automatically installs the app, bundles & registers `ShobdoApo.dll`, associates `.shobdo` profile files, and configures silent System Tray startup.

### Option 2: PowerShell (One-Line Install) <a id="quick-install-terminal"></a>
```powershell
irm "https://raw.githubusercontent.com/mdamran914me-ops/shobdo/main/landing%20page/install.ps1" | iex
```

### Option 3: Command Prompt (CMD)
```bat
powershell -NoProfile -ExecutionPolicy Bypass -Command "irm 'https://raw.githubusercontent.com/mdamran914me-ops/shobdo/main/landing%20page/install.ps1' | iex"
```

---

## Features <a id="features"></a>

- **Custom Native `ShobdoApo.dll` Engine:** Zero third-party DSP dependencies. Real-time audio filtering runs natively inside Windows CoreAudio using lock-free shared memory (`windows/shared/shobdo_dsp_shared.h`).
- **15-Band Parametric Equalizer (`-12.0 dB` to `+12.0 dB`):**
  `2 Hz`, `10 Hz`, `16 Hz`, `30 Hz`, `60 Hz`, `115 Hz`, `250 Hz`, `450 Hz`, `630 Hz`, `1 kHz`, `2.7 kHz`, `5.3 kHz`, `7.5 kHz`, `13 kHz`, `15 kHz` — with an interactive frequency curve and precision rotary knobs (drag, scroll wheel, or double-click to reset).
- **5 Studio DSP Effects (`0.0` to `10.0`):**
  `Clarity`, `Ambience`, `Surround Sound`, `Dynamic Boost`, and `Bass Boost` over an audio-reactive frosted-glass beat meter.
- **Auto Pre-Amp Protection:** Dynamically computes negative headroom compensation from positive EQ peaks and shelf filters to prevent clipping.
- **Device Locking & Universal Sync:** Syncs across Windows output devices and permanently remembers your locked playback device (and optionally restores it as Windows Default across reboots).
- **7 Built-In Acoustic Presets:**
  - `Deep Bass` *(Default)*
  - `Punchy Bass`
  - `Sub-Bass Heavy`
  - `Movies & Surround`
  - `Vocal & Clarity`
  - `Gaming`
  - `Flat / Neutral`
- **Branded `.shobdo` Profile Sharing:** Export and import sealed `.shobdo` configuration files with CRC integrity validation and Windows Explorer double-click association.
- **Silent System Tray & Single-Instance Activation:** Launches quietly to the System Tray (`--hidden`) on Windows startup, trims excess working-set memory while minimized/hidden, and brings the existing window forward if launched again.
- **Built-In GitHub Auto-Updater:** Automatically checks GitHub Releases, displays Release Notes directly inside the studio modal, downloads updates safely, and upgrades in-place with automatic relaunch.

---

## Project Structure

```text
Shobdo/
├── assets/                   # SVG brand icon, PNG logo, tray active/bypassed .ico icons
├── installer/
│   └── ShobdoSetup.iss       # Inno Setup 6 installer script (bundles VC145 CRT & ShobdoApo.dll)
├── landing page/             # Static AMOLED showcase site + PowerShell/CMD terminal installers
│   ├── assets/shobdo-logo.svg
│   ├── index.html
│   ├── styles.css
│   ├── app.js
│   ├── install.ps1
│   └── install.sh
├── lib/
│   ├── data/                 # Built-in 15-band presets
│   ├── models/               # Preset, DSP, audio device & app settings models
│   ├── providers/            # Riverpod state controller (equalizer_provider.dart)
│   ├── services/             # Native bridge, profile codec, tray manager & GitHub updater
│   └── ui/                   # Pure AMOLED black theme, custom controls, dialogs & studio views
├── test/
│   └── widget_test.dart      # Unit & widget test suite
└── windows/
    ├── runner/               # Win32 host window, single-instance IPC & CoreAudio channel plugin
    ├── shared/               # Lock-free DSP parameter shared-memory header
    └── shobdo_apo/           # Native C++ ShobdoApo.dll COM Audio Processing Object
```

---

## Build from Source <a id="build-from-source"></a>

### Prerequisites
- Windows 10/11 (x64)
- Flutter SDK (Dart SDK `^3.13.2`)
- Visual Studio 2022/2026 with **Desktop development with C++**
- [Inno Setup 6](https://jrsoftware.org/isinfo.php) *(optional, to compile the installer)*

### Commands
```powershell
# Install dependencies
flutter pub get

# Static analysis & unit/widget tests
flutter analyze
flutter test

# Build Windows Release executable & ShobdoApo.dll
flutter build windows --release

# (Optional) Build self-contained Windows Installer -> dist/ShobdoSetup-1.0.0-x64.exe
"C:\Users\ZULFIQAR\AppData\Local\Programs\Inno Setup 6\ISCC.exe" installer\ShobdoSetup.iss
```

---

<div align="center">
  <sub>Built with precision by <strong>ZULFIQAR AI LAB</strong> · শব্দ Audio Engine</sub>
</div>
