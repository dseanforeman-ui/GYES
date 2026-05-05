# GYES — Goal Yield Execution System

## Original Problem Statement
Single-file HTML PWA (`index.html`) with Firebase Auth + Firestore. User wanted to:
1. Deploy as-is (single HTML file, keep Firebase backend)
2. Re-skin from gold luxury theme → **Miami Vice neon** (hot pink + cyan)
3. Add full PWA support (`manifest.json` + `service-worker.js`)

## Architecture
- **Frontend**: Vanilla HTML/CSS/JS served via the existing CRA dev server out of `/app/frontend/public/index.html`. React `App.js` returns `null` so the bundle mounts cleanly without conflicting with the GYES UI mounted in `#app`.
- **Backend**: Firebase (project `gyes-7b908`) — Auth (email/password) + Firestore (`users` + `chat` collections).
- **PWA**: Service worker with cache-first for static assets, network-first for navigation, and bypass for Firebase/PostHog network calls.

## Core Features (live)
- Email/password login & signup (Firebase Auth) with key-in splash animation
- Build-mode and Solo-mode streaks with daily check-in
- **Progressive Dream Build** — each check-in reveals one more part (3 stages × 4 builds: muscle, sixpack, fast-car, motorcycle), Miami-Vice SVG art
- **Reset button** for build progress
- Water tracker (8 bottles/day)
- This-week check-in grid
- Realtime Squad Chat (Firestore `onSnapshot`) — orderBy `clientTs` so messages appear instantly without waiting for server timestamp
- **Live EST clock** in dashboard header (1-second tick), format `M/D/YY: H:MMAM/PM EST`
- **TEST MODE** (currently ENABLED): 1 day = 30 seconds, full build = 90 seconds. Pink "TEST · 30s = 1 day" badge in time bar. Auto-refresh when day-bucket flips to re-enable check-in.
- Username change via custom modal (replaces unreliable `prompt()`)
- Theme toggle (dark / light)
- Installable PWA (manifest + service worker + icons 192/512/180)

## Implementation Log
- **2026-01 (rev 1)**: Miami-Vice rebuild — color palette, fonts, gradients, neon grid, key-in splash, PWA assets.
- **2026-01 (rev 2)**: Feature pack —
  - Progressive build SVGs (`getBuildSVG(type, stage)`) with stage-by-stage parts for car / moto / muscle / sixpack
  - 30-second TEST_MODE day-bucket via `getDayKey()` helper (replaces `Date.toDateString()`)
  - Live EST time ticker (`formatTimeEST()` + 1-sec setInterval)
  - Reset Build button + handler
  - Username change modal (replaces `prompt()` which was failing in PWA contexts)
  - Squad Chat fix: try/catch + disable button while sending + `clientTs` field for instant ordering (avoids `serverTimestamp()` initial-null skipping)
  - White text on all neon gradient pills (avatar-initials & chat-initials were dark)
  - Time-bar with TEST badge UI
  - BUILD_TOTAL set to 3 (was hard-coded to 3 already)

## Files
- `/app/frontend/public/index.html` — full GYES app (replaces CRA template)
- `/app/frontend/public/manifest.json` — PWA manifest (Miami-Vice theme color)
- `/app/frontend/public/service-worker.js` — offline caching
- `/app/frontend/public/icon-192.png`, `icon-512.png`, `apple-touch-icon.png` — generated PWA icons
- `/app/frontend/src/App.js` — empty React shell (returns `null`)

## Important Notes
- **TEST_MODE is ON** in `index.html` line ~298 (`const TEST_MODE = true`). Set to `false` for production (24-hour days).
- Old Firestore chat docs (without `clientTs` field) won't appear in the new listener — clean break by design.

## Backlog (P1/P2)
- Push notifications for streak reminders
- Squad leaderboard / friend system
- Streak-share milestone posters (7/30/100 days) — viral marketing hook
- Stage-specific celebration animations on check-in
- Light theme polish — currently inverts but loses neon vibe

## Next Action Items
- User to test 30-second cycle and progressive build reveal end-to-end
- Confirm Squad Chat is sending messages
- Optional: flip `TEST_MODE = false` once verified
