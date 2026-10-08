# AFX bank

Every sound effect pooled for the mystery dungeon, with its licence and the numbers that decide
whether it can ship. **This page is generated** by `tools/audio/afx_bank.py` from
`play/codex/afx_bank.csv` -- do not edit it by hand.

## Ability sounds and creature cries

**Ability sounds play now; creature cries arrive in an upcoming update.** The rules: `docs/spec-audio.md`
§ Ability compositions and § Creature cries.

- **Ability sounds.** Every ability plays a sound of its own, composed from the clips on this page: one to four of
  them, each with its own loudness, pitch, delay and repeats, timed so the hit you hear lands with the hit you see.
  Like the picture ([Move VFX](Move-VFX)), a move keeps its first sound at every stage and adds to it as it grows -
  up to 0.9 s at stage 1, 1.2 s at stage 2, 1.6 s at stage 3. Every clip is levelled to one loudness and never
  peaks loud. The basic attack keeps its own sound, and an enemy's ability is heard only when you can see it. The
  **Sound effects** slider (and its **Attacks** row) turns them down with every other effect. Interface, coin,
  fanfare and door clips never go on an ability.
- **The mix is gated.** An ability's sound is also measured as a whole - its clips mixed, pitched and timed the way
  they play - and must keep under a fifth of its energy above 3 kHz, the same line that tags a clip *shrill* on this
  page. A shrill clip can still serve, pitched down or under a deeper layer; a sound over the line fails the build
  (`docs/spec-audio.md` § The gate).
- **Creature cries.** Every creature will get a cry, made by a synthesiser rather than recorded: 100 lines, three stages
  each, 300 cries. A line shares one voice - a grunt, a caw, a croak, a hiss, a moan - chosen from what the creature
  is, and each stage sounds lower, longer and rougher than the last. No screeches: nothing in a cry sits above a low
  pitch ceiling, and every cry is levelled to the same loudness.

**852 clips** from 30 packs, 16 MB - **every one CC0 1.0**: no attribution, no fee, commercial use and redistribution both allowed.

## The number that matters

**497 of the 852 can ship untouched.** The other 355 break one of
the two lines in [Audio](Audio) § Nothing shrill and need levelling or re-picking first:

- **98 peak above 0 dBFS** - they are
  distributed clipped. Nothing may peak above 0, so none of these becomes a cue by being copied.
- **312 put a fifth or more of their
  energy above 3 kHz** - the register the standing rule refuses.

Only the clips that pass both are listed below. The full manifest, including the ones that do not, is
`play/codex/afx_bank.csv`, and the gallery shows all of them with the failures flagged in red.

## Playing them

A wiki page cannot run scripts, so playback lives on the gallery: **[https://playdfmc.com/dungeon-dev/afx.html](https://playdfmc.com/dungeon-dev/afx.html)**.
Every **Play** link below opens the gallery on that clip and plays it straight away. On the gallery
itself each row has its own Play button, the provenance card beside the player names the licence, and
*hide shrill* / *hide clipped* reduce the bank to exactly the list on this page.

## Licences

| Pack | Licence | Source |
| --- | --- | --- |
| 100 CC0 SFX | CC0-1.0 | https://opengameart.org/content/100-cc0-sfx |
| 25 CC0 bang / firework SFX | CC0-1.0 | https://opengameart.org/content/25-cc0-bang-firework-sfx |
| 30 CC0 SFX loops | CC0-1.0 | https://opengameart.org/content/30-cc0-sfx-loops |
| 40 CC0 water / splash / slime SFX | CC0-1.0 | https://opengameart.org/content/40-cc0-water-splash-slime-sfx |
| 75 CC0 breaking / falling / hit SFX | CC0-1.0 | https://opengameart.org/content/75-cc0-breaking-falling-hit-sfx |
| 80 CC0 creature SFX | CC0-1.0 | https://opengameart.org/content/80-cc0-creature-sfx |
| 80 CC0 creature SFX #2 | CC0-1.0 | https://opengameart.org/content/80-cc0-creture-sfx-2 |
| Bones rattle | CC0-1.0 | https://opengameart.org/content/bones-rattle |
| Catching fire | CC0-1.0 | https://opengameart.org/content/catching-fire |
| Deep Bone Crack / Break SFX | CC0-1.0 | https://opengameart.org/content/deep-bone-crackbreak-sfx |
| Different steps on wood, stone, leaves, gravel and mud | CC0-1.0 | https://opengameart.org/content/different-steps-on-wood-stone-leaves-gravel-and-mud |
| Dragon Flap | CC0-1.0 | https://opengameart.org/content/dragon-flap-0 |
| Fire Crackling | CC0-1.0 | https://opengameart.org/content/fire-crackling |
| Fireplace Sound loop | CC0-1.0 | https://opengameart.org/content/fireplace-sound-loop |
| Flare ignition | CC0-1.0 | https://opengameart.org/content/flare-ignition |
| Fleshy Bone Break / Snap SFX | CC0-1.0 | https://opengameart.org/content/fleshy-bone-breaksnap-sfx |
| Ghost Monster Voice Moaning and Growling | CC0-1.0 | https://opengameart.org/content/ghost-monster-voice-moaning-growling |
| Ice breaking / shattering | CC0-1.0 | https://opengameart.org/content/ice-breakingshattering |
| Ice spells | CC0-1.0 | https://opengameart.org/content/ice-spells |
| Kenney Casino Audio | CC0-1.0 | https://kenney.nl/assets/casino-audio |
| Kenney Digital Audio | CC0-1.0 | https://kenney.nl/assets/digital-audio |
| Kenney Impact Sounds | CC0-1.0 | https://kenney.nl/assets/impact-sounds |
| Kenney Interface Sounds | CC0-1.0 | https://kenney.nl/assets/interface-sounds |
| Kenney Music Jingles | CC0-1.0 | https://kenney.nl/assets/music-jingles |
| Kenney RPG Audio | CC0-1.0 | https://kenney.nl/assets/rpg-audio |
| Kenney Sci-fi Sounds | CC0-1.0 | https://kenney.nl/assets/sci-fi-sounds |
| Kenney UI Audio | CC0-1.0 | https://kenney.nl/assets/ui-audio |
| Rain + Long Thunder | CC0-1.0 | https://opengameart.org/content/rain-long-thunder |
| Sand spell | CC0-1.0 | https://opengameart.org/content/sand-spell |
| wind1 | CC0-1.0 | https://opengameart.org/content/wind1 |

Provenance travels per clip, not per page: `Licence`, `Licence_URL`, `Attribution`, `Pack` and
`Source_URL` are columns of the manifest. Full terms in `docs/assets-licences.md`; the rule for
admitting a new source is `docs/spec-afx.md` § 4.

## The bank, by category

### Interface

Clicks, toggles, confirms, errors.

60 of 151 clips ship untouched - 91 need levelling first.

| # | Name | Sec | Centroid | >3 kHz | Peak | Used in | |
| --- | --- | ---: | ---: | ---: | ---: | --- | --- |
| **AFX-182** | Back 001 | 0.06 | 1818 Hz | 15.20% | -1.0 dB | move_autowalk_stop.ogg | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-182) |
| **AFX-183** | Back 002 | 0.07 | 614 Hz | 0.63% | -1.0 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-183) |
| **AFX-184** | Back 003 | 0.09 | 1288 Hz | 8.30% | -0.7 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-184) |
| **AFX-185** | Back 004 | 0.07 | 827 Hz | 0.78% | -0.9 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-185) |
| **AFX-186** | Bong 001 | 0.12 | 231 Hz | 0.00% | -0.9 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-186) |
| **AFX-187** | Click 001 | 0.10 | 1460 Hz | 15.94% | -1.4 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-187) |
| **AFX-188** | Click 002 | 0.01 | 858 Hz | 0.01% | -0.8 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-188) |
| **AFX-189** | Click 003 | 0.01 | 2262 Hz | 0.02% | -1.4 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-189) |
| **AFX-191** | Click 005 | 0.01 | 512 Hz | 1.59% | -0.6 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-191) |
| **AFX-196** | Confirmation 001 | 0.29 | 525 Hz | 0.00% | -0.9 dB | combat_heal.ogg | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-196) |
| **AFX-198** | Confirmation 003 | 0.32 | 2664 Hz | 8.72% | -1.0 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-198) |
| **AFX-199** | Confirmation 004 | 0.49 | 1196 Hz | 0.81% | -0.9 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-199) |
| **AFX-201** | Drop 002 | 0.19 | 792 Hz | 0.00% | -1.1 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-201) |
| **AFX-202** | Drop 003 | 0.19 | 731 Hz | 0.00% | -1.1 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-202) |
| **AFX-203** | Drop 004 | 0.29 | 869 Hz | 0.00% | -0.9 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-203) |
| **AFX-207** | Error 004 | 0.10 | 1065 Hz | 10.79% | -1.2 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-207) |
| **AFX-208** | Error 005 | 0.50 | 104 Hz | 0.07% | -1.0 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-208) |
| **AFX-209** | Error 006 | 0.50 | 180 Hz | 0.21% | -0.8 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-209) |
| **AFX-210** | Error 007 | 0.19 | 562 Hz | 3.04% | -0.2 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-210) |
| **AFX-211** | Error 008 | 0.14 | 359 Hz | 0.88% | -1.0 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-211) |
| **AFX-212** | Glass 001 | 0.28 | 1921 Hz | 0.00% | -1.1 dB | status_apply.ogg | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-212) |
| **AFX-213** | Glass 002 | 0.13 | 1990 Hz | 0.00% | -1.0 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-213) |
| **AFX-214** | Glass 003 | 0.12 | 1809 Hz | 0.28% | -1.0 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-214) |
| **AFX-216** | Glass 005 | 0.11 | 2674 Hz | 18.63% | -1.0 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-216) |
| **AFX-217** | Glass 006 | 0.11 | 1720 Hz | 0.00% | -1.0 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-217) |
| **AFX-218** | Glitch 001 | 0.02 | 690 Hz | 5.49% | -1.1 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-218) |
| **AFX-219** | Glitch 002 | 0.03 | 1354 Hz | 18.26% | -1.0 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-219) |
| **AFX-227** | Maximize 006 | 0.38 | 344 Hz | 0.00% | -0.9 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-227) |
| **AFX-228** | Maximize 007 | 0.19 | 2307 Hz | 0.12% | -1.0 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-228) |
| **AFX-229** | Maximize 008 | 0.23 | 345 Hz | 0.00% | -0.9 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-229) |
| **AFX-230** | Maximize 009 | 0.22 | 1255 Hz | 0.00% | -0.9 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-230) |
| **AFX-236** | Minimize 006 | 0.38 | 343 Hz | 0.00% | -1.0 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-236) |
| **AFX-237** | Minimize 007 | 0.19 | 2449 Hz | 0.66% | -1.3 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-237) |
| **AFX-238** | Minimize 008 | 0.23 | 348 Hz | 0.00% | -0.9 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-238) |
| **AFX-239** | Minimize 009 | 0.22 | 1276 Hz | 0.00% | -0.9 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-239) |
| **AFX-246** | Question 001 | 0.49 | 1479 Hz | 0.00% | -0.9 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-246) |
| **AFX-247** | Question 002 | 0.33 | 752 Hz | 0.00% | -0.9 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-247) |
| **AFX-248** | Question 003 | 0.33 | 2148 Hz | 1.01% | -0.9 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-248) |
| **AFX-249** | Question 004 | 0.33 | 492 Hz | 0.00% | -0.9 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-249) |
| **AFX-256** | Scroll 002 | 1.00 | 530 Hz | 0.32% | -0.9 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-256) |
| **AFX-257** | Scroll 003 | 1.00 | 1454 Hz | 11.45% | -0.9 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-257) |
| **AFX-261** | Select 002 | 0.04 | 1198 Hz | 18.67% | -0.9 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-261) |
| **AFX-262** | Select 003 | 0.38 | 3025 Hz | 17.81% | -0.8 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-262) |
| **AFX-263** | Select 004 | 0.38 | 1980 Hz | 14.74% | -0.7 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-263) |
| **AFX-264** | Select 005 | 0.38 | 1268 Hz | 0.87% | -1.3 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-264) |
| **AFX-265** | Select 006 | 1.94 | 536 Hz | 0.04% | -0.8 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-265) |
| **AFX-269** | Switch 002 | 0.61 | 969 Hz | 1.32% | -0.9 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-269) |
| **AFX-270** | Switch 003 | 0.50 | 233 Hz | 0.82% | -0.9 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-270) |
| **AFX-271** | Switch 004 | 0.50 | 1107 Hz | 14.09% | -0.8 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-271) |
| **AFX-272** | Switch 005 | 0.61 | 137 Hz | 0.92% | -1.0 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-272) |
| **AFX-273** | Switch 006 | 0.61 | 319 Hz | 1.44% | -0.9 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-273) |
| **AFX-274** | Switch 007 | 0.61 | 833 Hz | 0.39% | -1.0 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-274) |
| **AFX-278** | Toggle 001 | 0.14 | 2287 Hz | 12.49% | -0.9 dB | pen_start.ogg | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-278) |
| **AFX-282** | Click 1 | 0.09 | 1193 Hz | 12.48% | -1.4 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-282) |
| **AFX-283** | Click 2 | 0.06 | 390 Hz | 2.09% | -1.2 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-283) |
| **AFX-290** | Rollover 2 | 0.06 | 2001 Hz | 8.74% | -1.7 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-290) |
| **AFX-292** | Rollover 4 | 0.11 | 1278 Hz | 8.36% | -1.4 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-292) |
| **AFX-293** | Rollover 5 | 0.11 | 890 Hz | 3.00% | -1.3 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-293) |
| **AFX-294** | Rollover 6 | 0.17 | 119 Hz | 0.00% | -1.6 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-294) |
| **AFX-297** | Switch 11 | 0.30 | 1822 Hz | 13.38% | -0.8 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-297) |

