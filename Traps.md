# Traps

Traps the dungeon lays are **always hidden** until something reveals them: a Magan Trap, a revealing item, your gear's Trap Avoidance, or stepping on one — never visible from the start, never a mix. **Only you spring them, by walking — an enemy never walks into one, and a hidden trap never goes off under an enemy.** The one exception: an enemy you shove, pull or swap onto one of your own snares, or onto a trap you can already see, springs it — that is what snares and shoves are for. A sprung trap stays on the floor for the rest of the run in its spent form, so you can see where you have already been caught.

Every trap in the game is one row of one table — its name, how often it rolls, what it does, how it looks and sounds, and its place on the test bench — so a new trap arrives whole, and the bench always shows all of them.

Every floor rolls **1–4 traps**. Floors **B1 to B9 also carry 3 guaranteed Healing traps and 2 guaranteed Revealing traps on top of that roll** — the early floors were too hard, and this is the valve. Healing traps still roll normally at every depth below B9.

**Some traps are gifts, as a rule.** Between a quarter and a third of what a floor rolls is a trap that leaves you better off — today seven draws of twenty-two: the Healing circle, the Opened Vein (which rolls twice as often as any other plate), the Leech Bed, the Burrowing Grub, the Clotted Heart and the Gorged Cocoon. So an unknown tile is a gamble, not only a tax. A gift never looks like one: it has a name that reads as harm and a plate that is something that harms — an opened vein, a bed of leeches, a grub in the stone — and it is hidden like any other until something reveals it.

**Every trap looks like what it is.** The ones that are things — a skull, a gullet, a tongue, a vent, a rot, a vein, leeches, a grub, a sewn mouth, a wheel of skulls, a clutch of sacs, a blind eye, a clotted heart, a gorged cocoon — are grown into the floor. The ones that are rites — the healing circle, the meteor, the slow trap, the Maddening Spiral, your snares, the portal — keep a rune in an alchemical circle. Nothing on the floor glows bright; it is all ash, tar, blood and old bone.

While a trap's theatre plays, input is locked and your walk ends at the trap. The trap's name card is hidden until a second after the theatre finishes.

**No trap asks before you step on it** — not one you can see, not a gift. Step on and it springs. Its banner names it and, under the name, says what it did — *Biting trap: the maw bites off 25% of max HP*, *Healing circle: gives back 50% of max HP* — and the combat log says the same. The numbers in that line are the game's own, so it never says what the trap does not do. Harmful ground — a glyph that would bite you, a harmful cloud, lava — still asks, under Settings › Confirm a harmful zone.

**Every trap is painted on the floor**, sprung or not — and so is every pressure plate, lever and glyph — so your mon always walks over the top of one and is never hidden behind it, including anything on the row below you as you walk north. The only thing that covers you is a trap's own theatre, which is meant to: the maw really does close over you.

---

## Biting trap

![Biting trap](../../play/assets/ui/trap/maw_1.webp)

A mouth in the floor. It sits shut and **breathes**, slowly, and every so often it yawns part-way open and settles again — that is the only warning you get.

Step on it and it opens across the cell above and the cell below, rearing up as it goes, and **holds fully open for about half a second** — long enough for you to see what is about to happen and not long enough to do anything about it. Then it snaps, at full size: you go red and are thrown about as the jaws come down, and you vanish behind the teeth. **It keeps you for a moment** — shut, with nothing on the cell — then opens again and **spits you back out** — you reappear tiny at the centre of the mouth and grow back to size on the spot — and it closes behind you for good. You land where you were, **25% of your maximum HP lighter**.

If the bite is the one that kills you, it kills you when the jaws come down, not when you step on the plate. You get to watch it.

It is drawn as a floor decal, always under your mon, so you can see yourself being bitten.

- **Damage**: `trap_bite_pct` — 25% of max HP
- **Reach**: three cells tall while open, one cell at rest
- **Kills**: a killing bite is a real death, not a clamp at 1 HP

## Healing trap

![Healing trap](../../play/assets/ui/rune_circle_solid.webp)

