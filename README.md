# Beatmakerbox

Free in-browser audio tools for beatmakers and producers.
Audio processing runs **100% in the browser** — no upload, no signup.
The sample pack directory is served by a small separate API.

## Stack

- pnpm monorepo, TypeScript everywhere
- Web: Vue 3, Vite, vite-ssg (pre-rendered pages), Tailwind CSS v4
- Audio: Web Audio API, [fft.js](https://github.com/indutny/fft.js), Web Worker for BPM analysis
- Packs API: Fastify, SQLite (`node:sqlite`), node-cron

## Features

| Feature | Route |
|---|---|
| Key Finder | `/key-finder` |
| BPM Finder | `/bpm-finder` |
| EQ Visualizer | `/eq-visualizer` |
| Metronome | `/metronome` |
| Note Tuner | `/note-tuner` |
| Sample Chopper | `/sample-chopper` |
| Gain Meter | `/gain-meter` |
| BPM Tap | `/bpm-tap` |
| Bit Crusher | `/bit-crusher` |
| Free sample packs | `/packs` |

## Architecture

```
apps/
  web/                  # Vue SPA, served by nginx in production
    src/pages/          # One page = one route = one SEO target
    src/components/     # Shared UI
    src/composables/    # Vue glue around Web Audio
    src/workers/        # BPM analysis off the main thread
    src/lib/packsApi.ts # Packs API client
  aggregator/           # Packs API: collects free packs from public sources
    src/sources/        # One file per source
    src/jobs/           # Aggregation and reclassification
    src/api/            # HTTP routes
packages/
  dsp/                  # Pure TypeScript audio analysis, no Vue
```

## Algorithms

### Key Finder
1. Decode → mono → centered 60-second slice
2. STFT (Hann window, FFT 8192, hop 4096)
3. Map each FFT bin in C2..C7 to one of 12 pitch classes → chromagram
4. Pearson-correlate the L1-normalized chromagram with the 24 rotated
   Krumhansl-Kessler key profiles
5. Output: key + mode + Camelot code + top-3 alternatives

### BPM Finder
1. Decode → mono → centered 90-second slice → downsample to 22050 Hz
2. Spectral flux (FFT 1024, hop 512) → onset function
3. Autocorrelation over lags corresponding to 70-180 BPM
4. Pick top 3 peaks (with exclusion zones), parabolic-interpolate them
5. Octave-fold each candidate into [70, 180] BPM; boost candidates whose
   ×2 or ÷2 also has support in the autocorrelation
6. Runs in a Web Worker so long tracks don't freeze the UI

### EQ Visualizer
- Real-time Web Audio graph: `<audio>` → MediaElementSource →
  7 × BiquadFilter (low-shelf, 5× peaking, high-shelf) → AnalyserNode →
  destination
- Spectrum is sampled **after** the EQ chain — what you see is what you hear
- Log-frequency canvas with dB grid, refreshed via `requestAnimationFrame`

## Development

```bash
pnpm install
pnpm dev              # web on http://localhost:5173
pnpm dev:aggregator   # packs API on http://localhost:3002
pnpm type-check       # all packages
```

In development, Vite forwards `/api` to the local aggregator, so
`VITE_PACKS_API_URL` is not needed.

## Configuration

| Variable | Used by | Description |
|---|---|---|
| `VITE_PACKS_API_URL` | web, **at build time** | Public URL of the packs API, including `/api`, no trailing slash |
| `BEATMAKERBOX_DOMAIN` | web, Docker Compose | Public domain, used in the Traefik labels |

- The web Docker build fails if `VITE_PACKS_API_URL` is missing. Changing it
  requires a rebuild, not just a restart.
- Vite inlines `VITE_*` variables in the JavaScript sent to browsers: never
  put a key or password in them.
- The aggregator has its own variables, documented in
  [apps/aggregator/.env.example](./apps/aggregator/.env.example). Its
  `CORS_ORIGINS` must include the web app's origin.

## Deployment

Each app has its own `Dockerfile` and `docker-compose.yml`, and sits behind
Traefik on the external `traefik_proxy` network. To build and start the web app:

```bash
cd apps/web
cp .env.example .env
# edit BEATMAKERBOX_DOMAIN and VITE_PACKS_API_URL
docker compose up -d --build
```

Server setup details: [web](./apps/web/INTEGRATION-VPS-OPS.md),
[aggregator](./apps/aggregator/INTEGRATION-VPS-OPS.md).

## License

Private. All rights reserved.
