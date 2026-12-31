# BroNite (v1)

An Intercade open-world first-person battle royale arcade game built as a single self-contained HTML file (`index.html`).

**Version:** `1.0.0` (single `VERSION` constant inside `#intercade-sim`)  
**Play live:** https://rszrama.github.io/bronite/

## Overview
Four squads of five drop from helicopters into opposite corners of a varied 3D battlefield (hills, winding ravine, creek, pine trees, four corner towns, and a central crossroads outpost). Everyone starts unarmed with bare fists and loots towns for classic melee weapons (Battle Axe), Pistols, Assault Rifles, Rocket Launchers, Armor Vests, and Medkits.

Squads can drive **Humvees** (5 seats: driver, 360° mounted roof machine gunner, and 3 passengers firing from the sides/back) or solo **Motorcycles**, **Four-Wheelers (ATVs)**, and **Hover Bikes** (which skim smoothly across the creek). An always-on Dino Wand-style threat compass above the weapon bar tracks nearby enemies in **red** and friendly teammates in **blue**.

## Controls
| Action | Desktop | Mobile / Touch |
|---|---|---|
| Move / Drive | `WASD` or `Arrow Keys` (diagonals supported) | Lower-left virtual joystick |
| Look / Aim | Mouse (Pointer Lock, or click-drag fallback) | Drag on right side of screen |
| Fire / Punch | Left Click (or `Enter`) | `FIRE` button |
| Jump / Drop from Chopper | `Space` | `DROP/JMP` button |
| Enter / Exit Vehicle | `E` or `F` | `USE` button |
| Switch Seat / Cycle Weapon | `C`, `Q`, or `Tab` | `SWAP` button |
| Weapon Slots | `1` (Fists/Axe), `2` (Pistol), `3` (Rifle), `4` (Rocket) | `SWAP` button |
| Sprint / Reload | `Shift` / `R` | — |
| Mute / Pause | `M` / `P` or `Esc` | Top-right HUD buttons |

## Tuning
All gameplay constants live in one clearly labeled block inside `<script type="module" id="intercade-sim">`:

```js
// ==== INTERCADE TUNING CONFIG (edit here) ====
export const CONFIG = {
  MAP_SIZE: 420, // Battlefield width & depth in meters — adjust here to tune pacing
  ...
};
// ==== END TUNING CONFIG ====
```

Key knobs include `MAP_SIZE`, terrain amplitudes (`HILL_AMP`, `RAVINE_DEPTH`, `CREEK_WATER_LEVEL`), drop timings, shrinking zone (`ZONE_START_TICK`, `ZONE_SHRINK_TICKS`, `ZONE_DPS`), weapon damage/cooldowns/spread, vehicle speeds/HP, AI sight/accuracy, and scoring values.

## Architecture & Determinism
- **Packaging:** Single self-contained `index.html` (~112 KB). Only external dependency is pinned Three.js `0.160.0` via importmap (`https://cdn.jsdelivr.net/npm/three@0.160.0/build/three.module.js`). All 3D geometry, HUD, and Web Audio sound effects are generated inline.
- **Deterministic Simulation:** Lives in `<script type="module" id="intercade-sim">` with zero DOM, browser, or CDN dependencies. Runs at a fixed `TICK_RATE = 60` Hz with a `mulberry32` seeded PRNG and a 1024-entry polynomial trig lookup table (no engine trig or `Math.random`/`Date.now`/`performance.now`).
- **Multiplayer-Friendly Entities:** All 20 combatants (human + 4 AI teammates + 15 AI enemies) are updated through the same `applyCombatantInput(combatant, inputInt)` pipeline using the documented integer bitmask + quantized yaw/pitch.
- **Replay Logging:** Input changes are logged as `[deltaTick, inputInt]` and hashed via `sim.hash()`. The extracted sim block runs headlessly in Node.
