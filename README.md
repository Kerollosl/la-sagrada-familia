# La Sagrada Família — 3D Construction Timeline

An interactive Three.js visualization (React + Vite) that animates the construction of Antoni Gaudí's basilica in Barcelona, from the crypt in 1882 to the planned completion. Scrub or play the timeline to watch cranes stack each stage. Toggle labels, weather, focus mode and narration.

Keyboard: Space play/pause · H hide HUD · R reset view · N narrate · T time · F focus · L labels · Esc close detail.

## Run locally

```
npm ci
npm run dev        # Express + Vite on http://localhost:3000, with Gemini TTS narration at /api/tts
```

The dev server needs `GEMINI_API_KEY` in `.env` for Gemini narration (see `.env.example`). Without it, or when `/api/tts` can't be reached, Narrate falls back to the browser's built-in voice.

Other scripts: `npm run lint` (type-check), `npm run build` (full build for the Express server), `npm run build:site` (static build).

## Claude artifact

- [Open La Sagrada Família as a Claude artifact](https://claude.ai/artifact/HsvVCMaxCmXEaxAoFaaegp) (private)
- Build for artifact: `npm run build:artifact` (runs `npx vite build --base ./ --mode site`), then publish every file in `dist/` to that artifact.
- `--mode site` drops the `/api/tts` server call. Narration uses the browser's speech synthesis, and the Narrate button is hidden where the browser has none.