### Impact - generic

The moment something lands, no material named.

57 of 62 clips ship untouched - 5 need levelling first.

| # | Name | Sec | Centroid | >3 kHz | Peak | Used in | |
| --- | --- | ---: | ---: | ---: | ---: | --- | --- |
| **AFX-077** | Impact Bell heavy 000 | 1.48 | 493 Hz | 0.00% | -1.1 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-077) |
| **AFX-078** | Impact Bell heavy 001 | 1.74 | 357 Hz | 0.00% | -1.2 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-078) |
| **AFX-079** | Impact Bell heavy 002 | 0.70 | 344 Hz | 0.00% | -0.8 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-079) |
| **AFX-080** | Impact Bell heavy 003 | 0.65 | 460 Hz | 0.00% | -1.0 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-080) |
| **AFX-081** | Impact Bell heavy 004 | 0.30 | 277 Hz | 0.00% | -1.1 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-081) |
| **AFX-082** | Impact Generic light 000 | 0.14 | 599 Hz | 0.00% | -1.2 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-082) |
| **AFX-083** | Impact Generic light 001 | 0.12 | 875 Hz | 0.02% | -1.0 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-083) |
| **AFX-084** | Impact Generic light 002 | 0.14 | 725 Hz | 0.01% | -1.0 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-084) |
| **AFX-085** | Impact Generic light 003 | 0.14 | 910 Hz | 0.03% | -1.1 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-085) |
| **AFX-086** | Impact Generic light 004 | 0.14 | 956 Hz | 0.02% | -0.9 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-086) |
| **AFX-127** | Impact Plate heavy 000 | 0.49 | 243 Hz | 1.41% | -0.8 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-127) |
| **AFX-128** | Impact Plate heavy 001 | 0.35 | 98 Hz | 0.15% | -0.9 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-128) |
| **AFX-129** | Impact Plate heavy 002 | 0.49 | 203 Hz | 1.13% | -1.5 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-129) |
| **AFX-130** | Impact Plate heavy 003 | 0.35 | 101 Hz | 0.20% | -1.1 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-130) |
| **AFX-131** | Impact Plate heavy 004 | 0.56 | 142 Hz | 0.56% | -0.9 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-131) |
| **AFX-132** | Impact Plate light 000 | 0.54 | 626 Hz | 4.73% | -1.0 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-132) |
| **AFX-133** | Impact Plate light 001 | 0.65 | 1020 Hz | 9.04% | -1.7 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-133) |
| **AFX-134** | Impact Plate light 002 | 0.49 | 952 Hz | 8.06% | -1.0 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-134) |
| **AFX-135** | Impact Plate light 003 | 0.53 | 847 Hz | 7.22% | -1.0 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-135) |
| **AFX-136** | Impact Plate light 004 | 0.66 | 827 Hz | 6.20% | -0.9 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-136) |
| **AFX-137** | Impact Plate medium 000 | 0.61 | 398 Hz | 2.47% | -1.4 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-137) |
| **AFX-138** | Impact Plate medium 001 | 0.62 | 719 Hz | 4.56% | -1.0 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-138) |
| **AFX-139** | Impact Plate medium 002 | 0.52 | 475 Hz | 2.77% | -1.1 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-139) |
| **AFX-140** | Impact Plate medium 003 | 0.65 | 228 Hz | 1.10% | -1.2 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-140) |
| **AFX-141** | Impact Plate medium 004 | 0.53 | 350 Hz | 2.39% | -1.0 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-141) |
| **AFX-142** | Impact Punch heavy 000 | 0.65 | 128 Hz | 0.00% | -1.0 dB | combat_hurt.ogg | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-142) |
| **AFX-143** | Impact Punch heavy 001 | 0.54 | 143 Hz | 0.01% | -1.2 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-143) |
| **AFX-144** | Impact Punch heavy 002 | 0.46 | 122 Hz | 0.00% | -1.0 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-144) |
| **AFX-145** | Impact Punch heavy 003 | 0.47 | 142 Hz | 0.01% | -0.9 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-145) |
| **AFX-146** | Impact Punch heavy 004 | 0.54 | 135 Hz | 0.01% | -1.0 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-146) |
| **AFX-147** | Impact Punch medium 000 | 0.43 | 193 Hz | 0.01% | -1.1 dB | combat_hit.ogg | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-147) |
| **AFX-148** | Impact Punch medium 001 | 0.40 | 205 Hz | 0.01% | -1.1 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-148) |
| **AFX-149** | Impact Punch medium 002 | 0.54 | 220 Hz | 0.05% | -0.8 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-149) |
| **AFX-150** | Impact Punch medium 003 | 0.46 | 221 Hz | 0.02% | -0.9 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-150) |
| **AFX-151** | Impact Punch medium 004 | 0.54 | 204 Hz | 0.00% | -1.0 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-151) |
| **AFX-152** | Impact Soft heavy 000 | 0.51 | 97 Hz | 0.00% | -0.9 dB | combat_death_enemy.ogg | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-152) |
| **AFX-153** | Impact Soft heavy 001 | 0.57 | 89 Hz | 0.00% | -1.0 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-153) |
| **AFX-154** | Impact Soft heavy 002 | 0.57 | 89 Hz | 0.00% | -0.9 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-154) |
| **AFX-155** | Impact Soft heavy 003 | 0.54 | 70 Hz | 0.00% | -1.0 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-155) |
| **AFX-156** | Impact Soft heavy 004 | 0.50 | 86 Hz | 0.00% | -1.0 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-156) |
| **AFX-157** | Impact Soft medium 000 | 0.12 | 102 Hz | 0.00% | -1.0 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-157) |
| **AFX-158** | Impact Soft medium 001 | 0.18 | 88 Hz | 0.00% | -0.9 dB | move_blocked.ogg | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-158) |
| **AFX-159** | Impact Soft medium 002 | 0.14 | 86 Hz | 0.00% | -1.0 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-159) |
| **AFX-160** | Impact Soft medium 003 | 0.14 | 91 Hz | 0.00% | -0.9 dB | status_bleed.ogg | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-160) |
| **AFX-161** | Impact Soft medium 004 | 0.15 | 97 Hz | 0.00% | -1.0 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-161) |
| **AFX-785** | Slam 02 | 0.64 | 490 Hz | 3.42% | 0.0 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-785) |
| **AFX-786** | Slam 03 | 0.56 | 616 Hz | 1.48% | -2.5 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-786) |
| **AFX-808** | Deep Break 1 | 0.93 | 457 Hz | 0.66% | -1.6 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-808) |
| **AFX-809** | Deep Break 10 | 0.65 | 625 Hz | 0.90% | -5.3 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-809) |
| **AFX-810** | Deep Break 2 | 0.79 | 758 Hz | 1.88% | -3.8 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-810) |
| **AFX-811** | Deep Break 3 | 0.83 | 693 Hz | 1.07% | -4.1 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-811) |
| **AFX-812** | Deep Break 4 | 0.94 | 671 Hz | 1.06% | -3.3 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-812) |
| **AFX-813** | Deep Break 5 | 0.78 | 1389 Hz | 5.29% | -8.1 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-813) |
| **AFX-814** | Deep Break 6 | 0.78 | 376 Hz | 0.51% | -1.8 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-814) |
| **AFX-815** | Deep Break 7 | 0.88 | 750 Hz | 1.92% | -4.8 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-815) |
| **AFX-816** | Deep Break 8 | 0.83 | 836 Hz | 1.21% | -2.9 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-816) |
| **AFX-817** | Deep Break 9 | 0.56 | 824 Hz | 1.00% | -4.0 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-817) |

