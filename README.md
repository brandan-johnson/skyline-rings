# Skyline Rings: Aerobatic Combo Landing

[![make.fun · best-flight-game-20261220-1200](https://make.fun/badge/best-flight-game-20261220-1200.svg)](https://make.fun/bounty/best-flight-game-20261220-1200?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261220-1200)
[![rank](https://make.fun/badge/best-flight-game-20261220-1200/brandan-johnson/skyline-rings/rank.svg)](https://make.fun/bounty/best-flight-game-20261220-1200/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261220-1200)
[![reward](https://make.fun/badge/best-flight-game-20261220-1200/brandan-johnson/skyline-rings/reward.svg)](https://make.fun/bounty/best-flight-game-20261220-1200?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261220-1200)


Single-file, zero-dependency Canvas 2.5D flight game: three missions
(day / dusk / twilight), a full instrument cockpit, ring-combo chains
with PERFECT-centre bonuses, S/A/B/C landing grades and synthesised
WebAudio sound — offline, no network requests, no external assets,
no build step. Open it in a desktop browser and fly.

## How to play

You fly a chase-view light aircraft over a river valley. Thread the
golden rings to build a COMBO chain: a PERFECT centre hit scores +200,
a GOOD edge hit +100, and every combo step adds +25 — miss a ring and
the chain breaks. Clear every ring to unlock the landing phase, then
line up with the runway and grease the touchdown: sink rate, centreline
offset and speed decide your S/A/B/C landing grade and bonus. The
results card shows total score, best combo, Perfect count and grade.
Each mission adds a ring and changes the light (day → dusk → twilight).

Watch the instruments: airspeed, altitude, vertical speed, heading and
the artificial horizon are all live. Fly too slowly and you stall; come
down anywhere except the runway — or too fast, too steep, or banked —
and the flight ends in a crash.

## Controls

| Input | Action |
|---|---|
| W A S D / Arrow keys | Pitch and roll |
| Mouse move | Steer toward the pointer |
| Mouse wheel, Shift / Ctrl | Throttle up / down |
| Space | Boost |
| P or Esc | Pause / resume |
| R | Restart level |
| M | Mute / unmute |
| Touch drag | Steer (mobile fallback) |

## Run it

- Directly: open `game/index.html` in a desktop browser.
- Via the entry point: `node main.ts` (Node 22+) validates that the game
  has zero external references and copies it to `out/index.html`.

## File structure

```
game/index.html   The whole game (Canvas 2.5D, synthesised audio)
main.ts           Node entry point: validate + package to out/
screenshots/      Rendered screenshots of the game
dossier.md        Design notes and validation record
LICENSE           MIT
```

## Tech notes

- Canvas 2D pseudo-3D: perspective terrain bands, a winding river,
  parallax ridges and clouds, projected rings/runway/trees, a hand-drawn
  banking aircraft with ground shadow, and a lit cockpit instrument panel.
- Sound is synthesised with WebAudio (engine hum, ring chimes) — no audio
  files.
- `game/index.html?shot=1..4` renders composed in-flight scenes used for
  the screenshots.
