# Ship Happens — Deploy bundle

Drop this whole folder onto Railway. Railway sees `package.json`, runs `npm
start`, and serves the files via `serve` on the port Railway assigns.

## Files

- `index.html` — the live game (served at `/`)
- `og.png` — social-share image (referenced by OG meta tags at the root URL)
- `versions.html` — picker page linking to the legacy build
- `the-everything-app.html` — legacy main game (for the picker)
- `everything-app-wiki.html` — bonus in-universe wiki
- `package.json` — tells Railway how to run the static server

## How `npm start` works

```bash
npx -y serve -l tcp://0.0.0.0:${PORT:-3000} .
```

`-y` auto-installs `serve` on first run. `tcp://0.0.0.0:$PORT` binds to all
interfaces (Railway requirement). `${PORT:-3000}` falls back to 3000 for local
testing.

## Local test

```bash
cd deploy && npm start
# then open http://localhost:3000
```
