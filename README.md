# Scoreboard

A tap-to-score board for playing games with friends. Runs as a Home Screen web app on iPad.

## Files

| File | What it is |
|---|---|
| `index.html` | The whole app — markup, styles, and logic |
| `manifest.webmanifest` | Makes it install standalone (own icon, no browser chrome) |
| `sw.js` | Offline support; network-first so updates land immediately |
| `icon-180.png` | Home Screen icon (iOS) |
| `icon-192.png` / `icon-512.png` | Manifest icons |

All five files go in the root of the repo. Keep the names as-is.

## Deploy

1. github.com → new **public** repo.
2. Add file → upload files → drag in all six files (including this README).
3. Settings → Pages → Source: *Deploy from a branch* → `main` / `/ (root)` → Save.
4. Wait ~1 minute, then open `https://<username>.github.io/<repo>/` in **Safari** on the iPad.
5. Share → Add to Home Screen.

## Updating

Edit the file on github.com and commit. The change is live in about a minute — reopen the
app and it picks up the new version, because the service worker checks the network first.

If you ever want to force every cached file to be discarded, change `CACHE` in `sw.js`
(e.g. `scoreboard-v1` → `scoreboard-v2`) in the same commit.

## Notes

- Scores are stored on the iPad in `localStorage`, under the key `scoreboard.v1`.
  Nothing leaves the device and nothing is in the repo.
- Deleting the Home Screen icon deletes the saved game with it.
- Works offline once it has loaded successfully at least once.
