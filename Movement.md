# Movement

Press and drag anywhere on the floor — including on an item or a creature — and the stick appears under your finger or pointer.

The stairs down are an open stone stairwell; while the floor's gate holds they are a locked, wax-sealed trapdoor. Step onto a sealed one and it tells you what would open it — how many kills are left, which lever is unthrown, that a key turns it. **Standing on a sealed staircase does not tie your hands**: if a lever, a door or something to Inspect is beside you, the interact button offers that instead, and falls back to the stairs when there is nothing else.

A portal is a spinning alchemical circle — purple and fast while it is live, grey and slowly turning once spent, both where you fell in and where you came out.

Every floor is generated fresh each time you enter it — layout, enemies, items and drops all change; only the gate type follows its dealt sequence. A run resumed from its save is the same floor it saved.

Source of the public wiki page https://github.com/eccestanczyk/dfmc/wiki/Movement (wiki lives on the public `dfmc` repo — this private repo cannot host one on the Free plan). Edit here, then push to the wiki. Binding rules live in `docs/spec-floors.md`, `docs/spec-targeting.md` and `docs/spec-engine.md`.

## Basics
- Movement is 4-way (orthogonal). A diagonal neighbour is two steps away.
- Each step is one 100-energy action; the enemy pass resolves between steps.
- No corner rule: every step is N/E/S/W, so nothing can cut a corner (`spec-targeting.md § 1`).
- Nothing ever stands on a wall — not the player, not enemies, not displaced or summoned actors. There are no wall-walking creatures.
- And nothing is ever drawn over one: the walls lie flat and every creature stands in front of them, but a head, a crest or a lunge that reaches into a wall stops at the wall's edge. Health bars and status icons are not cut.

## Auto-walk
1. **Trigger.** **With a mouse, click a floor tile more than one step away and you walk there at once** — one click, in the dungeon, the starter chamber and town alike. The arrows stay on every tile still to cross, the destination outlined, until you arrive. **On touch**, the first tap previews the route and a second tap on the same tile walks it — a finger mis-taps, and the preview is the check. From the map overlay: pick a tile, then tap it again (or press Walk). **One exception, on both pointers:** a click on a *thing* — a lever, a locked door, an effigy, a shrine, the stairs, the portal — first plots the walk and names what it will do, and the second click walks there and does it (see Interface › the interact button). The floor keeps its one click.
2. **Where you can go.** Any *revealed* tile, in any room. Destination and every tile on the route must have been seen; unrevealed tiles refuse ("Unexplored — walk there first"). There is no same-room restriction (dropped 2026-09-09). The fog is the only limit.

### Stone and rubble

Heaps of blasted stone lie about the floor. You can walk over them and anything dropped on one sits on top of it.

**Stone spires** are different: tall rocks you cannot walk through and cannot see past. Hit one and it cracks, and the cracks deepen as it weakens — there is no health bar, the stone itself is the readout. Break it and it collapses in a cloud of dust, leaving rubble you can walk straight over. A spire takes about as much work as one of the floor's monsters, and nothing ever spawns on top of one.

**A Gasping Lung** stands in the way like a spire but you can see over it, and it breathes on the eight cells round it every third tick — see [Traps](Traps) § Gasping Lung. Break it the way you break a spire.

### The ambush trap

A pentagram burnt into the floor, glowing red. Step on it and the circle flares, something laughs, and whatever was waiting warps in around you. Nothing spins: the circle swells and falls back. Once it has sprung the pentagram stays where it is, grey and dead, under your feet for the rest of the floor, and it will not catch you twice.
- The circle and the shapes coming out of it burn **dark red**, not white — the things it calls arrive as red silhouettes that resolve into themselves.

### The fog

The floor starts buried under drifting smoke. Walk toward a patch and it thins and pulls apart as you get close, and it never comes back — what you have opened stays open for the rest of the run, leaving a room does not re-fog it, and a save keeps it.
3. **Floor 0 — starter chamber.** The chamber is fully lit, so every floor tile is revealed, including the stairs in the alcove. The alcove is a paint region of the chamber, not a separate room; the old same-room check that refused walking to the stairs is gone (fixed 2026-09-09).
4. **Route.** Genuine shortest path over revealed tiles (A*, Manhattan); among equally short routes the one with the fewest changes of heading.
5. **Refused before it starts** when an enemy is in view ("Not while something is watching"), the target is a wall, unexplored ("Unexplored — walk there first"), or no revealed route exists ("No known way there"). The map, the minimap and a tap on the world all refuse the same way, and say why: no route is drawn. The route never crosses a trap you know about. Settings → Gameplay can turn off the "something is watching" refusal and the stop when you are hit, and refuses a walk while you are under the Low-HP warning.
6. **Stops mid-walk** when the path is blocked, an enemy comes into view, you are hit, or a trap fires.
7. **Any input ends it** — key, tap, stick, gamepad button, ability, item. That first input is spent stopping the walk and does nothing else; a stopped walk never takes another step.
8. **Pace.** 95 ms per step while 14 or more steps remain, easing to 170 ms by the last 4; 150 ms in the chamber; 60 ms before the first step (`autowalk_*` rows in `play/codex/tuning.csv`).

