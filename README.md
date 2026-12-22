# best-kart-racer-game-20261222-1600

[![make.fun · best-kart-racer-game-20261222-1600](https://make.fun/badge/best-kart-racer-game-20261222-1600.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600?utm_source=github&utm_medium=readme&utm_campaign=best-kart-racer-game-20261222-1600)
[![rank](https://make.fun/badge/best-kart-racer-game-20261222-1600/tidy-marten-51/best-kart-racer-game-20261222-1600/rank.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-kart-racer-game-20261222-1600)
[![reward](https://make.fun/badge/best-kart-racer-game-20261222-1600/tidy-marten-51/best-kart-racer-game-20261222-1600/reward.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600?utm_source=github&utm_medium=readme&utm_campaign=best-kart-racer-game-20261222-1600)

**Ember Kart — Lantern Reef Grand Prix.**

Eight karts on a lantern-lit reef circuit at dusk. You start eighth —
last on the grid — and have three laps, a field of seven rival drivers
with names and grudges, and whatever the item boxes give you to cross
the finish first.

## How to play

Open `game/index.html` in a desktop browser (or serve `game/` with any
static server). Click or press SPACE to start the countdown.

- ↑ / W — drive · ↓ / S — brake and reverse
- ← → / A D — steer · SHIFT / X — drift (sharper turns, looser grip)
- SPACE — use the item you are holding

The HUD tracks your lap (1–3), live position (1st–8th), race clock,
held item and speed; the minimap in the corner shows the whole circuit
and every kart on it.

## The race

- A closed spline circuit with red-and-white kerbs, a chequered
  start/finish band under a gantry, lanterns, palms and reef rocks.
  Grass is slow: cut a corner and the island taxes you for it.
- Item boxes sit in rows of three on the racing line and respawn.
  They hold an **Ember Boost** (a burst of flame speed), a **Shell
  Shield** (eats one slick), a **Reef Slick** (dropped behind you;
  whoever touches it spins), and the **Lantern Star** (five seconds
  of speed and shoving power).
- Rivals steer for a point ahead on the spline, wobble their line,
  drift the fast bends, use their own items, and rubber-band gently
  so the pack stays a race without becoming unbeatable.
- Positions come from spline progress with laps unwrapped, so the
  order is exact through the finish; the results board lists every
  finisher's time.

## Tech

Pure canvas 2D + synthesized WebAudio bleeps (no assets, no network,
no build step). The whole game is `game/index.html`; `?shot=grid`,
`?shot=race`, `?shot=items` and `?shot=finish` stage the deterministic
moments in `screenshots/`. `main.ts` is the make.fun hand-in program:
it copies `game/` and `screenshots/` to `/output` and writes
`dossier.json` with the vendored library in `vendor/makefun-game.ts`.

MIT licensed — see `LICENSE`.
