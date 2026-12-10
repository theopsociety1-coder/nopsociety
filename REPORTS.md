# Adding reports to the archive

The "Latest reports" section on the homepage reads `reports.json`.
Add one object per post. Newest dates show first, so order doesn't matter.

```json
[
  {
    "date": "2026-12-08",
    "category": "CONFLICT",
    "type": "NEWS",
    "title":   { "en": "English headline", "kr": "한국어 헤드라인" },
    "summary": { "en": "One or two sentences.", "kr": "한두 문장 요약." },
    "url":     { "en": "https://www.instagram.com/p/XXXX/", "kr": "https://www.instagram.com/p/YYYY/" },
    "image": "images/reports/2026-12-08-conflict.jpg",
    "lat": 50.45,
    "lon": 30.52
  }
]
```

Fields

- `date` (required): `YYYY-MM-DD`.
- `category`: one of POLITICS, CONFLICT, ECONOMY, DIPLOMACY, SOCIETY, MILITARY, TRADE, INTEL. Sets the card color.
- `type`: NEWS, INTEL or REPORT. Defaults to NEWS (INTEL for the INTEL category).
- `title` (required), `summary`, `url`: either a plain string or `{ "en": ..., "kr": ... }`.
  The card shows the version for the site language and falls back to the other one.
- `image` (optional): a path in this repo (e.g. `images/reports/...jpg`) or a full https URL.
  4:5 images (1080×1350, the Instagram post size) fit best. Without an image, the card shows a NOPS placeholder.

- `lat`, `lon` (optional): where the story happened, in decimal degrees (north and east are positive).
  Reports with coordinates also show as pulsing markers on the homepage situation map; hovering shows the headline and clicking opens the post. The 40 newest are plotted.

Filter buttons only appear for categories that have at least one report.
If the file is empty, the section shows a "first reports coming" message with the Instagram links.
