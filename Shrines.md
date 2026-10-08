# Offering shrines

An altar that wants something. About one floor in two, somewhere inside a room, a shrine stands on the floor. It blocks the way like a spire, nothing can attack it, and it asks for **one specific item**.

Walk up to it — any of the eight cells round it — and the context button reads **Offer Potion** (or whatever it wants). Press it and the altar takes one of that item out of your bag and drops its hoard at its foot; walk onto the hoard to pick it up like any drop. Offering costs your action, so the enemies move after it.

Press with nothing to give and it tells you what it wants, for free. Hover it to read what it wants and what it says. Once it has been given it goes cold and dark, keeps nothing more for you, and still stands in the way.

What each shrine pays is decided the moment the floor is laid, so a reload never loses it.

Each shrine has its own voice when it takes: the Gorged Idol swallows, the Marrow Gate's ribs grind shut, the Worm Font's black water sloshes.

A shrine, a stone spire or a pool of water can stand on a floor with a locked room too, but never where it would cut you off from the stairs or the room's key before you have turned it.

## The Gorged Idol
![shrine](../../play/assets/props/shrine.webp)
A squat idol of stitched hide with a slack, lipless mouth. It drinks what would have saved you.
- **Wants**: a Potion
- **Pays**: 30 Scrap on B1–B10, 60 on B11–B20, 90 on B21–B30 and so on — the same depth rule as a broken spire
- **Where**: from B1

## The Worm Font
A stone basin where pale worms turn in black water. Feed it iron and it gives up what it swallowed.
- **Wants**: a Dart
- **Pays**: one consumable drawn from the pool of the floor five deeper than this one — things this floor would not drop yet
- **Where**: from B2

## The Marrow Gate
A doorway of fused ribs. The dark between them is not dark; it is deep.
- **Wants**: an Ether
- **Pays**: one piece of gear rolled one grade band ahead of the floor, the way a mutant's drop is
- **Where**: from B3

The table is `play/codex/shrines.csv`; the rule is `docs/spec-floors.md` § Offering shrines. Every shrine stands on the test bench (`/dungeon-test`) on its own row.
