# Reporting bugs

Bugs go from inside the game. The Dungeon is a PC download (and an Android app) now and the website no longer runs it, so the button in the game is the way to tell us; it needs the internet only for the moment you press Send.

The **Report a bug** button sits bottom-right, above the Bag. It stays on top of every menu, card and window and it always works — report from wherever you are, without losing what you were doing. While a panel is open it sits in the panel's header, beside Close.

Pick a kind, write what happened, press **Send**. You see "Sent. Thank you." and nothing else.

## What goes with a report, always

You do not have to describe any of this — it is attached for you:

- **Which build you were on**: the PC download (later, Steam) or the Android app — a report from the phone is marked `android` — and which page of it — the game or the test bench. (The bench keeps its own save: nothing you do on the practice level — including its 9999 Scrap — touches your game. A lord's floor there, B10, B20 and on, is the lord's real den, still in the bench's own save.)
- **The test bench is six small floors**, one per kind of thing, each the size of a dungeon floor: B1 Traps · B2 Ground (glyph and trap ground, the Gasping Lung, the Barrow Cairn) · B3 Consumables (with the mines and fuses) · B4 Places (terrain, the standing effigies and totem, the shrines) · B5 Gates (the keys, plates, levers and the locked door) · B6 Loot (gear, remains, currency, an egg, the loot quarries). Three training dummies stand on every one. The stairs walk them in turn. It comes with the download: start the game with a floor's name after it — `HerumonDungeon.exe --bench=consumables` (or `--bench=3`) — or with `--room=traps.spring` to stand right beside one thing (the row's name, a dot, the thing's name). With the game already open, the same command takes the open window there.
- **Where you were**: floor, gate, your mon and its level and HP, your position, whether auto-walk was running, how many enemies were alive.
- **How you were playing**: input mode, viewport size, pixel ratio, browser.
- **The last 40 messages** from the in-game log, and **the last 20 errors** the page recorded.

## The screenshot is a tick-box

**Include a screenshot** sits just above Send, and it is **off until you tick it**.

Ticking it asks the browser to share this tab. That prompt is the point: the capture is taken from what the browser is **actually drawing**, so the picture is the game as you are seeing it.

- The **panel hides itself** for the instant of the capture, so the picture is the game and not the form you are filling in.
- The label tells you where it has got to — *Pick this tab to share…*, *Capturing…*, *Screenshot attached* — and a **thumbnail** appears beside it so you can see exactly what was grabbed.
- **One frame, then it stops.** Nothing is recorded, nothing keeps running, and the picture only ever leaves with the report you send.
- **One box per picture.** Once a picture is taken it becomes its own row with its thumbnail, and a fresh box — *Include another screenshot* — appears under it. Up to four per report. Untick a row and that picture is dropped.
- **They go with the report you send.** After *Sent. Thank you.* the pictures are cleared; the next report starts clean.

**It is never in the way.** If the browser cannot share a tab — most phones, for instance — the box is greyed out and says so. If you dismiss the prompt or change your mind, the label says *Screenshot not captured — sending without*, and Send still works.

**Typing on a phone does not move the game.** While you type in the form, the on-screen keyboard does not resize the dungeon: the floor keeps its size behind the form, the form moves into the space above the keyboard, and nothing is redrawn when the keyboard opens or closes. (It used to redraw the whole floor at a smaller size each time, which was the black flash some phones showed.)

## Why it is not automatic any more

It used to take the screenshot by itself, by redrawing the page into an image. That redraw could not handle how this game is put together: trap circles came out as flat coloured squares, the floor came out as a plain stone tile sheet instead of the zone you were standing in, and the minimap came out as a grey block.

Reports were arriving with pictures of something that was never on screen — which is worse than arriving with no picture at all. The tick-box costs one extra click and gives a picture that can be trusted.

## Known: the screen may twitch

While the browser is sharing a tab it shows a bar saying so, and that bar makes the page a little shorter. The game holds its layout still for the length of the capture so the world does not jump, and settles once afterwards. If you do see a twitch, say so in a report — with the box ticked.

## Slow on your phone? Put the numbers in the picture

Add `?stats=1` to the game's address (for example `https://playdfmc.com/dungeon/?stats=1`) and a small panel of numbers appears at the top left, under the floor name: how many times a second the world redraws, how long its slowest frames take, how much graphics memory it holds, how long the floor took to lay out, and your phone's screen size and iOS version. Play to the moment that feels slow, take an ordinary screenshot with the phone's own buttons, and attach it to a report. The panel is only there when the address asks for it; it changes nothing in the game.