## Tap-to-move (one step)
- Tapping an adjacent tile moves one step immediately, no preview.
- Tapping your own tile: touch = Wait; mouse click does nothing (Space waits) — unless you stand on open stairs, the town portal or a lever, where the click is the press (the card opens, the lever is thrown).
- Walking into a wall does nothing: no step, no turn spent, no step sound — one dull thud per press. It does turn you, though: there is no separate turn key, and a blink that names no cell (the six Self blinks) goes the way you last tried to move.

## Stairs and leaving
- Stepping on the stairs asks: Descend or Stay. **Each option has a number**: press 1 or 2, or E for the first one. Enter also descends, Esc stays. Landing on any stairs stops you where you stand, quietly; only a sealed staircase says anything, and what it says is what would open it. The stairs only ever go down — the way home is the town portal beside them.
- **The town portal.** On every floor from B1 to B10, and after that on every checkpoint floor, a portal lies on one of the squares touching the stairs. It is **grey and turns slowly** while the stairs are sealed — stepping on it then only tells you what the stairs still need — and turns **green** once they open. Step onto the green portal and a green card asks: **Return to Geistburg** (1, E or Enter) — the run ends there with everything you carry, no corpse — or **Stay** (2 or Esc). It also tells you how much loot you are leaving behind, and on a floor that is not a checkpoint it warns that you will come back down from your last checkpoint, not from here. After Stay it does not ask again until you step off and back on; standing on it, the action button reads *Return to Geistburg*. Before this update the stairs card itself offered the way home, on checkpoint floors only.
- On a checkpoint floor (B5, B10, B15 … — every fifth floor), the first time you reach its open stairs — or its green portal — a chime plays and the line says *B5 cleared — checkpoint registered*: the checkpoint is yours from that moment, whether you then descend, walk out, or stay. There is no way out of a floor without a town portal except a Homeward Orb — or dying.
- Tap-to-walk and the minimap walk go around the town portal unless you aim at the portal itself. Enemies can stand on it; it does nothing for them.

## The fog and the dark
- Smoke hides what you have never seen, and it never comes back once it lifts.
- A room you have already walked through stays on your map but goes **dark** once you leave its light — you remember the shape, not what is in it. Step back in and it lights up again. The walls keep their own light either way.
- Inspecting a plate or lever tells you only **live** or **not live**; long-pressing it afterwards says the same, nothing more.

## Terrain
- **Water** — no one can stand on it; attacks and sight pass over it. Pushes stop at the edge like a wall.
- **Lava** — walkable, but stepping on it burns 10% of max HP; Elemental creatures are immune. Enemies walk around it.
- **Rubble** — walkable stone heaps. They do not block sight.
- **Line of sight works as in Dofus**: a straight line from the middle of your tile to the middle of the target; every tile it crosses must be clear. A line through a tile corner slips between the two tiles at that corner. Sight is mutual — if you can see a tile, whatever stands on it can see you and you can aim at it.
- Each zone has its own mix (deep water in the Bog and the Underwater Cave, lava in the Flaming Hellscape). Boss floors have none.

## Traps
- A trap that fires announces itself in a banner at the top of the screen, bursts red on its cell and leaves a cracked, dim plate behind for the rest of the floor. The plate is walkable and never fires again.
- Warp traps throw you to a random free cell of the floor — and you land there as if you had walked in: you pick up what lies on it, and a glyph there bites at once; summon traps spawn two enemies beside you; reveal traps — a blinking, bloodshot eye set in the floor — show every trap on the floor.

