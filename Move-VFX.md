# Move VFX

Source of the public wiki page https://github.com/eccestanczyk/dfmc/wiki/Move-VFX. Binding rules live in `docs/spec-vfx.md` § 8.

Every ability has its own visual effect, composed from the effects of the [[VFX-Bank]]. **Every ability now plays
its own composition** when you use it (see *In the dungeon* below). They come from the DFMC codex, so a move looks
the same here as in Herumon Tower.

## What a composition is

A few bank effects played together, each one a **layer** placed on part of the fight:

- on **the user** (the creature using the ability), or on **every target**;
- on **the ground** under a target or under the user — a ring or a pool at its feet;
- on **both** the user and the targets at once;
- on **everyone on the user's side**, for the rare ability that reaches all of them (a cleanse).

Each layer can be sized, sped up, delayed, looped, recoloured to the ability's element, turned, flipped to face the
way the blow travels, or drawn behind the creature. Three touches go on top:

- a **hit tint** — every creature caught in the blow flashes the same hurt tint a hit gives it;
- a **shake** — a short, small shake of the board, stage 3 only;
- a **hit-stop** — the effect holds its frame for a beat at the impact (longer at each stage). Only the effect
  pauses; the creatures and the game never wait for it.

## Three stages, one family

An ability grows with your mon, and its effect grows with it. Every effect at stage 1 is still there at stage 3:
a stage **adds** a layer and **grows**, it never swaps the effect for another, so the move stays recognisable.

| stage | layers | longest | size |
|---|---|---|---|
| 1 | 1–2 | 0.7 s | about half a tile |
| 2 | 2–3 | 0.9 s | a little larger |
| 3 | 3–4 | 1.2 s | larger again, and may shake |

## Where it lands

- The impact lands within a fifth of a second, together with the damage number.
- An attack plays on its target, not on its user — unless it also does something to the user. A drain hits the target
  first and answers on the user a moment later; a self buff plays on the user alone.
- The settings that calm the screen trim the effect down (see below); Screen shake scales the shake.

## In the dungeon

- **Every ability plays its own composition**, at the stage your mon has reached with it — learn the move's next
  stage and its effect grows the next time you use it.
- An ability that covers an area (a line, a cone, a ring) plays its target effect on **every tile it reaches**.
- Effects at the feet (a ring, a pool) are drawn **behind** the creatures, the rest in front of them.
- The **basic attack keeps its gold ring**, as do items and the few boss moves with no composition yet. Buffs and
  debuffs still show their rising rune beside the new effect.
- With **Decoration set to Low**, **Battery saver** on, or **Reduce motion** on, an ability plays the short form: its
  first layer only, a little quicker, with no hit tint, shake or hit-stop.

## Reading one

**Rampart Break** — Thornback's Ram Charge at stage 2:

`FX-003@t s0.7 v1.5 k h270 br0.6 sat1.35 | FX-039@t d120 s0.55 k h270 br0.3 sat1.5 | !flash`

Pale Detonation on the target (`@t`) at 0.7 of a tile, 1.5× speed, recoloured violet (`h270`); a Shard Burst on the
target 120 ms later (`d120`); the hit tint (`!flash`). The anchors are `@u` user, `@t` target, `@g` the target's
feet, `@ug` the user's feet, `@b` both, `@a` the user's side.
