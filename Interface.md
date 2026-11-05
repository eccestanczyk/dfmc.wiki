# Interface

Source of the public wiki page https://github.com/eccestanczyk/dfmc/wiki/Interface. Binding rules live in `docs/spec-ui.md`.

## Screen corners
- **Top-left**: the floor and its name, the stairs gate and your run Scrap and Ichor; hover it for the full rundown.
- **Bottom-left**: your mon's face, HP, SP and the XP strip, with your statuses beside the health bar.
- **Bottom-middle**: the four ability slots (1–4 / pad face buttons), the item quickslots beside them, and the context action just above them when there is something to do.
- Your bound creature walks with you around Geistburg and the void chamber — it follows your path a step behind, taking the route you took around buildings rather than cutting corners, and turning to face the way it is going.
- Everyone in town — you, your creature and the townsfolk — breathes gently while standing still, and passes behind a building or a prop until you are south of its base.
- The buildings in Geistburg are solid across their whole base: you cannot walk into one or stand on its picture, you walk round it, and you are only ever drawn behind a building when you are north of it.
- Browser zoom (Ctrl +/−) does not change the game's size; use the camera zoom instead.
- **Bottom-right**: **Bag** (the sack) in the corner, the **Settings** wheel to its left, **Report a bug** above the Bag, and a small camera button left of the wheel that opens a zoom slider; the mouse wheel over the game zooms too, and so does pinching it with two fingers on a phone, separately for the dungeon and the town, and it is remembered. Tap anywhere off the slider to put it away; opening any panel (the bag, the map, a shop) puts it away too. In Geistburg the ground and the buildings zoom together, so pulling the camera back never leaves the town floating on the mist.
- **Top-right**: the **minimap**, a fullscreen button under it, then the All-seeing Eye panel once an Eye has been used on the floor.

