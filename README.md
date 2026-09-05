# MONSTER RED — 2035 Edition

A monster-catching RPG in the spirit of Pokémon Red, remastered in an HD-2D
style — original creatures, art, and names, zero dependencies, one HTML file.

Two versions:

- [index.html](index.html) — **2035 Edition**: full color, dynamic day/night lighting,
  weather, particles, animated battles, generative music, autosave.
- [classic.html](classic.html) — the original Game Boy-style version (160×144,
  4-shade green palette).

## Play

Open either file in a browser, or serve the folder:

```sh
python3 -m http.server 8123 -d monster-red
```

## Controls

| Key | Action |
|---|---|
| Arrows / WASD | Move / navigate menus |
| Z / Enter / Space | Confirm, interact, advance text |
| X / Esc | Cancel / back |
| M | Mute audio |

On phones and tablets an on-screen D-pad and A/B buttons appear automatically,
and the canvas scales to the screen. The page footer links to
[aifreedom.in/course](https://aifreedom.in/course) and Amazon affiliate
searches — set `AFFILIATE_TAG` in `index.html` to your Amazon Associates tag
to earn commission from them.

## The game — 36 levels, 6 biomes, 1 champion

A linear world of 36 connected maps, south to north:

| Levels | Biome | Town | Boss |
|---|---|---|---|
| 1–6 | Verdant Meadows | Ember Town | Scout Nora |
| 7–12 | Elderwood Forest | Ferndale | Ranger Bram |
| 13–18 | Mirror Lakes | Mistharbor | Angler Mira |
| 19–24 | Hollow Caverns (always dark) | Deeprock Village | Miner Orin |
| 25–30 | Stormpeak Highlands | Cloudrest | Skycaptain Vega |
| 31–36 | Emberfall Reach (lava) | Cinder Camp | **Champion Aurelia** |

- Pick a starter from Prof. Maple: **EMBERCAT** (fire), **SPROUTLE** (grass), or **AQUAFIN** (water). Your rival REX takes the one that counters yours and guards Ember Town's north gate.
- 12 species roam the wilds — each biome has its own encounter pool, with levels rising from ~3 in the meadows to ~30 in the lava fields.
- Battles: FIGHT / CATCH / SWITCH / RUN with type effectiveness, STAB, speed order, EXP, and level-ups. Monsters learn a stronger signature move at a species-specific level.
- Bosses run multi-monster teams and can't be escaped or caught. Beat one to unlock the next biome and earn a stash of ORBs.
- Weaken a wild monster, then throw an ORB to catch it. Orb caches (+5) lie hidden in wild areas.
- Face any town door and press Z to heal, save, and set your respawn checkpoint.
- Beat Champion Aurelia on level 36 to earn the ★ title.

Wild maps are procedurally generated from a fixed seed (same world every playthrough) and every map is verified walkable from entrance to exit.

## 2035 Edition features

- **Day/night cycle** (4-minute days): dusk tint, darkness, glowing house
  windows, a light halo around the player, fireflies at night.
- **Weather**: rain fronts roll through periodically.
- **HD-2D battles**: time-of-day sky, parallax hills, idle/lunge/shake
  animations, floating damage numbers, type-colored hit particles, animated
  HP and EXP bars, glass-panel UI.
- **Generative audio**: synthesized overworld and battle music plus sound
  effects, all WebAudio — no audio files. Pauses when the tab is hidden.
- **Autosave** to localStorage after battles, catches, and rests; the title
  screen offers CONTINUE / NEW GAME.

## Tech notes

- Single canvas (640×576), no libraries. The static map is prerendered to an
  offscreen canvas; animated tiles (tall grass, water, flowers) redraw per frame.
- Monster sprites are hand-authored 16×16 pixel grids (left half, mirrored),
  colorized per type with 4-shade ramps.
- Damage formula follows the Gen 1 shape: `((2L/5+2)·power·atk/def)/50 + 2`,
  with type effectiveness, STAB ×1.5, and a 0.85–1.0 roll.
- `window.G` exposes debug hooks: `warp(x,y)`, `gotoMap(i)`, `forceBattle(id, level)`,
  `forceBoss(mapIdx)`, `setDayT(0..1)`, `setRain(bool)`, `grid(i)`, and `step(dt)`
  for headless frame-stepping.
