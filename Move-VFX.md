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

Each layer can be sized, sped up, delayed, looped, recoloured (in the dungeon, to the ability's colour family — see
*Grimdark* below), turned, flipped to face the way the blow travels, or drawn behind the creature. Three touches go
on top:

- a **hit tint** — every creature caught in the blow flashes the same dark blood-red hurt tint a hit gives it;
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
- The **basic attack keeps its gold ring**, as do items and Vargr's pack call (his call keeps its own summoning ring). Vargr's other three moves borrow the composition of a codex move with the same effect: his Savage Swipe is Saltjaw's Thrash (a blood slash), Packleader's Aggression is Herne's Wild Command cast on himself with his own howl (an ember burst), and Packleader's Resolve is Golgoth's Calcify (a bone ward). Buffs and
  debuffs still show their rising rune beside the new effect.
- With **Decoration set to Low**, **Battery saver** on, or **Reduce motion** on, an ability plays the short form: its
  first layer only, a little quicker, with no hit tint, shake or hit-stop.

## Grimdark: the dungeon's colours

The Tower's effects were made for a bright battle screen — pale, holy, glowing. On the dungeon's dark floor they
washed out to white, so the dungeon draws every composition **darker, in its own colours**. Where and when each layer
plays is unchanged; only its colour and the way it lights up are different.

- **Every ability has one colour family** — a ramp from near-black through a deep middle to a dim top (the same
  ramps the ground effects and traps use). The effect keeps its shape and light-and-dark, and takes the ramp's
  colours: nothing is drawn brighter than a dull bone.
- **What the ability does picks the ramp first**: a burn or an attack buff is ember, a bleed or a drain is blood,
  poison is bile, a weakening curse is bruise, a defence break is slate, a heal or a cleanse is verdigris, a slow is
  pitch, a ward is bone, a haste is storm-blue.
- **A plain physical blow takes its creature's nature**: a dragon's or a demon's strike is ember, a beast's, a
  reptile's or a serpent's blood, an ooze's or an insect's bile (ichor), a fungus's spore, a construct's bone (masonry
  dust), an undead's bone, a spectre's void. A blow no nature claims is blood.
- **Only fire glows.** At most one layer of an ability — a fire or ember effect — adds light; every other layer is
  drawn as substance (blood, ichor, smoke), and drawn thick enough to read as one, so a blow reads as something
  hitting you, not a flash.
- **Grit.** When the stage has room for another layer, a small one lands just after the impact: a **spatter of blood**
  (a claw rake, turned with the blow) on a physical blow or a bleed, a **drip of ichor** (smoke turned upside down,
  sagging low) on poison, a **puff of miasma** (a small void bloom) on a hex, a slow or a drain. The short form never
  has it.
- **The hit tint is a dark blood red**, never white, whatever the ability's colour: a creature's bright parts go to a
  dark tan and its middle tones to blood.
- The effects gallery (`vfx.html`, Compositions) can show a move either way — as the Tower drew it, or as the dungeon
  does — and lays a sheet of one move per colour family at stage 1 and stage 3.

## Reading one

**Rampart Break** — Thornback's Ram Charge at stage 2:

`FX-003@t s0.7 v1.5 k h270 br0.6 sat1.35 | FX-039@t d120 s0.55 k h270 br0.3 sat1.5 | !flash`

Pale Detonation on the target (`@t`) at 0.7 of a tile, 1.5× speed, recoloured violet (`h270`); a Shard Burst on the
target 120 ms later (`d120`); the hit tint (`!flash`). The anchors are `@u` user, `@t` target, `@g` the target's
feet, `@ug` the user's feet, `@b` both, `@a` the user's side. The colour tokens (`h`, `sat`, `br`, `k`) are the
Tower's; in the dungeon the move's ramp takes their place (see *Grimdark* above).
