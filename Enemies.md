# Enemies

Source of the public wiki page https://github.com/eccestanczyk/dfmc/wiki/Enemies. Binding rules live in `docs/spec-floors.md`.

## Roster
- Every floor spawns 4–9 creatures drawn from that floor's table; some start asleep — stepping next to one is a chance it wakes, striking it always does.
- From B20, one floor in about seven hides a **monster house**: a room full of bait items where a second roster wakes the moment you step in.
- Boss floors (every 10) hold the zone's lord and its two escorts instead of a roster — except B10, where the Alpha comes alone and calls his pack (see below).
- The floor above a boss floor is a checkpoint: it warns you who waits below, the town portal beside its stairs offers the walk home, and going down refills HP and SP (see Movement, Checkpoints and leaving).

## Lords are big
- A lord stands on a **2x2 block of 4 cells**, not on one. All four are solid: you cannot walk through any of them, and you cannot see past them.
- Because its body is 4 cells wide, it **strikes from whichever of its cells is nearest you**, and an attack of yours that covers **any** of the four hits it.
- It walks like the block it is: a gap one cell wide is not a gap to it, so it comes round the corner rather than squeezing through.
- **A lord is drawn as itself** — its own portrait from the codex, not a stand-in.
- **Its den is an arena**: one walled room, no corridors and no side rooms, nothing on the floor but the lord and its two escorts. You come in at the south wall, it holds the middle, and the stairs are behind it — they do not open until it falls.
- When a lord falls, **its hoard drops on the floor where it died** — its gear, **its egg** and its Ichor — there is no reward screen. Pick it up: the gear and the egg are yours from then on — walk out and they go into your stores, and die on the way up and the Kasha drags them home with you. Its Ichor is safe only once it is banked (at a checkpoint or on the walk out); die before that and the Kasha keeps it as its fare. (What each kind of kill pays: Items § What a kill drops.)
- **A lord's moves are the full moves** — the area, the reach and whether they need to see you all come from the move itself, exactly as when you cast that line: a Ring 2 is a Ring 2, a Star that needs no sight needs none, a Line is aimed in a line. And when a lord aims, it aims from the cell of its body nearest you and counts you as one target, not as the cells you stand on. (2026-09-30)
- 2026-09-30 — review fix F6-10: a lord keeps all four of its moves if you reload mid-fight — closing and reopening the tab in a den used to leave it swinging nothing.

## Vargr, the Alpha — B10, The Alpha's Den
- **He comes alone and calls his pack.** No escorts stand in the den: while fewer than two of his wolves are standing and a cell beside him is free, he spends his turn calling one — a **Gaunt Wolf**, a gaunt, quill-backed dire wolf at the floor's level (it wears the Dustcur's look, the grown form you meet much deeper) — onto the free cell nearest you. Two is the cap; when one falls he calls another. With no free cell around him the call is skipped and he does something else.
- **Packleader's Aggression** and **Packleader's Resolve**: two howls that reach every wolf of his on the floor — +30% to the damage they deal, −30% to the damage they take, each for three turns and cast again once it has run out. He raises them as soon as a wolf stands without them. Each has its own look: Aggression an ember burst on him with his howl, Resolve a pale bone ward.
- **Savage Swipe**, his own bite: a low-damage hit at reach 1 that leaves you **Hamstrung** for three turns — every tile you move, walked or shoved, costs you 10% of your max HP on landing (a blink of three costs three shares). Standing still costs nothing. He does not Swipe again until it has worn off. A Panacea takes it off.
- A wolf is an enemy in every other way: it counts for the gate and it can be slept, snared and bleached. **But killing one pays nothing** — no XP, no Ichor, no Scrap, no drop. The wolves are his, not prey: the pack is the fight, and **Vargr himself is the target**. He is a lean old lord with 85 HP; reach him through the pack and he falls fast. (2026-11-04 — before this the den was an XP farm: a mon that fought the endless wolves instead of him levelled up there, healed fully at every level and never had to face him.)
- **Summon the Pack is his alone.** Vargr is a lord, never a creature you can hatch, and if his call ever reached your own bar the game would refuse it and spend nothing — *Only the packleader can call the pack*. (2026-10-07)

