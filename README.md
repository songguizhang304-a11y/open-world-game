# Aurora Vale — a tiny open world

[![make.fun · best-open-world-game-20261224-0000](https://make.fun/badge/best-open-world-game-20261224-0000.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000?utm_source=github&utm_medium=readme&utm_campaign=best-open-world-game-20261224-0000)
[![rank](https://make.fun/badge/best-open-world-game-20261224-0000/songguizhang304-a11y/open-world-game/rank.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-open-world-game-20261224-0000)
[![reward](https://make.fun/badge/best-open-world-game-20261224-0000/songguizhang304-a11y/open-world-game/reward.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000?utm_source=github&utm_medium=readme&utm_campaign=best-open-world-game-20261224-0000)

Entered on [make.fun](https://make.fun/bounty/best-open-world-game-20261224-0000).

A single-file open-world mini game. Open `game/index.html` in any modern browser
(desktop or mobile) and play — no build step, no external assets, no network.

## The game

You wake in a procedurally generated vale: lakes, sandy shores, forests,
meadows, dry hills and rocky highlands, with a village at its heart and a
shrine in the north-east. Elder Mira has a quest chain for you:

1. Talk to Elder Mira in the village.
2. Gather 8 aurora crystals scattered across the vale (40 exist in total).
3. Defeat 6 night slimes (they swarm after dark).
4. Carry the light to the shrine to restore the aurora.

Along the way you gain XP, level up, and score points. Finn the Fisher will
patch you up with grilled fish. The world runs on a full day/night cycle
(4 minutes per day) with changing weather — clear skies, breeze, rain and
mist — and houses light their windows at night.

## Controls

| Action | Desktop | Mobile |
| --- | --- | --- |
| Move | WASD / arrow keys | Virtual joystick |
| Sword swing | Mouse click (aims at cursor) or Space | ATK button |
| Dash | Shift | DASH button |
| Talk / interact | E | TALK button |

A gold arrow at the screen edge points to your current quest target, and the
minimap (bottom-right) shows terrain, crystals, the village, the shrine and
your position.

## Tech notes

- One HTML file, Canvas 2D, zero dependencies.
- Terrain is value-noise fBm with elevation/moisture biomes; the world is
  4200×4200 px with ~2,600 scattered trees, rocks and flowers.
- Depth-sorted sprite drawing, camera follow with screen shake, particles,
  floating damage numbers, dynamic night lighting and rain.
- Deterministic seed, so every player explores the same vale.

## License

MIT — see `LICENSE`.
