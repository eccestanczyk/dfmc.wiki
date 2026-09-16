# Move VFX

Every ability in Herumon Tower draws a composed effect from the [[VFX-Bank]]: 401 moves at three stages plus the 18 class ultimates and the character's strike, **1221 compositions, 3017 sheet layers, 47 of 48 sheets in use** (2026-09-17).

The compositions live in `codex/move_vfx.csv` (columns `FX_S1`, `FX_S2`, `FX_S3`) in the public codex, one per move and stage; the grammar, budgets and colour rules are in `codex/VFX_SPEC.md` ("Bank compositions"), and the research that set them is `dfmc-client/docs/vfx-research-2026-09-17.md`. The client draws them as stepped sprite-sheet animations over the unit tile; the codex review page <https://eccestanczyk.github.io/dfmc/vfx.html> draws the same thing from the same columns.

## How a move evolves

A move keeps its family (the same primary sheet and colour) at every stage and **adds** as it advances, the way its name does. Stage 1 is one or two layers under 0.7 s; stage 2 adds a cast beat on the user or a second impact and grows; stage 3 adds a ground ring, a lingering tail or a heavier sheet, may shake the stage, and runs up to 1.2 s. Ultimates are four or five layers up to 2 s.

**Skullplate Onslaught** (`M-THORNBACK-2`)

| stage | composition |
|---|---|
| S1 | `FX-045@t f s1.0 v1.6 h25 \| !flash` |
| S2 | `FX-045@t f s1.3 v1.5 h25 \| FX-004@g d140 s1.4 v1.6 \| FX-038@u s0.7 v2 \| !flash` |
| S3 | `FX-045@t f s1.6 v1.4 h25 \| FX-004@g d140 s1.8 v1.3 \| FX-046@t d200 s1.5 v1.4 h25 \| FX-038@u s0.7 v2 \| !flash` |

**Exsanguinate** (`M-SANGLEECH-1`)

| stage | composition |
|---|---|
| S1 | `FX-050@t s1.2 v1.8 h345 \| FX-051@u s1.0 v1.9 h350 br1.2 d120 \| !flash` |
| S2 | `FX-050@t s1.6 v1.5 h345 \| FX-051@u s1.2 v1.5 h350 br1.2 d120 \| FX-055@u s1.1 v1.7 h0 d200 \| !flash` |
| S3 | `FX-050@t s2.0 v1.2 h345 \| FX-038@t s1.2 v1.5 d160 \| FX-051@u s1.4 v1.3 h350 br1.2 d120 \| FX-055@u s1.3 v1.4 h0 d260 \| !flash \| !shake` |

**Calcify** (`M-GOLGOTH-4`)

| stage | composition |
|---|---|
| S1 | `FX-029@u s1.2 v1.6 sat0.4` |
| S2 | `FX-029@u s1.5 v1.4 sat0.4 \| FX-047@u d160 s1.3 v1.5 sat0.5 \| FX-038@u s0.7 v2` |
| S3 | `FX-029@u s1.9 v1.3 sat0.4 \| FX-047@u d160 s1.7 v1.4 sat0.5 \| FX-034@ug d60 s1.9 v1.3 br1.4 \| FX-038@u s0.7 v2` |

## Reading a composition

`FX-041@t f s1.2 v1.6 | FX-038@u s0.7 v2 | !flash` - Crescent Slash on the target, directional (`f`), 1.2x the tile, at 1.6x speed; a Strike Flash twinkle on the user; a white hit-flash on the target. Anchors: `@u` user, `@t` every target, `@g` the target's feet, `@ug` the user's feet, `@b` both. Modifiers: `s` scale, `v` speed, `d` delay ms, `n` loops, `h` hue (absolute, 0-359), `sat`, `br`, `a` opacity, `x`/`y` offset in % of the tile, `r` rotate, `z` behind the sprite, `m` mirror. Flags: `!flash`, `!shake` (stage 3 and ultimates), `!stop` (hit-stop).

## Where each sheet is used

| # | Name | layers | moves |
|---|---|---:|---:|
| FX-038 | Strike Flash | 320 | 175 |
| FX-055 | Hex Motes | 226 | 136 |
| FX-034 | Sanctified Circle | 155 | 111 |
| FX-018 | Candle Smoke | 144 | 75 |
| FX-054 | Empowerment | 138 | 69 |
| FX-046 | Heavy Impact | 127 | 67 |
| FX-045 | Impact Star | 124 | 53 |
| FX-004 | Pale Plume | 105 | 65 |
| FX-044 | Claw Rake | 105 | 34 |
| FX-036 | Cyclone Ring | 102 | 47 |
| FX-051 | Mending Ring | 98 | 47 |
| FX-050 | Void Bloom | 96 | 48 |
| FX-048 | Piercing Bolt | 85 | 31 |
| FX-047 | Warded Impact | 82 | 33 |
| FX-042 | Wide Slash | 76 | 26 |
| FX-039 | Shard Burst | 74 | 50 |
| FX-041 | Crescent Slash | 66 | 22 |
| FX-053 | Radiant Burst | 58 | 34 |
| FX-032 | Thunder Ring | 58 | 27 |
| FX-005 | Ash Plume | 57 | 36 |
| FX-029 | Rime Bloom | 55 | 34 |
| FX-019 | Rising Column | 52 | 24 |
| FX-049 | Water Shard | 50 | 20 |
| FX-037 | Tempest Coil | 49 | 20 |
| FX-003 | Pale Detonation | 48 | 23 |
| FX-052 | Cure Ring | 47 | 22 |
| FX-022 | Wisp Smoke III | 46 | 26 |
| FX-035 | Gale Vortex | 43 | 18 |
| FX-031 | Arc Strike | 32 | 15 |
| FX-020 | Wisp Smoke I | 31 | 18 |
| FX-011 | Pyre Orb IV | 29 | 17 |
| FX-023 | Wisp Smoke IIIb | 26 | 16 |
| FX-012 | Standing Flame | 23 | 14 |
| FX-030 | Shatterfrost | 22 | 11 |
| FX-021 | Wisp Smoke II | 21 | 10 |
| FX-014 | Hollow Flame | 21 | 11 |
| FX-043 | Spin Slash | 19 | 7 |
| FX-033 | Storm Descent | 17 | 6 |
| FX-001 | Cinder Burst | 16 | 8 |
| FX-013 | Slender Flame | 15 | 9 |
| FX-009 | Pyre Orb II | 14 | 5 |
| FX-040 | Ember Sphere | 12 | 6 |
| FX-006 | Ember Blast | 9 | 4 |
| FX-002 | Ash Detonation | 7 | 4 |
| FX-028 | Frost Burst | 6 | 2 |
| FX-007 | Ember Blast, Greater | 6 | 4 |
| FX-008 | Pyre Orb I | 5 | 2 |

Unused: FX-010 Pyre Orb III.

Anchors used: user 928, target 1724, target ground 224, user ground 125, both 16. Flags: !flash 779, !shake 81, !stop 6.

Low VFX, Battery Saver and Reduce Motion play only the first layer of a composition at 0.75x length, with no flash and no shake.