## Targeting
- Press an ability (button, 1–4, pad face): the legal cells light up and a cursor sits on the auto-picked target.
- **Mouse:** press the same ability again to fire on the cell under the pointer. For an area ability, the pointer anywhere inside the highlighted area counts as aiming at it — click or hotkey fires. If the pointer is on neither a legal cell nor the current area, the ability is cancelled instead. Clicking a lit cell fires; clicking anywhere else cancels. The plate under the abilities shows what the ability does while you aim.
- **Keyboard / pad / touch:** Space, Enter, the same slot or a second tap fires **on the cell the cursor is drawn on** — what you see highlighted is what gets hit, never somewhere else; the map still refuses illegal cells.
- **With nothing chosen, the aim opens on the nearest enemy** — on the closest cell whose area reaches it when it is in range, and otherwise on the legal cell closest to it, so a second press still goes that way rather than the way you last walked.
- **An area never takes in a wall, and its blow never lands on you.** An ability that lays ground — a glyph or a cloud — is the one kind whose area keeps the tile you stand on: the ground is laid there too, whole, and it catches anything that steps in later. Your own ground never bites you; only Warding covers you as well.
- **A blink with no target** goes along the way you last tried to move — a bump into a wall or a body counts and costs nothing — or, straight after a load, the way you last stepped.
- **Anything else cancels:** Esc, walking, the context action, opening an overlay. Pressing a different ability switches to it.

## Checkpoints and leaving
- Every fifth floor is a checkpoint floor. Every staircase only goes down; the way home is the **town portal** beside the stairs, on **every floor from B1 to B10 and then on every checkpoint floor** (in the Void Apex, its checkpoint floors only). It is grey until the stairs open and green after — step on it to **return to Geistburg** with everything you carry.
- **The floor above every lord's den is a checkpoint too** — B9, B19 and so on, and in the Void Apex every odd floor. Arriving there tells you which lord waits below, its stairs card names it again, its town portal offers the walk home, and going down refills your HP and SP before the fight. No lord is met without warning.
- Reaching a checkpoint floor's open stairs registers it at the dungeon entrance (the card coming up is the moment — the stairs' or the green portal's). Coming back to it lands you in a quiet antechamber above the next floor — no enemies, the stairs ahead and the town portal just north of them, both open. Going down from there is a fresh floor.
- The entrance opens on the **deepest checkpoint you have unlocked**, so the usual run needs no picking at all. Choose a shallower one any time you want to farm it; closing the panel forgets the choice.
- Passing a checkpoint refills HP and SP and banks your Scrap and Ichor.
- **If you die, the Kasha drags you home.** The Kasha — a demon cat that hauls the dead — takes the fallen mon up to Geistburg at once: the corpse waits at the Soulweaver for its revive (your starter needs no corpse and revives free), and the gear it wore and everything in its bag go into your stores. There is no walk back down for your body, and nothing of yours is left on the floor.
- **The Kasha's fare is your purse.** It keeps the Scrap and Ichor you had not banked yet; what a checkpoint, a walk-out or a Kasha Effigy's cart already banked is never touched — set a Kasha down mid-floor and its cart sends your purse up to the bank in one turn. So a death costs you the floors since your last checkpoint, the coin you picked up on them and, for any mon but your starter, the revive fee. The death panel says what came home and what the Kasha kept (*It keeps 40 Scrap and 3 Ichor for its fare*), and the Scrap on the floor plate reads *(unbanked — the Kasha keeps it if you fall)* until it is banked.
- A death is not quiet. Your mon **comes apart into pieces of itself** and they fall to the cell, on top of the splatter. Die while shouldering a body from a run saved before the Kasha's rule and it comes home with you, delivered to the Soulweaver with yours; a body still lying on a floor in such a save is brought home whole when you load, with no fare taken. A death is written down once: pressing keys over the death panel adds nothing.
- Leaving the dungeon — by the town portal, by an orb or by dying — puts Geistburg's own music on, whatever floor you left, boss floors included.
- **Every zone has its own music**, and it changes when you cross into the next one: the Grasslands, the Tidal Shallows, the Desert Plains, the Swarm Thicket, the Crag, the Storm Peaks, the Sunken Bog, the Underwater Cave, the Gemstone Cave, the Flaming Hellscape and the Void Apex are eleven different recordings, not one tune retuned. A boss floor still overrides its zone with the boss theme. Resuming a save starts the bed for the floor you are on, not the first one.

