# Decisions

| Decision | Why | Cost |
| --- | --- | --- |
| XWayland windows | a native Wayland window cannot choose its position or stay on top | depends on XWayland |
| Own drawing, no UI toolkit | small binary, no cgo, full control of the bubble | layout is by hand |
| GStreamer for capture | reads the portal's PipeWire stream | extra system packages |
| Segments per pause | pause is exact and the join is lossless | a join step on save |
| No notes window | Linux offers no way to hide a window from screen capture | a second screen or paper for notes |
| Signed releases | an altered download is never installed | a private key to keep safe |
