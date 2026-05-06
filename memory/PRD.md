# GYES — Gym-Gated Idle Tycoon V1

## Architecture
- **Frontend**: Single-file vanilla HTML/CSS/JS PWA at `/app/frontend/public/index.html` (~1230 lines). React `App.js` returns `null`.
- **Backend**: Firebase project `gyes-7b908` — Auth + Firestore (`users` collection only; `chat` deprecated).
- **PWA**: Service worker v6 — network-first navigation, auto-update on reload.
- **Theme**: Miami Vice neon (hot pink + cyan + magenta on dark purple) preserved across V1.

## V1 Core Loop
1. **Gym Check-In** (1×/day, 30s in TEST_FAST_TIME) → GPS verified within radius of `PUBLIC_GYMS`
2. **Reward Modal**: Pick **New Character** (3-stage build queue) OR **+5 NPCs** (instant)
3. **Build Queue**: Passive timestamp-based progression. 1 stage per hour IRL (10s in TEST). Mask reveals top 33% → 66% → 100% of character SVG.
4. **Build Complete**: Confetti celebration → Equip Now / Equip Later → character added to portfolio.
5. **NPCs**: Generate cash passively at 100/hr each. Cap = 50.
6. **Cash**: Spend on Drip cosmetics (Gold Chain, Tribal Tattoo, Pose Pack, Gym Bench). NEVER on characters/NPCs/income.

## Test Flags (split, both ON for testing)
- `TEST_FAST_TIME = true` → 30s = 1 day, 10s = 1 build stage, 1.25s = 1 game-hour income tick
- `TEST_BIG_RADIUS = true` → 4828m radius (vs 200m prod)
- Set BOTH `false` for App Store

## 5 Screens (bottom nav)
1. **Gym** — Check-in card, active build queue, stats
2. **Shop** — Drip tab (4 cosmetics by Cash) + Premium tab (Prince $9.99 Coming Soon stub)
3. **World** — Animated stage with active character + walking NPCs + sun + grid horizon
4. **Portfolio** — Stats summary + grid of owned characters (tap to equip)
5. **Board** — Top 100 weekly leaderboard (resets Sunday)

## Characters (4 stubs, inline Miami-Vice SVG)
- **Rookie** (free, default — equipped at signup)
- **Tank** (free, unlock via build)
- **Shredder** (free, unlock via build)
- **Prince** (premium $9.99 — Coming Soon stub, no Stripe in V1)

## Firestore Schema (V1)
```
users/{uid} = {
  email, name,
  npcs: 0,                  // 0..50
  cash: 0,                  // GYES Cash (lifetime)
  characters: ["rookie"],   // unlocked character ids
  activeCharacter: "rookie",
  activeBuild: null | { type:"character", name:"tank", startTime:<ms> },
  lastCheckIn: 0,           // ms timestamp
  lastGym: null,
  cosmetics: { chains:[], tattoos:[], poses:[], props:[] },
  weeklyCash: 0,            // resets Sunday
  weekStart: <ms>,          // last Sunday midnight
  lastIncomeTick: <ms>,
  schemaVersion: 1,
  createdAt: <ms>
}
```

## Anti-Whale Rules (enforced)
- IRL $ → BASE unlocks ONLY (characters, worlds, premium cosmetics). Zero income boost. Zero build skip.
- GYES Cash → DRIP + decor ONLY. Never characters. Never NPCs.
- Bought characters STILL require 3-stage gym build.
- NPC cap = 50 hard wall. Once maxed, +5 NPC option hidden, only character build available.

## Implementation Log
- **2026-01 r1-r5**: Original Miami Vice rebuild + PWA + progressive build SVGs + GPS + character/NPC modals + check-in/build separation
- **2026-01 r7**: Removed character modal from check-in flow
- **2026-01 v6 (tycoon)**: Full V1 rewrite — 5 screens with bottom nav, idle income tick, build queue with timestamp-based progression, weekly leaderboard, anti-whale economy, cosmetic shop, premium stub, fresh schema migration

## Files
- `/app/frontend/public/index.html` — full V1 app (1230 lines)
- `/app/frontend/public/service-worker.js` — v6 cache, network-first navigation
- `/app/frontend/public/manifest.json` — PWA manifest
- `/app/frontend/public/icon-{192,512}.png`, `apple-touch-icon.png`
- `/app/frontend/src/App.js` — empty React shell

## Important Notes
- Existing test users get auto-wiped to fresh V1 schema on next login (`schemaVersion !== 1` triggers reset).
- Idle income calculated from `(now - lastIncomeTick) / INCOME_TICK_MS * npcs * 100` — accumulates while app closed.
- Build queue progresses passively from `startTime` timestamp — closes app, reopens, build is wherever elapsed time put it.
- Weekly reset checks `weekStart < lastSunday` on each load.
- Leaderboard query: `orderBy weeklyCash desc, limit 100`. Highlights current user with cyan border.
- GPS still has iframe detection + test override modal (any of 5 PUBLIC_GYMS pickable in TEST_BIG_RADIUS mode).

## V1 NOT BUILT (per spec)
Squad mode, water tracker, voice notes, multiple worlds, cars/houses, real payments, NPC build queues, weekly leaderboard reset job (uses client-side check on load).

## Backlog (V1.1+)
- Real Stripe / Apple IAP for Prince purchase
- More characters (rockstar, ninja, etc.)
- Cosmetic preview before buy
- Push notifications when build completes
- Squad mode (deferred from earlier)
- User-uploaded character PNGs (replace SVG silhouettes)
- Streak-share milestone posters

## Next Action Items
- User: hard-refresh (or close+reopen PWA), sign up fresh user
- Test: check-in → +5 NPCs path → world screen shows walking NPCs → cash accumulates
- Test: check-in → New Character → Tank → wait 30s → claim → equip → portfolio shows 2 chars
- Test: leaderboard renders top 100 by weeklyCash
- Once happy, flip both `TEST_FAST_TIME` and `TEST_BIG_RADIUS` to `false`
- User can upload custom character PNG art in next message to replace SVG silhouettes
