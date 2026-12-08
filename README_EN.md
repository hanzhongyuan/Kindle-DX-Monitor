# Kindle DX Monitor

**English** | [简体中文](README.md)

[![Version](https://img.shields.io/badge/version-v1.0.2-blue.svg)](CHANGELOG.md)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Platform](https://img.shields.io/badge/platform-Windows%2011%20x64-lightgrey.svg)](#requirements--scope)

![Kindle-DX-Monitor Preview](assets/preview.svg)

Turn a **Kindle DX Graphite (B009 / firmware 2.5.8)** into a standalone **Windows extended display** over USBNetwork and VNC, with driver-level 4-way screen rotation (`0°` / `90°` / `180°` / `270°`).

> Split from the original all-in-one repository. Looking for the other Kindle tools?
> - **Kindle DX Sleep-Screen Message Board**: [Kindle-DX-MessageBoard](https://github.com/hanzhongyuan/Kindle-DX-MessageBoard)
> - **Kindle Paperwhite 2 Wi-Fi Message Board & Offline Clickable Todo**: [Kindle-PW2-MessageBoard-Todo](https://github.com/hanzhongyuan/Kindle-PW2-MessageBoard-Todo)

## Key Features

- **True Windows Extended Monitor**: Works with Virtual Display Driver and TightVNC so you can drag any Windows window directly onto your Kindle DX e-ink screen.
- **4-Way Hardware Rotation**: Switch cleanly between `0°` (portrait), `90°` (landscape), `180°` (inverted portrait), and `270°` (inverted landscape), with automatic persistence of your last choice.
- **Automatic USB Reconnect**: Recovers gracefully from temporary USB disconnects; keeps streaming when minimized to the taskbar.
- **Safe & Reversible**: Pins your Kindle's SSH host key in `runtime/kindle_known_hosts` and restores the normal Kindle reader UI when disconnected.

> Note: E-ink displays are ideal for static text, code, and documentation — not video playback.

## Quick Start

1. Download the latest release ZIP from **[Releases](https://github.com/hanzhongyuan/Kindle-DX-Monitor/releases)** (or **Code → Download ZIP**) and extract the full folder.
2. Follow the setup guides (in Chinese):
   - [Beginner Setup Guide (Jailbreak, USBNetwork & Python)](docs/BEGINNER_GUIDE.zh-CN.md)
   - [Extended Display Setup Guide (Virtual Display Driver, TightVNC & kindlevncviewer)](docs/EXTENDED_DISPLAY.zh-CN.md)
3. Connect your Kindle DX in USBNetwork mode, double-click **`KindleDisplay.exe`**, pick an orientation, and click **Connect**.

## Requirements & Scope

- **Device**: Kindle DX Graphite (B009, firmware 2.5.8; DXG upgraded to 3.x is not covered).
- **Host OS**: Windows 11 x64, PowerShell 7, Python 3.13 + `paramiko`.
- **Link**: Direct USBNetwork (`192.168.2.1` → `192.168.2.2`), `824×1200` portrait / `1200×824` landscape.

## Build & Test

```powershell
# Build KindleDisplay.exe
.\scripts\build-windows-app.ps1

# Run offline unit tests
.\.venv\Scripts\python.exe -m unittest discover -s scripts -p 'test_*.py' -v
```

## License

Released under the [MIT License](LICENSE). Third-party tools (NiLuJe hacks, `kindlevncviewer`, Virtual Display Driver, TightVNC, Paramiko) are not bundled and remain subject to their respective licenses.
