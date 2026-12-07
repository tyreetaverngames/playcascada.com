# Hold length and lit window (2026-12-06, shared with the video pipeline)

Both rules must stay identical in the game and in the video pipeline.

## Hold length (chart solver)
Imported MIDIs often store a note's full pedal ring as its duration, so a tapped note can "last" 4–6 s. The solver read that duration as how long the finger holds the key. It then thought keys and fingers were busy and dropped real melody notes (skip), even at L7.

    hold = max(0.08, min(durationSec, 0.35, nextOnsetOfSamePitch − startSec − 0.03))

`computeHolds()` sets `n.holdSec` at the start of every chart, and `holdOf(n)` reads it. These parts use the hold instead of `durationSec`:
- `repairKeyOverlaps`: when a key is busy.
- `capSimultaneity`: which notes count as held at once.
- `solvePlan`: when an auto-shift happens at note-off.

`durationSec`, playback length, falling-note length, and the melody extraction's "still ringing" test are unchanged. The note still rings for its full length.

At L7 (typing layout), comparing the original MIDI before → after, against the pre-shortened `_f35` file:

| song | orig before | orig after | f35 |
|---|---|---|---|
| Mrs Magic | 71/81 | 81/81 | 81/81 |
| Beethoven Virus | 711/1073 | 951/1073 | 948/1073 |
| If I Am With You | 290/383 | 383/383 | 383/383 |
| Minecraft | 168/202 | 202/202 | 202/202 |
| I Will Survive | 154/181 | 181/181 | 181/181 |

Beethoven Virus gets 3 more notes than `_f35` because the game still uses the real ring length for musical decisions, such as melody extraction. Built-in songs: no song lost a note, and several gained up to 5% (e.g. Clair de Lune L5 1358→1429).

## Lit window (rendering)
A played note's piano key and its computer key light for the same window. They turn on at the hit. They turn off at the note's end, or `LIT_GAP_SEC` = 0.07 s (about 2 frames) before that same piano key **or** that same computer key is struck again, whichever comes first (`litEnd()`). Fast repeats flash on both. This applies to the piano key glow (play and listen) and the listen-mode computer keys. Two exceptions:
- In play mode the computer keys still show your real key presses.
- The `shot` beam style still lights the key `shotFrames` early, so the beam can fly in.

## Punctuation key labels
With the typing layout, notes often land on `, . ; ' /`. At letter size those glyphs are a few pixels, so the note looks keyless. `keyGlyph()` draws them larger, at weight 800, with a thin stroke in the fill colour (lineWidth 3.5% of the size), nudged to sit centred: `,` and `.` up 0.18×size, `;` up 0.07, `'` down 0.15. Sizes: `, . '` at 2×, the same as the videos. `; /` at 1.4×: at 2× they spilled out of the falling-note tag into the note name. Letters are unchanged. It applies to falling-note labels (all three label styles) and piano-key letters. Computer-keyboard keycaps are already large and are unchanged. The pocket edition shows note names, not keys.
