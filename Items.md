# Items

A thrown Dart flies as itself, point first, to whatever it hits: pick a target, the dart flies, the hit lands, then the enemies take their turn. Aiming at an empty cell cancels the throw and keeps the Dart.

Walk onto an item to take it; the message names it — "Potion acquired", "Worn Weapon acquired", "7 Ichor acquired".

**A Potion at full health and an Ether at full ether will not be drunk.** The game says which one is already full and refuses; the vial stays in your bag and the turn is not spent. The same goes for a Panacea with nothing afflicting you, Bile Salts with a clear head, a Bone Whistle with no mine buried, and any aimed item with nothing to act on.

**Every bottle bubbles.** The Potion, the Panacea, the Ether, the Ember Vial and the Frost Vial show bubbles rising in their liquid wherever the icon is — the bag, the quickslots, the floor, the bank — and the bubbles are the colour of what the bottle does: blood red for the Potion, ember orange, ether blue, ice, and violet for the Panacea, which now wears a plain purple vial instead of a bare gem.

Source of the public wiki page https://github.com/eccestanczyk/dfmc/wiki/Items. Binding rules live in `docs/spec-consumables.md` and `docs/spec-run.md`.

## Getting out alive
- **Homeward Orb** — use it anywhere below B0 and you are in Geistburg with your bag and purse the moment it is used; no corpse. Nothing on the floor gets another move: a pack standing round you cannot kill you as you go. It is a rare drop (never above B10) and expensive in town. There is no limit on carrying them.
- **Packs and loadouts** — at the dungeon entrance you choose how many of each stored consumable to bring (up to five of a class) and can save three loadouts. Applying a loadout pulls it from the bank — what the bank holds comes out first, so **Buy missing** never spends Scrap on something already banked; if store and bank together are short, a window lists what is missing with **Buy missing** (Scrap from the bank, at the item's price), **Craft missing** (what has a recipe) and **Continue** — Buy and Craft grey out once nothing more can be done.
- **Soul Anchor** — a self-revive. Forged at the crafting table for a large sum of Scrap and Ichor; it never drops and is never sold. You can hold only one — in your store, the bank, your bag or a satchel on some floor — and the forge refuses a second while you do. It packs itself for your next descent. It cannot go on a quickslot, and it does nothing from the bag: the moment your mon would die, the anchor shatters and your mon stands up again at full HP where it fell, every status cleared. After that, the next death is real.
- **The Retrieved Corpse and the Retrieved Satchel** — a mon that dies leaves **two** things where it fell: its **Retrieved Corpse**, a bone pile, which is the mon itself and carries nothing — **it must be carried back to the Soulweaver in Geistburg before that mon can be revived at all** — and its **Retrieved Satchel**, a burlap sack holding everything it had: gear, bag and unbanked purse. The starter comes home instead and leaves only its satchel. Walk any mon onto either to shoulder it. It is **sealed**: what is inside stays inside until you reach Geistburg, where it opens and banks with everything else you carried out. You cannot use, bank or spend any of it on the way. Die on the way and it drops again, on the floor you fell on, beside your own. Several bodies on one floor lie scattered, one per room where the rooms allow, and the floor plate in the top-left corner shows how many are still down there.
- Neither works in the Halls of beginning.
- 2026-09-30 — review fix F6-12, F6-11/F6-15, R2 P4.18-02: closing the game right after entering a checkpoint's antechamber, shouldering a body or equipping from the bag now comes back exactly as you left it — the pack is not handed back twice, the body is still on your shoulder, and a piece you put on is worn and not also in the bag.

## Glyphs and the totem
- **Glyph of Enfeeblement** (the old Ward Glyph, renamed) lays a five-cell cross up to two cells ahead, over walls, for **five turns**: an enemy that steps into it or starts an action inside it hits for 20 % less. It lies on the floor as a **bruise-violet sigil that weaves itself** over its cells, with the rune **ᚾ Naudiz** (need — constraint) in its middle while it lasts, and its bag icon is a purple rune-stone carved with a heart.
- **Glyph of Warding** is its twin: same cross, same range, same five turns, and whoever stands inside takes **20 % less damage from blows** — you included. A blow is a move's hit; a bleed, a dart, a collision, a trap, a mine or burning ground still lands in full, and a ward is never counted as a debuff by anything that counts, moves or strips debuffs. Its ground is **a slow ring of bone-ash motes** with **ᛉ Algiz** (the protection rune) in the middle, and its icon is a light-blue rune-stone carved with a shield. The protection shows above your health bar as a buff, so a Panacea leaves it alone.
- **Aim one at your own feet and it covers them.** The cross is laid whole, so aiming a glyph at the cell beside you puts its fifth cell under your own mon — the wash reaches under you, and that is deliberate: your own Enfeeblement never bites you, and a Warding you lay at your feet is the one you were standing in all along. Anything that walks in later is still caught.
- Every glyph a creature's ability lays looks the same way: one soft-edged patch over its cells, never hard squares, that stops at the edge of the cells it covers and shows as strongly on every one of them — the one under your own mon included — so the floor tells you exactly where it bites; with a rune for what it does — **ᚲ Kenaz** (torch) on one that burns, **ᛜ Ingwaz** on one that slows (the slow trap's own rune), **ᚦ Thurisaz** (thorn) on one that strips Defence. And the ground itself shows what it does, whoever laid it: **burning ground** is a crust of embers breathing along its cracks, **slowing ground** grey-blue streaks dragged along the row, **exposing ground** iron scales with some of them gone. Every rune is cut in the brightest colour of its own ground.
- **Marrow Spikes** — a sheaf of splintered marrow-bone cast on the ground: the same five-cell cross as the glyphs, up to two cells ahead, for five turns, and every enemy that steps into it or starts an action in it **bleeds** 6 % of its health a turn — and keeps bleeding for two turns after it steps off. It lies as **a dark pool of blood** with a wet sheen, **ᛏ Tiwaz** (the spear point) in the middle.
- **Hex of Rot** — a tablet of plague-pit stone. Same cross, five turns, and every enemy that steps into it or starts an action in it takes **20 % more damage** from every move you use — the Warding glyph turned inside out. The flat-damage items are the exception both ways: a Dart, the Ogre Knuckles, the Tusked Skull and the other items that hit for a fixed share of your Attack hit for exactly that, in the Hex or in a Warding. **Churning bile-green rot**, with **ᛗ Mannaz** (mortal flesh) in the middle.
- **Grave Pitch** — a cracked pot of grave-pitch. Same cross, four turns, and an enemy that steps into it or starts an action in it is **held fast**: it can still swing at you from where it stands, but every step it tries is spent struggling, and the pitch takes hold again every action it starts inside — nothing walks out of it while it lasts. Once the ground fades, the last hold breaks on the third try. **Black tar that crawls**, with the snare's own **ᛁ Isa** in the middle; a body held in it shakes in place and grows no icicles — those belong to the snare.
- **Spined Carapace** — a beetle-king's shell, its rim all spines. Same cross, five turns, and every enemy that steps into it or starts an action in it **tears itself** on every blow it lands: 40 % of what it does to you comes straight back out of it. **Verdigris bramble bristling with spines**, with **ᚢ Uruz** (the goring horn) in the middle.
- **Gloomcap Puffball** — a gloomcap's fruiting body, swollen with black spore. Cast down up to two cells ahead it bursts into the same five-cell cross — but a **cloud**, not a glyph: thickest the moment it bursts and **thinning by a fifth every turn**, so an enemy that steps in or acts in it coughs blood for 8 % of its health a turn at first, then 6, 5, 3, 2, and after the fifth turn the cloud is gone. It rises and drifts on the floor, fading as it thins, blood red with **ᛏ Tiwaz** in the middle, and the chip's card tells you how thick it still is. A thing to drive enemies through early, not ground to hold. An enemy already bleeding from it keeps the thicker bite it took; the thinning cloud only keeps the bleed going.
- **Some creature ground is a cloud too.** Fire a creature lays — Flare Up, Discordant Roar — burns hardest the turn it lands and dies down to embers; the Simoom's sand-storm settles the same way. Its glow fades as it thins, so you can see how much bite is left in it before you cross.
- **Ground bites the moment you step in.** Every glyph — yours, an enemy's, a creature's burning ground — catches whatever comes to rest in it right away, walked in or shoved, pulled, swapped or blinked in: an enemy that walks into fire burns on that step, and so do you. It is still one bite per step in: the action you start next inside it is not bitten again, the ones after are. Being pushed straight *through* a glyph and out the other side does not count. Enemies do not walk round it — they charge straight through, which is what a glyph in a corridor is for. Your own bite shows the moment your mon lands on the cell, not while it is still gliding there.
- **Your own ground never bites you.** The spikes, the hex, the pitch and the carapace only ever catch enemies; only Warding covers you too. And an enemy that is held is truly held now: stuck in your ice or your pitch, it stays put and struggles, exactly as you do.
- **Taunting Totem** is placed on a cell within three. It carries about as much health as a regular creature of the floor you are on — so it is still worth throwing at the bottom of the dungeon, not just at the top; in a lord's den, where there are no regular creatures, it takes the measure of the floor just above — and it stands for five turns; every enemy within seven cells of it goes for it instead of you, walls or no walls, and goes back to hunting you the moment it falls. You cannot hit it, and its breaking is not a death — no corpse, no drop, nothing lost. It is only a lure: shoved onto a cell by an enemy it picks nothing up and sets off no trap and no monster house (a mine of yours under it still bursts), and a sleeping creature still wakes to *your* step beside it, totem or no totem. On the test bench one stands already on its own **Totems** row, built exactly as a thrown one (its health and its five turns), beside the one in the Consumables row you can pick up and throw.

