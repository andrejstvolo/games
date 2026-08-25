# Bastion of the Sunfall

An original 3D portrait-mode settlement-defense vertical slice for the browser.
Lead the Warden along sunlit routes, gather Aurelight, rebuild the settlement,
and hold the Beacon Hearth when the Duskborn raid the camp.

**100% procedural** — every mesh, sound, and UI element is generated in code.
No external art, audio, or font assets. No copied IP.

## Run

```bash
npm install
npm run dev      # local dev server
npm run build    # production build → dist/ (base './', deployable in a subfolder)
```

Append `?fast=1` to the URL to speed up expeditions ×6 and the raid clock ×5
(used by the automated playtest).

## How to play

Portrait 9:16, mobile-first (desktop shows a centered portrait frame).

1. **Expeditions** — the Warden walks the route automatically. At fork zones,
   drag left/right to choose a lane. Caches give Aurelight ✦, rescue nodes add
   guards, patrols trigger deterministic combat (squad power vs enemy threat).
2. **Rebuild** — spend Aurelight at glowing build sites: Beacon Hearth
   (3 upgrade levels, raises squad power and Radiance), Lumen Mill (income),
   Radiant Palisade (raid HP), Forge Cart (guard bonus).
3. **Raid** — after the Mill is built the Duskborn attack in waves. Defenders,
   hearth beam, and the one-time **Beacon Pulse** decide the outcome.
4. **Finale** — recover the Relay Shard on the last expedition and build the
   Relay Tower to finish the chapter.

Pause menu (⏸ or top-right): sound, reduced motion, restart chapter, reset save.
Backquote `` ` `` toggles the debug overlay (fps + full state dump).

## Architecture

```
src/
  data/config.ts     ALL tuning: palette, balance, buildings, enemies,
                     expeditions (nodes/forks), raid waves, quests, dialogue
  state/store.ts     zustand store — phases, resources, quests, combat math,
                     debounced localStorage save (key bastion_sunfall_v1)
  audio/sfx.ts       WebAudio synth — 13 named hooks + ambient wind loop
  fx/fx.ts           event bus: bursts, spirals, rings, camera shake, float text
  scene/
    path.ts          CatmullRom route, lane offsets, fork envelope, ribbon builder
    Stage.tsx        lights, fog, camera rig (camp/follow/close), sky motes
    Environment.tsx  seeded diorama: cliffs, mesas, pools, aqueduct, wind pumps
    Settlement.tsx   5 buildables with per-level visuals, workers, dressing
    Expedition.tsx   route loop, lane drag, node triggers, combat beats
    Raid.tsx         wave spawner, enemy AI, bolts, hearth beam, Beacon Pulse
    units.tsx        procedural low-poly characters (Warden, guards, Duskborn…)
    Effects.tsx      instanced particle pool + expanding rings
  ui/                HUD, quest chip, medallion, context bar, dialogue, overlays
```

Combat is deterministic: `power − threat` → clear win / narrow (margin ≤ 5)
/ loss. No RNG in combat resolution; decoration scatter uses a seeded PRNG.

## Balance tuning

Everything lives in `src/data/config.ts` (`BALANCE`, `BUILDINGS`, `ENEMIES`,
`EXPEDITIONS`, `RAID_WAVES`, `QUESTS`). Suggested values from the design spec:
start power 12, guard +2, hearth +4/level, cache +6 radiance, barricade −8,
barricade requirement 20, elite threat 35, pulse damage 14 + 55% slow for 4 s.
The full loop was verified winnable on a first attempt by an automated
Playwright playtest (all 5 quests, raid victory, finale).

## Replacing assets

There are no binary assets to replace — but if you want real models later,
swap the mesh builders in `src/scene/units.tsx` (characters),
`Settlement.tsx` (buildings) and `Environment.tsx` (scenery) for GLTF loaders.
Sound hooks are named calls in `src/audio/sfx.ts` — replace the synth bodies
with sample playback keeping the same hook names.
