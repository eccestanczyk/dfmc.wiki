# VFX bank

Every effect available to the mystery dungeon, with its number, its name and where it is used.
**This page is generated** by `tools/render/fx_bank.py` from `play/codex/fx_bank.csv` -- do not edit it by hand.

**52 effects** - 3 wired, 49 unassigned - 2915 KB - all CC0
(Unity Labs Paris; see `docs/assets-licences.md`).

![VFX bank contact sheet](https://playdfmc.com/dungeon-dev/assets/fx/bank/_contact.webp)

Each tile above sits half on a dark floor and half on a light one, so fringe and additive behaviour both show.

## Playing them

A wiki page cannot run scripts, so playback lives on the gallery: **[https://playdfmc.com/dungeon-dev/vfx.html](https://playdfmc.com/dungeon-dev/vfx.html)**.
Every **Play** link in the table opens the gallery on that effect and plays it straight away. On the gallery
itself each row has its own Play button, Space replays, *Play all* walks the list, and the zone, cell size and
frame rate are all switchable.

## Blend

`lighter` effects were authored on black and are **additive**: they brighten whatever is under them and have no
alpha to cut. That is right for fire and wrong for smoke, which is why the FX layer draws in two passes.
`source-over` effects carry real alpha and composite normally.

## The bank, by category

### Slash & sweep

4 effects - 0 wired - 59 KB

| # | Name | Blend | Frames | Size | Used in | Candidate | |
| --- | --- | --- | ---: | ---: | --- | --- | --- |
| **FX-041** | Crescent Slash | `lighter` | 26 | 128x128 | _unassigned_ | [P] basic melee attack | [Play](https://playdfmc.com/dungeon-dev/vfx.html#FX-041) |
| **FX-042** | Wide Slash | `lighter` | 26 | 128x89 | _unassigned_ | [P] sweeping attack, 3-cell arc | [Play](https://playdfmc.com/dungeon-dev/vfx.html#FX-042) |
| **FX-043** | Spin Slash | `lighter` | 26 | 128x115 | _unassigned_ | [P] spin attack, all adjacent cells | [Play](https://playdfmc.com/dungeon-dev/vfx.html#FX-043) |
| **FX-044** | Claw Rake | `lighter` | 26 | 128x89 | _unassigned_ | [P] beast melee attack | [Play](https://playdfmc.com/dungeon-dev/vfx.html#FX-044) |

### Melee impact

6 effects - 0 wired - 102 KB

| # | Name | Blend | Frames | Size | Used in | Candidate | |
| --- | --- | --- | ---: | ---: | --- | --- | --- |
| **FX-038** | Strike Flash | `lighter` | 7 | 128x128 | _unassigned_ | [P] basic attack connects | [Play](https://playdfmc.com/dungeon-dev/vfx.html#FX-038) |
| **FX-039** | Shard Burst | `lighter` | 11 | 128x107 | _unassigned_ | [P] critical hit, armour break | [Play](https://playdfmc.com/dungeon-dev/vfx.html#FX-039) |
| **FX-045** | Impact Star | `lighter` | 24 | 128x87 | _unassigned_ | [P] attack connects | [Play](https://playdfmc.com/dungeon-dev/vfx.html#FX-045) |
| **FX-046** | Heavy Impact | `lighter` | 24 | 112x128 | _unassigned_ | [P] critical hit | [Play](https://playdfmc.com/dungeon-dev/vfx.html#FX-046) |
| **FX-047** | Warded Impact | `lighter` | 24 | 110x128 | _unassigned_ | [P] attack blocked or resisted | [Play](https://playdfmc.com/dungeon-dev/vfx.html#FX-047) |
| **FX-048** | Piercing Bolt | `lighter` | 24 | 51x128 | _unassigned_ | [P] thrown Dart, spear attack | [Play](https://playdfmc.com/dungeon-dev/vfx.html#FX-048) |

### Explosion & blast

8 effects - 1 wired - 829 KB

| # | Name | Blend | Frames | Size | Used in | Candidate | |
| --- | --- | --- | ---: | ---: | --- | --- | --- |
| **FX-001** | Cinder Burst | `source-over` | 24 | 128x128 | _unassigned_ | [P] melee crit impact | [Play](https://playdfmc.com/dungeon-dev/vfx.html#FX-001) |
| **FX-002** | Ash Detonation | `source-over` | 24 | 128x128 | _unassigned_ | [P] trap payload — blast | [Play](https://playdfmc.com/dungeon-dev/vfx.html#FX-002) |
| **FX-003** | Pale Detonation | `source-over` | 24 | 128x128 | _unassigned_ | [P] holy / light ability impact | [Play](https://playdfmc.com/dungeon-dev/vfx.html#FX-003) |
| **FX-004** | Pale Plume | `source-over` | 24 | 128x128 | _unassigned_ | [P] holy / light ability impact | [Play](https://playdfmc.com/dungeon-dev/vfx.html#FX-004) |
| **FX-005** | Ash Plume | `source-over` | 24 | 128x128 | _unassigned_ | [P] creature death | [Play](https://playdfmc.com/dungeon-dev/vfx.html#FX-005) |
| **FX-006** | Ember Blast | `source-over` | 24 | 128x128 | _unassigned_ | [P] boss phase change | [Play](https://playdfmc.com/dungeon-dev/vfx.html#FX-006) |
| **FX-007** | Ember Blast, Greater | `source-over` | 24 | 128x128 | meteor trap impact | [P] boss death | [Play](https://playdfmc.com/dungeon-dev/vfx.html#FX-007) |
| **FX-040** | Ember Sphere | `lighter` | 24 | 125x128 | _unassigned_ | [P] fire ability impact | [Play](https://playdfmc.com/dungeon-dev/vfx.html#FX-040) |

### Fire projectiles

4 effects - 1 wired - 126 KB

| # | Name | Blend | Frames | Size | Used in | Candidate | |
| --- | --- | --- | ---: | ---: | --- | --- | --- |
| **FX-008** | Pyre Orb I | `lighter` | 24 | 128x128 | _unassigned_ | [P] fire ability projectile | [Play](https://playdfmc.com/dungeon-dev/vfx.html#FX-008) |
| **FX-009** | Pyre Orb II | `lighter` | 24 | 128x128 | meteor trap rock | [P] fire ability projectile | [Play](https://playdfmc.com/dungeon-dev/vfx.html#FX-009) |
| **FX-010** | Pyre Orb III | `lighter` | 24 | 128x128 | _unassigned_ | [P] fire ability projectile | [Play](https://playdfmc.com/dungeon-dev/vfx.html#FX-010) |
| **FX-011** | Pyre Orb IV | `lighter` | 24 | 128x128 | _unassigned_ | [P] fire ability projectile | [Play](https://playdfmc.com/dungeon-dev/vfx.html#FX-011) |

### Standing flame

3 effects - 1 wired - 199 KB

| # | Name | Blend | Frames | Size | Used in | Candidate | |
| --- | --- | --- | ---: | ---: | --- | --- | --- |
| **FX-012** | Standing Flame | `source-over` | 24 | 64x128 | _unassigned_ | [P] zone 10 lava vein, town brazier | [Play](https://playdfmc.com/dungeon-dev/vfx.html#FX-012) |
| **FX-013** | Slender Flame | `source-over` | 24 | 64x128 | meteor trap tail | [P] town brazier | [Play](https://playdfmc.com/dungeon-dev/vfx.html#FX-013) |
| **FX-014** | Hollow Flame | `lighter` | 48 | 64x128 | _unassigned_ | [P] burning status on an actor | [Play](https://playdfmc.com/dungeon-dev/vfx.html#FX-014) |

### Ice & frost

3 effects - 0 wired - 31 KB

| # | Name | Blend | Frames | Size | Used in | Candidate | |
| --- | --- | --- | ---: | ---: | --- | --- | --- |
| **FX-028** | Frost Burst | `lighter` | 24 | 127x128 | _unassigned_ | [P] ice ability impact | [Play](https://playdfmc.com/dungeon-dev/vfx.html#FX-028) |
| **FX-029** | Rime Bloom | `lighter` | 24 | 105x128 | _unassigned_ | [P] freeze status applied | [Play](https://playdfmc.com/dungeon-dev/vfx.html#FX-029) |
| **FX-030** | Shatterfrost | `lighter` | 24 | 121x128 | _unassigned_ | [P] ice ability impact, greater | [Play](https://playdfmc.com/dungeon-dev/vfx.html#FX-030) |

### Lightning & shock

3 effects - 0 wired - 53 KB

| # | Name | Blend | Frames | Size | Used in | Candidate | |
| --- | --- | --- | ---: | ---: | --- | --- | --- |
| **FX-031** | Arc Strike | `lighter` | 24 | 128x126 | _unassigned_ | [P] thunder ability impact | [Play](https://playdfmc.com/dungeon-dev/vfx.html#FX-031) |
| **FX-032** | Thunder Ring | `lighter` | 24 | 128x121 | _unassigned_ | [P] shock burst, stun applied | [Play](https://playdfmc.com/dungeon-dev/vfx.html#FX-032) |
| **FX-033** | Storm Descent | `lighter` | 32 | 80x128 | _unassigned_ | [P] charged thunder, boss cast | [Play](https://playdfmc.com/dungeon-dev/vfx.html#FX-033) |

### Water

1 effect - 0 wired - 13 KB

| # | Name | Blend | Frames | Size | Used in | Candidate | |
| --- | --- | --- | ---: | ---: | --- | --- | --- |
| **FX-049** | Water Shard | `lighter` | 26 | 128x122 | _unassigned_ | [P] water ability impact | [Play](https://playdfmc.com/dungeon-dev/vfx.html#FX-049) |

### Wind & vortex

3 effects - 0 wired - 100 KB

| # | Name | Blend | Frames | Size | Used in | Candidate | |
| --- | --- | --- | ---: | ---: | --- | --- | --- |
| **FX-035** | Gale Vortex | `lighter` | 24 | 128x127 | _unassigned_ | [P] wind ability impact | [Play](https://playdfmc.com/dungeon-dev/vfx.html#FX-035) |
| **FX-036** | Cyclone Ring | `lighter` | 24 | 124x128 | _unassigned_ | [P] knockback, gust | [Play](https://playdfmc.com/dungeon-dev/vfx.html#FX-036) |
| **FX-037** | Tempest Coil | `lighter` | 24 | 128x128 | _unassigned_ | [P] wind ability, greater | [Play](https://playdfmc.com/dungeon-dev/vfx.html#FX-037) |

### Holy & light

4 effects - 0 wired - 138 KB

| # | Name | Blend | Frames | Size | Used in | Candidate | |
| --- | --- | --- | ---: | ---: | --- | --- | --- |
| **FX-034** | Sanctified Circle | `lighter` | 24 | 114x128 | _unassigned_ | [P] heal, revive, blessing | [Play](https://playdfmc.com/dungeon-dev/vfx.html#FX-034) |
| **FX-051** | Mending Ring | `lighter` | 26 | 128x115 | _unassigned_ | [P] heal applied | [Play](https://playdfmc.com/dungeon-dev/vfx.html#FX-051) |
| **FX-052** | Cure Ring | `lighter` | 26 | 126x128 | _unassigned_ | [P] status cured | [Play](https://playdfmc.com/dungeon-dev/vfx.html#FX-052) |
| **FX-053** | Radiant Burst | `lighter` | 24 | 118x128 | _unassigned_ | [P] light ability impact | [Play](https://playdfmc.com/dungeon-dev/vfx.html#FX-053) |

### Dark & void

1 effect - 0 wired - 45 KB

| # | Name | Blend | Frames | Size | Used in | Candidate | |
| --- | --- | --- | ---: | ---: | --- | --- | --- |
| **FX-050** | Void Bloom | `lighter` | 26 | 112x128 | _unassigned_ | [P] dark ability impact | [Play](https://playdfmc.com/dungeon-dev/vfx.html#FX-050) |

### Buff & debuff

2 effects - 0 wired - 46 KB

| # | Name | Blend | Frames | Size | Used in | Candidate | |
| --- | --- | --- | ---: | ---: | --- | --- | --- |
| **FX-054** | Empowerment | `lighter` | 26 | 126x128 | _unassigned_ | [P] buff applied | [Play](https://playdfmc.com/dungeon-dev/vfx.html#FX-054) |
| **FX-055** | Hex Motes | `lighter` | 26 | 97x128 | _unassigned_ | [P] debuff applied | [Play](https://playdfmc.com/dungeon-dev/vfx.html#FX-055) |

### Smoke & dust

6 effects - 0 wired - 723 KB

| # | Name | Blend | Frames | Size | Used in | Candidate | |
| --- | --- | --- | ---: | ---: | --- | --- | --- |
| **FX-018** | Candle Smoke | `source-over` | 24 | 51x128 | _unassigned_ | [P] snuffed torch | [Play](https://playdfmc.com/dungeon-dev/vfx.html#FX-018) |
| **FX-019** | Ground Ring Smoke | `source-over` | 24 | 64x128 | _unassigned_ | [P] floor arrival, stairs | [Play](https://playdfmc.com/dungeon-dev/vfx.html#FX-019) |
| **FX-020** | Wisp Smoke I | `source-over` | 24 | 128x128 | _unassigned_ | [P] replaces CSS hud-puff | [Play](https://playdfmc.com/dungeon-dev/vfx.html#FX-020) |
| **FX-021** | Wisp Smoke II | `source-over` | 24 | 128x128 | _unassigned_ | [P] replaces CSS hud-smoke | [Play](https://playdfmc.com/dungeon-dev/vfx.html#FX-021) |
| **FX-022** | Wisp Smoke III | `source-over` | 24 | 128x128 | _unassigned_ | [P] corpse placement | [Play](https://playdfmc.com/dungeon-dev/vfx.html#FX-022) |
| **FX-023** | Wisp Smoke IIIb | `source-over` | 24 | 128x128 | _unassigned_ | [P] corpse placement | [Play](https://playdfmc.com/dungeon-dev/vfx.html#FX-023) |

### Vapour & cloud

4 effects - 0 wired - 451 KB

| # | Name | Blend | Frames | Size | Used in | Candidate | |
| --- | --- | --- | ---: | ---: | --- | --- | --- |
| **FX-024** | Vapour Bank I | `source-over` | 24 | 128x128 | _unassigned_ | [P] parallax backdrop drift | [Play](https://playdfmc.com/dungeon-dev/vfx.html#FX-024) |
| **FX-025** | Vapour Bank II | `source-over` | 24 | 128x128 | _unassigned_ | [P] parallax backdrop drift | [Play](https://playdfmc.com/dungeon-dev/vfx.html#FX-025) |
| **FX-026** | Vapour Bank III | `source-over` | 24 | 128x128 | _unassigned_ | [P] parallax backdrop drift | [Play](https://playdfmc.com/dungeon-dev/vfx.html#FX-026) |
| **FX-027** | Vapour Bank IV | `source-over` | 24 | 128x128 | _unassigned_ | [P] parallax backdrop drift | [Play](https://playdfmc.com/dungeon-dev/vfx.html#FX-027) |


**Used in** is the wiring ledger: it stays *unassigned* until an effect has a real call site in the game, and
then it names it. **Candidate** is a `[P]` proposal only and binds nothing.

Spec: `docs/spec-vfx.md`. Licences and provenance: `docs/assets-licences.md`.
