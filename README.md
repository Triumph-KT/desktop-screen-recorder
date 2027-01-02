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
| Windows 10/11, 64-bit | `silikclip-<version>-windows-amd64.zip` | **preview**: starts under Wine, not yet tried on a Windows PC |
| macOS, Apple Silicon | `silikclip-<version>-macos-arm64.zip` | **preview**: starts on a Mac, screen recording not yet tried |

Previews record the screen and microphone, not the computer's sound. Reports are welcome in the issues.

### Linux
```bash
sudo apt install ./silikclip_*_amd64.deb
```
Open **SilikClip** from the applications menu. The tray icon on GNOME needs the AppIndicator extension
(`gnome-shell-extension-appindicator`, on by default on Ubuntu). Remove with `sudo apt remove silikclip`.

### Windows
1. Install FFmpeg: `winget install ffmpeg`, then sign out and in.
2. Unzip into a folder you own, such as `Documents\SilikClip`, and run `silikclip.exe`.
3. If SmartScreen stops it, choose **More info**, then **Run anyway** (the program is not code-signed).

### macOS
1. Install FFmpeg: `brew install ffmpeg`.
2. Unzip and drag **SilikClip** into Applications.
3. Open it. macOS blocks unsigned apps the first time: allow it under **System Settings → Privacy & Security →
   Open Anyway**.
4. Allow Screen Recording, Camera and Microphone when asked. An update may make macOS ask again.

## Use
1. Choose camera, microphone, computer sound, bubble size, shape and background (light or strong blur, or one of eight
   colours, worked out on your computer), and where to save.
2. Press **Start recording** or Ctrl+Alt+C (Control+Option+C on a Mac). On Linux the first time, the desktop asks which screen to share.
3. After the countdown only your camera bubble stays on screen. Drag it anywhere; point at it for pause, stop, discard and hide.
   A clock stays on the bubble. Stop, discard and hide pause first and ask you to confirm.
4. Stop with Ctrl+Alt+C. Videos land in `Videos/SilikClip`. Ctrl+Alt+P pauses, Ctrl+Alt+B hides the camera.

Saved videos are evened to a standard loudness. On Linux an overloaded microphone is turned down for you.

Recording keeps going and the bubble stays with you across windows and workspaces. One screen is recorded.

## Updates
Install once. The app asks GitHub once a day for a newer release; when there is one, **Update to …** appears in the
window and tray menu. Click it and the new version starts (Linux asks for your password). Every download is checked against a
signed list of digests first. To stop the daily check set `"noUpdateCheck": true` in
`~/.config/silikclip/settings.json`.

## Stack
Go · X11/XWayland, Win32 and AppKit windows · XDG ScreenCast portal · PipeWire · GStreamer · FFmpeg · Ed25519

## Terms
Free to download and use, provided as is, without warranty. Open-source parts are credited in
`THIRD_PARTY_NOTICES.txt` on each release. Problems and ideas: [open an issue](https://github.com/Triumph-KT/desktop-screen-recorder/issues).

## Documents
[Architecture](docs/ARCHITECTURE.md) · [Decisions](docs/DECISIONS.md) · [Challenges](docs/CHALLENGES.md) ·
[Metrics](docs/METRICS.md)