## The look of panels
- **The button you came for stays on screen.** On a short screen a panel's body scrolls, and its main button (Descend, Buy, Send, Enter the den, the Reckoning's way home, the Soulweaver's three feeds with the ichor you hold) sits on a dark bar pinned to the panel's bottom. A button you cannot use yet turns to grey stone.
- **The interface is judged at the screens players use**: a phone upright (360 × 660) and sideways (800 × 360), a foldable (690 × 829), a laptop (1536 × 729), and desktops at 1423 × 687, 1920 × 945 and 2560 × 1271.
- **A floor banner and the short news line never overlap**: while a banner is up, the news lines hang just under it, and return to their place when it goes.
- **A town place name stays on screen**: when its building stands at the edge of the view, the name slides just inside the edge instead of being cut off.
- **On a phone or a foldable, choice cards show no keyboard keys** — only their buttons (a pad still shows its own).
- **In the void chamber the spoken line sits above the room**, clear of its door, and the room fills more of a large screen.
- Every panel — the map, the bag, the log, the mon sheet, the boss card, the town's shops, the bank, the Breeding Pens and the settings — sits in one iron-and-bone frame whose edge smoulders faintly, over a dark veil where a slow miasma breathes.
- **Dimensional traveler levels** — a creature that came over from Herumon Tower (the Steam builds share a folder; the Tower sends a signed copy, once per creature, and nothing ever goes back) shows a line under its level on the mon sheet and on its roster card: *Dimensional traveler levels — Tower 13 · Dungeon 20*, its level when it left and its level here. When such a creature reaches level 50 in the Dungeon it earns the **Dimensional Traveler** tag beside its name. The web build has no shared folder and shows none of this.
- One kind of button everywhere: iron for ordinary actions, blood for the one action a panel exists for, plain text for row actions. A button darkens and sinks when pressed, fades when it cannot be used, and shows a thin gold ring when the keyboard or a pad is on it.
- Tabs are dimmed iron plates; the open one lifts and is underlined in gold. An empty place (a free slot, an empty list) is a socket carved into the panel, never a dashed box.
- Nothing on a panel is white: bone is the brightest colour, and the item grade colours are muted — spent grey, verdigris, slate, bruise, ember, blood, bone, storm and void, in the familiar order. The darkest of them (Void and Abyssal) are lifted just enough that their edge still reads against the panel, and a grade's name is lifted a little further so it reads as text.
- The title screen's flames and the glow on the title are the same smouldering ember as every fire in the game — no gold.
- With reduced motion on (your system's setting), the smoulder and the breath stand still.
- **Who keeps each place.** Under a service panel's title sits the one who keeps it: Deca the Soulweaver, the Chandler,
  the Kasha, and in the dungeon the Slagwright over his forge, each with a small round portrait and one line (the strip never repeats the panel's title: under THE SOULWEAVER it reads just "Deca"). The rules of each panel sit behind the `?` beside its section header. The entrance, the roster and the bank have no keeper, so
  they carry an inscription instead. A mon's portrait is the same round bone-ringed well everywhere: washed in its soul
  grade's colour, greyed and slashed in blood when it is dead, veiled in ash while it waits in a pen.
- **The roster and Compare.** The roster is a grid of cards: portrait, line, level, soul grade, gear, an XP strip and a
  seal that says its reason in words — Ready, Penned, or Dead — so a phone can read it too. A dead mon's corpse is
  already waiting at the Soulweaver: the Kasha brings every fallen mon home, so there is no body to go back down for. Tap a card to bind that mon. Press **Compare**, then tap another card: your bound mon
  (A) and that one (B) sit side by side, level, soul grade, HP, SP, Attack, Defense and Speed, with B's difference as
  ▲ +n or ▼ −n. The numbers are the ones each would walk into the dungeon with, soul grade and worn gear included.
  Tapping does not change which mon is bound; Close or Esc puts Compare away.
- **The screen around the board is made the same way.** The ability slots are dark iron sockets, so the move's icon
  is the brightest thing on the bar. A slot cooling down fills with purple ichor that drains a step with each of your
  actions, with the count over it. A slot that has just come ready kindles once and keeps a faint ember edge. A move
  you have not learned yet is an empty socket with a dim lock and the level it opens at.
- Your HP, SP and XP bars sit on a small iron plate: HP in blood, SP in bruise purple, XP in bone. Your mon's face is
  in a bone ring. The floor's name, the minimap, the short news line at the top and every hover card sit on the same
  kind of plate.
- While Haste or Slow is on you, its badge sits as a small tab on the plate's top-right corner, so the XP strip and your level stay on one line.

## Minimap
- Shows only what you have explored: every explored floor cell as a pale square, brighter where your light reaches; water (blue), lava (orange), rubble (grey).
- **One colour code on the minimap and the full map, and red means shut, green means open.** The colours are the game's own muted blood, verdigris, bile and bruise, brightened just enough to find on the map, and the colour-blind palette moves them with everything else. The stairs once you have seen them (treads: red while sealed, green once open); levers are rings, red until thrown and green after; a pressure plate is a disc with a mark on it — dark red carrying a light down arrow until it is pressed, dark green carrying a light check once it is; a locked door is a red keyhole; an effigy is a small standing figure; an offering shrine is an altar with a flame, green until you have spent it and red after; other items you have seen are green dots and keys are gold diamonds (you are the round gold dot); revealed traps are red blocks and sprung ones the same block hollow, so a spent trap never looks like a lever's ring.
- Enemies appear only while they stand in your light (red dots; bosses bigger). The All-seeing Eye tells you *how many* are on the floor; the minimap only ever shows *where* the ones you can see are.
- **Both maps show the part of the floor you have explored, not the whole floor.** The minimap's window and the full map's field fit what you have seen, with a margin of two squares and never narrower than 24, and they grow as you explore — so the known part fills the map instead of sitting in a corner of an empty floor. A faint line along a side means that side is the floor's edge; the frame alone means the known part ends there. Nothing you have seen ever leaves either map.
- You are the gold dot. Tap the minimap — or press **Tab** — to open the full map, where you can plot an auto-walk. On a desktop the full map stands as tall as its key beside it.
- **Right-click a square on the minimap** to plot a walk to it without opening anything; right-click it again to take it. The route appears as gold pips on the minimap with the destination ringed, and it obeys the same rules as any other auto-walk — explored ground only, and never while something is watching. (Mouse only: the minimap is too small to aim at on a phone.) The full map shows everything the minimap knows, in the same colour code: items (green), keys (gold), revealed traps (red blocks) and sprung ones (red rings), levers (red until thrown, green after) and plates (a down arrow until pressed, a check after), stairs (red while sealed, green once open), locked doors (red keyholes), effigies, offering shrines, enemies in view. **The key beside it shows those icons themselves** rather than describing them in words, with both states side by side for the things that have two — so what the key shows is always what the maps draw. Every marker — you, enemies, items, keys, traps and sprung traps included — is one and the same drawing on the minimap, the full map and the key: same shape, same colour.
- **The size button under the map** (beside the fullscreen button) opens a small card to the map's left: a slider from 50 % to 200 %, **Reset**, and **Hide** — which folds the map down to the small button that still opens the full map — or **Show**, which brings it back at its usual size. The map never grows wider than the room beside the floor plate or taller than 40 % of the screen, so on a phone held upright the slider mostly shrinks it. The same slider is in Settings → Interface as **Minimap size**; a tap anywhere else closes the card.
- **Floor effects** sit to the left of the minimap: one round badge per effect this floor carries, the same dark well as the statuses by your bars. Hover it — or tap it, on a phone — for its name and what it does; the card opens to the badge's left, clear of the minimap. On **B0 to B5** — the Halls of beginning included — that is the **Diaphanous Miasma**: *Enemies have 30% less all stats.*
- **The short line at the top** — the item you just used and what it does, and the other small news — wraps onto a second line on a narrow screen instead of running off it. Nothing in it is ever cut short.

## Statuses and keys
- Anything on you shows as an icon beside your health bar with the number of your own actions it has left: **what helps you sits above the bar** (beside your mon's face), **what works against you hangs below it**. Ground you are standing in — a glyph, a ward — shows there too, with a gold ring, for as long as you stand in it; a glyph whose bite has not landed yet counts the glyph's own remaining life instead. A **cloud** — ground that thins turn by turn, like a spore cloud or embers — says on its card how thick it still is, and the bite its first line names is the bite it has left in it, not the one it started with.
- **Hover an icon — or tap it, on a phone — for its card**: what it does, how long it has left, and **what put it there** — the move, the item, the trap or the ground it came from. The card opens to the **right** of your health and SP bars, never over them.
- **Point at an enemy to see what is on it.** An enemy carrying a buff or a debuff — the crack your Cairnstone left, the slow of a Frost Vial, your glyph under its feet — opens a card when you hover it: its name, then one row per effect with the same icon and count as your own, what it does, how many of **its** actions it has left, and what put it there. Nothing is drawn over the enemy's own health bar; an enemy with nothing on it just shows its name.
- **Each glyph is its own icon, titled with its own name.** Stand in a Glyph of Enfeeblement and an Exposing ground at once and you carry two icons, *Glyph of Enfeeblement* and the other by its name; the same glyph biting again only resets its count.
- **A hold counts tries, not actions.** Frozen by a snare, a Frost Vial or pitch, the icon's number is how many **steps** it takes to break free; waiting or swinging in place does not move it.
- **Sleep is an icon too.** Put to sleep, you carry a *Sleep* icon below the bar with how many of your actions it has left and what cast it, like any other debuff; it ends when the count runs out, when you are struck, or when a cure takes it.
- A **Panacea** clears everything working against you and leaves what is helping. It is the rarest vial in the dungeon and never appears above the first zone's floors.
- **Confused** hangs below the bar with the curse glyph while it lasts, and a red **?** stands over your beast's head the whole time, pulsing slowly (held still under Reduce motion); it goes with the action the confusion ends on. Each action you try becomes a stumble — a step any way, or any move you have ready fired blind — and the line says *you reel*, *you lash out blindly* or *you stagger in place*. Only a cure (Bile Salts, a Panacea, a cleansing move) goes where you aim it. See Items § Confusion.
- A **key** you are carrying sits to the right of your health bar: gold for a floor key, pale for a door key.
- **Kinship.** Some abilities carried a "<Type> allies gain +N%" line from Herumon Tower. There are no allies here, so each of those moves has a Kinship of its own instead, shaped by what the line did. A **Rally** puts the full number on your next attack. A **Call**, **Ward** or **Aegis** is an "instead" line's second mode: fire the move at an empty cell and the buff lands on you rather than the debuff on them. **Plating** is the Defense number on you, and attackers take that share of their damage back. **Stride** is the Speed stage, and one debuff shaken off. **Mend** heals you from the damage the move deals. A snare-setter's Kinship pays out when its snare springs. The ability sheet says exactly what you get ("Kinship · Rally: your next attack within 3t deals +15% more."), and the badge above your health bar carries the kind's name.

## Fog of war
- The floor is under a field of drifting smoke. Getting close clears it, and **once a patch is gone it is gone** — walking out of a room never brings it back.
- Clearing is measured **through the floor**: walls hold the smoke back, and a room you have never set foot in keeps its fog however close you walk past the outside of it.
- The fog runs past the edges of the map and thins out there, so it ends in torn smoke a few tiles beyond the map, never in a straight line. Light a room on the map's border and the smoke drains beside it like anywhere else.

## Bug reports
The bug button and its panel stay on top of every menu, card and window, and the button always works — report from wherever you are. With a panel open, the button moves into that panel's header beside Close, so it never covers what you are reading; when a townsperson speaks to you it moves into their dialogue frame, at the left of its buttons.
- Report a bug (bottom-right, above the Bag): pick a kind, write what happened, Send. The kinds sit on one row, every name whole even on a phone, and Send stays in view at the foot of the form on even the shortest landscape screen — the text box is what gives way. The floor, your mon and the last messages go with it automatically; a **screenshot** goes with it if you tick the box above Send — the report panel steps out of the way for the picture, so it shows the game, not the form. You see "Sent. Thank you." and nothing else.
- Full detail, including what the screenshot does and why it is a tick-box: **[[Reporting-Bugs]]**.

## Bag and items
- **The bag sorts itself.** A strip of chips stands above it — **All**, then one chip for each kind of thing you carry, with its count: **On yourself** (potions, ethers, the Lens, the Bone Whistle…), **Thrown** (darts, vials, spores, runes, stones — anything you aim), **Laid** (glyphs, clouds, mines and fuses), **Gear**, **Eggs**, **Remains** and **Passive** (the Soul Anchor and keys, which have nothing to use). Under All the bag shows every kind under its own header, in that order; tap a chip and only that kind shows. The chip goes back to All each time you open the bag. On a phone the strip slides sideways under your thumb. **Grid | List** at the strip's end: Grid is the tiles; List lays each thing as a row with what it does written beside its name, which is the view for a full bag. The game remembers Grid or List (it is also the **Bag view** row under Settings › Interface). The strip and the Worn column stay put while the tiles scroll under them. The town inventory's Carried and Bank tabs sort themselves the same way; the Eggs tab is one kind and has no chips.
- The bag is a grid of tiles, the same tile as everywhere else items are shown: the art, the name, and one badge in the corner (how many you hold, or a piece's tier). **Tap a tile, or press Enter on it, to open its window**: what it does, and its buttons: **Use** (or **Aim**), **Slot**, (an egg has none — it is carried out and hatched in Geistburg), and for gear **Equip**, compared with what you wear in that slot. Using from the bag is two taps; the quickslots are the one-tap way. Gear tiles are ordered best first (grade, then tier, then refinement, then slot) and edged in their grade colour; hovering one compares it with what you wear. Everything you find is fully read on pickup — there is no appraising. A piece shows its +N only once it has been refined; the three worn slots sit beside the grid, and an empty one is a dark socket named by its slot. An empty bag says what goes in it: whatever you step on in the halls, the pack you set at the entrance — and not Scrap or Ichor, which go to your purse.
- Hover (or focus) any row for its details — what a consumable does, a piece's lines. **Click a row to open those details as a window** in the middle of the screen: it stays until its ✕, Esc, or a click anywhere outside it. The row's buttons still do their own job. Items on the floor use the same icons.

- **Tap a Worn slot** — in the bag's Worn column or in the stat sheet's Gear — to see what you carry that fits it: the piece you wear (or "Nothing worn here"), then every piece for that slot, best first. Each shows ▲ or ▼ and how much its main stat beats or trails what you wear (its tier, when the slot is empty). Tap one and it goes on at once; the one it replaces goes back into the bag. Nothing fits? The window says so. It costs no turn, like Equip.

## Reading the screen
Bottom-left: HP, SP and an XP strip that fills toward the next level, with the mon's face just above them on the left. Tap the face for the stat sheet — level and XP, HP/SP, Attack, Defense, Speed and Utility with their grades, the creature's description, and its four abilities with what each does and when it upgrades. Each stat is one row: its value, and its grade as ten small sockets with that many filled; on any screen at least 1000 pixels wide the portrait, level and worn gear stand on the left and the stats and abilities on the right.
- Top left: the floor and its name; under it the stairs gate and your run Scrap and Ichor. Hover it for the full rundown — the gate's rule appears there, as on the plate, only once you have stood on the sealed stairs. (The next-checkpoint figure is gone; the entrance menu is where checkpoints are read.)
- Town panels keep their rules behind a small **?** — hover or focus it.
- **The line that flashes at the top tells you what a thing is and what it does**, and nothing more: use a
  Taunting Totem and it reads *"Taunting Totem — 96 HP for 5 turns; enemies take it as their mark"*. The numbers
  are the real ones — that HP is whatever the totem actually got on the floor you are standing on, so it grows as
  you go down — and you get one line per action, not two.
- **Floors and corridors are two materials, not a grid of tiles.** Rooms alternate between the zone's two floor
  surfaces, and corridors always carry the first one, so about half the rooms read differently from the corridor
  that reaches them. Where they meet, the corridor's floor carries a short way into the room and fades out across
  roughly a third of that first square, so the two surfaces run into each other instead of meeting on a line.

## Quickslots
In the bag, open an item's window and press **Slot** to put it on a quickslot; once slotted its tile shows the key in its top-left corner, and the window's button reads **Unslot [7]** to take it off.
- Slots 5–12 on the action bar hold items. In the bag, press **Slot** on an item and a window shows all twelve slots — pick where it goes (a taken slot is swapped out). Press the key that then shows on the button to take it off. Keys 5 and 6 are the first row; 7 8 9 0 - = add a second, smaller row of six.
- A slot keeps its item's icon when you run out — wholly grey and still (a potion stops bubbling) until you carry one again.
- The item fills its slot; the key sits in the top-left corner and the count in the bottom-right, small, clear of the item itself.
- Aiming an item that takes more than one cell — the three effigies — draws every cell it will take: the block it stands on is outlined in gold around the cell you aim at, and the ring on that cell turns red where no block fits.

## Picking things up
When you walk onto something and take it, a short line names it — with its picture — right above your ability buttons, and fades after a couple of seconds. What a beaten enemy drops is not announced: the pieces lie on the floor where it fell (the Message log key still lists them).

## Loading
The game opens on a loading screen and shows one on every floor arrival — the gold alchemical circle turning over the floor's name — until everything on the other side has loaded. The circle keeps turning even while the game is at its busiest loading in, so a still ring means something is wrong rather than something is slow.

## Fog and memory
What you see now is lit. What you have seen is drawn dimmed. What you have never seen is under the smoke (see Fog of war above). Examine (long-press) tells you only what the map shows: under the smoke it says "unexplored", and in a dimmed room it names the ground and what you remember, never a creature you cannot see.

## Saves
The game saves itself after every action you take and whenever you arrive on a floor — there is no save slot and no load button. (Settings → System can copy the save to a file to carry it to another device; that copy can never take a run back to an earlier point, see below.) Close or reload the game mid-run and it comes back on the same floor, on the same tile, with the same enemies and items; the enemies' pending moves play out from the save first. Dying or returning to Geistburg ends the run save; the town then loads at its fixed spawn.

## Arriving on a floor
A loading screen shows the floor, its name, the zone and a tip while the floor is laid out. Nothing moves under it; you get control back when it fades.

## Cutscenes
Every speaker talks in the same frame: a thin bone border on dark parchment, the speaker's face in a round bone-ringed well, their name on a soot plate and their trade beside it. Scenes use it at the bottom of the screen; so does a building whose keeper is missing — walk up to it and it tells you, in that frame, where they were last seen (*"Rutherford, the Chemist, was last seen around B30 in the Dungeon."*), and opens nothing until they are home. While they speak the town behind dims, as under any panel. A keeper you have never met shows a blood-red rune ring where the face would be. The line keeps a book's measure — about fifty-five letters a line on any screen, never a narrow column on a large monitor. Leave, Esc, B or a tap outside closes it. A family building opens with its first keeper home; each later one adds their own bench or shelf.

The first time you stand in Geistburg, Deca greets you — the arrival plays itself, once. The city's name sits in the top corner (Geistburg, City of Souls); it is not also spoken over the town when you arrive. While a line is spoken over the town, or the floor banner or the advancement scene is up, the names over the buildings fade so the line reads alone, and come back when it ends.

When a scene plays, the rest of the interface hides and a dialogue box sits at the bottom of the screen with the speakers' portraits and name cards on its top edge; lines are voiced and the text appears as it is spoken. Click, tap, Enter or Space completes the line and then moves to the next; any input shows a Skip button bottom-right (Esc skips too). A skipped scene counts as seen. The box is always the same size, whatever the screen; a long speech is broken into pages, and a small arrow at its corner means there is more to read — tap to go on. With **Dialogue advance** on **Manual** the arrow shows under every finished line, since every line waits for you. A speaker's title sits on a dark band so it reads off the stone.

On a gamepad, A advances a scene and B or Start skips it; the stick does nothing under a scene. Any button dismisses a card (the death card, the cleared card), and in the starter chamber A asks and then binds, B backs out — the chamber says so under its buttons on a pad. The stairs card answers A descend, B stay; the town portal's card answers A return to Geistburg, B stay; and on a pad their buttons and hints show those letters instead of keys. X answers no card.
- A bruise-violet miasma runs along Geistburg's castle edges — south, east and west, and around the west walkway — so the city floats on it rather than on any ground you can reach. The game draws it by default; the classic renderer (`?render=dom`, kept as the fallback for a browser without WebGL and as a safety switch) shows the castle without it.
- The miasma, in the town and over the halls, is drawn the way the shader site it was learnt from draws its own: at half a screen pixel, scaled up (it is soft, so nothing is lost), and redrawn ten times a second — measured, a step at ten a second changes the picture no more than one at thirty. On a phone it now does about a thirteenth of the work it did.

## Traps and the interact button
- A revealed trap tells you what it is: hover it with the mouse, or stand on it, and its name appears with **(active)** or **(inactive)** underneath — active means it can still spring, inactive means it is spent.
- The interact button is the circle centred just above your slot bar. It appears only when there is something to do, and its hotkey is on the badge. **The icon tells you what it will do**: an **eye** to inspect, a **hand** to throw a lever, a **down arrow** to take the stairs, a **key** to unlock a door, an **arch** to take the portal home. The button is a painted iron disc now, and it **glows softly** while there is something to do (Reduce motion stills the glow).
- **You can click the thing itself.** Beside a lever, a locked door, an effigy, a shrine, the stairs or the portal, click or tap it and that is the press. Far from it, the first click plots the walk and says what it will do ("4 steps — click again to throw the lever"); the second click walks you there and does it — on mouse and on touch alike. Any stop on the way (an enemy appearing, a hit, a trap, a key press) ends the walk and nothing is done. A locked door you reach without its key only tells you where the key is. A pressure plate or a trap is never "a thing": a click on one walks you there as any floor tile does.

- **Pressing a slot again fires it.** That is true of an item on a quickslot exactly as it is of an ability: the first press opens the aim, the second commits it on whatever you are pointing at. If the mouse is pointing somewhere the move cannot go, the second press cancels the aim instead. With no mouse — keyboard, pad or a phone — it fires on the cursor cell, the one drawn highlighted.

## Pause, death and the Reckoning
- **Esc, the settings wheel and Start open the pause menu**: Resume, Settings, Bestiary, Glossary, Report a bug, and in the halls **Abandon run**. While it is up nothing reaches the board: keys, taps and the pad move nothing and no turn passes. Esc backs out of Settings to the pause menu, and Esc again resumes.
- **Abandoning asks you to type FORSAKE.** The run then ends exactly as a death would: the mon falls where it stands, the Kasha drags it home with its gear and its bag, and the Kasha keeps the Scrap and Ichor you had not banked. Only the town portal beside the stairs or a Homeward Orb walk you out with your purse.
- **Every run ends on the Reckoning**: the floors you went through, what you slew, the spoils you picked up, the Ichor you drew, and two columns — what was **banked** (at a checkpoint, on the walk out, or brought home by the Kasha after a death) and, after a death, **the Kasha's fare**: the unbanked Scrap and Ichor it kept. A death shows it over the blood and ink as your mon's portrait greys; a walk-out shows it on arrival in Geistburg.
- **The boss card** names the lord, gives one line about it, its level, HP, soul grade, the beasts beside it and its moves (hover or focus a move for its numbers), and one button into the den.
- **The Bestiary** (pause menu, in the halls and in Geistburg) holds every creature you have seen on this save, grouped by its line: its portrait, its stage, the floor and zone where you first met it, and how many have died. The ones you have not met yet are black silhouettes marked "???". At the top: how many of the 300 you have seen, and how many you have slain. On a desktop screen it shows two lines side by side; on a phone, one.
- **The Glossary** (pause menu, after the Bestiary; also Settings → Accessibility → Codex / glossary) lists every status and every kind of ground the game's underlined words explain, grouped by kind, with the game's own numbers.

## Combat log
- A strip bottom left, above your HP, writes every blow, status, miss, kill, pickup and trap as it happens, with the game's own numbers: ember for damage you deal, blood for damage you take, green for healing, the status's own colour for a status, bone for a kill, gold for loot, ash for a miss. It shows the last four lines, the older ones fainter. **Tap it, or press L**, for the last fifty; **Fold**, L or Esc puts it away. It is on at a desk and off at first on a phone — **Settings → Interface → Combat log** turns it on or off, and L opens it either way. It is separate from the message log (M), which holds the game's announcements.
- **How much it says** — Settings › Interface › **Combat log detail**: **Normal** writes every line; **Brief** keeps only what you do and what is done to you (your blows, the blows and bleeding you take, what lands on you, kills, pickups, the traps under you) and drops misses, other creatures' bleeding and statuses renewing; **Verbose** writes Normal's lines with the numbers behind each — *crit* and the multiplier on a blow, a status's strength. Switching it rewrites the lines already there.

## Settings
- **Settings is a set of tabs**: Audio, Language, Display, Gameplay, Combat, Controls, Accessibility, Assist, Interface and System. Every setting has one line under it saying what it does, and every tab with settings has a **Defaults** button that puts only that tab back; the keys have their own **Key defaults**. **System → Reset all settings** puts every tab back without touching your run, your hub or your keys. Everything is remembered between runs, even through a death.
- **Sliders are ichor gauges and switches are sigils.** A gauge fills with violet ichor up to its bone peg. Drag it, or Tab to it and use the arrow keys, Home and End. A switch's diamond sigil is inked in ichor when it is on and grey ash when it is off; Space or Enter flips it. Everything in the panel can be reached with Tab and shows a gold ring when it has focus. On a phone every control is at least a finger tall, and each slider takes the full width under its name.

## System
- **Export save** downloads one file holding your beasts, the bank, the run in progress, your settings and your keys. **Import save** loads such a file — on a new phone or computer, say. It checks the whole file before it writes anything, asks before it replaces a save you already have, and then restarts the game. It refuses a file from a run that has ended, or one older than where that run has already got on this device: the file moves a run, it never rewinds one. The full-game unlock is never in the file.
- **Delete all data** erases the run, your beasts, the bank, every setting, your keys and the first-time hints on this device. Type **DELETE** to confirm; anything else deletes nothing. The unlock stays.
- **Bug report includes screenshot / state** — on, a report you send from the game carries its screenshots, where you are and the last lines of the log. Off, it sends only what you write and any errors the browser caught.
- **Frame-rate cap** — 30, 60 (the default), 120 or Uncapped: the most frames a second the world is drawn. Lower saves a phone's battery.
- **Battery saver** — one switch for 30 frames a second, no particles, low decoration, no idle animation and a lower render resolution. Turn it off and every one of those settings is back as you left it.
- **Pause rendering when idle** (on by default) — after 10 seconds with no key, click or touch and nothing on the board moving, the game stops redrawing it. Any input starts it again at once; a scene or a turn never pauses.
- **Credits** — the last row: *Open* lists every music track or sound used under a credit licence (Creative Commons Attribution 4.0), one line each, with its title, author and source. Close or Esc goes back to Settings. Today every sound is public domain or made for the game, so it says no credit is needed yet ([Audio](Audio)).

## Gameplay
None of these changes what happens — only how fast you see it, and what the game stops or asks before you act.
- **Animation speed** — how fast your beast's steps, blows and throws play, from 0.5× to 3×. Walking keeps pace with the steps, so 2× also walks twice as fast.
- **Enemy-pass speed** — how fast the enemies' turns play after yours. 2× is the usual pace; **Instant** puts every enemy down at once and the log sums up the damage they did you.
- **Fast-forward** — hold **Shift** (Settings → Controls can move it) and everything plays four times faster until you let go. Your quickslots still work while you hold it. On the Controls tab you can make it a toggle instead: one press on, the next off.
- **Skip off-screen enemy moves** — an enemy out in the dark costs no time on screen when it acts.
- **Movement step delay** — a pause on every tile when you hold a direction or walk to a tapped tile, if you like to watch each step.
- **Interrupt travel** — a walk to a tapped tile will not start, and stops, while an enemy is in the light; a walk or a held direction stops when you are hurt. Either can be turned off.
- **Click / tap-to-move pathing** — click a far tile and you walk there at once; on touch, tap it to see the route and tap it again to walk. The route never crosses a trap you know about. Off, a far tap takes one step toward it.
- **Remember last target** — an ability opens aimed at the last enemy you used one on, while it lives and you can see it.
- **Tutorial hints** — All shows a hint until you have done what it teaches; New only shows each one once; Off hides them. **Reset hints** shows them all again.
- **Confirm a harmful zone** — the game asks before you step into a glyph that would bite you, fire, a harmful cloud or lava. Walking on inside a cloud you are already in does not ask again. A trap never asks, not even one you can see: step on and it springs, and its banner says what it did (the old *Confirm a revealed trap* setting is gone).
- **Confirm leaving the floor** — the stairs ask before you go down and tell you how much loot is still lying where you have been. Off, you go straight down, on every floor. The town portal always asks before it takes you home.
- **Confirm the last of a stack** — off unless you turn it on: asks before you use your last one of an item.
- **Low-HP warning** — at or under this share of your HP your portrait bleeds and a walk to a tapped tile will not start.
- **Mis-tap guard (touch)** — on a phone, a tap that would step or wait must be tapped twice, or held a moment.

## Combat
What the game already knows, shown or hidden. Nothing here changes a blow, and nothing shows what the dark hides — only you and the enemies in the light.
- **Damage numbers** — Off, Simple or Detailed. Detailed adds **crit** and a multiplier like **×1.5**: there are no element types on a blow, so gear, statuses and the target's own defences fold into that one number — above 1 the target is weak to you, below 1 it resists. A hit on an immune target says **immune**. **Damage number size** makes them bigger or smaller. The numbers draw over every body and health bar, so a blow on a big creature is never hidden behind it, but never over the fog: a fight you cannot see prints nothing.
- **Intent preview** — Off, On hover (the usual), On click or Always: what an enemy in sight will do with its next move if you wait: the cells it will strike are outlined in red, the cell it will step to in gold. Move, and it may change its mind. A sleeping, confused or stunned enemy shows nothing. On hover it is the enemy you point at — on a touch screen, long-press an enemy and it shows until your next move; Always marks every enemy in sight, all the time.
- **Attack preview** — while you aim, each body your blow reaches shows the damage it would take (**5–6**: the low and high end of the roll), **KO** if even the low roll kills it, **→** if it gets moved, and the cell a push lands it on is outlined in ice. Blows never miss in this game — a body that cannot be hurt by it says **immune**.
- **Turn-order bar** — under the floor plate, the next 5 (or 10) turns: you in gold, the enemies in sight in red, a sleeping one dimmed. A fast enemy can appear twice before your next turn.
- **Enemy HP bars** — Always (the usual), only once an enemy is hurt, or only when you point at it. On a touch screen, long-press an enemy and its bar shows until your next move.
- **Status icons over units** — off unless you turn it on (an enemy's statuses are in its hover card): small icons above each body's health bar, with their own size slider.
- **Threat range** — the cells an enemy can step into (gold) or strike (red) with its next move: the one you point at, or every enemy in sight with Always. On a touch screen, long-press an enemy (or tap it under Single-pointer Read) and its threat shows until your next move; on a gamepad, use Always.
- **On click** (both rows above): click or tap an enemy and its marks show — the click does nothing else — and they stay while you act, until you click or tap anywhere else, or the same enemy again. Pointing at an enemy shows nothing in this mode.

## Controls
The keys first (see **Remapping the keys** below), then how a key, a finger and your phone reach the game. None of it changes what an action does.
- **Key repeat delay** and **rate** — hold a direction and your beast takes one step, waits the delay (300 ms), then walks on at the rate (8 steps a second). A step is never cut short, so to walk faster than your beast's stride, raise **Animation speed** on the Gameplay tab.
- **Input buffer** — keys you press while a trap or a summoning plays out are kept (2 of them, or 1, or all, or none with Off) and taken in order once it is over.
- **Fast-forward key** — Hold (fast while the key is down) or Toggle (one press on, the next off).
- **Long-press duration** — how long you hold a finger on a tile before it tells you what is there, or on an ability before its details open (400 ms).
- **Touch target size** — makes the ability and item slots and the D-pad bigger, up to 150 %, as far as the screen has room for six slots in a row.
- **On-screen D-pad** — four arrows on every screen you walk: the halls, the chamber and Geistburg. On the left (above your health in the halls, above your beast's name in town) or the right (above the settings wheel). Tap for one step; hold to keep walking — in town, hold to walk the way the keys do.
- **Handedness** — Left mirrors the slot bar: your items come first and your abilities sit at the far end.
- **Haptics** — your phone buzzes when your beast is hit, when a trap springs under it and when it levels up; **Haptic strength** makes the buzz shorter. iPhones' browsers cannot buzz, so the two rows are not shown there.

## Accessibility
Four **presets** at the top — **Vision**, **Hearing**, **Motion**, **Motor** — each switch a handful of the rows below, which you can then change one by one. Below the tab's own rows, **Also on other tabs** repeats the settings from other tabs that help the same people (mono, subtitles, shake, animation speed, key repeat…): change one here and it changes there too.
- **UI scale** — the whole HUD, the slot bar and the menus, 75 to 200 %; it never grows past what fits your screen, so it grows most on a landscape phone, a tablet or a computer; on a phone held upright the minimap shrinks to make room, so it grows there too. **Text size** grows the words you read (toasts, tips, item and ability cards, the dialogue) without growing the HUD.
- **Font** — Atkinson Hyperlegible, OpenDyslexic or your system's font for every text except the logo.
- **Colour-blind palette** — Protanopia, Deuteranopia or Tritanopia recolour the board: you and the cells an enemy will step to turn blue (green under Tritanopia), enemies and the cells they will strike vermillion, and every other colour on the board — glyphs, clouds, trap rings, item grades, the minimap — is shifted so the difference survives — never brighter than it was, so nothing glares.
- **Shapes, not colour alone** (on) — cells an enemy will strike are hatched, a plate you know shows a solid ring when it is live, a double one when it is a trap and a dotted one when it is dead, a lever's base is dashed until you know it, a spent plate is slashed, a good floor item shows its grade's letter, and the minimap crosses out sealed stairs.
- **High-contrast outlines** — a ring round every body (light for your beast, red for enemies), and with **Units + hazards + items** round items, traps, glyphs and plates too. **Background dimming** darkens the floor under them.
- **Always highlight stairs** — a gold ring and arrow on any stairs you have seen, even in the dark. **Grid lines** draws the tile borders, faint or strong.
- **Screen reader for menus** — a screen reader reads every toast, every caption and each panel or card as it opens.
- **Visual cue for every sound** (on) — a sound you cannot see the cause of (an alarm, an ambush, a lord arriving, the heartbeat, something in the dark) shows as a small icon under the top line. **Sound captions** (on the Language tab) writes every sound out — *[a trap clicks, left]*. **Directional sound indicators** points an arrow at the screen's edge toward a sound you cannot see.
- **Single-pointer mode** — **−** and **+** for zoom, and a **Read** button: tap it, then tap a tile or a slot to read it instead of holding your finger down.
- **Objective reminder** (on) — one line under the minimap saying what the floor wants: find the stairs, open them, beat the lord, or go down.
- **Reduced log noise** — hides the toasts that only confirm what you just did; damage, loot and danger always show.
- **Flash reduction** — every flash becomes a dim pulse, never more than three a second. **Reduce motion** stops the shake, the camera's glide, the idle bobbing, the backdrop's drift and the warp's spin at once; it starts on if your device asks for reduced motion.
- Nothing in the game is timed: every turn waits for you.

## Assist
Unlike every other tab, these change what happens, so each row is marked **Run modifier · recorded**. A run is played under the assists it left town with: they are saved with it, a change here waits for your next descent from town, and the tab tells you what the run you are in began under. When a run under any assist ends — in death, or walking home through the town portal or a Homeward Orb — the Reckoning names them.
- **Difficulty preset** — **Story** (you take half damage, enemies have three quarters of their health, traps do half, hidden traps shimmer), **Standard** (the game as made) or **Hard** (you take half again as much, enemies have a quarter more health, traps hit half again as hard). Move any row below and it says **Custom**.
- **Damage taken** — every wound your beast and its totems take, 25 to 200 %, except from traps.
- **Enemy HP** — the health every enemy, lord and spire is born with, 50 to 200 %. Your totems keep theirs.
- **Trap damage** — what traps, snares, mines and the rot a trap lets loose do to you, 0 to 200 %.
- **Hidden traps** — **Hidden** (the dungeon's way), **Hinted** (the ground shimmers over a hidden trap one step from your beast — it does not say which trap) or **Revealed** (every trap is drawn). This only changes what you see, never what a trap does: a trap shown this way is not one the dungeon has revealed, so shoving an enemy onto it does not spring it.

## Interface
Where the pieces of the screen sit and how much of each shows. None of it changes what happens.
- **Minimap** — **Corner** (the usual), **Large** (half again as big where your screen has room; a phone held upright keeps it at Corner's size) or **Off** (a small folded-map button stays in its place and still opens the full map).
- **Minimap size** — a slider from 50 % to 200 % (100 % the usual) on top of Corner or Large, within the room the screen has; the button under the map opens the same slider, with Reset and Hide.
- **Bag view** — **Grid** (the usual: tiles) or **List** (each thing as a row with what it does beside its name), for the bag and the town inventory alike; the Grid and List buttons above the bag set the same thing.
- **Message log position** and **Message log lines** — the game's lines stack up at the **Top** (where they always were), the **Bottom**, down the left **Side**, or nowhere with **Hidden**; up to 4 stand at once (2 to 12), each fading a moment after it arrives, so two things that happen together are two lines. In the dungeon, **M** opens the last 60 lines — under Hidden that is the only place to read them. Hidden is where the lines stand, not which lines there are: one said under Hidden still fades on its own clock, so switching back within two seconds shows it for the moment it has left.
- **Ability bar layout** — **Full** writes each ability's name on its slot (the name gives way to the countdown while the ability cools down); **Compact** (the usual) keeps the icons alone.
- **Cooldown display** — on a slot cooling down: the draining ichor **Fill**, the **Number** of your actions left, or **Both**.
- **Tooltip delay** — how long the mouse rests on something before its card opens (300 ms; 0 opens it at once). A tap, a long press, a click or the keyboard never waits. It is on the Accessibility tab too.
- **Party panel** — your beast's portrait and bars, bottom left. **HP bars only** hides the portrait (click the bars for the stat sheet); **Hidden** hides the bars too, while its statuses still show — on a phone the portrait stays, as your way into the sheet. In the dungeon **C** opens the stat sheet whatever this is set to (Settings → Controls can move it, and the log's M too).
- **Safe-area padding** — keeps the HUD clear of a notch or rounded corners. **Device** uses what your screen reports; a number puts that much room on every side instead.
- **Keyword glossary links** (on) — a status or a kind of ground named in a card or an ability's sheet is underlined (Bleed, Sleep, Held fast, Lava, Mire…): tap it, click it or rest the mouse on it to read what it does. It works in a card you have pinned or a sheet you are holding open; a card that only shows while you point at something closes as you move onto the word.
- **Pickup toasts** — the line when you pick something up, right above your ability buttons with the thing's picture: **Compact** (the usual) names it, **Full** adds what it does, **Off** says nothing. A Full line is never cut short however long it runs, and it never covers a button.
- **Level-up / evolution popups** — **Popup** plays the scene of your beast taking its next form; **Log only** changes it with a sound and a line. A level gained is always just a line.

## Display
- **Window mode** — Fullscreen hides the browser around the game; Windowed and Borderless leave fullscreen. Installed as an app, the game is already fullscreen.
- **Brightness** and **Contrast** change the world only — the floor, the creatures, the fog — never the HUD. Raise the brightness if a dark floor is hard to read on a dim phone.
- **Pixel scaling** — Smooth (the default) blends the painted art as it is drawn smaller; Crisp draws it with hard pixel edges.
- **Render resolution** — draws the world at 75 % or 50 % of your screen's pixels: softer, but lighter on a weak phone's battery and heat. It acts only on the game's world renderer, so the row is not shown on the classic view (`?render=dom`, or a device where the renderer could not start), which draws at your screen's own resolution either way.
- **Particles** — the little bursts: ice shards, potion bubbles, healing motes, the embers when a beast changes. Reduced keeps half, Off none. The fog of war is never thinned away.
- **Decoration** — Low stills the moving sky, the miasma and the lava's pulse; Full keeps them all; Auto picks Low on a touch screen.
- **Default zoom** — every floor starts at this zoom; zoom in or out during a floor and it lasts until the stairs. Zooming in, the picture is soft for a blink and snaps sharp about a third of a second after your last notch or pinch (the halls; the town keeps the size it had when you came in). **Zoom sensitivity** sets how far one wheel notch or one pinch goes.
- **Camera follow** — *Dead-zone* (the default) lets you take a step or two before the view moves; *Always centre* keeps you in the middle; *Edge only* moves the view only when you near the edge. A teleport or a new floor always centres you again.
- **Follow the acting enemy** — during the enemies' turn the view visits each one as it acts, then comes back to you. Acting again brings it straight back.
- **Screen shake** — the board shakes when a big hit lands on you, when a lord strikes you and when a trap blasts. 0 % keeps it still. The HUD never shakes.
- **Camera smoothing** — off, the view cuts to its new place instead of gliding.

## Sound
- **Settings → Audio** has a slider for each layer of sound: **Master**, **Music**, **Voices** (the spoken lines of the cutscenes and every creature's cry — drag it and you hear your mon's), and **Sound effects**, with four under it — **Attacks** (blows, casts, hits, deaths), **Effects** (steps, pickups, traps, plates, the town), **Interface** (clicks, panels, toasts) and **Alerts** (an ambush, a monster house, an alarm, a lord arriving). They are live — drag one and you hear a sound from that layer straight away.
- **Mute when the game is hidden** (on by default) silences everything while you are in another tab or app. **Mono** plays the same mix from both speakers.
- **Low-HP heartbeat**: after each of your actions that leaves you at or under the threshold (25 % of your max HP unless you move it), you hear a heartbeat. It is on the Alerts layer, so you can keep it loud with the music off.
- **Sound glossary**: a list of every sound in the game by layer, with what it means and a ▶ to hear it.
- **Every piece of music plays at the same level.** The bed under a floor, the town, the title screen and a boss room are all matched, so walking into a boss fight no longer jumps in volume and you never have to ride the slider. If you want the music louder or quieter, that is what the music slider is for, and it will hold everywhere.
- **The floor beds are the good copies.** Each of the ten zones has its own piece of music rather than one tune played everywhere, and they loop without a click or a gap.

## Language and the dialogue box
- **Settings → Language**: **Text language** and **Voice language** are chosen separately. English is the only language so far; a line not recorded in the voice language you pick is shown instead of spoken.
- **Subtitles** off hides the words of a line that is being spoken (a line nobody speaks always shows). **Speaker names** off hides who is talking.
- **Subtitle size** makes the words bigger or smaller; the box keeps its size and turns the page sooner. **Subtitle background** makes the parchment behind the words more or less solid.
- **Text speed** (Slow, Normal, Fast, Instant) is how fast a line writes itself out. **Dialogue advance** on **Manual** waits for your press after every line; on **Auto**, the **Auto-advance delay** is how long a finished line stays.

## Remapping the keys
- **Settings → Controls.** Click the key beside an action, press the new one. Esc keeps the old key, and **Key defaults** puts the whole lot back.
- **Every action has a second key**, in the Alternate column: click it and press a key, or press Backspace to clear it. The numpad works here — bind Num 8 and it is its own key, separate from the 8 on the number row.
- **Movement keys** sets all four moves at once: **WASD** (the default), **Numpad** (8 4 6 2), **vi-keys** (K H L J), or **Arrows**, which frees the letters and leaves the arrows to move you. There are four because everything in the dungeon steps up, down, left or right.
- A key can only do one thing: try to take one that is already in use and it tells you what owns it, and nothing changes.
- Three things stay put on purpose — the arrows always move, Enter always confirms, Esc always backs out, even when you move Settings to another key, and no other action can take Esc — and the number row belongs to your slots.

- **Starting up.** The turning circle is on screen from the first frame now, and it stays until whatever you are returning to is ready — the town, or the floor you were standing on. Reloading mid-run no longer flashes the starter chamber on the way past.
