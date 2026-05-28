# Xulux Pitch Deck

Standalone HTML pitch deck for Xulux.ai, deployed as a static site.

## Local

```bash
npm install
npm start
# → http://localhost:3000
```

## Deploy on Railway

1. Push this repo to GitHub.
2. In Railway: **New Project → Deploy from GitHub repo** → select this repo.
3. Railway auto-detects Node, runs `npm install`, then `npm start`. It injects `$PORT`; `serve` binds to it.
4. Add a public domain under **Settings → Networking → Generate Domain**.

No environment variables required.
