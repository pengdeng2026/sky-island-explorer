# Aether Isles — Star Shard Explorer

[![make.fun bounty](https://make.fun/badge/best-open-world-game-20261224-0000.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000)
![rank](https://make.fun/badge/best-open-world-game-20261224-0000/pengdeng2026/sky-island-explorer/rank.svg)
![reward](https://make.fun/badge/best-open-world-game-20261224-0000/pengdeng2026/sky-island-explorer/reward.svg)

Built for the [make.fun](https://make.fun) open world game bounty by [@peng-deng](https://make.fun/profile/peng-deng).

An original open-world sky-island adventure in a **single self-contained HTML file**.
No build step, no dependencies, no external assets — open `index.html` in any modern
desktop or mobile browser (including straight from `file://`, fully offline) and play.

## The quest

The Star Shrine on Verdant Haven has gone dark. Explore seven floating isles connected
by rope bridges, recover the **12 Star Shards** scattered across the archipelago, then
return to the shrine and relight the beacon.

## The world

Seven distinct biomes, each with its own palette, flora and weather:

- **Verdant Haven** — green hills, cottages, a pond, and the Star Shrine
- **Petal Meadow** — blossom trees and drifting petals
- **Crystal Frost** — snow pines, glowing crystals, snowfall (slippery sprinting)
- **Ember Dunes** — orange dunes with erupting ember vents (they hurt — watch the glow)
- **Gilded Terrace** — golden grass and a rose-roofed cottage
- **Twilight Grove** — violet trees and glowing mushrooms
- **Lagoon Atoll** — turquoise shallows around a rippling lagoon

Plus: a full **day–night cycle** (~4 minutes) with gradient skies, sun, moon, twinkling
stars and lantern light; parallax clouds and distant floating islets; birds; hopping
sky-foxes; five islanders with dialogue and hints; sky-apples (health) and aether orbs
(energy); a live **minimap** with shard markers; an off-screen golden guide arrow; and a
fully synthesized **WebAudio** soundscape (ambient pad + effects, mutable).

## Controls

| Input | Action |
|---|---|
| `W A S D` / arrow keys | Move |
| `Shift` | Sprint (drains energy) |
| `E` / `Space` | Talk to islanders, use the Star Shrine |
| `M` | Mute / unmute sound |
| `P` / `Esc` | Pause |
| Touch (left half) | Virtual joystick |
| Touch buttons | ✦ Talk / ⚡ Run |

## Tips

- The golden arrow at the screen edge always points at the nearest remaining shard
  (or the shrine, once you hold all twelve).
- Befriending an islander (finish their dialogue) restores health and energy.
- Ember vents rumble orange before they erupt — step clear.
- If your health runs out, a sky-fox carries you home; shards are never lost.

## Tech notes

- Hand-written Canvas 2.5D renderer: extruded island cliffs with strata, depth-sorted
  entities, soft shadows, dynamic sky/lighting, particles and weather.
- Deterministic seeded world generation — the archipelago is identical every visit.
- Collision keeps you on islands and bridges; the void below is for clouds and foxes.
- All art is drawn in code; all sound is synthesized with oscillators. Original IP,
  no copyrighted names or assets.
