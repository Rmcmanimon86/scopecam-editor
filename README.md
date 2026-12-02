# ScopeCam Editor

Browser-based dual-camera editor for aligning two recordings of the same event into one vertical split-screen export.

## Features
- Import two local videos (files stay on your device)
- Manual trim/sync offsets
- **Audio auto-sync** via envelope cross-correlation (with playback-based decode fallback when `decodeAudioData` rejects the container)
- Shared timeline, framing, overlays
- Elapsed overlay time as `SS:t` (seconds : tenths)
- Diagnostics on a separate tab
- Experimental 9:16 export via MediaRecorder

Open `index.html` locally or serve the folder over HTTP (required for some browsers to decode video/audio).