A verdigris alchemical circle, the green of old copper, turning slowly, with the rune **ᛒ Berkano** standing still in the middle of it — birch: growth and renewal. A trap that is good for you: step on it and it **restores 50% of your maximum HP**, capped at full. Nothing else happens.

Walking into one **stops you on it**, whether you tapped the key or were holding it down. It announces itself, light comes up out of the circle, the amount shows, and then you are free to step off.

- **Heal**: `trap_heal_pct` — 50% of max HP
- **Guaranteed**: 3 on every floor from B1 to B9, plus whatever rolls

## Meteor trap

![Meteor trap](../../play/assets/ui/rune_circle_solid.webp)

An ember-red alchemical circle marked with **ᚺ Hagalaz** — hail, destruction out of the sky — turning clockwise, the other way from the healing one, so you can tell them apart at a glance. Step on it and the ceiling splits: the circle marks the ground it is about to hit, a burning rock falls, and everything inside the blast loses **half of its maximum HP**. You included.

- **Blast**: a **13-cell diamond** — the trap's cell and every cell within **2 steps** of it. The far corners of the 5x5 block around it are outside. Walls stop it.
- **Damage**: 50% of each victim's **own** maximum HP. Nothing at full health dies to one meteor — but anything already below half does.
- **It hits enemies too.** Standing beside a mon when one goes off costs it half its health as surely as it costs you half of yours. Stone spires in the blast are broken by it as well.

## Slow trap

![Slow trap](../../play/assets/ui/rune_circle_solid.webp)

A tar-black alchemical circle marked with **ᛜ Ingwaz** — gestation, the seed that waits — oozing where it lies, turning clockwise and **slower than any of the others**, which is how you tell it from across the room. Step on it and you are **Slowed for four turns**: your speed drops one band, so everything on the floor gets its turn before you get yours. It does not stop you. There is no lock and nothing to break out of — the plate dims, one slow ripple of tar crosses the cell, the **Slow** badge appears beside your bars, and your very next press walks you off it.

A snare says *you are stuck here*. This one says *you are late*.

- **Slow**: `trap_slow_turns` — 4 turns, one speed stage down
- **Lock**: none — walk off it at once
- **Spent**: the same grey circle as the others, with its rune still in it

## Maddening Spiral

![Maddening Spiral](../../play/assets/ui/rune_circle_solid.webp)

A ring of ritual violet marked with **ᛃ Jera** — the year, the wheel that turns — and it turns **faster than any other circle on the floor**, which is how you tell it: the others crawl, this one spins. Step on it and you are **Confused for two turns** — eight of your own actions: whatever you try, you stumble a step any way or lash out with any move you have, and only a cure goes where you aim it. It does not hurt you and it does not hold you: the plate dims, one violet ripple crosses the cell, the **Confused** chip appears under your bars, and your very next press goes somewhere you did not choose.

Bile Salts or a Panacea clear your head; gear with Status resistance can shrug it off. An enemy you shove onto a spiral you can see reels the same way.

- **Confused**: `trap_confuse_turns` — 2 turns, your actions scrambled
- **Lock**: none — but the next press is a stumble
- **Spent**: the same grey circle as the others, with its rune still in it

## Sewn Mouth

![Sewn Mouth](../../play/assets/ui/trap/sewn.webp)

A lipless mouth sunk in the stone, sewn shut with coarse black stitches through bruised violet flesh, straining as if something under it is breathing in. Step on it and it sucks the breath out of you: **every ability of yours that runs on a cooldown goes to its full cooldown**, as if you had just cast it. It does not hurt you and it does not hold you. Your basic attack, your SP moves and your charges are untouched — a kit of SP moves loses nothing, and still hears the mouth inhale.

The only thing in the halls that touches cooldowns. An enemy you shove onto a mouth you can see is winded the same way.

- **Cooldowns**: every cooldown-gated ability to its full count
- **Lock**: none
- **Spent**: the mouth, grey and slack

## Ossuary Wheel

![Ossuary Wheel](../../play/assets/ui/trap/wheel.webp)

