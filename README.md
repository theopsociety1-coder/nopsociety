# NOPS — nopsociety.vercel.app

Static site: one `index.html`, no build step. Deploys on Vercel as-is.

| Path | What it is |
|---|---|
| `index.html` | The whole site (styles + scripts inline) |
| `reports.json` | Entries for the "Latest reports" archive — see `REPORTS.md` |
| `media/` | Hero video + poster — see `media/README.md` |
| `fonts/` | Self-hosted Archivo, Instrument Serif, JetBrains Mono (SIL OFL) |
| `vendor/` | Motion (motion.dev) and anime.js v5, vendored so the site has no CDN dependency (MIT) |

Interaction stack

- **anime.js** — preloader, split-letter hero title, report card entrances, roadmap line drawing
- **Motion** — scroll-linked effects (progress bar, hero parallax, manifesto word reveal, horizontal Content track, marquee), in-view reveals, spring tilt and magnetic buttons
- **WebGL** — custom halftone "signal field" over the hero video; reacts to the pointer, pulses on click/tap
- Respects `prefers-reduced-motion` (static layout, no video, no WebGL) and Save-Data (no video)