### Impact - material

Glass, metal, wood, plank, tin, mining.

64 of 118 clips ship untouched - 54 need levelling first.

| # | Name | Sec | Centroid | >3 kHz | Peak | Used in | |
| --- | --- | ---: | ---: | ---: | ---: | --- | --- |
| **AFX-087** | Impact Glass heavy 000 | 0.24 | 708 Hz | 0.03% | -1.1 dB | egg_dismantle.ogg | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-087) |
| **AFX-088** | Impact Glass heavy 001 | 0.43 | 925 Hz | 0.03% | -1.0 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-088) |
| **AFX-089** | Impact Glass heavy 002 | 0.25 | 763 Hz | 0.07% | -0.9 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-089) |
| **AFX-090** | Impact Glass heavy 003 | 0.17 | 666 Hz | 0.04% | -0.9 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-090) |
| **AFX-091** | Impact Glass heavy 004 | 0.40 | 621 Hz | 0.01% | -1.2 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-091) |
| **AFX-092** | Impact Glass light 000 | 0.21 | 1527 Hz | 0.00% | -1.5 dB | egg_hatch.ogg | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-092) |
| **AFX-093** | Impact Glass light 001 | 0.21 | 1771 Hz | 0.00% | -0.9 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-093) |
| **AFX-094** | Impact Glass light 002 | 0.21 | 1576 Hz | 0.08% | -1.2 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-094) |
| **AFX-095** | Impact Glass light 003 | 0.21 | 1517 Hz | 0.00% | -1.1 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-095) |
| **AFX-096** | Impact Glass light 004 | 0.21 | 1332 Hz | 0.01% | -0.8 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-096) |
| **AFX-097** | Impact Glass medium 000 | 0.54 | 987 Hz | 0.00% | -1.1 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-097) |
| **AFX-098** | Impact Glass medium 001 | 0.54 | 1223 Hz | 0.02% | -0.9 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-098) |
| **AFX-099** | Impact Glass medium 002 | 0.54 | 1143 Hz | 0.00% | -1.0 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-099) |
| **AFX-100** | Impact Glass medium 003 | 0.54 | 1153 Hz | 0.02% | -1.2 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-100) |
| **AFX-101** | Impact Glass medium 004 | 0.54 | 903 Hz | 0.00% | -1.4 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-101) |
| **AFX-102** | Impact Metal heavy 000 | 0.17 | 1631 Hz | 18.69% | -0.9 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-102) |
| **AFX-104** | Impact Metal heavy 002 | 0.12 | 1322 Hz | 0.12% | -1.2 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-104) |
| **AFX-105** | Impact Metal heavy 003 | 0.21 | 1391 Hz | 12.39% | -1.0 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-105) |
| **AFX-106** | Impact Metal heavy 004 | 0.13 | 1165 Hz | 2.01% | -1.3 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-106) |
| **AFX-112** | Impact Metal medium 000 | 0.27 | 1242 Hz | 0.34% | -1.2 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-112) |
| **AFX-113** | Impact Metal medium 001 | 0.14 | 1050 Hz | 0.07% | -1.2 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-113) |
| **AFX-114** | Impact Metal medium 002 | 0.12 | 1065 Hz | 2.29% | -1.1 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-114) |
| **AFX-115** | Impact Metal medium 003 | 0.25 | 1364 Hz | 9.47% | -1.3 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-115) |
| **AFX-116** | Impact Metal medium 004 | 0.11 | 1156 Hz | 7.37% | -1.0 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-116) |
| **AFX-117** | Impact Mining 000 | 0.94 | 110 Hz | 0.29% | -1.1 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-117) |
| **AFX-118** | Impact Mining 001 | 0.87 | 144 Hz | 0.46% | -1.1 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-118) |
| **AFX-119** | Impact Mining 002 | 0.80 | 114 Hz | 0.43% | -1.2 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-119) |
| **AFX-120** | Impact Mining 003 | 0.99 | 139 Hz | 0.37% | -1.1 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-120) |
| **AFX-121** | Impact Mining 004 | 0.83 | 73 Hz | 0.29% | -0.9 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-121) |
| **AFX-122** | Impact Plank medium 000 | 0.78 | 180 Hz | 0.12% | -1.2 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-122) |
| **AFX-123** | Impact Plank medium 001 | 0.78 | 143 Hz | 0.01% | -1.0 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-123) |
| **AFX-124** | Impact Plank medium 002 | 0.78 | 135 Hz | 0.03% | -1.0 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-124) |
| **AFX-125** | Impact Plank medium 003 | 0.78 | 160 Hz | 0.02% | -1.0 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-125) |
| **AFX-126** | Impact Plank medium 004 | 0.78 | 170 Hz | 0.12% | -0.9 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-126) |
| **AFX-162** | Impact Tin medium 000 | 0.16 | 685 Hz | 0.06% | -1.0 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-162) |
| **AFX-163** | Impact Tin medium 001 | 0.17 | 735 Hz | 0.05% | -1.4 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-163) |
| **AFX-164** | Impact Tin medium 002 | 0.13 | 703 Hz | 0.05% | -1.1 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-164) |
| **AFX-165** | Impact Tin medium 003 | 0.21 | 788 Hz | 0.16% | -1.1 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-165) |
| **AFX-166** | Impact Tin medium 004 | 0.18 | 760 Hz | 0.05% | -1.3 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-166) |
| **AFX-167** | Impact Wood heavy 000 | 0.31 | 117 Hz | 0.00% | -0.9 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-167) |
| **AFX-168** | Impact Wood heavy 001 | 0.31 | 126 Hz | 0.00% | -0.9 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-168) |
| **AFX-169** | Impact Wood heavy 002 | 0.31 | 95 Hz | 0.00% | -1.0 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-169) |
| **AFX-170** | Impact Wood heavy 003 | 0.31 | 141 Hz | 0.00% | -0.9 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-170) |
| **AFX-171** | Impact Wood heavy 004 | 0.31 | 135 Hz | 0.00% | -1.0 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-171) |
| **AFX-172** | Impact Wood light 000 | 0.27 | 371 Hz | 0.00% | -1.1 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-172) |
| **AFX-173** | Impact Wood light 001 | 0.27 | 327 Hz | 0.00% | -0.9 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-173) |
| **AFX-174** | Impact Wood light 002 | 0.27 | 351 Hz | 0.00% | -1.1 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-174) |
| **AFX-175** | Impact Wood light 003 | 0.27 | 297 Hz | 0.00% | -0.9 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-175) |
| **AFX-176** | Impact Wood light 004 | 0.27 | 390 Hz | 0.00% | -1.2 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-176) |
| **AFX-177** | Impact Wood medium 000 | 0.33 | 212 Hz | 0.00% | -1.0 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-177) |
| **AFX-178** | Impact Wood medium 001 | 0.33 | 203 Hz | 0.00% | -1.0 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-178) |
| **AFX-179** | Impact Wood medium 002 | 0.33 | 253 Hz | 0.00% | -1.1 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-179) |
| **AFX-180** | Impact Wood medium 003 | 0.33 | 230 Hz | 0.00% | -1.0 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-180) |
| **AFX-181** | Impact Wood medium 004 | 0.33 | 215 Hz | 0.00% | -1.1 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-181) |
| **AFX-505** | Impact Metal 000 | 0.63 | 185 Hz | 0.00% | -0.9 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-505) |
| **AFX-506** | Impact Metal 001 | 0.69 | 49 Hz | 0.00% | -0.9 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-506) |
| **AFX-507** | Impact Metal 002 | 0.47 | 98 Hz | 0.00% | -0.9 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-507) |
| **AFX-508** | Impact Metal 003 | 0.78 | 189 Hz | 0.00% | -0.9 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-508) |
| **AFX-509** | Impact Metal 004 | 0.39 | 205 Hz | 0.00% | -0.9 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-509) |
| **AFX-698** | Splash 04 | 1.01 | 944 Hz | 14.01% | -1.0 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-698) |
| **AFX-703** | Splash 09 | 0.36 | 667 Hz | 3.28% | -5.3 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-703) |
| **AFX-704** | Splash 10 | 0.32 | 888 Hz | 6.33% | -0.5 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-704) |
| **AFX-724** | Bfh 1 rock falling 02 | 0.51 | 1449 Hz | 5.02% | -5.8 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-724) |
| **AFX-851** | Sand spell | 1.18 | 624 Hz | 1.83% | -3.5 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-851) |

