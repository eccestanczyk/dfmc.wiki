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

## The gate

One shared check, `tools/audio/gate.mjs`, measures every sound a build tool writes — harshness, a silent gap, and
the loop seam — and the build stops on a sound outside it. The review picture for audio work is a spectrogram, the
way a hole in the Void bed was first seen.

As of 2026-09-28, nothing in the table peaks above −3 dBFS once its gain is applied, all sixteen music tracks pass
the loop checks, and 24 older sourced effects are still brighter than the rule and wait on a rebuild.

## Where the sounds come from

Sourced sounds are CC0 (Kenney, OpenGameArt); the whole library the game can draw on is the [AFX Bank](AFX-Bank).
Generated sounds are built by seeded scripts under `tools/audio/`, so a rebuild sounds and measures the same.