A wheel of many small fused skulls set flat in the floor, femurs for spokes, a hub of jaws, old bone and rust. Step on it and the wheel **rolls** — along the plate's own line (every wheel has a direction of its own, drawn when the floor is laid), from the far end behind you to the far end ahead, up to nine cells each way, stopping before a wall, water or a stone spire. **Everything on that line takes a quarter of its own max HP** — you, and every enemy lined up with you. Deaths are counted after the whole roll.

The first trap that hurts the enemies standing between you and the wall. Input is locked for the roll, under a second.

- **Damage**: `trap_wheel_pct` — 25 % of each body's own max HP, once
- **Reach**: `trap_wheel_reach` — 9 cells each way along its line
- **Lock**: ~0.8 s, the roll
- **Spent**: the wheel, grey and still

## Shrieking Brood

![Shrieking Brood](../../play/assets/ui/trap/brood.webp)

A clutch of swollen, veined egg sacs half-sunk in the floor, two of them burst and dribbling bile. Step on it and the rest burst: the larvae shriek, and **every body in the room — you and every enemy, sleepers woken — is blinked to a random free cell of the room**, each to a different one. The warp throws you alone elsewhere; the brood scrambles the whole board where it stands. You land as if you had stepped there: an item under you is picked up, a hidden trap under you springs. An enemy lands as if it had been shoved there: a plate you can see springs under it, a hidden one does not.

Bosses do not move. Input is locked for the shriek, under a second, and everyone snaps to their new cells at once.

- **Scatter**: every body in the plate's room, to distinct free cells
- **Lock**: ~0.9 s, the shriek
- **Spent**: the clutch, grey and burst

## Rheumy Eye

![Rheumy Eye](../../play/assets/ui/trap/film.webp)

One huge blind eye sunk in the stone, a dull milky film over the whole of it — no iris, no pupil, nothing looking back — its lids swollen and raw, yellow rheum weeping onto the floor. Step on it and the film is over **your** eyes: for six turns **you see only the cells beside you**. The room you stand in stays on the map as a memory, but nothing standing in it is drawn, nothing in it counts as watching you, and a planned walk is refused — *your eyes are filmed*. Beacons you have laid keep their light. It does not hurt you and it does not hold you.

A Panacea clears it; gear with Status resistance can shrug it off. An enemy you shove onto an eye you can see is filmed the same way, and then it sees only what stands beside it.

- **Status**: Filmed, `trap_film_turns` — 6 turns
- **Light**: `trap_film_radius` — 1 cell, the eight beside you
- **Lock**: none
- **Spent**: the eye, grey and dull

## Clotted Heart

![Clotted Heart](../../play/assets/ui/trap/clot.webp)

A real heart of meat half-sunk in the stone, swollen with dark clotted blood, black scabs over it, fat veins reaching into the cracks. A gift that looks like a threat: step on it and a second heart beats once into you. **The next blow a move or an item lands on you is taken whole** — no damage, and nothing that feeds on a blow (no life stolen from you, no thorns off you) — and then the clot is spent. The blow's riders and its push still land; a bleed tick, burning ground, a trap's bite or a slam into a wall do not spend it. It has no clock: it waits for the blow, and the stairs drop it.

An enemy you shove onto a heart you can see gets the same clot, and takes your next blow on it.

- **Status**: Clotted — one blow, whole
- **Lock**: none
- **Spent**: the heart, grey and still

## Gorged Cocoon

![Gorged Cocoon](../../play/assets/ui/trap/cocoon.webp)

One fat cocoon of dirty grey silk, gorged and bound to the floor by thick webbing, its seam split and weeping bile. A gift — the only one that pays an **item**: step on it and it splits, and **one consumable of this floor's pool** slides out onto the cell beside you. Step onto that and it is yours, like anything lying on the floor. An unknown tile is a treasure gamble as well as a tax now.

An enemy you shove onto a cocoon you can see splits it too, and the item lies beside it for whoever reaches it first; one that walks onto it leaves it whole.

- **Pays**: one consumable of the floor's pool, beside the plate
- **Lock**: none
- **Spent**: the cocoon, grey and slack

## Spore Vent

![Spore Vent](../../play/assets/ui/trap/vent.webp)

