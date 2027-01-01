# Problems met and fixed

- **Bubble vanished under other windows** seconds into a recording. The window manager drops stay-on-top when a window
  is hidden; the state is now written again before every show, confirmed on the running window.
- **Speckled circle edges.** An alpha blend overflowed at partial coverage; the weight is now rounded up, with a test.
- **Camera circle drawn off centre.** The scaler ignored the sub-image origin.
- **A wrong assumption about full screen.** The bubble was expected to be covered by full-screen windows; a real
  recording with a full-screen video window showed it stays on top.
