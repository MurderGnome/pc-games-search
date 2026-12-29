# PC Games Search

Search PC repacks / torrents across BitSearch, TorrentGalaxy, 1337x, SteamRIP,
FitGirl, DODI, ATOP, AnkerGames, Gnarly Repacks and Rave Game Search.

Google Programmable Search Engine ID: `d613bbfaede9e4374`
Public CSE page: https://cse.google.com/cse?cx=d613bbfaede9e4374

## Host on GitHub Pages (easiest, phone-friendly)

1. On github.com create a **new public repository**, e.g. `pc-games-search`
   (do NOT add a README — keep it empty).
2. In the repo: **Add file → Upload files** → upload `index.html` from this folder → Commit.
3. Go to **Settings → Pages**:
   - Source: **Deploy from a branch**
   - Branch: `main` / `/ (root)` → **Save**
4. Wait ~1 minute. Your site is live at:
   `https://<your-username>.github.io/pc-games-search/`

## Alternative: push with git / gh

```bash
cd pc-games-search
gh auth login        # once, creates repo + pushes
gh repo create pc-games-search --public --source=. --remote=origin --push
# then enable Pages: Settings -> Pages -> Deploy from branch main /
```

## 1337x note

Google indexes `1337x.st`, not `1337x.to` (Cloudflare). In the Programmable
Search Engine control panel → Setup → Sites to search, add:
`1337x.to/*`, `*.1337x.to/*`, `1337x.st/*`, `*.1337x.st/*`, `x1337x.cc/*`,
`x1337x.ws/*`, `x1337x.eu/*`, `x1337x.se/*`.
The `index.html` also has a direct 1337x search button that works immediately.