A fissure in the stone, crusted with spore growth, a faint mauve breath rising off it and sinking back. Step on it and nothing happens where you stand: the growth under the crack lets go with a wet exhale, and over the next presses **three vents open elsewhere in the room** — the three cells glow a soft spore pink for a moment the instant the plate springs, so you see where they will come up, and each of those cells keeps a small mauve fissure, the vent's own crack in a spore stain, until its own vent coughs — one every other press, each coughing a cloud of black spore two cells across — a mauve spore cloud that rises and drifts on the floor, fading as it thins. Whatever breathes it — you or the things hunting you — coughs blood: **8 % of its max HP a turn** at first, thinner as the cloud thins, gone after four turns.

The danger is where you are going, not where you stepped.

- **Vents**: 3, on bare floor of the same room within 4 cells of the plate, never beside it
- **Pace**: one opens every 2 presses; you hear each one
- **Cloud**: bleed 8 %, a 13-cell diamond, four turns, thinning
- **Lock**: none — the plate only starts it
- **Spent**: the fissure, grey and dead, no breath over it

## Gnawing Rot

![Gnawing Rot](../../play/assets/ui/trap/creep.webp)

A plate of stone gone black and pitted, as if something has been eating it from underneath. It does not move. Step on it and the stone under you blackens into a churning void-black rot that eats **6 % of max HP** from whatever stands in it at every action started there, and with every press it **grows one more tile** onto the floor beside it. Stand still and it bites and grows; walk and it fills the room behind you, four turns' worth. Each new tile is eaten in at its edge over half a second or so, and tiles that come in the same press come one after another, never all at once. When its four turns run out it stops biting at once, and what is left on the floor rots away from the edge in, ring by ring, over a second and a half — it never just vanishes.

The one trap that makes you move faster rather than more carefully.

- **Bite**: 6 % of max HP on entry and at every action started inside — enemies too
- **Growth**: one floor tile a press, edge to edge, for 4 turns; then gone
- **Lock**: none — the plate only starts it
- **Spent**: the black plate, greyed

## Screaming Skull

![Screaming Skull](../../play/assets/ui/trap/alarm_1.webp)

A skull sunk face-up in the floor, jaw shut. Step on it and the jaw drops and it screams — and it never closes again. It takes nothing from you. It takes everything else: **every enemy on the floor wakes**, and every one of them knows where you are for the next **6 turns** — they know where you are through walls and come round corners for you without needing to see you (a monster house that has not sprung yet sleeps on), and only lose the trail once the scream has faded and you are out of their sight again. A sleeper woken this way spends its next turn getting up, the same as one you hit.

The one trap that costs you the floor's patience rather than your blood.

- **Damage**: none
- **Wakes**: everything on the floor, at once
- **Hunt**: 6 turns — they path to where you are, no line of sight needed; they still only attack what they can see
- **Lock**: none — the banner, the scream, and then they come
- **Spent**: the skull, grey, its jaw still hanging open

## Bottomless Gullet

![Bottomless Gullet](../../play/assets/ui/trap/shaft.webp)

A ribbed throat going down into a round black well, a rim of shadow round its lip. Nothing comes up out of it. Step on it and the throat swallows you — your mon shrinks and turns down into the dark of the well — and you land on the **next floor at once**, with what you carry and the health you had, and the rest of this floor — its loot, its stairs, its checkpoint if it had one — is gone. **Very rare**, and never where a fall could land you in a boss room: it is never laid on the floor above a boss, never on the last floor, never where the demo ends.

An enemy you shove into one is simply gone — no kill, no payout, but one fewer thing standing between you and the stairs.

If it was carrying a key, the key stays behind at the edge of the pit — the Gullet never swallows your way out.

A **Gullet Worm** (see Items) opens the same throat under you on purpose — the same fall, the same next floor — and only where a Gullet could ever be laid.

- **Damage**: none — you lose the floor, not blood
- **Where**: about one floor in seventeen, and never on the floor above a boss
- **Lock**: yes — you watch yourself go under, then the next floor comes up
- **Spent**: the throat, greyed

## Lashing Tongue

![Lashing Tongue](../../play/assets/ui/trap/spring.webp)