## Things that move bodies
- **Rune of Pull** — aim down a straight line, up to four cells: the first body on it is yanked two cells toward you. Whatever it meets on the way — a wall, another body — stops it, and both are hurt. Pull an enemy onto a trap, or off the stairs.
- **Ogre Knuckles** — an ogre's knuckles, wrapped in its own hide. Use them on the body beside you: it takes a blow and is shoved two cells straight away from you. A wall or another body stops it short and hurts both of them.
- **Shackled Wisp** — a wraith's breath strapped into a ring of grave-stone. Aim any empty cell within three and you are standing on it. You land as if you had walked there, so whatever lies under that cell is yours: a hidden trap, an item.
- **Changeling Cowl** — a cowl with nothing inside it. Aim a body within four and the two of you have exchanged places. Not a boss, and not anything too big to fit where you stood.
- **Tusked Skull** — a beast's skull, tusks first. Aim along a straight line, up to five cells: you charge down it and stop before the first thing in your way. If that thing is a body, it is gored; a wall just stops you.
- **What a body lands on counts.** A snare you laid, or any trap that has already shown itself, springs under an enemy that is shoved, pulled or swapped onto it — and the enemy gets all of it: the maw bites it, the Healing circle heals it, a portal throws it across the floor. An enemy that walks onto one of them on its own leaves it set. A hidden dungeon trap never fires under an enemy — only under you. Only a boss cannot be moved at all.
- **Aim at nothing and you keep the item.** The Dart, the Sleep Spore, the Rune of Pull, the Knuckles and the Cowl want a body on the cell; the Wisp wants an empty one; the Carrion Heart wants an enemy in its ring. The game says so, no turn passes, and the item stays in your bag.

