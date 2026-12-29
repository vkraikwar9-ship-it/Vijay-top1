# Vijay top1 — App Hub

Single-file web app (`index.html`) for **Vijay top1** (repo: `github.com/anayraikwar-ctrl/VijayLp2`).

## Files Included
- `index.html` — Complete single-file App Hub with search, category filters, MB file-size scanner, toast notifications, and `localStorage` persistence.
- `apps.json` — Default app catalog metadata (add real `https://` `downloadUrl` values before publishing).
- `render.yaml` — Static site deployment blueprint for Render.

## Deploy
1. Upload `index.html`, `apps.json`, and `render.yaml` to `VijayLp2`.
2. On Render, create a Static Site connected to `VijayLp2` with publish directory `.`.
