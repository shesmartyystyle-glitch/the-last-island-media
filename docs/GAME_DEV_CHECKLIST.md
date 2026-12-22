---
name: island-game-dev
description: Game-developer checklist for THE LAST ISLAND browser game (engine/src/island/*, island.html, last-island.ts map features). Use for ANY change to the game: walking, map, houses, districts, rooms, UI, sound. Owner's standing request (22 Dec 2026): "learn the game developer skill and look at every detail so it keeps developing".
---

# Island game: developer checklist

Work like a game developer, not a web page maker. Every change goes through all of this.

## 1. Before changing
- Read PROJECT_STATUS.md (last island entries) and the owner's exact words. Owner writes Russian, often by voice: read the intent, ask only if two readings lead to different work.
- Find the real cause from a screenshot first (e.g. "washed out" = glow drawn over walls), then fix that.

## 2. Look (art)
- Readability first: silhouette, value contrast between house / street / sky; light comes from windows and lamps, never washes over walls.
- Every surface has a material: stone courses, planks, shingles, framed windows, door + step. District = its own material and colour.
- Night palette from DESIGN_SYSTEM (obsidian, navy, teal, gold, platinum). Gold = interactive / important only.
- No floating text over the play area. Names live ON the world (door plaques), only with consent.

## 3. Feel ("juice")
- Movement: dt-based speed, ease in/out, stride + lantern sway, footstep sound per step, camera leads in the walking direction and eases.
- Every action answers: sound + visual + short text (knock -> 3 knocks -> door -> room).
- Inputs: hold buttons, keyboard (arrows/WASD/E/Enter/Esc), tap-to-walk. ▲▼ appear only where a path goes up/down.

## 4. World & wayfinding
- Every home reachable on foot (path network: main street, back streets, alleys, stairs, pier).
- Lamps as breadcrumbs, landmarks (pond, lighthouse, woods, ridge door) as orientation; one colour per road type.
- Railings wherever a path runs along a drop.
- Growth is honest: new districts open only at REAL follower counts; next district shown as dashed outlines. Simulation only via ?sim=N with "SIMULATED · NOT REAL DATA".

## 5. Test every change (no invented results)
- `npx tsc --noEmit -p engine`
- Dev server: `npx vite --config engine/vite.config.ts --port 5179` -> /engine/island.html
- Playwright: iPhone 13 + desktop 1440x860; drive the walker (keys / player.target) through main street -> alley -> back street -> stairs -> pier; collect pageerror/console errors.
- Screenshots: LOOK at them; fix overlaps, crowding, cut-offs, too-dark/too-bright; re-shoot.
- Audio: measure levels with an AnalyserNode (no clipping; menu = theme forward, walk = storm forward).
- Episodes EP.01–03 must not change: new map features sit behind map-only state flags (state.lamps, districts, plaques).

## 6. Ship
- `npx tsx scripts/build-island.ts`; recreate robots.txt, _headers (noindex), netlify.toml in release/island; deploy to the PRIVATE Netlify preview only.
- Public launch, domain, prices, paid tools: only with the owner's explicit yes.
- Log in PROJECT_STATUS.md (done / files / checks / issues / next). Save stills to launch/island_preview/.

## 7. Keep it developing
After each delivery, propose 2–3 concrete next improvements, ranked by player impact (look, feel, wayfinding, social: friends, names, votes).
