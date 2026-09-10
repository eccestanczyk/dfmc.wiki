# Movement

Press and drag anywhere on the floor — including on an item or a creature — and the stick appears under your finger or pointer.

The stairs down are an open stone stairwell; while the floor's gate holds they are a locked, wax-sealed trapdoor.

A portal is a spinning alchemical circle — purple and fast while it is live, grey and slowly turning once spent, both where you fell in and where you came out.

Every floor is generated fresh each time you enter it — layout, enemies, items and drops all change; only the gate type follows its dealt sequence. A run resumed from its save is the same floor it saved.

Source of the public wiki page https://github.com/eccestanczyk/dfmc/wiki/Movement (wiki lives on the public `dfmc` repo — this private repo cannot host one on the Free plan). Edit here, then push to the wiki. Binding rules live in `docs/spec-floors.md`, `docs/spec-targeting.md` and `docs/spec-engine.md`.

## Basics
- Movement is 4-way (orthogonal). A diagonal neighbour is two steps away.
- Each step is one 100-energy action; the enemy pass resolves between steps.
- Corner rule: a route never cuts a wall corner (`spec-targeting.md § 1`).
- Nothing ever stands on a wall — not the player, not enemies, not displaced or summoned actors. There are no wall-walking creatures.

## Auto-walk
1. **Trigger.** Tap or click a floor tile more than one step away. The route is previewed — an arrow on every tile crossed, the destination outlined. Tap the same tile again to walk. From the map overlay: pick a tile, then tap it again (or press Walk).
2. **Where you can go.** Any *revealed* tile, in any room. Destination and every tile on the route must have been seen; unrevealed tiles refuse ("Unexplored — walk there first"). There is no same-room restriction (dropped 2026-09-09). The fog is the only limit.
3. **Floor 0 — starter chamber.** The chamber is fully lit, so every floor tile is revealed, including the stairs in the alcove. The alcove is a paint region of the chamber, not a separate room; the old same-room check that refused walking to the stairs is gone (fixed 2026-09-09).
4. **Route.** Genuine shortest path over revealed tiles (A*, Manhattan), corner rule honoured; among equally short routes the one with the fewest changes of heading.
5. **Refused before it starts** when an enemy is in view ("Not while something is watching"), the target is a wall, or no revealed route exists ("No known way there").
6. **Stops mid-walk** when the path is blocked, an enemy comes into view, you are hit, or a trap fires.
7. **Any input ends it** — key, tap, stick, gamepad button, ability, item. That first input is spent stopping the walk and does nothing else; a stopped walk never takes another step.
8. **Pace.** 170 ms per step in the dungeon, 150 ms in the chamber, 60 ms before the first step (`AUTOWALK_*_MS` in `play/index.html`, tunable via `hud-tuning.js`).

## Tap-to-move (one step)
- Tapping an adjacent tile moves one step immediately, no preview.
- Tapping your own tile: touch = Wait; mouse click does nothing (Space waits).
- Walking into a wall does nothing: no step, no turn spent, no step sound — one dull thud per press.

## Stairs and leaving
- Stepping on the stairs asks: Descend or Stay. Enter descends, Esc stays.
- On a checkpoint floor (B1, B6, B11, B16 … — every 5 floors, starting at B1) the stairs also offer **Return to Geistburg**: the run ends there with everything you carry, no corpse. There is no exit on other floors except a Homeward Orb — or dying.

## Terrain
- **Water** — no one can stand on it; attacks and sight pass over it. Pushes stop at the edge like a wall.
- **Lava** — walkable, but stepping on it burns 10% of max HP; Elemental creatures are immune. Enemies walk around it.
- **Rubble** — walkable stone heaps. They do not block sight.
- **Line of sight works as in Dofus**: a straight line from the middle of your tile to the middle of the target; every tile it crosses must be clear. A line through a tile corner slips between the two tiles at that corner. Sight is mutual — if you can see a tile, whatever stands on it can see you and you can aim at it.
- Each zone has its own mix (deep water in the Bog and the Underwater Cave, lava in the Flaming Hellscape). Boss floors have none.

## Traps
- A trap that fires announces itself in a banner at the top of the screen, bursts red on its cell and leaves a cracked, dim plate behind for the rest of the floor. The plate is walkable and never fires again.
- Warp traps throw you to a random free cell of the floor; summon traps spawn two enemies beside you; reveal traps — a blinking, bloodshot eye set in the floor — show every trap on the floor.

## Targeting
- Press an ability (button, 1–4, pad face): the legal cells light up and a cursor sits on the auto-picked target.
- **Mouse:** press the same ability again to fire on the cell under the pointer. For an area ability, the pointer anywhere inside the highlighted area counts as aiming at it — click or hotkey fires. If the pointer is on neither a legal cell nor the current area, the ability is cancelled instead. Clicking a lit cell fires; clicking anywhere else cancels. The plate under the abilities shows what the ability does while you aim.
- **Keyboard / pad:** Space, Enter or the same slot fires on the cursor cell; the map still refuses illegal cells.
- **Anything else cancels:** Esc, walking, the context action, opening an overlay. Pressing a different ability switches to it.

## Checkpoints and leaving
- Every fifth floor is a checkpoint floor. Its stairs let you **return to Geistburg** with everything you carry; every other staircase only goes down.
- Clearing a checkpoint floor registers it at the dungeon entrance. Coming back to it lands you in a quiet antechamber above the next floor — no enemies, the stairs ahead and the way out both open. Going down from there is a fresh floor.
- Passing a checkpoint refills HP and SP and banks your Scrap and Ichor.

## Traps
- A revealed trap shows what it is: a **portal** (throws you across the floor), a **summoning circle** (an ambush — two enemies answer), or a **watching eye** (reveals every trap on the floor). A sprung trap stays on the floor, dead, and never fires again.
- Traps play out before you can act again: a portal pulls you in and spits you out elsewhere; an ambush materialises around you.
