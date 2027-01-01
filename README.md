# Desktop screen recorder

A screen recorder with your camera in a draggable bubble, written in Go. It records the screen, your microphone and the
computer's sound to an MP4 on your own machine. Nothing is uploaded. The app appears in your applications menu as
**SilikClip**.

**[Download the newest version](https://github.com/Triumph-KT/desktop-screen-recorder/releases/latest)** · **Demo video:** coming soon

The source code is private. This repository holds the downloads and documents the design, decisions, problems and
measurements.

## Download

| System | File | State |
| --- | --- | --- |
| Ubuntu 24.04+, Debian 13+ (GNOME, 64-bit Intel/AMD) | `silikclip_<version>_amd64.deb` | tested by real recordings |
| Windows, macOS | not published yet | |

Install on Linux, from the folder you downloaded to:

```bash
sudo apt install ./silikclip_*_amd64.deb
```

Open **SilikClip** from the applications menu. The tray icon on GNOME needs the AppIndicator extension
(`gnome-shell-extension-appindicator`, on by default on Ubuntu); log out and in once after installing it.
Remove with `sudo apt remove silikclip`.

## Use
1. Choose camera, microphone, computer sound, bubble size and shape, and where to save.
2. Press **Start recording** or Ctrl+Alt+C. The first time, the desktop asks which screen to share.
3. After the countdown only your camera bubble stays on screen. Drag it anywhere; point at it for the clock, pause and
   stop.
4. Stop with Ctrl+Alt+C. Videos land in `Videos/SilikClip`. Ctrl+Alt+P pauses, Ctrl+Alt+B hides the camera.

Recording keeps going and the bubble stays with you across windows and workspaces. One screen is recorded.

## Updates
Install once. The app asks GitHub once a day for a newer release; when there is one, **Update to …** appears in the
window and tray menu. Click it, enter your password, and the new version starts. Every download is checked against a
signed list of digests first. To stop the daily check set `"noUpdateCheck": true` in
`~/.config/silikclip/settings.json`.

## Stack
Go (no cgo) · X11/XWayland · XDG ScreenCast portal · PipeWire · GStreamer · FFmpeg · PulseAudio · Ed25519

## Terms
Free to download and use, provided as is, without warranty. Open-source parts are credited in
`THIRD_PARTY_NOTICES.txt` on each release. Problems and ideas: [open an issue](https://github.com/Triumph-KT/desktop-screen-recorder/issues).

## Documents
[Architecture](docs/ARCHITECTURE.md) · [Decisions](docs/DECISIONS.md) · [Challenges](docs/CHALLENGES.md) ·
[Metrics](docs/METRICS.md)
