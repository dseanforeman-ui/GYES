# GYES — Goal Yield Execution System

## Original Problem Statement
Single-file HTML PWA with Firebase Auth + Firestore. Miami Vice neon re-skin + PWA + progressive build art + GPS gym check-in.

## Architecture
- **Frontend**: Vanilla HTML/CSS/JS served from `/app/frontend/public/index.html` via CRA dev server. React `App.js` returns `null`.
- **Backend**: Firebase project `gyes-7b908` — Auth + Firestore (`users`, `chat`).
- **PWA**: Service worker v4 — network-only for HTML, cache-first for static, bypasses Firebase/PostHog.
- **GPS**: HTML5 Geolocation API + Haversine distance against `PUBLIC_GYMS` constant.

## Core Features (live in v4.2026-01-r3-gps)
- Email/password Firebase auth with key-in splash
- Build & Solo streak modes
- Progressive Dream Build (3 stages × 4 builds: muscle, sixpack, fast-car, motorcycle)
- Reset build button
- Water tracker (8/day)
- Week grid
- Realtime Squad Chat (clientTs-ordered for instant render)
- Live EST clock + version badge
- Username modal
- Theme toggle
- Installable PWA with auto-update on reload
- **GPS Gym Check-In** (BUILD mode only) — geolocates user, finds closest gym in `PUBLIC_GYMS`, checks against `RADIUS_METERS`, opens character/NPC picker modal
- **Character/NPC selection** — 4 characters (Trainer, Fighter, Racer, Lifter) + 4 NPCs (Coach, Spotter, Rival, Squad). Inline Miami-Vice SVG icons.
- **Gym banner** on dashboard shows today's gym + character

## Test Flags (split, both ON for testing)
- `TEST_FAST_TIME = true` → 30 sec = 1 day (cooldown)
- `TEST_BIG_RADIUS = true` → 3-mile gym radius (vs 200m)
- Set BOTH to `false` for App Store / production

## PUBLIC_GYMS list
- Planet Fitness Wellington · LA Fitness Royal Palm · Crunch Fitness · 24 Hour Fitness · Gold's Gym

## Solo vs Build mode
- **Build mode**: GPS-gated check-in (must be near a public gym, picks character/NPC, increments build stage)
- **Solo mode**: Instant private check-in (no GPS), only updates soloStreak

## New Firestore fields per user
- `lastGym` — name of last gym checked into
- `lastCharacter` — id of character/NPC picked at last check-in

## Implementation Log
- **2026-01 r1**: Miami Vice rebuild + PWA
- **2026-01 r2**: Progressive build SVGs, 30-sec test mode, EST clock, reset button, username modal, chat fix, white text on neon
- **2026-01 r3-gps**: Split TEST_FAST_TIME / TEST_BIG_RADIUS flags. PUBLIC_GYMS array. Haversine distance. GPS gating with permission/timeout error toasts. Character & NPC selection modal with inline neon SVGs. Gym banner on dashboard. SW cache bumped to v4.

## Files
- `/app/frontend/public/index.html` — full app
- `/app/frontend/public/service-worker.js` — v4 cache, network-first navigation
- `/app/frontend/public/manifest.json` — PWA manifest
- `/app/frontend/public/icon-{192,512}.png`, `apple-touch-icon.png`
- `/app/frontend/src/App.js` — empty React shell

## Important Notes
- Geolocation requires HTTPS — works on `*.preview.emergentagent.com` ✓
- iOS Safari prompts for location permission on first call. If denied, user must enable in Settings → Privacy.
- Distance to closest gym is logged to console when `TEST_BIG_RADIUS = true` for debugging.
- Existing user docs in Firestore won't have `lastGym`/`lastCharacter` until first GPS check-in (handled defensively with `||` fallbacks).

## Backlog (P1/P2)
- User-submitted custom build images (replace SVG silhouettes with reference photos when user sends them)
- "Request your gym" form to submit new gyms to PUBLIC_GYMS (admin-approved)
- Streak-share milestone posters
- Push notifications for streak reminders
- Squad leaderboard

## Next Action Items
- User hard-refresh (Cmd/Ctrl+Shift+R) or relaunch PWA to pick up v4
- User to test: Build mode → tap Check In → grant location → see character modal → pick character → streak/build advances + gym banner appears
- User can send reference images in next message to customize body/car art
- Flip `TEST_FAST_TIME = false` and `TEST_BIG_RADIUS = false` before App Store submit
