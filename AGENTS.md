# AGENTS.md

## What this is

Now Playing: Windows Media Player visualizations rebuilt in the browser (Alchemy, Battery, Ambience, Bars and Waves, Musical Colors — 34 presets). Vite 8 + React 19 + TypeScript + Three.js + Web Audio API. Client-only; no accounts or analytics.

## Commands

```bash
npm install
npm run dev         # vite
npm run build       # tsc -b && vite build
npm run preview     # vite preview
npm run lint        # oxlint src
npm test            # vitest run (audio analysis + prefs)
npm run demo        # python3 scripts/generate-demo.py — regenerates public/demo.wav
```

## CI / Deploy

`.github/workflows/ci.yml` (Node 22): `npm run lint`, `npm test`, `npm run build`. No deploy workflow in this repo.

## Architecture & pitfalls

- The visualization loop is **imperative**: React never calls `WebGLRenderer.render`. Keep render loops outside React state/renders.
- Presets are data files under `src/vis/presets/`; the registry (`src/vis/registry.ts`) maps families/presets. The Ambience and Musical Colors families share one ping-pong WebGL feedback engine; Bars, Spikes, and Particle are Three.js meshes/points. Audio feature extraction lives in `src/audio/features.ts` (`AudioEngine.ts` owns the Web Audio graph).
- `public/demo.wav` is generated (`npm run demo`, pure Python, no third-party samples) — regenerate it, never hand-edit or commit outside audio.
- Accessibility/comfort rules: collapse all motion under `prefers-reduced-motion`; render no ink when nothing is playing (no idle strobe).
- Attribution boundary: homage to WMP visualization **names** only — no Microsoft binaries, skins, or reverse-engineered ports. Original code and generated assets only.
