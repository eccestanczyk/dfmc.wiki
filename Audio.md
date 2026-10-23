# Audio

Every sound in the game is one row of `codex/audio_cues.csv`: what fires it, the file it plays, the gain it plays
at and the bus it plays on. A row with no file is synthesised at runtime from its recipe. The mixer's sliders are
under **Settings → Audio** (see [Interface](Interface)).

## The rules every sound keeps

- **Nothing shrill.** "Never use annoying high pitched sounds, deeper is better and more comfortable." A sound is
  judged by measurement: its spectral centroid and its share of energy above 3 kHz. Deep is the default; a sound
  is bright only where the brightness means something.
- **No words.** A voice never says a phrase you can read — a found recording is cut into grains shorter than a
  syllable and re-ordered first.
- **One level for all music.** Every music track plays at −29 LUFS, so walking from town into the halls or into a
  boss's den never jumps or drops in volume.
- **Every track loops without a seam.** Music loops end to start; each file is cut so that join is a moment the
  recording already contained — no click, and no stretch of silence at the loop point.
- **One bed per zone.** Each of the eleven zones has its own ambience, from its own recording.
- **A blow sounds by who it lands on.** A blow on your beast plays the "you are hit" sound; a blow on anything else —
  a mine or a glyph biting an enemy, an enemy shoved onto a trap — plays the "your blow lands" sound; a bleed's tick
  has its own.

## Ability sounds

Every ability has a sound of its own, composed from one to four clips of the [AFX Bank](AFX-Bank) and timed so the
hit you hear lands with the hit you see. It grows with the move: stage 2 and stage 3 keep the first sound and add
layers to it. The basic attack keeps its own sound. You hear an enemy's ability only when you can see it happen. Every
clip is levelled to the same loudness and never peaks loud, and the **Sound effects** slider (with its **Attacks**
row) turns them down like any other effect.

## Creature cries

Every creature has a cry of its own — synthesised, not recorded, the way the old monster games did it: one base cry
per evolution line, and each stage of the line lower, longer and rougher than the last. An enemy cries when it
wakes, the first time on a floor it lands a blow on you, and when it dies; your mon cries as each floor's loading
screen lifts on it, and when it dies. A death cry is the creature's own cry, a step lower and cut short. You hear a
creature only when you can see it, and only one cry at a time — two inside 0.4 s and the second is dropped. Cries are
on the **Voices** slider, not on Sound effects; dragging Voices plays your mon's cry. No cry has meaningful energy above
4 kHz.

## The gate

One shared check, `tools/audio/gate.mjs`, measures every sound a build tool writes — harshness, a silent gap, and
the loop seam — and the build stops on a sound outside it. The review picture for audio work is a spectrogram, the
way a hole in the Void bed was first seen.

As of 2026-09-28, nothing in the table peaks above −3 dBFS once its gain is applied, all sixteen music tracks pass
the loop checks, and 24 older sourced effects are still brighter than the rule and wait on a rebuild.

Since 2026-10-08 every ability's sound is checked as a whole, the way it plays — its clips mixed, pitched and timed —
and must keep under a fifth of its energy above 3 kHz. The codex's own sound table had 32 ability sounds over that
line; the Dungeon's build quiets or deepens the layers responsible in 34 cells (three moves trade an ice-shatter or a
gravel clip for a deeper one of the same kind), and a build with any sound over the line does not ship.

## Where the sounds come from

Sourced sounds are CC0 (Kenney, OpenGameArt); the whole library the game can draw on is the [AFX Bank](AFX-Bank).
Every file the game plays must be free to use commercially and ask at most a credit: public domain (CC0), or
Creative Commons Attribution 4.0 with its credit line. Anything not for commercial use, no-edits, share-alike or paid
is refused by the build, and so is a CC BY track with no credit. The credit lines are listed under
**Settings › System › Credits**, built from the same table, so a credited song can never ship without its line. Today
every sourced sound is CC0, so the screen says no credit is needed yet; the effect library stays CC0 only.
Every recorded sound is Ogg Vorbis, which Apple's browsers play from iOS / iPadOS 18.4 and macOS 15.4. On an older
iPhone or Mac the game still makes sound — each effect falls back to its synthesised stand-in, an ability plays the
shared ability sound, the music its stand-in tone, and the creature cries are synthesised anyway — only the recordings themselves are missing.
A bug report sent from such a device says so on its own.
Generated sounds are built by seeded scripts under `tools/audio/`, so a rebuild sounds and measures the same.
