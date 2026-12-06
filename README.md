# Pitchback

Vocal pitch-recall practice: play a note, sing it back, see how close you landed. A session is five notes at your own pace, with no countdowns, scales or music theory.

**Live:** https://pitchback-lab.vercel.app

- Installable, offline-capable PWA (`sw.js` caches the app shell).
- Recording and pitch analysis run in the browser. The app makes no network requests.
- Pick a comfortable range (lower / middle / upper) and a reference volume.

## Files

| File | Purpose |
|---|---|
| `index.html` | App shell and UI |
| `script.js` | Tone playback, recording, pitch detection, scoring |
| `sw.js` | Offline cache |
| `manifest.webmanifest`, `assets/` | Install metadata and icons |

## Run locally

```bash
python3 -m http.server 8080
```

Open http://localhost:8080. Microphone access requires `localhost` or HTTPS.