## Mutants
- About one spawn in forty is a **mutant** — the line's off-colour form. It is named "Mutant …" and drawn in its mutant colours.
- A mutant is one soul grade stronger than its kin: more Attack, Defense and HP, the same Speed.
- Killing one always drops a piece of gear, rolled a grade band above the floor (the same edge boss loot gets), and pays double Ichor.
- Bosses, boss escorts and summon-trap clones are never mutants, and none appear on B0.
- **One more may be lying in wait as a heap of stones**: the Barrow Cairn (see Sleeping enemies) is always a mutant, so a floor from B3 down carries about one extra mutant in five; and from B4 a **false stairs** (see False stairs) is one more, on about one floor in seven.
- In the Void Apex an ambush's clones are what everything else there is: level-100 mutants at the floor's soul grade, paying like one.

## Floor effects
- A floor can carry a **floor effect**: a rule that applies to every enemy standing on it. The badges to the left of the minimap tell you which ones are in force, and hovering or tapping one names it.
- **Diaphanous Miasma** hangs over **B0 to B9** — from the Halls of beginning to the door of the first lord's den: *Enemies have 30% less all stats.* Every enemy there is built with 70% of its hit points, attack, defence and speed. The first floors were harder than they were meant to be, and this is the thinning. You can see it: a thin bruise-violet haze drifting over the halls, which your light thins and which parts around your mon.
- It used to end at B5, and B6 was a wall: measured over 200 fights a floor, a mon on its first trip down with no gear died in 2–3 of every 100 fights on B5 and in more than half of them on B6 and B7. With the miasma down to B9 it dies in about 1 fight in 10 there. B10, the Alpha's Den, is the first floor whose enemies keep everything.
- It reaches everything the floor spawns, monster houses and summoned clones included, and it lands after the mutant roll — a mutant on B3 is a mutant the miasma has thinned. It never touches you.

## Breeding passes moves down
- A bred hatchling can know moves from **either parent**, overriding its own line's: 35% of the time none, 30% one, 20% two, 10% three, 5% all four. Its basic attack is never replaced.
- Those moves pass **further down**: breed the offspring and its inherited moves are in the pool, which is how you build a creature no codex describes.
- **Devour never passes moves**, and your starter can never be devoured.

## Levelling
- Levelling up **fully heals you**. Your ether is not refilled — that is what Ether vials are for.

## Advancement
- Every creature has three stages. Its codex entry says the level it advances at and what it becomes — a Whelp is a Dustcur at 25 and a Dusthound at 57.
- **The moment your mon reaches that level it advances**, on the floor or in Geistburg, with Herumon Tower's own ceremony: the old form burns down to a husk, a maelstrom, and the new form stands up out of the dark. Press **Continue** when it is done — nothing else gets through until then. Everything about the mon rides through: level, XP, soul grade, gear, the moves it bred with, the starter's badge and tint. Only what it is and what it is called change.
- The ceremony has its own sound, cut to its own beats: the old form gutters out, the maelstrom rises an octave through it, and the new form's colour arrives on a bloom an octave above the note it started on.
- A mon that is already past its level (one levelled before advancement existed) advances the next time you arrive in town, or the next time its run resumes.
- A dead mon waits until it is revived.

## Sleeping enemies
- Many enemies are asleep when you find them. Walking next to one is a **chance** it wakes — about one action in three — not a certainty, so creeping past is a real option and standing beside one is a real risk.
- **Hitting a sleeper always wakes it**, and the blow does **20% more damage** for catching it asleep.
- **One you put to sleep** (a Sleep Spore, an Orb of Stillness) carries a *Sleep* effect with a count of its own actions: walking beside it never wakes it while the count lasts, a hit still does, and when the count runs out it wakes by itself.
- **You hear it wake.** A creature you can see cries as it wakes, again the first time on a floor it lands a blow on you, and once more as it dies (see [Audio](Audio)).
- **Waking costs it its turn.** Something you woke with a hit spends its next action coming to, so you get the first move — it cannot wake and swing back in the same breath.