## Shapes you throw
Four items hit a whole shape of cells at once. The aim draws the shape before you commit, walls are never part of it, and none of them ever touches you.
- **Carrion Heart** — a heart still warm, bound in wire. Cast at your feet: every enemy standing exactly **two cells** from you — the ring just past arm's reach — lunges one cell toward you, all at once. Two bound for the same cell collide and both are hurt. No enemy in the ring, and you keep it.
- **Widow's Star** — a fist of blackened iron spines. Lob it two to four cells, over whatever stands between: it bursts in **eight rays**, two cells along every axis and every diagonal, and everything in them is hit.
- **Cairnstone** — a stone pried from a barrow-cairn. Hurled up to three cells, it splits a **3x3 block**; everything in it is hit and cracked open, taking more damage for three turns (-20% Defense).
- **Bile Fang** — a wyrm's fang with the bile-sac still full. Bite it open facing a cell beside you and the bile fans out in a **cone**: that cell, three past it, five past those.
- **Monsters have these shapes too.** Some of their moves now ring you, burst in a star, drop a block from above or breathe a cone — and a few lay the same ground as the zone items: bleeding glass, holding slime, a black mark that makes you take more, spikes that tear whoever swings inside them.

## Mines, and the whistle that sounds them
A mine is a trap you bury yourself. Aim it at a cell you can see, one or two away — bare ground, or a cell with a body standing on it — and it lies there in plain sight, a dark sac with the rune of what it will do, and **waits**. It goes off under whatever comes to rest on it: an enemy that walks onto it, one you shove, pull or swap onto it, or your own foot. When it bursts it catches **everything within one cell of it** — the thing that stepped on it, whatever stands beside it, and you, if you are standing that close. Then it lies spent, a grey circle with its rune still in it, like every sprung trap. You cannot bury one in a wall, on an effigy, or on a trap you can see that is still armed. A spent circle does not stop it, and neither does a trap hidden under the ground: the mine goes in over it, and still goes off.
- **Corpse Bloat** — a drowned thing's belly, swollen tight with corpse-gas and tied off with gut. It bursts for **30 % of the health** of everything within a cell. Its rune is the burning **ᚲ Kenaz**, in ember orange.
- **Black Cyst** — a cyst cut from a gloomcap-fed carcass, black and taut with spore. Everything within a cell **bleeds** 6 % of its health a turn for three turns. Blood red, **ᛏ Tiwaz**.
- **Gall Sac** — a gall torn whole from something that died of what it ate, still tight with bile. Everything within a cell is soaked and **rots**: it takes 25 % more damage for three turns. Rot green, **ᛗ Mannaz**.
- **Bone Whistle** — a hollow length of vertebra whittled to a mouthpiece. Blow it and **every mine you have buried that has not gone off bursts at once**, wherever it lies on the floor — each exactly as if something had stepped on it. With no mine armed the whistle is refused and stays in your bag; it is spent when it sounds.
- **A blast does not know whose it is.** Your own ground — the spikes, the hex, the pitch, the Puffball's cloud — never bites you; a mine does. Bury it ahead of you, not under your feet, and stand back before you blow the whistle.