### Blade

Draw, slice, chop.

1 of 6 clips ship untouched - 5 need levelling first.

| # | Name | Sec | Centroid | >3 kHz | Peak | Used in | |
| --- | --- | ---: | ---: | ---: | ---: | --- | --- |
| **AFX-029** | Draw Knife 3 | 0.48 | 1677 Hz | 10.08% | -11.4 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-029) |

### Footsteps

Carpet, concrete, grass, snow, wood.

35 of 44 clips ship untouched - 9 need levelling first.

| # | Name | Sec | Centroid | >3 kHz | Peak | Used in | |
| --- | --- | ---: | ---: | ---: | ---: | --- | --- |
| **AFX-033** | Footstep 02 | 0.24 | 511 Hz | 3.77% | -1.2 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-033) |
| **AFX-035** | Footstep 04 | 0.32 | 404 Hz | 0.19% | -3.5 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-035) |
| **AFX-036** | Footstep 05 | 0.28 | 301 Hz | 0.30% | -3.0 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-036) |
| **AFX-037** | Footstep 06 | 0.24 | 388 Hz | 0.56% | -0.3 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-037) |
| **AFX-040** | Footstep 09 | 0.22 | 295 Hz | 0.13% | -6.1 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-040) |
| **AFX-052** | Footstep carpet 000 | 0.14 | 452 Hz | 1.53% | -1.1 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-052) |
| **AFX-053** | Footstep carpet 001 | 0.14 | 463 Hz | 2.11% | -1.2 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-053) |
| **AFX-054** | Footstep carpet 002 | 0.14 | 463 Hz | 2.11% | -1.2 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-054) |
| **AFX-055** | Footstep carpet 003 | 0.14 | 313 Hz | 0.72% | -1.1 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-055) |
| **AFX-056** | Footstep carpet 004 | 0.14 | 313 Hz | 0.72% | -1.1 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-056) |
| **AFX-057** | Footstep concrete 000 | 0.11 | 242 Hz | 0.04% | -0.9 dB | move_step.ogg | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-057) |
| **AFX-058** | Footstep concrete 001 | 0.11 | 352 Hz | 0.89% | -1.1 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-058) |
| **AFX-059** | Footstep concrete 002 | 0.11 | 348 Hz | 0.83% | -1.0 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-059) |
| **AFX-060** | Footstep concrete 003 | 0.11 | 250 Hz | 0.11% | -1.1 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-060) |
| **AFX-061** | Footstep concrete 004 | 0.11 | 255 Hz | 0.04% | -1.0 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-061) |
| **AFX-062** | Footstep grass 000 | 0.78 | 641 Hz | 3.09% | -1.1 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-062) |
| **AFX-063** | Footstep grass 001 | 0.67 | 946 Hz | 6.72% | -1.1 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-063) |
| **AFX-064** | Footstep grass 002 | 0.69 | 993 Hz | 6.18% | -1.1 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-064) |
| **AFX-065** | Footstep grass 003 | 0.67 | 574 Hz | 2.76% | -0.9 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-065) |
| **AFX-066** | Footstep grass 004 | 0.59 | 692 Hz | 3.98% | -1.1 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-066) |
| **AFX-067** | Footstep snow 000 | 0.37 | 507 Hz | 1.34% | -0.8 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-067) |
| **AFX-068** | Footstep snow 001 | 0.37 | 281 Hz | 0.31% | -1.0 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-068) |
| **AFX-069** | Footstep snow 002 | 0.37 | 239 Hz | 0.21% | -0.9 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-069) |
| **AFX-070** | Footstep snow 003 | 0.37 | 301 Hz | 0.54% | -0.9 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-070) |
| **AFX-071** | Footstep snow 004 | 0.37 | 241 Hz | 0.28% | -1.1 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-071) |
| **AFX-072** | Footstep wood 000 | 0.25 | 120 Hz | 0.00% | -0.9 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-072) |
| **AFX-073** | Footstep wood 001 | 0.25 | 116 Hz | 0.00% | -1.0 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-073) |
| **AFX-074** | Footstep wood 002 | 0.25 | 109 Hz | 0.00% | -0.9 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-074) |
| **AFX-075** | Footstep wood 003 | 0.25 | 123 Hz | 0.00% | -1.1 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-075) |
| **AFX-076** | Footstep wood 004 | 0.25 | 100 Hz | 0.00% | -1.0 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-076) |
| **AFX-679** | Stomp 01 | 0.44 | 100 Hz | 0.00% | -0.6 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-679) |
| **AFX-847** | Stone 01 | 0.29 | 1155 Hz | 0.46% | -5.5 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-847) |
| **AFX-848** | Wood 01 | 0.24 | 250 Hz | 0.61% | -6.0 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-848) |
| **AFX-849** | Wood 02 | 0.24 | 204 Hz | 0.13% | -6.1 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-849) |
| **AFX-850** | Wood 03 | 0.32 | 168 Hz | 0.37% | -6.1 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-850) |

### Foley

Cloth, leather, books, creaks.

11 of 33 clips ship untouched - 22 need levelling first.

| # | Name | Sec | Centroid | >3 kHz | Peak | Used in | |
| --- | --- | ---: | ---: | ---: | ---: | --- | --- |
| **AFX-007** | Book Open | 0.15 | 1081 Hz | 12.07% | -11.5 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-007) |
| **AFX-012** | Cloth 1 | 0.66 | 493 Hz | 2.79% | -3.5 dB | combat_whiff.ogg | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-012) |
| **AFX-013** | Cloth 2 | 0.42 | 643 Hz | 2.49% | -7.9 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-013) |
| **AFX-014** | Cloth 3 | 0.48 | 333 Hz | 1.11% | -10.1 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-014) |
| **AFX-015** | Cloth 4 | 0.38 | 1115 Hz | 8.72% | -14.6 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-015) |
| **AFX-018** | Creak 1 | 0.66 | 2175 Hz | 16.19% | -6.7 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-018) |
| **AFX-019** | Creak 2 | 0.83 | 1719 Hz | 5.59% | -7.0 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-019) |
| **AFX-020** | Creak 3 | 0.34 | 1120 Hz | 1.09% | -7.4 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-020) |
| **AFX-030** | Drop Leather | 0.42 | 445 Hz | 2.96% | -0.1 dB | floor_gear_drop.ogg | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-030) |
| **AFX-043** | Handle Small Leather | 0.34 | 928 Hz | 8.16% | -11.6 dB | floor_item.ogg | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-043) |
| **AFX-852** | Dragonflap (cut 1.4s of 2.4s) | 1.40 | 40 Hz | 0.00% | -7.2 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-852) |

