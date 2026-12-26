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

## Campfire cooking 🔥

Ingredients grow all over the vale — 🍄 mushrooms in the forest, 🫐 berries
on the grass, 🐟 fish along sandy shores, 🍖 meat in the dry hills. Walk up
and press E to gather (they regrow after a while); your bag counts show in
the HUD. Campfires burn in the village and at five wild spots (orange dots
on the minimap) — press E beside one to cook:

| Dish | Ingredients | Effect |
| --- | --- | --- |
| 🍢 Roasted Mushroom | 🍄🍄 | +30 HP |
| 🥧 Berry Pie | 🫐🫐🍄 | +45 HP, swift feet 60s |
| 🍱 Grilled Fish | 🐟🫐 | +60 HP, stronger sword 60s |
| 🍲 Hearty Stew | 🍖🍄🫐 | +90 HP, lantern glow 90s |

Dishes keep in your bag: press **B** to open it, or keys **1–4** to eat on
the spot. The cooking panel calls out exactly which ingredients you're short.

## Mochi the fox cub 🦊

A fox cub waits near the village. Bring any ingredient (she loves berries),
walk up and press E to befriend her — she'll follow you everywhere. Feed her
ingredients or share a cooked dish from the bag to raise her fullness and
bond; she never dies, but a hungry Mochi just flops down sleepy. As bond
grows she helps out: at **30💛** she fetches nearby crystals and
ingredients, at **50💛** she glows at night to light your way, and at
**70💛** she bites slimes when you swing your sword.

## Controls

| Action | Desktop | Mobile |
| --- | --- | --- |
| Move | WASD / arrow keys | Virtual joystick |
| Sword swing | Mouse click (aims at cursor) or Space | ATK button |
| Dash | Shift | DASH button |
| Talk / gather / cook / befriend | E | TALK button |
| Bag (eat, feed Mochi) | B | BAG button |
| Eat dish 1–4 | 1–4 keys | BAG button → Eat |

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
