# 💣 HR Board

MLB home run prediction model — PropFinder batted-ball events + Baseball Savant season aggregates + live weather. Single-page PWA, no backend.

## Deploy to Vercel (from iPhone or desktop)

### 1. Create the GitHub repo

**From phone (GitHub app or browser):**
1. github.com → **New repository** (+ icon top-right)
2. Name: `hr-board` · Public or Private (your call)
3. **Don't** initialize with README — we're uploading files directly
4. **Create repository**

### 2. Upload the files

**Easiest way on iPhone:**
1. On the new empty repo page, tap **uploading an existing file** (blue link)
2. Tap **choose your files**
3. Pick all 6 files from this bundle: `index.html`, `manifest.json`, `sw.js`, `vercel.json`, `icon-192.png`, `icon-512.png`
4. Scroll down → **Commit changes**

### 3. Deploy to Vercel

1. vercel.com → **Add New Project** → **Import Git Repository**
2. Pick your `hr-board` repo → **Import**
3. Framework Preset: **Other** (it auto-detects static)
4. Root Directory: `./` (default)
5. Click **Deploy**

~30 seconds later you get a URL like `hr-board-chrisbass17.vercel.app`.

### 4. Install as PWA on iPhone

1. Open the Vercel URL in **Safari**
2. Tap the **share icon** (square with up arrow)
3. Scroll → **Add to Home Screen** → **Add**
4. Tap the home-screen icon → it opens full-screen like a native app
5. Your uploaded CSVs now persist across app launches (localStorage)

## File inventory

| File | Purpose |
|------|---------|
| `index.html` | The app — full HR Board code |
| `manifest.json` | PWA metadata (name, icons, theme color) |
| `sw.js` | Service worker (offline support, CDN caching) |
| `vercel.json` | Cache headers (forces `index.html`/`sw.js` to revalidate on each deploy) |
| `icon-192.png` / `icon-512.png` | App icons |

## Using the app

**Required CSVs to rank batters:**
- `BD.csv` — PropFinder batted-ball events
- `PvR.csv` — PropFinder pitcher vs RHB
- `PvL.csv` — PropFinder pitcher vs LHB

**Optional (Savant season aggregates — blends with PropFinder for better scoring):**
- Player Batting (LA SwSp%, Barrel%, HardHit%, EV50, AdjEV)
- Bat Tracking (Bat Speed, Squared Up, Blasts)
- Batted Ball Profile (FB%, Pull Air%, Straight/Oppo Air%)
- Exit Velocity & Barrels (EV FB/LD, Brls/PA)
- Player Pitching (allowed rates)
- Bat Tracking vs L + vs R
- Batted Ball Profile vs L + vs R
- EV & Barrels (allowed)

**Workflow:**
1. Drop in the 3 PropFinder CSVs (they're required)
2. Tap **BUILD HR BOARD**
3. Tap **FETCH WEATHER** (hits Open-Meteo, no API key needed)
4. Switch scoring method tabs to see Weighted Composite / Z-Score / Multiplicative side-by-side
5. Add Savant CSVs anytime to blend in season-stable rates

## Scoring model

- **Weighted Composite**: Power 40% / Matchup 20% / Park 15% / Weather 10% / L3D Streak 15%
- **Z-Score Normalized**: Equal-weight z-scores across 9 PropFinder fields + 13 Savant fields, modified by matchup/park/weather
- **Multiplicative Matchup**: Base HR probability (HR Parks / 30) × park × weather × batter barrel rate × Savant Pull Air × pitcher allowed rates

When Savant CSVs load, blend shifts to **65% PropFinder / 35% Savant** — PropFinder drives recent form, Savant anchors season rates with HR-predictive fields PropFinder lacks (Pull Air%, Blasts/Swing, Brls/PA).

## Updating the app

Push changes to GitHub → Vercel auto-deploys within ~30 seconds → reload the PWA to get the new version. The service worker's cache is versioned, so bumping `CACHE_NAME` in `sw.js` forces a fresh fetch of all assets on the next visit.

## Local development

Any static server works:

```bash
cd hr-board
python3 -m http.server 8000
# Visit http://localhost:8000
```

Service worker won't register on `file://` URLs — you need a real server (localhost is fine).

## Data privacy

Everything runs client-side in your browser. CSVs never leave your device. The only network requests are:
- Google Fonts CDN (for Bebas Neue / DM Mono / DM Sans)
- Cloudflare CDN (PapaParse CSV parser)
- Open-Meteo API (weather — no API key required, no tracking)
