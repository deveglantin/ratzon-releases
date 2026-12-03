# Ratzon

Presentation software for live events: songs, Bible passages, slides and media on the audience
screens, with a separate stage display for the people on stage.

## Download

| System | Download |
| --- | --- |
| **Windows** 10 or 11, 64-bit | [Ratzon-Setup.exe](https://github.com/devpottershaus/ratzon-releases/releases/latest/download/Ratzon-Setup.exe) |
| **Mac** with macOS 11 or later (Apple silicon and Intel) | [Ratzon.dmg](https://github.com/devpottershaus/ratzon-releases/releases/latest/download/Ratzon.dmg) |
| **Linux**, 64-bit (Ubuntu 22.04, Debian 12, Fedora 36 or later) | [Ratzon-x86_64.AppImage](https://github.com/devpottershaus/ratzon-releases/releases/latest/download/Ratzon-x86_64.AppImage) or [Ratzon-linux-x86_64.tar.gz](https://github.com/devpottershaus/ratzon-releases/releases/latest/download/Ratzon-linux-x86_64.tar.gz) |

These links always give the newest version. Windows without an installer:
[Ratzon-windows.zip](https://github.com/devpottershaus/ratzon-releases/releases/latest/download/Ratzon-windows.zip).
Earlier versions and what changed in each are on the [Releases](https://github.com/devpottershaus/ratzon-releases/releases) page.

## Installing

### Mac

1. Open **Ratzon.dmg** and drag **Ratzon** into **Applications**.
2. Open Ratzon from Applications. The first time, macOS says it could not check the app: click **Done**.
3. Open **System Settings › Privacy & Security**, scroll down to "Ratzon was blocked", click
   **Open Anyway**, and confirm with your password or Touch ID.

From then on Ratzon opens like any other app. Everything it needs comes with it.

### Windows

1. Run **Ratzon-Setup.exe**.
2. If a blue "Windows protected your PC" window appears, click **More info**, then **Run anyway**.
3. Follow the installer. It does not need administrator rights.

Ratzon then starts from the Start menu. Everything it needs comes with it: nothing else to install.

### Linux

Make the AppImage executable and run it:

```
chmod +x Ratzon-x86_64.AppImage
./Ratzon-x86_64.AppImage
```

Or unpack the `.tar.gz` and run `install.sh`, which adds Ratzon to your applications menu.
Both bring FFmpeg for videos, cameras, recording and streaming: nothing else to install.

## Checking a download

Each release has a `SHA256SUMS.txt` with the checksum of every file.

## Third-party software

The Windows and Linux downloads include [FFmpeg](https://ffmpeg.org) (`ffmpeg`, `ffprobe` and
their libraries) under the GNU General Public License version 3; the licence is next to them, in
`FFmpeg-LICENSE.txt` on Windows and `ffmpeg/LICENSE.txt` on Linux. FFmpeg is the build from [BtbN/FFmpeg-Builds](https://github.com/BtbN/FFmpeg-Builds),
whose scripts list every library it includes. The notes of each release name the exact FFmpeg
version and link to its source code.
