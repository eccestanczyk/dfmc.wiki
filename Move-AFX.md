# Move AFX
Every ability in Herumon Tower plays a composed sound from the AFX bank: 401 moves at three stages plus the 18 class ultimates, **1221 compositions, 173 distinct clips of the 606 in the bank** (2026-09-24). Nothing is synthesised any more; a move with no composition is silent.

The compositions live in `codex/move_vfx.csv` (columns `AFX_S1`, `AFX_S2`, `AFX_S3`, beside the visual `FX_S*` columns) in the public codex, mirrored onto `moves.csv`; the grammar, budgets and rules are in `codex/AFX_SPEC.md` and the gate is `tools/afx_lint.py`. The client plays them through one Web Audio player; the review page `workflow/vfx.html` in the dfmc repo plays the same thing from the same columns, in sync with the effect, and `workflow/audio.html` plays the bank, the event cues and the music beds. Both are served locally from `dfmc/workflow/` (`python -m http.server 8000` in the dfmc checkout, then `http://localhost:8000/workflow/<page>`; team pages left the public codex on 2026-11-03).

## The bank

606 CC0 clips from eight Kenney packs, shared verbatim with the mystery dungeon's bank (`playdfmc.com/dungeon/afx.html`). Every clip carries its measurements: spectral centroid, share of energy above 3 kHz, peak. The standing rule is **nothing shrill** - "never use annoying high pitched sounds, deeper is better" - so a clip with a fifth of its energy above 3 kHz may only be used pitched at least three semitones down, and a clip that peaks above 0 dBFS only at a gain of 0.7 or less. Interface, coin, jingle and door clips are refused on a move.

## How a move evolves

Like its effect, a move keeps its core clip at every stage and **adds**: stage 1 is one or two layers under 0.9 s, stage 2 adds a texture, stage 3 adds a low tail and runs up to 1.6 s. Ultimates are three to five layers up to 2.6 s. The first loud layer lands when the effect's first target layer does, so the hit is heard when it is seen.

**Skullplate Onslaught** (`M-THORNBACK-2`)

| stage | composition |
|---|---|
| S1 | `AFX-127 g0.6 p-3` |
| S2 | `AFX-127 g0.6 p-3 \| AFX-167 g0.55 p-2 d120` |
| S3 | `AFX-127 g0.6 p-4 \| AFX-167 g0.55 p-3 d130 \| AFX-121 g0.5 p-2 d220 \| AFX-495 g0.45 p-5 d380` |

**Calcify** (`M-GOLGOTH-4`)

| stage | composition |
|---|---|
| S1 | `AFX-130 g0.7 p-4` |
| S2 | `AFX-130 g0.7 p-4 \| AFX-119 g0.55 p-1 d150 \| AFX-502 g0.45 p0 d200` |
| S3 | `AFX-130 g0.7 p-5 \| AFX-119 g0.6 p-2 d150 \| AFX-502 g0.5 p-4 d250 \| AFX-526 g0.6 p-3 d350` |

**Exsanguinate** (`M-SANGLEECH-1`)

| stage | composition |
|---|---|
| S1 | `AFX-527 g0.7 p-7` |
| S2 | `AFX-527 g0.7 p-7 \| AFX-152 g0.5 p-5 d100 \| AFX-429 g0.5 p-3 d260` |
| S3 | `AFX-527 g0.7 p-7 \| AFX-152 g0.5 p-5 d100 \| AFX-429 g0.5 p-3 d260 \| AFX-526 g0.55 p-3 d400` |

## Reading a composition

`AFX-231 g0.9 p-5 | AFX-526 g0.55 d160` - clip 231 at 0.9 gain, five semitones down; clip 526 at 0.55 gain, 160 ms after the cast. Tokens: `g` gain 0.05-1.5, `p` pitch in semitones -12..12 (down lengthens the clip), `d` delay ms, `n` repeats with `i` ms between them, `j` random pitch jitter per play.

## Music

Each zone has its own bed, the ten beds the mystery dungeon authored from CC0 field recordings and drones, normalised to one level. **The Void Apex borrows them two floors at a time**: floors 101-102 play the Grasslands bed, 103-104 Tidal Shallows, and so on to 119-120 on the Flaming Hellscape bed. Hub screens, boss floors and the title have beds of their own. `codex/bgm.csv`.

| track | zone / state | floors |
|---|---|---|
| `grasslands` | Grasslands | 1-10, 101-102 |
| `tidal` | Tidal Shallows | 11-20, 103-104 |
| `desert` | Desert Plains | 21-30, 105-106 |
| `thicket` | Swarm Thicket | 31-40, 107-108 |
| `crag` | The Crag | 41-50, 109-110 |
| `peaks` | Storm Peaks | 51-60, 111-112 |
| `bog` | Sunken Bog | 61-70, 113-114 |
| `undercave` | Underwater Cave | 71-80, 115-116 |
| `gemstone` | Gemstone Cave | 81-90, 117-118 |
| `hellscape` | Flaming Hellscape | 91-100, 119-120 |
| `hub` | In file -12.1 LUFS, peak -0.2 dBFS; Gain 0.144 matches it to | - |
| `boss` | In file -11.0 LUFS, peak -0.9 dBFS; Gain 0.126 matches it to | - |
| `title` | In file -17.5 LUFS, peak 2.6 dBFS; Gain 0.267 matches it to  | - |

## Event sounds

34 event cues in `codex/afx_events.csv` (buttons, windows, refusals, toasts, the start and end of a fight, a unit falling, level-ups, the advancement ceremony, hatching, crafting, drops, purchases, the boss, the ascent), 20 of them wired in the client so far. Settings > Audio has Master, Music and Sound Effects sliders and Mute All Sound.

## Where each clip is used

| clip | name | group | layers |
|---|---|---|---:|
| **AFX-527** | Slime 000 | creature | 153 |
| **AFX-495** | Explosion Crunch 000 | blast | 147 |
| **AFX-526** | Low Frequency explosion 001 | blast | 141 |
| **AFX-430** | Low Random | arcane | 117 |
| **AFX-429** | Low Down | arcane | 100 |
| **AFX-014** | Cloth 3 | foley | 94 |
| **AFX-012** | Cloth 1 | foley | 86 |
| **AFX-442** | Phaser Down 1 | arcane | 65 |
| **AFX-020** | Creak 3 | foley | 55 |
| **AFX-152** | Impact Soft heavy 000 | impact | 53 |
| **AFX-431** | Low Three Tone | arcane | 51 |
| **AFX-443** | Phaser Down 2 | arcane | 48 |
| **AFX-013** | Cloth 2 | foley | 46 |
| **AFX-015** | Cloth 4 | foley | 46 |
| **AFX-509** | Impact Metal 004 | material | 45 |
| **AFX-444** | Phaser Down 3 | arcane | 45 |
| **AFX-507** | Impact Metal 002 | material | 44 |
| **AFX-505** | Impact Metal 000 | material | 41 |
| **AFX-119** | Impact Mining 002 | material | 34 |
| **AFX-501** | Force Field 001 | arcane | 32 |
| **AFX-155** | Impact Soft heavy 003 | impact | 32 |
| **AFX-506** | Impact Metal 001 | material | 32 |
| **AFX-471** | Tone 1 | arcane | 31 |
| **AFX-121** | Impact Mining 004 | material | 30 |
| **AFX-154** | Impact Soft heavy 002 | impact | 30 |
