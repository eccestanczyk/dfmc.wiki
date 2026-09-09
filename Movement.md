# Movement

Player-facing summary. Binding rules live in the dungeon repo: `docs/spec-floors.md`, `docs/spec-targeting.md`, `docs/spec-engine.md`.

## Basics
- Movement is 4-way (orthogonal). A diagonal neighbour is two steps away.
- Each step is one 100-energy action; the enemy pass resolves between steps.
- Corner rule: a route never cuts a wall corner (`spec-targeting.md § 1`).
- Nothing ever stands on a wall — not the player, not enemies, not displaced or summoned actors. There are no wall-walking creatures.

## Auto-walk
1. **Trigger.** Tap or click a floor tile more than one step away. The route is previewed — an arrow on every tile crossed, the destination outlined. Tap the same tile again to walk. From the map overlay: pick a tile, confirm.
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
