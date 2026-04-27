# qu0te

**Transcripts in seconds.** Drop in audio or video, get a clickable transcript with word-level timestamps. Copy quotes for research, captions, or content. Make kinetic clips for social.

[qu0te.app](https://qu0te.app) · an [0fam](https://0utput.co) app

![qu0te](og-image.png)

## what it does

- **Drop a file** — mp3, wav, m4a, mp4, mov, webm. Files >25MB compress in-browser via ffmpeg.wasm.
- **Get a transcript** — Groq Whisper Large v3 Turbo, with word-level timestamps and segment breaks.
- **Click any word** to seek the player. The current word highlights as audio plays.
- **Select text** for the floating toolbar:
  - Copy
  - Copy as quote (`"text" — 0:14`)
  - Copy with timestamp (`[0:14] text`)
  - Play just the selection
  - Make a kinetic clip
- **Export** — `.txt`, `.md` (with timestamps), `.srt`, `.vtt`, `.json`
- **Kinetic clips** — pick a passage, choose a template, export a vertical (or square or wide) WebM with words appearing in sync. Four templates, three aspect ratios, color and font controls.

## how it's built

Single HTML file. No build step. Ron's 0fam pattern.

- **Transcription:** [Groq Whisper](https://console.groq.com) Large v3 Turbo via the OpenAI-compatible API. BYOK — your key lives in `localStorage`, never on a server.
- **Compression:** [ffmpeg.wasm](https://ffmpegwasm.netlify.app) single-thread core (no SharedArrayBuffer, no COOP/COEP, deploys anywhere static). Lazy-loaded only when needed.
- **Kinetic export:** Canvas + `MediaRecorder` API. WebM out at 1080p, 30fps, 5Mbps.
- **Theme:** Light/dark with system default and persistent override. 0fam tokens (`#F9F9F9` / `#034D32` / `#028454`).
- **Fonts:** Space Mono (logo, UI labels), Inter (body), Instrument Serif (kinetic editorial template).

## privacy

Files don't leave your machine except for the call to Groq's API to generate the transcript. The Groq API key stays in your browser's `localStorage`. No analytics, no telemetry, no accounts.

## getting started

1. Visit [qu0te.app](https://qu0te.app)
2. Click the gear icon, paste a [Groq API key](https://console.groq.com/keys) (free tier is generous)
3. Drop a recording

## deployment

Drag the contents of this repo to any static host. Cloudflare Pages, Netlify, GitHub Pages — all work without configuration.

```
qu0te/
├── index.html              # the app
├── og-image.png            # 1200x630 social card
├── og-image-dark.png       # alt dark variant
├── favicon.svg             # vector favicon
├── favicon-16.png
├── favicon-32.png
├── favicon-48.png
├── favicon.ico             # multi-res
└── apple-touch-icon.png    # 180x180
```

## roadmap

- v04: in-place transcript editing (fix Whisper mistakes inline)
- v05: speaker labels (manual; pyannote diarization needs a backend)
- v06: more kinetic templates, manual word retiming, MP4 export option

## license

MIT

---

an 0fam app · [0utput.co](https://0utput.co)