### Doors

Open and close.

0 of 12 clips ship untouched - 12 need levelling first.

_Nothing in this category passes the standing rule as distributed._

### Coins & tokens

Handling, stacking, dice, cards.

14 of 56 clips ship untouched - 42 need levelling first.

| # | Name | Sec | Centroid | >3 kHz | Peak | Used in | |
| --- | --- | ---: | ---: | ---: | ---: | --- | --- |
| **AFX-553** | Card fan 1 | 0.72 | 1193 Hz | 14.67% | -0.8 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-553) |
| **AFX-555** | Card place 1 | 0.69 | 1247 Hz | 13.53% | -1.2 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-555) |
| **AFX-562** | Card shove 4 | 0.81 | 1746 Hz | 18.86% | -1.6 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-562) |
| **AFX-564** | Card slide 1 | 0.60 | 1021 Hz | 6.67% | -1.5 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-564) |
| **AFX-565** | Card slide 2 | 0.58 | 1066 Hz | 10.30% | -1.3 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-565) |
| **AFX-566** | Card slide 3 | 0.60 | 1424 Hz | 16.12% | -1.4 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-566) |
| **AFX-571** | Card slide 8 | 0.67 | 2083 Hz | 15.72% | -1.7 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-571) |
| **AFX-578** | Chip lay 3 | 0.24 | 844 Hz | 2.18% | -1.6 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-578) |
| **AFX-600** | Dice throw 1 | 0.63 | 1636 Hz | 17.84% | -1.2 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-600) |
| **AFX-602** | Dice throw 3 | 0.57 | 540 Hz | 1.16% | -1.6 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-602) |
| **AFX-603** | Die throw 1 | 0.53 | 820 Hz | 1.50% | -1.4 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-603) |
| **AFX-604** | Die throw 2 | 0.65 | 529 Hz | 0.75% | -1.3 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-604) |
| **AFX-605** | Die throw 3 | 0.73 | 492 Hz | 0.06% | -1.6 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-605) |
| **AFX-606** | Die throw 4 | 0.47 | 570 Hz | 0.58% | -1.0 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-606) |

### Blast

Explosions and low-frequency booms.

21 of 30 clips ship untouched - 9 need levelling first.

| # | Name | Sec | Centroid | >3 kHz | Peak | Used in | |
| --- | --- | ---: | ---: | ---: | ---: | --- | --- |
| **AFX-495** | Explosion Crunch 000 | 0.78 | 263 Hz | 1.30% | -1.0 dB | floor_house.ogg | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-495) |
| **AFX-496** | Explosion Crunch 001 | 1.36 | 282 Hz | 1.39% | -0.6 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-496) |
| **AFX-497** | Explosion Crunch 002 | 1.26 | 715 Hz | 2.73% | -1.0 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-497) |
| **AFX-498** | Explosion Crunch 003 | 1.55 | 319 Hz | 2.39% | -0.9 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-498) |
| **AFX-499** | Explosion Crunch 004 | 1.98 | 127 Hz | 0.51% | -0.9 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-499) |
| **AFX-525** | Low Frequency explosion 000 | 2.00 | 83 Hz | 0.00% | -0.9 dB | combat_death_player.ogg | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-525) |
| **AFX-526** | Low Frequency explosion 001 | 1.00 | 93 Hz | 0.00% | -0.8 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-526) |
| **AFX-548** | Thruster Fire 000 | 5.00 | 1244 Hz | 7.64% | -0.8 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-548) |
| **AFX-549** | Thruster Fire 001 | 5.00 | 845 Hz | 5.13% | -0.8 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-549) |
| **AFX-550** | Thruster Fire 002 | 5.00 | 1643 Hz | 10.68% | -0.7 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-550) |
| **AFX-551** | Thruster Fire 003 | 5.00 | 348 Hz | 1.88% | -1.2 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-551) |
| **AFX-552** | Thruster Fire 004 | 5.00 | 2601 Hz | 17.99% | -1.4 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-552) |
| **AFX-760** | Bang 02 | 0.89 | 924 Hz | 6.52% | 0.0 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-760) |
| **AFX-762** | Bang 04 | 1.09 | 742 Hz | 4.14% | -1.6 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-762) |
| **AFX-763** | Bang 05 | 1.11 | 1121 Hz | 8.78% | -0.4 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-763) |
| **AFX-766** | Bang 08 | 0.87 | 613 Hz | 2.84% | -0.2 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-766) |
| **AFX-767** | Bang 09 | 1.11 | 734 Hz | 6.04% | -0.5 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-767) |
| **AFX-768** | Bang 10 | 1.38 | 455 Hz | 0.45% | -0.2 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-768) |
| **AFX-772** | Cannon 04 | 0.92 | 1227 Hz | 13.69% | 0.0 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-772) |
| **AFX-792** | Flame 0 | 0.45 | 156 Hz | 0.04% | -0.6 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-792) |
| **AFX-800** | Rain thunder (cut 1.6s at 22s of 44.4s) | 1.60 | 216 Hz | 0.88% | -5.4 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-800) |

### Synth stings

The closest a cc0 pack gets to a rune firing or a charge.

57 of 84 clips ship untouched - 27 need levelling first.

