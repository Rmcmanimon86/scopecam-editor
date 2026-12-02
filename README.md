# ScopeCam Editor

Browser-based dual-camera editor for aligning two recordings of the same event into one vertical split-screen export.

## Features
- Import two local videos (files stay on your device)
- Manual trim/sync offsets
- **Audio auto-sync** via envelope cross-correlation
  - Direct Web Audio decode when the browser supports the container
  - **MP4/MOV AAC demux** fallback (helps with iPhone `.mov` / HEVC files where `decodeAudioData` fails)
  - Playback / captureStream fallbacks when demux is unavailable
- Shared timeline, framing, overlays
- Elapsed overlay time as `SS:th` (seconds : tenths+hundredths)
- **Saved exports library** (IndexedDB in this browser) with a dedicated Saved tab
- Diagnostics on a separate tab
- Experimental 9:16 export via MediaRecorder

Open `index.html` locally or serve the folder over HTTP (required for some browsers to decode video/audio). Auto-sync demux loads `mp4box.min.js` from the same folder.