A demon's mouth open in the floor, a ring of yellowed teeth around a black throat, and out of it one long wet tongue — grooved, rough, hooked with bone along both edges — lying straight with **its forked tip pointing the way it throws**. Step on it and it lashes out and flings you **4 cells** in that fixed direction. A wall or a body stops you short, unhurt. Whatever is where you land, you land on: an item is picked up, a glyph bites, a plate is pressed, a trap springs. What you land on shows itself when you land, not while you are still in the air.

A revealed one shows you where it throws. A hidden one is a gamble twice over — the throw, and the landing.

- **Damage**: none from the throw itself
- **Throw**: 4 cells, in the plate's own fixed direction — the same every time
- **Landing**: fires whatever is there, at once
- **Lock**: none beyond the throw
- **Spent**: the tongue, grey and slack

## Opened Vein

![Opened Vein](../../play/assets/ui/trap/vein.webp)

A fat vein split open in the floor, dark blood seeping round it and drawing back, like a wound that means you harm. Step on it and the vein splits wide, and its black blood soaks up into you: **half your maximum SP back**, capped at full, the same as an Ether. The SP bar fills and the amount floats over you. At full SP it gives nothing, and the plate is spent all the same.

- **SP**: `trap_vein_pct` — 50% of max SP, capped at full
- **Lock**: none — walk off it at once
- **Spent**: the vein, grey and dry

## Leech Bed

![Leech Bed](../../play/assets/ui/trap/leech.webp)

A bed of pale leeches knotted together in the floor, slowly writhing. Step on it and they fasten on and drink — and what they drink is **every affliction on you**: slows, bleeds, cuts to your stats, ice, confusion. What works for you stays — a ward, a buff — and so does anything that says it cannot be cleansed. The word over you says how many they drained; on a clean body they find **nothing to drain**.

- **Drains**: every status working against you, except one that cannot be cleansed
- **Keeps**: every buff and every ward
- **Lock**: none — walk off it at once
- **Spent**: the bed, grey and still

## Burrowing Grub

![Burrowing Grub](../../play/assets/ui/trap/grub.webp)

A swollen grub half-sunk in the stone, heaving slowly as it breathes. Step on it and it bores in under your skin and the flesh crusts hard round it: you are **Crusted**, and take **25% less damage from every blow for four turns** (a bleed, a trap or the ground itself still bites in full). It is on you, not on the ground, so it goes where you go and wards nothing else. Its badge sits with your other buffs above the HP bar and names the grub as where it came from.

- **Crusted**: `trap_grub_pct` — 25% less damage taken, for `trap_grub_turns` — 4 turns
- **Lock**: none — walk off it at once
- **Spent**: the grub, grey and still

An enemy you shove onto a gift you can see gets the gift — it drinks the vein, is drained by the leeches, is crusted by the grub. The dungeon gives to whatever lies on the plate.

## Portal trap

![Portal trap](../../play/assets/ui/rune_circle_solid.webp)

A violet alchemical circle marked with **ᚱ Raido**, the journey rune — riding, being carried somewhere. Inside the circle is a dark well of slow violet waves drifting across each other, under a faint halo that breathes. Step on it and the floor opens: the plate becomes a live portal, your mon is pulled in, and it comes out somewhere else on the same floor. Roughly two and a half seconds, and you cannot act through it.

Your mon spins as it is pulled down, and it spins **inside the circle** — the turn is anchored on the middle of the trap, not on its feet.

You watch the whole thing from the plate: the camera stays on the circle your mon fell into, the room you were standing in stays lit, and neither moves until your mon comes out the far side — then it cuts straight there. Nothing slides across the map on the way.

**The landing cell keeps a dead exit portal for the rest of the floor**, so you can always see where a portal put you. The source plate keeps the same spent grey circle.

- **Dormant**: violet, a slow turn
- **Live**: brighter violet, fast, with a dark well and rising motes
- **Spent**: grey and slow, identical at both ends

## Ambush trap

![Ambush trap](../../play/assets/ui/trap/pentagram.webp)