| # | Name | Sec | Centroid | >3 kHz | Peak | Used in | |
| --- | --- | ---: | ---: | ---: | ---: | --- | --- |
| **AFX-418** | High Down | 0.52 | 1286 Hz | 0.01% | -0.8 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-418) |
| **AFX-419** | High Up | 0.55 | 847 Hz | 0.11% | -0.1 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-419) |
| **AFX-420** | Laser 1 | 1.10 | 167 Hz | 0.06% | -0.8 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-420) |
| **AFX-421** | Laser 2 | 1.09 | 240 Hz | 0.39% | -0.9 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-421) |
| **AFX-422** | Laser 3 | 0.98 | 165 Hz | 0.09% | -0.8 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-422) |
| **AFX-423** | Laser 4 | 1.13 | 389 Hz | 0.74% | -0.8 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-423) |
| **AFX-424** | Laser 5 | 1.01 | 1057 Hz | 3.76% | -1.2 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-424) |
| **AFX-425** | Laser 6 | 0.97 | 1259 Hz | 6.35% | -1.2 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-425) |
| **AFX-426** | Laser 7 | 0.93 | 2083 Hz | 12.50% | -1.0 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-426) |
| **AFX-427** | Laser 8 | 0.99 | 3023 Hz | 15.01% | -0.2 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-427) |
| **AFX-428** | Laser 9 | 1.01 | 1190 Hz | 4.75% | -1.1 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-428) |
| **AFX-429** | Low Down | 0.78 | 82 Hz | 0.00% | -0.6 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-429) |
| **AFX-430** | Low Random | 0.55 | 124 Hz | 0.00% | -1.0 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-430) |
| **AFX-431** | Low Three Tone | 1.02 | 89 Hz | 0.00% | -0.5 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-431) |
| **AFX-432** | Pep Sound 1 | 0.52 | 288 Hz | 0.00% | -1.0 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-432) |
| **AFX-433** | Pep Sound 2 | 0.55 | 271 Hz | 0.00% | -1.1 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-433) |
| **AFX-434** | Pep Sound 3 | 0.44 | 434 Hz | 0.00% | -0.9 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-434) |
| **AFX-435** | Pep Sound 4 | 0.63 | 301 Hz | 0.00% | -0.8 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-435) |
| **AFX-436** | Pep Sound 5 | 0.63 | 665 Hz | 0.02% | -1.0 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-436) |
| **AFX-437** | Phase Jump 1 | 0.47 | 362 Hz | 0.00% | -1.2 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-437) |
| **AFX-438** | Phase Jump 2 | 0.39 | 512 Hz | 0.00% | -0.8 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-438) |
| **AFX-439** | Phase Jump 3 | 0.44 | 595 Hz | 0.05% | -0.5 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-439) |
| **AFX-440** | Phase Jump 4 | 0.47 | 1001 Hz | 0.69% | -0.8 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-440) |
| **AFX-442** | Phaser Down 1 | 0.47 | 751 Hz | 0.17% | -1.1 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-442) |
| **AFX-443** | Phaser Down 2 | 0.31 | 585 Hz | 0.13% | -1.3 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-443) |
| **AFX-444** | Phaser Down 3 | 0.50 | 547 Hz | 0.12% | -1.1 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-444) |
| **AFX-445** | Phaser Up 1 | 0.50 | 473 Hz | 0.03% | -1.3 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-445) |
| **AFX-446** | Phaser Up 2 | 0.42 | 618 Hz | 0.15% | -1.3 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-446) |
| **AFX-447** | Phaser Up 3 | 0.52 | 627 Hz | 0.08% | -1.1 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-447) |
| **AFX-448** | Phaser Up 4 | 0.37 | 631 Hz | 0.15% | -1.6 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-448) |
| **AFX-449** | Phaser Up 5 | 0.31 | 475 Hz | 0.03% | -1.2 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-449) |
| **AFX-450** | Phaser Up 6 | 0.34 | 634 Hz | 0.22% | -1.4 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-450) |
| **AFX-451** | Phaser Up 7 | 0.37 | 859 Hz | 0.40% | -1.1 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-451) |
| **AFX-469** | Three Tone 1 | 0.83 | 290 Hz | 0.03% | -1.0 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-469) |
| **AFX-470** | Three Tone 2 | 0.87 | 558 Hz | 1.89% | -1.4 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-470) |
| **AFX-471** | Tone 1 | 0.66 | 375 Hz | 0.48% | -1.0 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-471) |
| **AFX-472** | Two Tone 1 | 0.72 | 376 Hz | 0.38% | -1.1 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-472) |
| **AFX-473** | Two Tone 2 | 0.73 | 441 Hz | 0.45% | -1.7 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-473) |
| **AFX-475** | Zap 2 | 1.23 | 325 Hz | 0.29% | -0.5 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-475) |
| **AFX-476** | Zap Three Tone Down | 1.33 | 304 Hz | 0.26% | -0.4 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-476) |
| **AFX-477** | Zap Three Tone Up | 1.20 | 347 Hz | 0.29% | -0.1 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-477) |
| **AFX-478** | Zap Two Tone | 1.31 | 363 Hz | 0.33% | -0.6 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-478) |
| **AFX-479** | Zap Two Tone 2 | 1.20 | 564 Hz | 1.02% | -0.6 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-479) |
| **AFX-500** | Force Field 000 | 0.95 | 217 Hz | 0.00% | -0.9 dB | combat_drain.ogg | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-500) |
| **AFX-501** | Force Field 001 | 0.95 | 158 Hz | 0.00% | -0.9 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-501) |
| **AFX-502** | Force Field 002 | 0.96 | 273 Hz | 0.01% | -0.9 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-502) |
| **AFX-503** | Force Field 003 | 0.96 | 184 Hz | 0.01% | -0.9 dB | floor_warp.ogg | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-503) |
| **AFX-504** | Force Field 004 | 0.95 | 218 Hz | 0.01% | -0.9 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-504) |
| **AFX-510** | Laser Large 000 | 0.68 | 1241 Hz | 15.76% | -0.4 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-510) |
| **AFX-511** | Laser Large 001 | 0.72 | 702 Hz | 8.69% | -0.9 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-511) |
| **AFX-513** | Laser Large 003 | 0.72 | 1434 Hz | 19.29% | -0.5 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-513) |
| **AFX-514** | Laser Large 004 | 0.69 | 1700 Hz | 16.38% | -0.4 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-514) |
| **AFX-519** | Laser Retro 004 | 0.28 | 1477 Hz | 5.36% | -1.0 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-519) |
| **AFX-520** | Laser Small 000 | 0.24 | 571 Hz | 1.27% | -5.7 dB | combat_ability.ogg | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-520) |
| **AFX-523** | Laser Small 003 | 0.30 | 1171 Hz | 9.46% | -5.5 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-523) |
| **AFX-524** | Laser Small 004 | 0.41 | 90 Hz | 0.65% | -3.2 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-524) |
| **AFX-778** | Gong 02 | 1.19 | 511 Hz | 0.09% | -3.5 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-778) |

### Machine drone

Loops and hums.

48 of 69 clips ship untouched - 21 need levelling first.

| # | Name | Sec | Centroid | >3 kHz | Peak | Used in | |
| --- | --- | ---: | ---: | ---: | ---: | --- | --- |
| **AFX-464** | Space Trash 1 | 1.45 | 1716 Hz | 12.94% | -0.9 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-464) |
| **AFX-465** | Space Trash 2 | 1.47 | 1391 Hz | 10.51% | -0.8 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-465) |
| **AFX-466** | Space Trash 3 | 1.54 | 1798 Hz | 13.51% | -1.5 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-466) |
| **AFX-468** | Space Trash 5 | 1.43 | 1852 Hz | 15.21% | -1.0 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-468) |
| **AFX-480** | Computer Noise 000 | 5.00 | 1117 Hz | 0.10% | -1.0 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-480) |
| **AFX-481** | Computer Noise 001 | 5.00 | 1057 Hz | 0.12% | -0.9 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-481) |
| **AFX-482** | Computer Noise 002 | 5.00 | 882 Hz | 0.41% | -0.9 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-482) |
| **AFX-483** | Computer Noise 003 | 5.00 | 875 Hz | 0.42% | -1.0 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-483) |
| **AFX-490** | Engine Circular 000 | 5.00 | 925 Hz | 12.76% | -1.5 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-490) |
| **AFX-491** | Engine Circular 001 | 5.00 | 596 Hz | 6.90% | -0.3 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-491) |
| **AFX-492** | Engine Circular 002 | 5.00 | 539 Hz | 3.70% | -0.6 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-492) |
| **AFX-493** | Engine Circular 003 | 5.00 | 1228 Hz | 16.30% | -1.0 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-493) |
| **AFX-529** | Space Engine 000 | 5.00 | 59 Hz | 0.01% | -1.0 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-529) |
| **AFX-530** | Space Engine 001 | 5.00 | 65 Hz | 0.01% | -1.0 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-530) |
| **AFX-531** | Space Engine 002 | 5.00 | 117 Hz | 0.03% | -0.9 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-531) |
| **AFX-532** | Space Engine 003 | 5.00 | 173 Hz | 0.01% | -0.9 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-532) |
| **AFX-533** | Space Engine Large 000 | 5.00 | 129 Hz | 0.80% | -0.9 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-533) |
| **AFX-537** | Space Engine Large 004 | 5.00 | 566 Hz | 4.37% | -0.2 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-537) |
| **AFX-538** | Space Engine Low 000 | 5.00 | 159 Hz | 0.00% | -1.0 dB | boss_arrive.ogg | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-538) |
| **AFX-539** | Space Engine Low 001 | 5.00 | 134 Hz | 0.00% | -0.9 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-539) |
| **AFX-540** | Space Engine Low 002 | 5.00 | 61 Hz | 0.00% | -0.9 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-540) |
| **AFX-541** | Space Engine Low 003 | 5.00 | 123 Hz | 0.00% | -1.0 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-541) |
| **AFX-542** | Space Engine Low 004 | 5.00 | 111 Hz | 0.00% | -1.0 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-542) |
| **AFX-543** | Space Engine Small 000 | 5.00 | 136 Hz | 0.01% | -0.9 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-543) |
| **AFX-544** | Space Engine Small 001 | 5.00 | 315 Hz | 0.10% | -1.0 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-544) |
| **AFX-545** | Space Engine Small 002 | 5.00 | 228 Hz | 0.02% | -1.1 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-545) |
| **AFX-546** | Space Engine Small 003 | 5.00 | 268 Hz | 0.11% | -0.9 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-546) |
| **AFX-547** | Space Engine Small 004 | 5.00 | 283 Hz | 0.08% | -1.0 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-547) |
| **AFX-737** | Ambient 01 (cut 1.2s of 8.2s) | 1.20 | 210 Hz | 0.02% | -6.0 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-737) |
| **AFX-738** | Ambient 02 (cut 1.2s of 3.2s) | 1.20 | 697 Hz | 2.57% | -6.3 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-738) |
| **AFX-739** | Ambient 03 (cut 1.2s of 7.0s) | 1.20 | 311 Hz | 0.21% | -6.0 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-739) |
| **AFX-741** | Machine 02 | 0.63 | 787 Hz | 6.64% | -6.2 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-741) |
| **AFX-745** | Machine 06 (cut 1.2s of 3.2s) | 1.20 | 588 Hz | 5.95% | -5.6 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-745) |
| **AFX-747** | Machine 08 (cut 1.2s of 4.5s) | 1.20 | 457 Hz | 0.34% | -6.0 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-747) |
| **AFX-751** | Pump 01 (cut 1.2s of 3.1s) | 1.20 | 1272 Hz | 11.67% | -5.6 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-751) |
| **AFX-752** | Pump 02 (cut 1.2s of 2.1s) | 1.20 | 1318 Hz | 7.11% | -5.7 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-752) |
| **AFX-753** | Rolling | 1.06 | 338 Hz | 0.56% | -6.3 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-753) |
| **AFX-754** | Water boiling (cut 1.2s of 4.5s) | 1.21 | 672 Hz | 2.98% | -6.1 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-754) |
| **AFX-758** | Weird 03 (cut 1.2s of 3.5s) | 1.20 | 1548 Hz | 16.13% | -6.9 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-758) |
| **AFX-779** | Machine 01 | 0.55 | 1730 Hz | 18.58% | -6.5 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-779) |
| **AFX-781** | Machine 03 | 0.46 | 152 Hz | 0.27% | -14.6 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-781) |
| **AFX-791** | Fire 1 0 (cut 0.9s at 1s of 3.5s) | 0.90 | 377 Hz | 2.00% | -6.7 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-791) |
| **AFX-793** | Fire (cut 0.9s at 11s of 29.3s) | 0.91 | 592 Hz | 4.56% | -5.8 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-793) |
| **AFX-795** | Wind 1 (cut 1s at 8.5s of 60.0s) | 1.00 | 761 Hz | 0.00% | -6.5 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-795) |
| **AFX-796** | Wind 2 (cut 1s at 8.5s of 60.0s) | 1.00 | 712 Hz | 0.00% | -6.4 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-796) |
| **AFX-797** | Wind 3 (cut 1s at 8.5s of 60.0s) | 1.00 | 765 Hz | 0.00% | -5.6 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-797) |
| **AFX-798** | Wind 4 (cut 1s at 8.5s of 60.0s) | 1.00 | 703 Hz | 0.00% | -6.4 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-798) |
| **AFX-799** | Wind 5 (cut 1s at 8.5s of 60.0s) | 1.00 | 722 Hz | 0.00% | -6.8 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-799) |

