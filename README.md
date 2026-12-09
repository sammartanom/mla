# MLA Citation Maker

Static page (`index.html`) plus one Cloudflare Pages Function (`functions/api/check.js`) for the "Check" button.

Setup: Pages project > Settings > Bindings > Add > Workers AI, variable name `AI` (production and preview). No API key needed.
Optional: add a Cloudflare rate-limiting rule on `/api/check` to cap usage.
