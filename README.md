# ScopeCam Editor

Browser-based dual-camera editor for aligning two recordings of the same event into one vertical split-screen export.

## Features
- Import two local videos (files stay on your device)
- Manual trim/sync offsets
- **Audio auto-sync** via envelope cross-correlation
  - Each import is FileReader-copied once into memory; previews use that durable copy (not a picker `slice()`)
  - Choosing the second clip repairs the first preview if the browser emptied it
  - Auto-sync analyzes only the cached buffers; never rewrites the file inputs; does not tear down players after sync (v0.29+); richer diagnostics in v0.30
  - **MP4/MOV AAC demux first** for large/iPhone containers (avoids a slow full-file decode that usually fails)
- Shared timeline, framing, overlays
- **Per-clip Look** — brightness, contrast, saturation, warmth, and tint for Video A and Video B (preview + export)
- Elapsed overlay time as `SS:th` (seconds : tenths+hundredths)
- **Saved exports library** (IndexedDB in this browser) with a dedicated Saved tab
- Diagnostics on a separate tab
- Experimental 9:16 export via MediaRecorder
- **Dual-audio blend** — Top only, Bottom only, or Both (blend) with a mix balance (preview + export)

## Live URLs (GitHub Pages)
- **Latest (bookmark this):** https://rmcmanimon86.github.io/scopecam-editor/
- Same build mirror: https://rmcmanimon86.github.io/scopecam-editor/app/latest/
- Versioned snapshots stay under `/app/v0XX/` (e.g. `/app/v070/`)

Open `index.html` locally or serve the folder over HTTP (required for some browsers to decode video/audio). Auto-sync demux loads `mp4box.min.js` from the same folder.

## Friend pilot
See [PILOT.md](./PILOT.md) for a copy/paste invite brief and the pre-invite punch list (Play / Auto-sync / Export first).
