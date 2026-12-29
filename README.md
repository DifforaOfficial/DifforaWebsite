# Diffora Website

The Diffora app as a website — same features as the desktop software, hosted on the internet. Everything runs in the browser and talks directly to `api.github.com`: no backend logic, no database, nothing stored server-side.

## Contents

- `index.html` — the whole app (Home, Changes, Versions, Journal, Settings).
- `vendor/js-yaml.min.js` — YAML parser bundled locally (no CDN call).
- `server.js` — optional zero-dependency static server for Node hosts.
- `.env` / `.env.example` — local port for `server.js` (Render injects `PORT` itself).

## Run locally

```sh
npm start        # serves on PORT from .env (default 3000)
```

Or any static server (e.g. `python3 -m http.server`) — `index.html` is self-contained.

## Deploy on Render

- **Static Site (recommended)**: New + → Static Site → connect the repo (with this folder as root) → Publish Directory: `.` → no build command.
- **Web Service**: covered by the included `render.yaml` (Node runtime, `npm start`, zero dependencies, free plan works).

## Deploy elsewhere

Netlify, Vercel, GitHub Pages, Cloudflare Pages, any web server: serve this folder as-is. No build step, no environment variables required — the site is fully static.

## Functions

- **Home** — repository link, status and latest changes.
- **Changes** — diff of a commit against its first parent, report to copy, OpenAPI breaking-change analysis (YAML/JSON).
- **Versions** — read-only code, folder by folder, for every commit.
- **Journal** — detected changes, search, unread marker, release notes.
- **Settings** — branch, token, polling frequency, browser notifications, theme, code display.

## Limits

- Only commits pushed to GitHub are detected, not local file edits.
- Detection runs while the page is open.
- The last 100 commits are offered.
- Without a token, GitHub limits to 60 requests per hour.
- GitHub truncates very large repositories and very large changes.
- Files over 1 MB and binary files are not displayed.

## Data and security

Settings, commits and journal stay in the visitor's `localStorage`. The token stays in `sessionStorage` and is sent only to `api.github.com`. Use a fine-grained read-only token (Contents). The server (`server.js`) never sees any of it — it only serves static files.
