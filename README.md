<p align="center"><img src="assets/icon.png" alt="Milka" width="132"></p>

# Milka

A small screen recorder for Windows, by Alzahir. Portable, no installer, no account.

![Milka](assets/screenshot.png)

## What it records

- **Source** — entire screen, a single window, or the screen the mouse is on
- **Video** — 30 / 60 fps, quality preset from Draft to Lossless
- **Audio** — system audio and/or microphone
- **Cursor** — optional mouse cursor overlay
- A floating recording widget with adjustable opacity, so you can see it is running
- Optional duration limit, and a folder picker for where captures land

## Run it

Windows 10/11 x64. The download is self-contained — no .NET runtime to install.

1. Download `Milka-portable-1.0.0.zip` from [Releases](../../releases/latest)
2. Unzip anywhere
3. Start `Milka.exe`

Recordings are written to the folder shown under **Save to** (by default a `Recordings`
folder beside the exe). Settings live in `data`, next to the exe.

## Download

[**Milka portable 1.0.0**](../../releases/latest)

## Notes

- Built by Alzahir.
- This repository hosts the portable builds and the notes; the application itself is compiled.
- Recording system audio uses the Windows loopback path, so it works without virtual cables.