## Confusion — when the choosing is taken from you
A confused creature does not choose. Whatever it tries, each of its actions is replaced by a **stumble**: a step to any cell it can walk to, or a **blind cast** of any move it has ready, aimed any which way — which may still land on whoever stands that way. Walled in with nothing ready, it stands and reels. The only action that goes where it is aimed is a **cure**. It wears off on its own, counted in the creature's own actions; your chip beside the health bar counts them.
- **Moonstruck Eye** — an eye cut from a moon-mad hermit, swollen and grey, kept wet in a fold of its own lid. Hurl it at one enemy you can see, up to three cells off; it bursts, and whatever it splashes sees what he saw — **confused for two turns**. Aimed at bare ground it is refused and kept.
- **Bile Salts** — salts boiled down from a hag's bile, knotted into a twist of gut-skin. One sharp breath **clears your head** and nothing else — and using them while confused is the one action that is never scrambled. With a clear head they are refused and kept. A Panacea clears confusion too, at Panacea prices; a Potion does not, and drinking one while confused is a stumble.
- **Who confuses you.** The Mirenewt's coat: *Delirium Coat* muddles you for a turn, *Waking Nightmare* for two. Enemies reel the same way you do — an Eye thrown well takes a creature's next eight actions away from it.

## Bleaching Dust — the colour taken out
Quicklime slaked in a charnel pit and ground fine with the bone it ate, kept dry in a knot of shroud-cloth. Cast it down at your feet and it settles on everything within two cells of you, you included.
- **Every enemy in the circle loses every buff** it was carrying — a war-cry, a hardening, a quickening, whatever it had raised on itself, even the kind nothing else can strip.
- **You lose every debuff** — the bleeds, the slows, the curses — save the rare kind marked as unshakeable. A totem of yours standing in the circle is cleaned the same way. Your own buffs stay.
- The word **bleached** rises over every body it touched, so you see at once how much of the circle it reached.
- With nothing to bleach in the whole circle it is refused and kept. One thing to bleach spends it.
- Rare, but not deep: it turns up from B5 down — early enough to be in your bag before Vargr, the first lord, who raises his wolves' blood on B10 — and the shop asks 40 Scrap for it.

## The three Effigies — a forge, a shop and a cart, on the floor you are standing on
All three are thrown at a cell within three, like the totem, and stand there **for the rest of that floor** — on a block of two cells by two. Walk up to one and press the interact button.

