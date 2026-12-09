# MLA Citation Maker

Static page (`index.html`) plus one Cloudflare Pages Function (`functions/api/check.js`) for the "Check" button.

Setup: Pages project > Settings > Variables and Secrets > add secret `ANTHROPIC_API_KEY`.
Optional: add a Cloudflare rate-limiting rule on `/api/check` to cap usage.