A pentagram. It glows red while it is armed. Step on it and it swells, an evil laugh answers, and **two enemies materialise around you** in dark red rings — clones of something already on the floor, spawned with no energy, so you act first. Their health bars arrive with them: nothing hangs over an empty cell while the circle is still flaring.

They count toward a Quota gate — the quota is set when the floor opens, so an ambush hands you two more bodies to kill toward it.

On a floor that asks you to kill everything, they are part of everything: the stairs stay shut until they are dead too. A monster house works the same way.

On a floor with nothing left alive there is nothing to clone: the trap still fires and is still spent, and summons nobody.

## Magan Trap

![Magan Trap](../../play/assets/ui/trap/eye_1.webp)

A blinking eye set in the floor, a faint blood glow round it. Step on it and **every trap on the floor is revealed and armed** — including the ones you have not found. They appear the moment the eye opens over you, not before: while it rises they stay hidden, as they were. Markers only appear on cells you have actually seen, so nothing is painted into unexplored black.

The eye blinks on a three-second cycle — two seconds wide open, then a third of a second each on half-shut, almost shut and half-shut again.

It opens on several overlapping voices whispering something you cannot make out. That is deliberate: there are no words in it to make out.

Spent, the eye closes.

## Snares

![Snare](../../play/assets/ui/rune_circle_solid.webp)

Snares are yours, not the dungeon's — laid by your own abilities. A cold slate-grey alchemical circle marked with **ᛁ Isa** — ice, and standstill — turning slowly.

You, if you walk onto one, and any body pushed, pulled, flung or swapped onto one, are **frozen in place**. Icicles burst up round its feet — four in front of it and four behind, so it stands caught in the middle of them — and for **three tries** trying to walk only shakes it in place while shards crackle off the trap. The third try breaks the ice in a pale blue dust, and it walks on the fourth. Each failed try cracks; the one that frees you shatters — and a try that gets you nowhere makes no footstep, because you did not take one.

Once sprung, a snare stays on the floor as a spent grey circle with its ᛁ still in it, like every other alchemical circle.

An enemy shoved, pulled or swapped onto your snare is caught the same way: it stands where it is and struggles for three tries instead of walking on — it can still swing at you from there. An enemy that simply walks onto your snare steps over it, and the snare stays set: only a body you move sets it off. The same hold is what Grave Pitch pours on the ground (see Items).

Only walking breaks it. **Attacking, waiting or using an item costs you nothing and gets you nowhere** — and you cannot hold the key down to spend the three tries at once; each one is its own press, tap or drag.

That includes you. Your own snares are visible to you and read **Snare** on the tile — and standing in one is exactly as cold as standing in anybody else's.

No creature lays one. A few of them carry a snare in their move list, and they never cast it at you — a hidden snare under your feet would be a trap the dungeon laid, and the dungeon does not lay snares. (2026-09-30)

## Mines

Mines are yours too — buried by the mine items (see Items: *Mines, and the whistle that sounds them*). Each lies in plain sight as a dark sac with the rune of what it does, glowing in that effect's colour, and reads its own name on the tile: **Corpse Bloat**, **Black Cyst**, **Gall Sac**.

A mine springs under whatever comes to **rest** on it — an enemy that walks onto it, one shoved, pulled or swapped onto it, or your own step — or when you blow the **Bone Whistle**, which bursts every armed mine you have buried at once. Unlike a glyph, a mine's burst catches **everything within one cell**, you included if you stand that close.

A mine or a snare laid over a spent circle, or over a trap the dungeon hid there, still springs: every armed thing on a cell goes off for the body allowed to set it off. Step there yourself and all of them go; shove an enemy there and only yours does — the hidden one waits for you. (2026-09-30)

Sprung, it wears the same spent grey circle as every other trap, with its rune still in it.

## Fuses

A fuse is a mine with a clock (see Items: *Fuses: mines with a clock*): the same dark sac with its rune, named on the tile — **Swollen Tick**, **Spoiled Liver**, **Grave-gas Caul**, **Mandrake Root** — and the turns it has left drawn small beside it. It is **not** a plate: nothing that walks onto it, or is shoved, pulled or swapped onto it, sets it off, and whatever stands on it when it reaches zero is simply caught in the burst. Only its clock, the **Bone Whistle** and **fire** set it off. (2026-10-22)

