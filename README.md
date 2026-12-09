# MLA Citation Maker

- `public/index.html` is the whole site.
- `src/worker.js` serves it and handles `POST /api/check` (the Check button) with Workers AI.
- `wrangler.jsonc` declares the Workers AI binding. The `name` must match the Worker's name in Cloudflare.

Deploy: push to `main` (Workers Builds runs `npx wrangler deploy`). No dashboard bindings or API keys needed.