### Creature

Wet, organic.

44 of 102 clips ship untouched - 58 need levelling first.

| # | Name | Sec | Centroid | >3 kHz | Peak | Used in | |
| --- | --- | ---: | ---: | ---: | ---: | --- | --- |
| **AFX-528** | Slime 001 | 4.71 | 1666 Hz | 4.34% | -1.0 dB | hub_devour.ogg | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-528) |
| **AFX-612** | Burble 01 | 0.99 | 1320 Hz | 3.76% | -5.0 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-612) |
| **AFX-613** | Burble 02 | 0.93 | 1489 Hz | 4.73% | -2.1 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-613) |
| **AFX-615** | Eat 02 | 0.39 | 778 Hz | 6.56% | -1.8 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-615) |
| **AFX-618** | Grunt 01 | 0.93 | 353 Hz | 4.02% | -6.4 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-618) |
| **AFX-619** | Grunt 02 | 0.53 | 218 Hz | 0.01% | -8.2 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-619) |
| **AFX-620** | Grunt 03 | 0.67 | 423 Hz | 0.54% | -5.2 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-620) |
| **AFX-621** | Grunt 04 | 0.61 | 1123 Hz | 5.32% | -0.3 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-621) |
| **AFX-622** | Grunt 05 | 0.65 | 968 Hz | 7.59% | -2.5 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-622) |
| **AFX-623** | Howl | 0.72 | 512 Hz | 0.43% | -2.4 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-623) |
| **AFX-624** | Hurt 01 | 0.49 | 1743 Hz | 8.29% | -2.3 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-624) |
| **AFX-628** | Hurt 05 | 0.45 | 532 Hz | 1.49% | -2.4 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-628) |
| **AFX-631** | Monster 03 | 0.78 | 415 Hz | 2.32% | -0.5 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-631) |
| **AFX-632** | Monster 04 | 1.28 | 90 Hz | 0.00% | -2.1 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-632) |
| **AFX-634** | Monster 06 | 0.83 | 280 Hz | 0.28% | -0.8 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-634) |
| **AFX-635** | Monster 07 | 1.13 | 134 Hz | 0.00% | -0.3 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-635) |
| **AFX-636** | Roar 01 | 0.37 | 159 Hz | 0.02% | -10.7 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-636) |
| **AFX-637** | Roar 02 | 0.90 | 140 Hz | 0.12% | -3.3 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-637) |
| **AFX-642** | Troll 01 | 0.57 | 259 Hz | 0.04% | -8.6 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-642) |
| **AFX-643** | Troll 02 | 0.79 | 413 Hz | 1.06% | -1.8 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-643) |
| **AFX-644** | Troll 03 | 0.42 | 466 Hz | 0.79% | -0.9 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-644) |
| **AFX-645** | Attack 01 | 0.19 | 1851 Hz | 8.88% | -1.4 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-645) |
| **AFX-653** | Die 03 | 0.66 | 867 Hz | 1.46% | -0.5 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-653) |
| **AFX-655** | Monster 08 | 0.48 | 780 Hz | 5.24% | -1.0 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-655) |
| **AFX-656** | Monster 09 | 0.55 | 236 Hz | 0.10% | -1.2 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-656) |
| **AFX-657** | Monster 10 | 0.49 | 1595 Hz | 12.89% | -0.9 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-657) |
| **AFX-658** | Monster 11 | 0.41 | 1820 Hz | 7.88% | -0.5 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-658) |
| **AFX-660** | Monster 13 | 0.70 | 1796 Hz | 19.32% | -6.5 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-660) |
| **AFX-662** | Monster 15 | 0.40 | 451 Hz | 0.99% | -0.6 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-662) |
| **AFX-665** | Monster 18 | 0.79 | 2281 Hz | 10.46% | -0.8 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-665) |
| **AFX-667** | Monster 20 | 1.52 | 327 Hz | 0.88% | -1.0 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-667) |
| **AFX-668** | Roar 04 | 0.91 | 293 Hz | 0.00% | -1.4 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-668) |
| **AFX-669** | Roar 05 | 1.13 | 263 Hz | 0.11% | -0.7 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-669) |
| **AFX-670** | Roar 06 | 0.95 | 293 Hz | 0.15% | -1.6 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-670) |
| **AFX-672** | Slime 02 | 0.53 | 1551 Hz | 8.22% | -0.8 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-672) |
| **AFX-677** | Slime 07 | 0.38 | 1530 Hz | 9.36% | -3.7 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-677) |
| **AFX-678** | Slime 08 | 0.63 | 1230 Hz | 2.92% | -4.4 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-678) |
| **AFX-680** | Bubble 01 | 0.70 | 698 Hz | 0.75% | -3.9 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-680) |
| **AFX-681** | Bubble 02 | 0.36 | 510 Hz | 0.00% | -6.8 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-681) |
| **AFX-693** | Slime 09 | 0.65 | 1665 Hz | 19.53% | -0.3 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-693) |
| **AFX-694** | Slime 10 | 0.59 | 1372 Hz | 18.04% | -0.8 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-694) |
| **AFX-838** | Qubodup Ghost Moan 01 (cut 1.4s of 3.0s) | 1.40 | 93 Hz | 0.00% | -0.2 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-838) |
| **AFX-839** | Qubodup Ghost Moan 02 (cut 1.4s of 5.2s) | 1.40 | 107 Hz | 0.00% | -2.3 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-839) |
| **AFX-840** | Qubodup Ghost Moan 03 (cut 1.4s of 5.7s) | 1.40 | 59 Hz | 0.00% | -0.2 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-840) |

### Jingles

Short musical stingers -- the only music in the bank.

85 of 85 clips ship untouched.

