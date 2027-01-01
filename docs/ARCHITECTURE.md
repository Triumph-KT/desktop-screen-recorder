# Architecture

One process, one state machine, a few helper processes.

| Piece | Does | Uses |
| --- | --- | --- |
| Panel and bubble | borderless, translucent, always-on-top windows drawn by the app itself | X11 through XWayland, Win32 layered windows, AppKit panels |
| Controller | the only holder of state: idle, starting, counting, recording, paused, saving, done | |
| Worker | slow jobs in order, results posted back to the controller | |
| Screen on Windows and macOS (preview) | captured by FFmpeg | gdigrab, avfoundation |
| Screen stream | asks the desktop once, then reuses a restore token | XDG ScreenCast portal, PipeWire |
| Encoding | H.264 30 fps and AAC; each pause closes a segment, joined without re-encoding | GStreamer, FFmpeg |
| Camera and microphone | frames and levels read from helper processes | FFmpeg, PulseAudio tools |
| Single instance and shortcuts | a second launch sends its command to the first | Unix socket, GNOME keybindings |
| Updates | daily check, signed digest list, install through the system's password dialog | Ed25519, apt |