- **Slagwright Effigy** — a squat demon smith of iron and slag. He opens the **forge**: the same grade-up ladder and the same reroll the Blacksmith runs in town, at the same prices.
- **Chandler Effigy** — a tall demon shopkeep of candles, wax and gold. He opens the **shop**, and sells you back whatever your pack is short of, at the usual price. What you buy goes straight into your bag, not into your town store. He counts only what is in your bag — whatever you left in town does not count — so he fills your pack back up to what you packed and not one past it — a second Chandler two floors down sells you nothing you are already full of. (If you set no pack before you came down, he has nothing to offer you — that is worth knowing before you spend one.)
- **Kasha Effigy** — a demon cat harnessed to a cart that burns and is never consumed. Walk up to it and press **Send up to town**: every Retrieved Corpse and Retrieved Satchel you are carrying goes up to Geistburg in the cart and opens there exactly as if you had walked it home — the corpse to the Soulweaver, so the mon can be revived; the satchel's gear, worn or loose in the bag, into your inventory, its items into your store (the overflow into the bank), its Scrap and Ichor into the bank. Your own bag and purse stay on your back, still at risk. Sending takes a turn; an empty cart cannot be sent. The cat stays for the floor and hauls again if you shoulder another body.
- 2026-09-30 — review fix R12 P4.21-01, R13 P4.16-01/P4.19-01/P4.19-02, F6-53: the Kasha now brings loose gear home, the Anchor stays off quickslots and is one per player wherever it lies, a loadout takes from the bank before it buys, and the Chandler counts only your bag.

What is true of all three:
- **They need room.** Two cells by two of clear floor, with the cell you aimed at somewhere inside it — aim into a corner and the demon fills the corner. No room for him, and you keep the effigy.
- **Not in a room with an enemy in it**, asleep or awake. The smoke will not rise there, and you keep the effigy. A corridor is not a room.
- **The smith and the shopkeep spend your bank, never the Scrap you are carrying.** What is on your body can still be lost on your body; a permanent upgrade is never bought with it. The Kasha sells nothing and takes only the dead.
- **Opening one costs you nothing.** It is not a turn — nothing on the floor gets a free move while you shop.
- **Nothing walks through them.** They hold all four cells against a shove, an ambush and a warp alike.
- **Two in reach? The nearest answers.** Standing where you touch two demons at once, the button, the panel and Dismiss all mean the one nearest you — the one whose side you stand against before the one whose corner you touch — and, if they are just as near, the one you threw last.
- **One enemy blow sends them off in a puff of smoke.** Any blow that lands on any of their four cells — and an enemy whose way they bar will strike them down rather than wait behind them. Your own blows pass through them. So clear the room first, and keep it clear.
- **Dismiss.** Their panel has a Dismiss button beside Close: the demon goes in the same smoke. It takes a turn.
- **One of each per floor.** Throw a second of the same kind and the smoke has already taken — you keep the item.
- **They are gone when you take the stairs.** Where and when you spend one is the whole of the decision.

## What a kill drops
Every kill rolls three separate chances — **gear**, a **consumable** and the killed line's **egg** — and what it pays depends on what you killed:

| You killed | Gear | Consumable | Egg |
|---|---|---|---|
| an ordinary enemy | about 1 in 8 | about 2 in 5 | about 1 in 8 |
| a lord's two companions | about 1 in 4 | about 3 in 5 | about 1 in 8 |
| a mutant | always, one grade band better | about 2 in 5 | about 1 in 8 |
| a lord | always, one grade band better | about 2 in 5 | always — an egg of a line from its zone |

- **Sometimes more than one.** When a kill pays gear or a consumable, there is a one-in-five chance it pays another, and another after that — up to three of each.
- **What a kill dropped is settled the moment it dies.** The drop is part of your save: quit and come back and it is still lying there, and loading the same moment again drops the same thing. There is nothing to gain by reloading.
- **Every enemy that dies pays**, whatever killed it — your blow, a bleed you laid, a trap, the lava.
- One line names the whole drop: *"Potion, Worn Weapon ×2 and Worn Lamia Egg drop"*.

## Where drops land
Drops never pile up on one tile. If a kill pays more than one item, the extras land on the nearest free floor tiles around the body, so each is one step to pick up.

## Coming back to Geistburg
- You keep **up to five of each item** on you. Anything over five goes into the bank on arrival, and **all** your Scrap and Ichor is banked whatever the amount.
- What was banked floats up the screen as you arrive — one line per thing, with its icon, so you can see what went in without opening anything.
- The bank shows its stored items as tiles under the Scrap and Ichor. **Tap a tile to take that item out**, but only as far as five: it can never overfill you. A tile you already carry five of is dimmed, and tapping it tells you so.

