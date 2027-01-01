# BroNite (v3)

An Intercade open-world first-person battle royale arcade game built as a single self-contained HTML file (`index.html`).

**Version:** `3.0.0` (single `VERSION` constant inside `#intercade-sim`)  
**Play live:** https://rszrama.github.io/bronite/

## What's new in v3
- **Facing direction.** Character faces, noses, and vehicle headlights/hoods point along the direction of travel. Seated riders' legs and arms now reach forward toward the controls instead of pointing backward.
- **Humvee occupants hidden.** The driver and passengers inside a Humvee are not drawn. Only the roof machine gunner is visible, and only while that seat is occupied.
- **Slower safe zone.** `ZONE_SHRINK_TICKS` doubled from 9600 to 19200 (about 320 seconds instead of 160).
- **Squads leave their starting towns.** Each enemy squad gets a seeded cohesion value between `SQUAD_COHESION_MIN` and `SQUAD_COHESION_MAX`. After a short loot window (`AI_LOOT_TICKS`), cohesive squads share one objective (another squad, another town, or the zone) and regroup if a member drifts past a leash that tightens with cohesion. Loose squads pick personal destinations and roam or loot more independently. Arriving at a goal immediately picks another, so nobody stands at spawn. Loot is kept outside building walls, and stuck AI sidesteps.
- **Easier to hit enemies.** AI sideways movement is scaled by `AI_STRAFE_SPEED_FACTOR` (0.3). Strafe direction is held longer (`AI_STRAFE_MIN_TICKS` / `AI_STRAFE_RAND_TICKS`) so enemies do not jitter. Bullet hit volumes use `HIT_RADIUS` 1.0 and `HIT_HALF_HEIGHT` 1.05, swept along the shot.
- **Towns and buildings stay out of water.** Town pads are lifted to at least `CREEK_WATER_LEVEL + TOWN_WATER_CLEARANCE`. A building whose footprint touches water is slid toward the town center, then searched outward onto dry ground.
- **Faster shallow-water driving.** `shallowFactor`: Humvee 0.82, motorcycle 0.78, four-wheeler 0.85, hover bike 1.0.
- **No shooting through hills.** AI (enemies and teammates, including vehicle gunners and passengers) only targets and fires when terrain line of sight is clear (`LOS_STEP`, `LOS_CLEARANCE`). Bullets and rockets from everyone collide with the heightfield. A shot that passes through a combatant and then reaches the ground in the same tick still counts as a hit.

## What's new in v2
- **Third-person driving.** Driving any vehicle switches to a smooth chase camera behind and above it. Humvee gunner and passenger seats use an over-the-shoulder camera that stays aligned with your aim. On foot stays first-person. The camera is render-only and never feeds back into the sim.
- **Shallow vs. deep water.** The creek has shallow fords and deep channels. Only the hover bike can cross deep water. The Humvee, motorcycle, and four-wheeler can drive through shallow water (slowed) but are stopped by deep water. On foot you wade through shallow water and swim (slower) through deep water. Shallow water is light turquoise and see-through; deep water is darker blue and more opaque. AI routes to fords instead of getting stuck at deep water.
- **Less water overall.** New `WATER_AMOUNT` knob (default `0.6`) makes the creek shorter and narrower with fewer deep sections, while leaving enough deep water for the hover bike to matter.
- **Automatic drop.** No manual helicopter jump. Your squad jumps automatically, and you are dropped right after them. You can still steer the parachute to follow them in.
- **One on-foot speed.** Walking always uses the fast (former sprint) speed. The sprint key and sprint input bit are gone.
- **Visual pass.** Nicer low-poly vehicles (wheels with hubs, windows, lights, turret shield, hover glow), helicopters (rounded fuselage, glass nose, skids, tail rotor), buildings (hipped roofs, doors, windows, chimneys), trees (layered pines and broadleaf), pickups (recognizable weapons, armor vest, medkit), and terrain shading.
- **Humanoid characters.** Head, helmet, torso with vest and backpack, arms, legs, team-colored uniforms, walk/run limb swing, held weapons, sitting poses in vehicles, swimming strokes, and a parachute with canopy stripes and lines during the drop. First-person hands and weapons are improved too.

## Overview
Four squads of five drop from helicopters into opposite corners of a varied 3D battlefield (hills, winding ravine, creek with fords, trees, four corner towns, and a central crossroads outpost). Everyone starts unarmed with bare fists and loots towns for a Battle Axe, Pistols, Assault Rifles, Rocket Launchers, Armor Vests, and Medkits.

Squads can drive **Humvees** (5 seats: driver, mounted roof machine gunner, and 3 passengers firing from the sides/back) or solo **Motorcycles**, **Four-Wheelers (ATVs)**, and **Hover Bikes** (the only vehicle that crosses deep water). An always-on Dino Wand-style threat bar above the weapon slots tracks nearby enemies in **red** and friendly teammates in **blue**.

