# Items

A thrown Dart flies as itself, point first, to whatever it hits: pick a target, the dart flies, the hit lands, then the enemies take their turn. Aiming at an empty cell cancels the throw and keeps the Dart.

Walk onto an item to take it; the message names it — "Potion acquired", "Worn Weapon acquired", "7 Ichor acquired".

Source of the public wiki page https://github.com/eccestanczyk/dfmc/wiki/Items. Binding rules live in `docs/spec-consumables.md` and `docs/spec-run.md`.

## Getting out alive
- **Homeward Orb** — use it anywhere below B0 and you walk straight back to Geistburg with your bag and purse; no corpse. It is a rare drop (never above B10) and expensive in town. There is no limit on carrying them.
- **Packs and loadouts** — at the dungeon entrance you choose how many of each stored consumable to bring (up to five of a class) and can save three loadouts. Applying a loadout pulls it from the bank; if the store is short, a window lists what is missing with **Buy missing** (Scrap from the bank, at the item's price), **Craft missing** (what has a recipe) and **Continue** — Buy and Craft grey out once nothing more can be done.
- **Soul Anchor** — a self-revive. Forged at the crafting table for a large sum of Scrap and Ichor; it never drops and is never sold. You can hold only one, and it packs itself for your next descent. It does nothing from the bag: the moment your mon would die, the anchor shatters and your mon stands up again at full HP where it fell, every status cleared. After that, the next death is real.
- **The Retrieved Corpse and the Retrieved Satchel** — a mon that dies leaves **two** things where it fell: its **Retrieved Corpse**, a bone pile, which is the mon itself and carries nothing — **it must be carried back to the Soulweaver in Geistburg before that mon can be revived at all** — and its **Retrieved Satchel**, a burlap sack holding everything it had: gear, bag and unbanked purse. The starter comes home instead and leaves only its satchel. Walk any mon onto either to shoulder it. It is **sealed**: what is inside stays inside until you reach Geistburg, where it opens and banks with everything else you carried out. You cannot use, bank or spend any of it on the way. Die on the way and it drops again, on the floor you fell on, beside your own. Several bodies on one floor lie scattered, one per room where the rooms allow, and the floor plate in the top-left corner shows how many are still down there.
- Neither works in the Halls of beginning.

## Where drops land
Drops never pile up on one tile. If a kill pays more than one item, the extras land on the nearest free floor tiles around the body, so each is one step to pick up.

## Coming back to Geistburg
- You keep **up to five of each item** on you. Anything over five goes into the bank on arrival, and **all** your Scrap and Ichor is banked whatever the amount.
- What was banked floats up the screen as you arrive — one line per thing, with its icon, so you can see what went in without opening anything.
- The bank lists its stored items beside the Scrap and Ichor. **Take** pulls a class back out, but only as far as five: it can never overfill you.

## Your inventory in town
- Press **I** in Geistburg to open it. It is a grid of tiles: the art, the name, and one badge in the corner — how many you hold for an item, the tier in roman numerals for a piece of gear.
- **Identical gear stacks.** Two pieces only stack if you could not tell them apart: same type, tier, grade, refinement and the same lines at the same values. Anything rolled differently keeps its own tile.
- The **Bank** tab sits beside Carried, with your Scrap and Ichor above both. Tap a stored item to take it out — up to five, never more.
- Clicking a piece of gear takes you to the crafting table, where it is upgraded and equipped.

- **A piece of gear carries at most one line of each kind.** No more two Attack lines on the same weapon, and no more than one “Damage vs …” whatever creature it names.
