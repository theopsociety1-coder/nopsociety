# NOPS — nopsociety.vercel.app

Static site: one `index.html`, no build step. Deploys on Vercel as-is.

| Path | What it is |
|---|---|
| `index.html` | The whole site (styles + scripts inline) |
| `reports.json` | Entries for the "Latest reports" archive — see `REPORTS.md` |
| `media/` | Hero video + poster — see `media/README.md` |
| `fonts/` | Self-hosted Archivo, Instrument Serif, JetBrains Mono (SIL OFL) |
| `vendor/` | Motion (motion.dev) and anime.js v5, vendored so the site has no CDN dependency (MIT) |

Design: intel / war-room console — HUD bar, live situation map, world clocks, intel feed.

Interaction stack

- **anime.js** — boot sequence, letter-stagger headline, feed row entrances, globe animation
- **Motion** — scroll progress, directive word reveal, phase bar, in-view reveals with text-decode effect, channel ticker, spring tilt
- **Situation map** — canvas world map built from Natural Earth land data (public domain, via world-atlas) on a 2° grid: scan sweep, crosshair with live lat/lon, language nodes, and markers for any report in `reports.json` that has `lat`/`lon`
- Respects `prefers-reduced-motion` (no boot sequence, static map, no video) and Save-Data (no video)