## Your inventory in town
- Press **I** in Geistburg to open it. It is a grid of tiles: the art, the name, and one badge in the corner — how many you hold for an item, the tier in roman numerals for a piece of gear. Tap an item to open its window: what it does and how many you carry. On a phone, a long press on any tile opens its window without doing anything else.
- **Identical gear stacks.** Two pieces only stack if you could not tell them apart: same type, tier, grade, refinement and the same lines at the same values. Anything rolled differently keeps its own tile.
- **Grade is how many lines a piece carries**, up to nine at Void, and **no piece ever rolls the same line twice**. There are nine possible lines for each of the three types, so a Void piece really can carry one of each.
  - **Weapon** — Attack, Crit chance, Damage vs a creature type, Armour pierce, Life steal, Finisher (more damage to something nearly dead), Opener (more damage to something at full health), Crit damage, Bleed on hit.
  - **Armour** — Defense, Max HP, Heal on kill, Defense against a creature type, Thorns, flat Damage reduction, Status resistance, Heal on descend, Max HP as a percentage.
  - **Accessory** — SP max, SP on hit, SP on kill, SP drain, Sleep immunity, Stun immunity, **Floor sight** (a chance, rolled once as you arrive on a floor, that the whole floor is known at once — one floor in seven at the lowest roll, three in four at the very best; it is never certain, so the All-seeing Eye keeps its place), **Feather Steps** (a chance that walking past a sleeping enemy does not wake it — at the very best roll, it never does) and **Trap Avoidance** (a chance not to spring a trap you could not see; it is revealed instead, and stepping on it again after that will still spring it).
  - **Heal on descend** heals that share of your maximum HP each time you take the stairs down to a new floor. A checkpoint's stairs already refill you, and a run just started from Geistburg is already full, so it pays on the floors in between. Your HP otherwise carries down the stairs exactly as it was: taking the stairs never tops you up to full, whatever your gear and soul grade add to the maximum.
  - **Crit damage does nothing on its own.** It raises what a critical hit is worth, so without a Crit chance line somewhere on you, it never pays. That is the trade, not a bug.
  - 2026-09-30 — review fix F6-49, F6-36: **Status resistance** is a chance for any incoming affliction not to land — enemy moves, their counters, glyphs and clouds, traps and mines alike. A **healing-received** debuff (Cauterized, Ashen, Bled Dry) cuts every heal you get, the Potion, Life steal, Heal on kill, Heal on descend and the Healing circle included, and the green number shows what you actually got.
- The **Bank** tab sits beside Carried, with your Scrap and Ichor above both. Tap a stored item to take it out — up to five, never more.
- Clicking a piece of gear takes you to the crafting table, where it is upgraded and equipped. There your gear is the same grid: tap a piece to put it on the bench. To feed one piece to another, pick the food from the small tiles under **Feed**.
- 2026-10-02 — C81: the bag, the worn slots, the town inventory, the bank and the crafting table now share one tile and one item window.

- **Fusing keeps the same rule.** When two pieces are fused and you pick which lines to keep, the table refuses a pick with two lines of the same kind — two Attack lines, or two “Damage vs …” lines whatever creatures they name.
- **Identical means identical line by line.** A piece with Attack 3 and one with Crit chance 3, or Damage vs Beast and Damage vs Undead, or the same line at a different tier, each keep their own tile.
- **A piece of gear carries at most one line of each kind.** No more two Attack lines on the same weapon, and no more than one “Damage vs …” whatever creature it names.


## Scrap and Ichor on the floor
- Currency does not go straight into your purse. A kill leaves its **Scrap** where it fell and a broken spire leaves its own in the rubble; walk over a pile to collect it.
- Every pile shows **how much is in it** on its icon — gold for Scrap, violet for Ichor.
- Picking currency up never costs a bag slot.
- 2026-09-30 — review fix R3 P4.15-01/P4.29-01/P4.29-02/P4.29-03: the Ichor a kill pays goes into your run purse the moment the thing dies — it is in the save, so closing the game right after a kill (or a kill made by a bleed or a Dart) no longer loses it — and picking up an Ichor or Scrap pile says so once, with the amount.


## Ichor and your ceiling
- **Devour** and **Ichor spent at the Soulweaver** both give a mon XP, and both stop at the same line: the **highest level any of your mons has ever reached**. You cannot feed fodder into your main to push it past your own ceiling.
- That ceiling never falls — losing the mon that set it does not lower it.