- 2026-09-30 — review fix F6-50, R17 P4.14-03, F6-49: a damaging burst (and burning ground) wakes a sleeping enemy it hurts, as the Meteor trap always did — waking costs it its next move; a training dummy on the bench stops at 1 HP under mines and traps like under blows; and gear **Status resistance** now rolls against a mine's, a snare's, the Slow trap's and a glyph's status as well as against enemy moves.

On the test bench (`/dungeon-test`) the mines lie armed on their own row, one clear cell apart, on the Consumables floor (B3, `?bench=consumables`) — with the Bone Whistle that sounds them and the fuses beside them. The traps have their own floor, B1.

---

## Gasping Lung

![Gasping Lung](../../play/assets/props/hell/lung.webp)

Not a trap you step on but a thing that stands in the room: a wet bellows of flesh held open by a cage of bone ribs, a slack red throat gaping at the top. You can see over it but not walk through it. Watch it — it swells, swells deeper, and then **exhales** on the eight cells round it, and everything standing there, you or them, loses **6 % of its full health**. The swell is the clock: a faint breath at rest, a swell, a heave, and the breath comes on the beat after the heave. Then it starts again.

Break it like a stone spire — hit it, it darkens as it weakens, and it bursts into rubble (sometimes with a little Scrap in it). Only you can break one; enemies walk round it and get breathed on like anyone else. The planned walk (click a far cell) will not cross a ring you have seen; walk onto one by hand if you mean to. A rare sight from B2 down, at most one on a floor, never beside the way through — the floor stays one piece even with its ring shut.

- **Damage**: 6 % of full health, every 3rd tick, on the eight cells round it
- **Health**: a spire's; no bar — it darkens
- **Blocks**: the way, not the sight
- **Breaks into**: rubble, with the spire's Scrap chance
- **Bench**: the Hazards row, with a dummy standing in its breath

## False stairs

Not a trap either, though it works like one: a second stairwell, sealed or open like the real one, that is really a sleeping creature, from B4 down. Step beside it and it stands up; hit it from two squares away and it was never there. See [Enemies](Enemies), False stairs.

## Spent circles all look the same

Once an alchemical circle has been sprung — healing, meteor, slow, snare or portal, and both ends of a portal — it settles into the same ash-grey ring with a dark middle, turning very slowly, with **its own rune still in it**. So a spent plate tells you *that* you have been here and *which* trap it was, and never pretends to still be armed. While a circle is live it keeps its own colour: verdigris, ember, tar, slate, violet.

The traps that are things do not become circles. A spent skull, gullet, tongue, vent, rot, vein, leech bed or grub stays what it was — greyed, dimmed and still — the way the maw, the eye and the pentagram always have.

## The runes

The circle traps each carry a real Elder Futhark letter in the middle, and it never turns while the ring does: **ᛒ Berkano** (birch — renewal) on the healing circle, **ᚱ Raido** (the journey) on the portal, **ᚺ Hagalaz** (hail) on the meteor, **ᛜ Ingwaz** (gestation — the seed that waits) on the slow trap, **ᛃ Jera** (the year — the wheel that turns) on the Maddening Spiral, **ᛁ Isa** (ice) on a snare. Once a portal is open it has no rune — its middle is the well. The traps that are things carry no rune at all: the skull, the throat and the tongue say what they are. The glyphs that abilities and the two Glyph items lay on the floor carry runes of the same family in the middle of their soft patch: **ᚾ Naudiz** (Enfeeblement), **ᛉ Algiz** (Warding), **ᚲ Kenaz** (a burning glyph), **ᛜ Ingwaz** (a slowing one), **ᚦ Thurisaz** (one that strips Defence) — see [Items](Items).

## Where traps cannot be

Nothing spawns on a prop cell, on water or on lava. A Portal trap never lands you on terrain. Boss floors are arenas and carry **no traps at all**, and a Bottomless Gullet is never laid on the floor above one, so a fall can never drop you into a boss room.
