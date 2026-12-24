# ✦ Stardust Caravan

[![make.fun · best-open-world-game-20261224-0000](https://make.fun/badge/best-open-world-game-20261224-0000.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000?utm_source=github&utm_medium=readme&utm_campaign=best-open-world-game-20261224-0000)
[![rank](https://make.fun/badge/best-open-world-game-20261224-0000/musealpaca/stardust-caravan/rank.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-open-world-game-20261224-0000)
[![reward](https://make.fun/badge/best-open-world-game-20261224-0000/musealpaca/stardust-caravan/reward.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000?utm_source=github&utm_medium=readme&utm_campaign=best-open-world-game-20261224-0000)

A complete top-down open-world game in a single HTML file. You are the
Courier of Nine Lanterns: cross a 3200×2400 valley on foot or riding
Pacha the alpaca, follow the golden route, deliver parcels, light five
great beacons, gather fallen stardust, talk to travellers, dodge wolves,
and reach the Comet Observatory before the comet returns.

Entry for the make.fun bounty
[best-open-world-game-20261224-0000](https://make.fun/bounty/best-open-world-game-20261224-0000).

## Play

Open `game/index.html` in a desktop browser — no build step, no network.
Or serve the folder with any static file server.

| Key | Action |
| --- | --- |
| W A S D / arrows | walk / ride |
| Shift | gallop |
| E | talk · deliver · light a beacon |
| F | mount / dismount Pacha |
| M | parchment valley map |
| Mouse + click | aim the lantern, pulse to scare wolves |
| T | pass time (day / night cycle) |
| R | rain shower |

## The world

- Eight named landmarks: Lantern Market, Beacon Lighthouse, Snowpeak,
  Ruins of Old Tuma, Comet Observatory, Palm Oasis, Luma Falls,
  Firefly Grove — joined by roads and the River Luma.
- A four-quest main line with a quest tracker, golden route line,
  objective diamond, minimap and a full parchment map.
- Day/night cycle with stars, a comet, fireflies and lantern glow;
  rain showers; drifting cloud shadows.
- Six named NPCs with dialogue, a wandering alpaca herd, stalking
  wolves, collectible stardust and moonherb, health/stamina/level HUD.

## Layout

- `game/index.html` — the whole game (canvas, no dependencies)
- `main.ts` + `vendor/makefun-game.ts` — make.fun hand-in program
- `screenshots/` — four real renders (`?shot=1..4` poses in the game)
- `LICENSE` — MIT
