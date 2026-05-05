# GYES — Goal Yield Execution System

## Original Problem Statement
Single-file HTML PWA (`index.html`) with Firebase Auth + Firestore. User wanted to:
1. Deploy as-is (single HTML file, keep Firebase backend)
2. Re-skin from gold luxury theme → **Miami Vice neon** (hot pink + cyan)
3. Add full PWA support (`manifest.json` + `service-worker.js`)

## Architecture
- **Frontend**: Vanilla HTML/CSS/JS served via the existing CRA dev server out of `/app/frontend/public/index.html`. React `App.js` returns `null` so the bundle mounts cleanly without conflicting with the GYES UI mounted in `#app`.
- **Backend**: Firebase (project `gyes-7b908`) — Auth (email/password) + Firestore (`users` + `chat` collections). No FastAPI/Mongo in use.
- **PWA**: Service worker with cache-first for static assets, network-first for navigation, and bypass for Firebase/PostHog network calls.

## Core Features (live)
- Email/password login & signup (Firebase Auth)
- Build-mode and Solo-mode streaks with daily check-in
- Dream Build progression (Body / Car) with stage 0 → 3 visual reveal (Miami-Vice themed SVG car)
- Water tracker (8 bottles/day)
- This-week check-in grid
- Realtime Squad Chat (Firestore `onSnapshot`)
- Theme toggle (dark / light), name editing, key-in animation on login
- Installable PWA (manifest + service worker + icons 192/512/180)

## Implementation Log
- **2026-01**: Initial Miami-Vice rebuild
  - Color palette: `--gold` → `#ff006e` (hot pink), `--gold2` → `#00f0ff` (cyan), added `--magenta #ff10f0` and `--purple #9d4edd`
  - Fonts: Audiowide (display/logo) + Rajdhani (body) via Google Fonts
  - Background: layered linear gradient + neon grid (8% pink lines)
  - Cards: dark-purple with pink top-border accent + cyan/pink glow shadows
  - Buttons: pink→magenta→cyan gradient with hover background-position shift
  - Streak counters: glowing neon text-shadow (pink for build, cyan for solo)
  - Key-in splash: animated grid backdrop + multi-stop gradient logo
  - Car reveal SVG: redrawn with sunset gradient + grid horizon
  - Created `manifest.json`, `service-worker.js`, `icon-192.png`, `icon-512.png`, `apple-touch-icon.png`
  - Added `data-testid` attributes on all interactive elements

## Files
- `/app/frontend/public/index.html` — full GYES app (replaces CRA template)
- `/app/frontend/public/manifest.json` — PWA manifest (Miami-Vice theme color)
- `/app/frontend/public/service-worker.js` — offline caching
- `/app/frontend/public/icon-192.png`, `icon-512.png`, `apple-touch-icon.png` — generated PWA icons
- `/app/frontend/src/App.js` — empty React shell (returns `null`)

## Backlog (P1/P2)
- More build types (house, six-pack progress art per stage)
- Push notifications for streak reminders
- Squad leaderboard / friend system
- Stage 1 & 2 build artwork (currently only stage-3 fast-car SVG exists)
- Light theme polish (currently inverts colors but loses neon vibe)

## Next Action Items
- Optional: refine light theme to keep neon accents on white card surfaces
- Optional: add background music / synthwave loop on key-in screen
- Optional: streak shields / freeze tokens for gamification