| # | Name | Sec | Centroid | >3 kHz | Peak | Used in | |
| --- | --- | ---: | ---: | ---: | ---: | --- | --- |
| **AFX-333** | Jingles HIT 00 | 0.28 | 616 Hz | 2.97% | -4.0 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-333) |
| **AFX-334** | Jingles HIT 01 | 0.51 | 698 Hz | 5.77% | -4.2 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-334) |
| **AFX-335** | Jingles HIT 02 | 0.52 | 714 Hz | 6.24% | -4.1 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-335) |
| **AFX-336** | Jingles HIT 03 | 0.75 | 581 Hz | 2.67% | -3.8 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-336) |
| **AFX-337** | Jingles HIT 04 | 0.64 | 665 Hz | 3.67% | -4.1 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-337) |
| **AFX-338** | Jingles HIT 05 | 0.61 | 678 Hz | 5.37% | -4.0 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-338) |
| **AFX-339** | Jingles HIT 06 | 0.51 | 646 Hz | 5.06% | -4.1 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-339) |
| **AFX-340** | Jingles HIT 07 | 0.28 | 823 Hz | 9.27% | -4.4 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-340) |
| **AFX-341** | Jingles HIT 08 | 0.28 | 795 Hz | 8.94% | -4.1 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-341) |
| **AFX-342** | Jingles HIT 09 | 0.75 | 715 Hz | 6.67% | -4.2 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-342) |
| **AFX-343** | Jingles HIT 10 | 0.75 | 724 Hz | 6.92% | -4.2 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-343) |
| **AFX-344** | Jingles HIT 11 | 0.96 | 545 Hz | 2.04% | -4.0 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-344) |
| **AFX-345** | Jingles HIT 12 | 0.28 | 579 Hz | 2.76% | -4.0 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-345) |
| **AFX-346** | Jingles HIT 13 | 0.29 | 577 Hz | 2.74% | -4.1 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-346) |
| **AFX-347** | Jingles HIT 14 | 0.42 | 462 Hz | 1.65% | -3.9 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-347) |
| **AFX-348** | Jingles HIT 15 | 1.16 | 763 Hz | 3.91% | -4.1 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-348) |
| **AFX-349** | Jingles HIT 16 | 0.29 | 625 Hz | 3.03% | -3.8 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-349) |
| **AFX-350** | Jingles NES 00 | 1.76 | 893 Hz | 4.94% | -5.2 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-350) |
| **AFX-351** | Jingles NES 01 | 0.41 | 890 Hz | 4.88% | -4.7 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-351) |
| **AFX-352** | Jingles NES 02 | 0.39 | 892 Hz | 4.91% | -6.0 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-352) |
| **AFX-353** | Jingles NES 03 | 0.60 | 964 Hz | 5.39% | -4.1 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-353) |
| **AFX-354** | Jingles NES 04 | 0.60 | 969 Hz | 5.45% | -4.9 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-354) |
| **AFX-355** | Jingles NES 05 | 0.91 | 868 Hz | 4.99% | -4.6 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-355) |
| **AFX-356** | Jingles NES 06 | 0.80 | 945 Hz | 5.59% | -6.4 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-356) |
| **AFX-357** | Jingles NES 07 | 0.75 | 938 Hz | 5.11% | -4.9 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-357) |
| **AFX-358** | Jingles NES 08 | 0.62 | 922 Hz | 5.12% | -4.6 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-358) |
| **AFX-359** | Jingles NES 09 | 0.44 | 1056 Hz | 6.16% | -4.4 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-359) |
| **AFX-360** | Jingles NES 10 | 0.41 | 1057 Hz | 6.08% | -6.1 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-360) |
| **AFX-361** | Jingles NES 11 | 0.83 | 985 Hz | 5.41% | -4.9 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-361) |
| **AFX-362** | Jingles NES 12 | 0.85 | 983 Hz | 5.38% | -4.6 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-362) |
| **AFX-363** | Jingles NES 13 | 1.05 | 810 Hz | 4.32% | -4.1 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-363) |
| **AFX-364** | Jingles NES 14 | 0.37 | 856 Hz | 4.96% | -4.2 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-364) |
| **AFX-365** | Jingles NES 15 | 0.43 | 856 Hz | 4.98% | -5.9 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-365) |
| **AFX-366** | Jingles NES 16 | 0.51 | 789 Hz | 4.24% | -4.1 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-366) |
| **AFX-367** | Jingles PIZZI 00 | 0.49 | 445 Hz | 0.51% | -6.1 dB | progress_level_up.ogg | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-367) |
| **AFX-368** | Jingles PIZZI 01 | 1.00 | 402 Hz | 0.36% | -5.1 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-368) |
| **AFX-369** | Jingles PIZZI 02 | 0.96 | 397 Hz | 0.35% | -3.9 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-369) |
| **AFX-370** | Jingles PIZZI 03 | 1.15 | 310 Hz | 0.15% | -4.2 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-370) |
| **AFX-371** | Jingles PIZZI 04 | 0.56 | 326 Hz | 0.20% | -2.9 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-371) |
| **AFX-372** | Jingles PIZZI 05 | 0.54 | 322 Hz | 0.19% | -5.6 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-372) |
| **AFX-373** | Jingles PIZZI 06 | 0.69 | 302 Hz | 0.13% | -4.2 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-373) |
| **AFX-374** | Jingles PIZZI 07 | 1.32 | 368 Hz | 0.22% | -5.7 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-374) |
| **AFX-375** | Jingles PIZZI 08 | 0.57 | 359 Hz | 0.21% | -4.8 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-375) |
| **AFX-376** | Jingles PIZZI 09 | 0.57 | 360 Hz | 0.21% | -5.1 dB | town_enter.ogg | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-376) |
| **AFX-377** | Jingles PIZZI 10 | 0.80 | 394 Hz | 0.29% | -4.6 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-377) |
| **AFX-378** | Jingles PIZZI 11 | 0.79 | 393 Hz | 0.26% | -4.2 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-378) |
| **AFX-379** | Jingles PIZZI 12 | 0.99 | 336 Hz | 0.18% | -4.2 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-379) |
| **AFX-380** | Jingles PIZZI 13 | 0.88 | 387 Hz | 0.24% | -6.2 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-380) |
| **AFX-381** | Jingles PIZZI 14 | 0.92 | 377 Hz | 0.26% | -4.9 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-381) |
| **AFX-382** | Jingles PIZZI 15 | 0.81 | 369 Hz | 0.25% | -3.6 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-382) |
| **AFX-383** | Jingles PIZZI 16 | 0.46 | 446 Hz | 0.54% | -5.4 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-383) |
| **AFX-384** | Jingles SAX 00 | 0.39 | 925 Hz | 0.39% | -10.2 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-384) |
| **AFX-385** | Jingles SAX 01 | 0.89 | 849 Hz | 0.36% | -9.5 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-385) |
| **AFX-386** | Jingles SAX 02 | 0.87 | 850 Hz | 0.36% | -10.0 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-386) |
| **AFX-387** | Jingles SAX 03 | 1.12 | 596 Hz | 0.14% | -10.6 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-387) |
| **AFX-388** | Jingles SAX 04 | 0.39 | 743 Hz | 0.34% | -10.1 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-388) |
| **AFX-389** | Jingles SAX 05 | 0.46 | 742 Hz | 0.34% | -10.4 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-389) |
| **AFX-390** | Jingles SAX 06 | 0.51 | 598 Hz | 0.15% | -10.4 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-390) |
| **AFX-391** | Jingles SAX 07 | 1.74 | 672 Hz | 0.16% | -10.6 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-391) |
| **AFX-392** | Jingles SAX 08 | 0.39 | 707 Hz | 0.21% | -10.5 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-392) |
| **AFX-393** | Jingles SAX 09 | 0.37 | 706 Hz | 0.21% | -10.6 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-393) |
| **AFX-394** | Jingles SAX 10 | 0.64 | 814 Hz | 0.36% | -9.8 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-394) |
| **AFX-395** | Jingles SAX 11 | 0.62 | 813 Hz | 0.36% | -10.4 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-395) |
| **AFX-396** | Jingles SAX 12 | 0.85 | 679 Hz | 0.21% | -10.5 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-396) |
| **AFX-397** | Jingles SAX 13 | 0.78 | 762 Hz | 0.25% | -10.6 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-397) |
| **AFX-398** | Jingles SAX 14 | 0.75 | 792 Hz | 0.32% | -9.8 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-398) |
| **AFX-399** | Jingles SAX 15 | 0.60 | 760 Hz | 0.30% | -10.2 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-399) |
| **AFX-400** | Jingles SAX 16 | 0.41 | 920 Hz | 0.39% | -10.1 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-400) |
| **AFX-401** | Jingles STEEL 00 | 0.93 | 716 Hz | 1.22% | -2.6 dB | floor_checkpoint.ogg | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-401) |
| **AFX-402** | Jingles STEEL 01 | 1.38 | 656 Hz | 0.80% | -0.8 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-402) |
| **AFX-403** | Jingles STEEL 02 | 1.39 | 669 Hz | 0.85% | -0.8 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-403) |
| **AFX-404** | Jingles STEEL 03 | 1.39 | 524 Hz | 0.05% | -1.5 dB | hub_revive.ogg | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-404) |
| **AFX-405** | Jingles STEEL 04 | 0.91 | 533 Hz | 0.05% | -1.5 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-405) |
| **AFX-406** | Jingles STEEL 05 | 0.94 | 534 Hz | 0.05% | -2.2 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-406) |
| **AFX-407** | Jingles STEEL 06 | 1.38 | 507 Hz | 0.04% | -1.4 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-407) |
| **AFX-408** | Jingles STEEL 07 | 1.55 | 615 Hz | 0.08% | -2.6 dB | progress_bind.ogg | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-408) |
| **AFX-409** | Jingles STEEL 08 | 0.80 | 599 Hz | 0.07% | -1.8 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-409) |
| **AFX-410** | Jingles STEEL 09 | 0.59 | 593 Hz | 0.07% | -1.0 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-410) |
| **AFX-411** | Jingles STEEL 10 | 0.91 | 661 Hz | 0.70% | -1.3 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-411) |
| **AFX-412** | Jingles STEEL 11 | 0.83 | 654 Hz | 0.68% | -0.7 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-412) |
| **AFX-413** | Jingles STEEL 12 | 1.26 | 556 Hz | 0.06% | -1.2 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-413) |
| **AFX-414** | Jingles STEEL 13 | 1.05 | 635 Hz | 0.10% | -2.4 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-414) |
| **AFX-415** | Jingles STEEL 14 | 1.38 | 622 Hz | 0.52% | -1.2 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-415) |
| **AFX-416** | Jingles STEEL 15 | 0.94 | 614 Hz | 0.63% | -1.5 dB | _unassigned_ | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-416) |
| **AFX-417** | Jingles STEEL 16 | 0.91 | 719 Hz | 1.16% | -2.6 dB | boss_fell.ogg | [Play](https://playdfmc.com/dungeon-dev/afx.html#AFX-417) |