## Traps
- **Stone spires** block the way and block sight. Hit one and it cracks, then bursts into a heap of rubble you can walk over; sometimes there is a little Scrap in it. Rubble and the loose rock heaps already on the floor lie flat — they never cover you, an item or a body.
- A pressure plate is a carved stone disc set in the floor. Step on it and the carving lights red and **stays lit** for the rest of the floor — plates are one-way and never reset. The line under it reads *Pressure plate activated.* (a lever says *Lever activated.*). A lever is thrown from the cell you stand on as well as from any of the eight around it.
- **Some plates are traps wearing a plate's face.** You cannot tell until you stand on one. When one goes off it is an ambush, and what it leaves behind is the burnt summoning circle, not a lit plate.
- **On the test bench** (`/dungeon-test`, its Gates floor: `?bench=gates`) the **Fixtures** row stands one of each: a plate that counts, a trap plate, a dead plate, the same three levers, and a locked door that the bench's room key opens — laid from the gate table (`play/codex/gates.csv`), in that order, so they can be tried without finding them on a floor first.
- A revealed trap shows what it is: a **portal** (throws you across the floor), a **summoning circle** (an ambush — two enemies answer), or a **watching eye** (reveals every trap on the floor). A sprung trap stays on the floor, dead, and never fires again. The grey or green portal beside the stairs is not a trap: it is the way home (see Stairs and leaving).
- Traps play out before you can act again: a portal pulls you in and spits you out elsewhere; an ambush materialises around you.
- A live portal is a solid violet well in the floor, not a glow on it — and while it is pulling you in, the room around you stays lit. Whatever was closing on you is still there right up until you go through.
- **The watching eye** rises out of the floor on top of you, opens, throws a ring of sick green light out across the room, closes and sinks back under your feet. Everything it saw stays on your map.
- The map only ever shows what you have explored. A revealed trap appears on it once you have seen the ground it sits on — knowing a trap exists is not the same as knowing the room it is in.

## Your creature in town
- Your bound creature walks Geistburg behind you, a step or so back, along the route you actually took rather than cutting across props. It walks with the same gait it uses in the dungeon and faces the way it is walking — never backwards. When it stops it keeps facing the way it last walked; revived, it comes back behind you facing the way you face.
- Revive it at the Soulweaver and it falls in behind you straight away — it no longer has to shake itself loose of the shrine first.
- **Tap a building and you walk right up to it, and it opens** — from any side. Walking up from the south used to stop you a step short, and nothing opened.

## Walking, and being interrupted
- **Right-click a minimap square to plot a walk to it, right-click again to take it** — the same auto-walk the full map plots, without opening the map. Mouse only.
- **Autowalk speeds up when the way is long** and slows back to its normal pace as it arrives, so the last few cells are still easy to read.
- **Anything that hits you stops you.** Held keys, the stick and an autowalk all drop the moment you take a blow — you will not walk three more cells into it before you notice.
- **A gamepad counts too.** Holding the stick or the d-pad through a hit stops you the same way: let go and press again to move on. A held pad steps at the same pace as a held key, waits for a turn to finish before it rounds a corner, and while ice holds your feet a held pad is worth one try — release and press again for the next.
- **While something is in view the stick turns dark red** and its dead centre grows: a small nudge in a fight no longer becomes a step.

## The camera
- **Zooming, going fullscreen or resizing the window no longer drags the character across the screen.** The view is re-drawn at the new size rather than sliding to it.
- **Zooming the browser no longer turns spent traps into white squares.** Every trap ring and rune is a plain picture now, so there is nothing for the browser to draw half-finished while it re-draws the page at the new size.
- **Zooming the browser no longer pushes the dungeon off the screen.** Ctrl + and Ctrl − used to leave the dungeon drawn at its old size, so your character slid towards the bottom right and, past about 150 %, only the backdrop was left. The dungeon now re-sizes with the page at every step and stays centred on you, with no black or blank frame in between.
- Rolling the wheel shows the zoom percentage for a moment and then it fades; open it from the camera button if you want it to stay.
- **On a phone, pinch the dungeon with two fingers to zoom.** Putting the second finger down cancels the first one's tap or stick, so a pinch never takes a step, waits or opens a description.
- **A corner is two steps, never a diagonal**, however fast you turn — with the keys, and on the stick. Swing the stick to a new direction while a step is still in flight and that turn waits for the step to land, so you round the corner instead of sliding across it.
- Stepping onto a trap ends the walk there, on that very step — even with enemies on the move around you. You will not carry on past it while the trap plays out.


## Stairs
- Stepping onto a staircase **stops you where you are** and asks what you want to do — you cannot drift off it while the prompt comes up.
- **On a gamepad:** A descends, B stays. On the town portal's card, A walks you back to Geistburg and B stays.
- What locks a staircase is **not shown until you stand on it**. Once you have, the condition and its progress sit in the corner, and the moment it is met the game says **Stairs unlocked.** (The All-seeing Eye can tell you without the walk.)
- On the minimap and the full map the stairs are drawn as stairs: red while they are sealed, green once they are open.
- **Stairs can lie.** From B4 down a second stairwell may be a sleeping creature that stands up when you step beside it; hit it from two squares away and it vanishes (see [Enemies](Enemies), False stairs).

## Locked stairs
- A floor key is **spent at the trapdoor**, not when you find it. Walk onto the stairs — or onto any square touching them — and the key turns, the gate opens and the key is gone.
- A locked **room** door is different: you turn that key deliberately, standing next to the door.
