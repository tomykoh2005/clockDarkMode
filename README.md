# clockDarkMode

Frameless desktop clock, weather & BBC news overlay widget built with **PyQt6** and **Pillow**.

## Features

| Feature | Description |
| :--- | :--- |
| **Desktop Overlay** | Frameless, translucent widget pinned to the desktop |
| **Animated Gradient** | Smooth spotty gradient motion with transition pause/resume |
| **Directional SFX** | Separate MP3 sound effects for next/prev title and body transitions |
| **Single-File Build** | Bundles `Font` and `SFX` resources into a standalone `.exe` via PyInstaller |

## Preview

![clockDarkMode Preview](screenshot.png)

## Build (PyInstaller)

```bash
pyinstaller --noconfirm --clean --onefile --windowed --collect-all PyQt6 --add-data "Font;Font" --add-data "SFX;SFX" ClockDarkMode.py
