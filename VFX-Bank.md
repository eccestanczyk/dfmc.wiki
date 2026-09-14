# VFX bank

Every effect available to the mystery dungeon, with its number, its name and where it is used.
**This page is generated** by `tools/render/fx_bank.py` from `play/codex/fx_bank.csv` -- do not edit it by hand.

**27 effects** - 0 wired, 27 unassigned - 2416 KB - all CC0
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

## The bank

| # | Name | Group | Blend | Frames | Size | Used in | Candidate | |
| --- | --- | --- | --- | ---: | ---: | --- | --- | --- |
| **FX-001** | Cinder Burst | explosion | `source-over` | 24 | 128x128 | _unassigned_ | [P] melee crit impact | [Play](https://playdfmc.com/dungeon-dev/vfx.html#FX-001) |
| **FX-002** | Ash Detonation | explosion | `source-over` | 24 | 128x128 | _unassigned_ | [P] trap payload — blast | [Play](https://playdfmc.com/dungeon-dev/vfx.html#FX-002) |
| **FX-003** | Pale Detonation | explosion | `source-over` | 24 | 128x128 | _unassigned_ | [P] holy / light ability impact | [Play](https://playdfmc.com/dungeon-dev/vfx.html#FX-003) |
| **FX-004** | Pale Plume | explosion | `source-over` | 24 | 128x128 | _unassigned_ | [P] holy / light ability impact | [Play](https://playdfmc.com/dungeon-dev/vfx.html#FX-004) |
| **FX-005** | Ash Plume | explosion | `source-over` | 24 | 128x128 | _unassigned_ | [P] creature death | [Play](https://playdfmc.com/dungeon-dev/vfx.html#FX-005) |
| **FX-006** | Ember Blast | explosion | `source-over` | 24 | 128x128 | _unassigned_ | [P] boss phase change | [Play](https://playdfmc.com/dungeon-dev/vfx.html#FX-006) |
| **FX-007** | Ember Blast, Greater | explosion | `source-over` | 24 | 128x128 | _unassigned_ | [P] boss death | [Play](https://playdfmc.com/dungeon-dev/vfx.html#FX-007) |
| **FX-008** | Pyre Orb I | fire | `lighter` | 24 | 128x128 | _unassigned_ | [P] fire ability projectile | [Play](https://playdfmc.com/dungeon-dev/vfx.html#FX-008) |
| **FX-009** | Pyre Orb II | fire | `lighter` | 24 | 128x128 | _unassigned_ | [P] fire ability projectile | [Play](https://playdfmc.com/dungeon-dev/vfx.html#FX-009) |
| **FX-010** | Pyre Orb III | fire | `lighter` | 24 | 128x128 | _unassigned_ | [P] fire ability projectile | [Play](https://playdfmc.com/dungeon-dev/vfx.html#FX-010) |
| **FX-011** | Pyre Orb IV | fire | `lighter` | 24 | 128x128 | _unassigned_ | [P] fire ability projectile | [Play](https://playdfmc.com/dungeon-dev/vfx.html#FX-011) |
| **FX-012** | Standing Flame | flame | `source-over` | 24 | 64x128 | _unassigned_ | [P] zone 10 lava vein, town brazier | [Play](https://playdfmc.com/dungeon-dev/vfx.html#FX-012) |
| **FX-013** | Slender Flame | flame | `source-over` | 24 | 64x128 | _unassigned_ | [P] town brazier | [Play](https://playdfmc.com/dungeon-dev/vfx.html#FX-013) |
| **FX-014** | Hollow Flame | flame | `lighter` | 24 | 64x128 | _unassigned_ | [P] burning status on an actor | [Play](https://playdfmc.com/dungeon-dev/vfx.html#FX-014) |
| **FX-015** | Votive Flame | flame | `source-over` | 24 | 64x128 | _unassigned_ | [P] torch prop | [Play](https://playdfmc.com/dungeon-dev/vfx.html#FX-015) |
| **FX-016** | Votive Flame, Small | flame | `source-over` | 24 | 64x128 | _unassigned_ | [P] torch prop | [Play](https://playdfmc.com/dungeon-dev/vfx.html#FX-016) |
| **FX-017** | Votive Flame, Least | flame | `lighter` | 24 | 64x128 | _unassigned_ | [P] candle prop | [Play](https://playdfmc.com/dungeon-dev/vfx.html#FX-017) |
| **FX-018** | Candle Smoke | smoke | `source-over` | 24 | 51x128 | _unassigned_ | [P] snuffed torch | [Play](https://playdfmc.com/dungeon-dev/vfx.html#FX-018) |
| **FX-019** | Ground Ring Smoke | smoke | `source-over` | 24 | 64x128 | _unassigned_ | [P] floor arrival, stairs | [Play](https://playdfmc.com/dungeon-dev/vfx.html#FX-019) |
| **FX-020** | Wisp Smoke I | smoke | `source-over` | 24 | 128x128 | _unassigned_ | [P] replaces CSS hud-puff | [Play](https://playdfmc.com/dungeon-dev/vfx.html#FX-020) |
| **FX-021** | Wisp Smoke II | smoke | `source-over` | 24 | 128x128 | _unassigned_ | [P] replaces CSS hud-smoke | [Play](https://playdfmc.com/dungeon-dev/vfx.html#FX-021) |
| **FX-022** | Wisp Smoke III | smoke | `source-over` | 24 | 128x128 | _unassigned_ | [P] corpse placement | [Play](https://playdfmc.com/dungeon-dev/vfx.html#FX-022) |
| **FX-023** | Wisp Smoke IIIb | smoke | `source-over` | 24 | 128x128 | _unassigned_ | [P] corpse placement | [Play](https://playdfmc.com/dungeon-dev/vfx.html#FX-023) |
| **FX-024** | Vapour Bank I | vapour | `source-over` | 24 | 128x128 | _unassigned_ | [P] parallax backdrop drift | [Play](https://playdfmc.com/dungeon-dev/vfx.html#FX-024) |
| **FX-025** | Vapour Bank II | vapour | `source-over` | 24 | 128x128 | _unassigned_ | [P] parallax backdrop drift | [Play](https://playdfmc.com/dungeon-dev/vfx.html#FX-025) |
| **FX-026** | Vapour Bank III | vapour | `source-over` | 24 | 128x128 | _unassigned_ | [P] parallax backdrop drift | [Play](https://playdfmc.com/dungeon-dev/vfx.html#FX-026) |
| **FX-027** | Vapour Bank IV | vapour | `source-over` | 24 | 128x128 | _unassigned_ | [P] parallax backdrop drift | [Play](https://playdfmc.com/dungeon-dev/vfx.html#FX-027) |

**Used in** is the wiring ledger: it stays *unassigned* until an effect has a real call site in the game, and
then it names it. **Candidate** is a `[P]` proposal only and binds nothing.

Spec: `docs/spec-vfx.md`. Licences and provenance: `docs/assets-licences.md`.