## Barrow cairns
- From B3 down, about one floor in five hides a **Barrow Cairn**: a grey heap of stones in a room that is really a sleeping **mutant**. It looks like any pile — no "z", no health bar, "Barrow Cairn" on the label, nothing on the minimap or the turn bar, and Inspect only says it is quiet.
- It wakes exactly as any sleeper does: stand beside it and it may stir, hit it and it always does, a Gasping Lung's breath wakes it too. When it stands up the stones burst in a puff, the log says *The cairn stands.*, and the creature is what it was all along — a mutant, one soul grade above its kin, dropping gear and double Ichor when it falls.
- It never holds a floor's key, never lies in the start room, the monster house or on a room's edge, and never on a floor where the stairs wait for every kill.

## False stairs
- From B4 down, about one floor in seven has **a second staircase that is not one**: a sleeping **mutant** standing in a room as a stairwell. It looks exactly like the real stairs — the same stone, sealed while they are sealed and open once they open, the same name on hover, the same words on Inspect, no "z", no health bar, nothing on the turn bar.
- **Step onto any of the eight squares around it and it stands up** — every time, no chance about it. The log says *The stairs stand up.*, and it is what it was all along: a mutant, one soul grade above its kin, dropping gear and double Ichor when it falls. Hit it from beside it and it wakes the same way, with the sleeper's 20% extra damage on that first blow.
- **Hit it from two squares away or more and the illusion breaks**: a move or a thrown item, as long as it is your own blow. The log says *The stairs were never there.*, it is gone, and it costs you nothing — and pays nothing: no Ichor, no drop, no kill. A mine or burning ground does not break it; they wake it, like any sleeper.
- It never holds a floor's key, never stands in the start room, in the real stairs' room, in the monster house or on a room's edge, and never on a floor where the stairs wait for every kill. A floor has at most one.

## The order of a turn
- A creature's speed is its Speed grade read in three bands, and its codex card prints the one the game uses: **50 energy per tick** at grade 1 (acts every other turn), **100** at grades 2–8 (once per turn), **200** at grades 9–10 (twice per turn). 100 energy is one action.
- Your action resolves first. Then the enemies act, **one at a time, nearest to you first** — and that is how it is shown: one actor's numbers land, then the next.

## Eggs off kills
- Any kill can drop an **egg**, about one in eight, rolled separately from the gear drop — so a kill can pay both, one, or neither. A lord always drops one: an egg of a line from its zone, lying in its den with the rest of its hoard.
- The egg is always the **Stage 1** of the line you killed. Kill a Thornhide and you get a Bristle egg.
- Its grade is rolled on the floor you are on and never passes **Legendary** — breeding is the only way to anything above that.
- **The egg lies on the floor where the thing died.** Walk over it to pick it up — it wears its own shell, coloured by its grade, and the bag names it ("Worn Bristle Egg") rather than calling it an egg.
- It rides in your bag like anything else you found. **Carry it out and it goes into your inventory; die with it and the Kasha drags it home with you**, into your stores with everything else in your bag.
- **You hatch it in Geistburg: carry it out first.** Hatching is an inventory action, not a building, and it is yours from the start — but an egg in your bag cannot be hatched or broken down in the dungeon; it waits in your bag until you walk out (a checkpoint's Return or the Homeward Orb) or until a death, when the Kasha brings it home with everything else. In town the eggs you carried out sit under the **Eggs** tab of your inventory, with **Hatch All** for the pile and **Dismantle** for the ones you would rather turn into Ichor.
- Hatch All runs one egg at a time and shows you each one. **Hold to fast-forward** through the ordinary ones — but an **Abyssal or better** egg always cracks at full pace, holding or not. You get one results window at the end.
- **The Breeding Pens hatch nothing.** The building is the pens, and breeding is all it does — once the B40 lord has fallen and the Beastwarden is home.

## The Void Apex
- Once the Godforge on B100 falls, a second door opens in Geistburg: the Void Apex, twenty floors, V1 to V20.
- Every creature there is a level-100 mutant, and any creature in the codex can appear. Their souls grow with depth — Worn on V1, Void by V19.
- The ten lords return on the even floors, unmade: level 100, Void quality, each with its signature rule.
- Checkpoints are V1, V5, V9, V13 and V17. Death works as in the main dungeon: the Kasha drags the fallen home and keeps the unbanked purse.