## Controls
| Action | Desktop | Mobile / Touch |
|---|---|---|
| Move / Drive | `WASD` or `Arrow Keys` (diagonals supported) | Lower-left virtual joystick |
| Look / Aim | Mouse (Pointer Lock, or click-drag fallback) | Drag on right side of screen |
| Fire / Punch | Left Click (or `Enter`) | `FIRE` button |
| Jump (on foot) | `Space` | `DROP/JMP` button |
| Enter / Exit Vehicle | `E` or `F` | `USE` button |
| Switch Seat / Cycle Weapon | `C`, `Q`, or `Tab` | `SWAP` button |
| Weapon Slots | `1` (Fists/Axe), `2` (Pistol), `3` (Rifle), `4` (Rocket) | `SWAP` button |
| Reload | `R` (reserved) | — |
| Mute / Pause | `M` / `P` or `Esc` | Top-right HUD buttons |

The helicopter drop is automatic: your squad jumps first and you follow right after. Steer the parachute with the movement keys or joystick.

## Tuning
All gameplay constants live in one clearly labeled block inside `<script type="module" id="intercade-sim">`:

```js
// ==== INTERCADE TUNING CONFIG (edit here) ====
export const CONFIG = {
  MAP_SIZE: 420,     // Battlefield width & depth in meters
  WATER_AMOUNT: 0.6, // 1.0 = v1 creek; lower = shorter/narrower creek, fewer deep sections; 0 = no water
  ...
};
// ==== END TUNING CONFIG ====
```

Water knobs:
- `WATER_AMOUNT` — overall amount of water (see above).
- `DEEP_WATER_DEPTH` (0.9) — depth above which water counts as deep.
- `FORD_SPACING` (105), `FORD_HALF_WIDTH` (15), `FORD_BED_DEPTH` (0.45) — ford placement and depth.
- `SHALLOW_FOOT_FACTOR` (0.62), `DEEP_SWIM_FACTOR` (0.42) — on-foot speed multipliers in shallow / deep water.
- Per vehicle: `shallowFactor` (speed in shallow water; v3: Humvee 0.82, motorcycle 0.78, four-wheeler 0.85, hover bike 1.0) and `deepWater` (`"block"` or `"cross"`).
- `LOWLAND_FLOOR` — keeps low hills outside the ravine from turning into accidental lakes.

Drop knobs: `SQUAD_DROP_TICK` (75), `PLAYER_DROP_DELAY` (50), `ENEMY_DROP_TICK` (60).

v3 knobs: `ZONE_SHRINK_TICKS` (19200), `SQUAD_COHESION_MIN` (0.15), `SQUAD_COHESION_MAX` (0.95), `AI_LOOT_TICKS` (720), `AI_GOAL_TICKS` (900), `AI_STRAFE_SPEED_FACTOR` (0.3), `AI_STRAFE_MIN_TICKS` (70), `AI_STRAFE_RAND_TICKS` (70), `TOWN_WATER_CLEARANCE` (0.8), `LOS_STEP` (2.0), `LOS_CLEARANCE` (0.2), `HIT_RADIUS` (1.0), `HIT_HALF_HEIGHT` (1.05).

Other knobs include `MAP_SIZE`, terrain amplitudes, shrinking zone (`ZONE_START_TICK`, `ZONE_SHRINK_TICKS`, `ZONE_DPS`), weapon stats, vehicle speeds/HP, AI sight/accuracy, and scoring.

## Architecture & Determinism
- **Packaging:** Single self-contained `index.html`. Only external dependency is pinned Three.js `0.160.0` via importmap (`https://cdn.jsdelivr.net/npm/three@0.160.0/build/three.module.js`). All 3D geometry, HUD, and Web Audio sound effects are generated inline.
- **Deterministic Simulation:** Lives in `<script type="module" id="intercade-sim">` with zero DOM, browser, or CDN dependencies. Runs at a fixed `TICK_RATE = 60` Hz with a `mulberry32` seeded PRNG and a 1024-entry polynomial trig lookup table.
- **Input bitmask:** `LEFT=1, RIGHT=2, UP=4, DOWN=8, FIRE=16, JUMP=32, (bit 64 unused since v2), INTERACT=128, SEAT=256, SLOT1=512, SLOT2=1024, SLOT3=2048, SLOT4=4096, RELOAD=8192`. Bits 16–25 hold quantized yaw (0–1023) and bits 26–32 hold quantized pitch (0–127). Input changes are logged as `[deltaTick, packedInput]`.
- **Multiplayer-Friendly Entities:** All 20 combatants are updated through the same input pipeline using that packed integer.
- The renderer loads the sim block from a Blob URL, which works from `file://` and from GitHub Pages.
