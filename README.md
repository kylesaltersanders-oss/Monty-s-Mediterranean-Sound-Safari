# Monty's Mediterranean Sound Safari

Eight listening puzzles about how sound reaches a microphone. Two clips a round, pick which is which, then see the measurement that proves it.

**[Play it](https://kylesaltersanders-oss.github.io/Monty-s-Mediterranean-Sound-Safari/)** once Pages is switched on, or just open `index.html`.

## The puzzles

1. **In the room, or out of a phone speaker** — a small driver physically cannot make deep notes
2. **Behind a closed door** — the opposite of puzzle 1, and most people get it backwards
3. **Near or far** — loudness matched, so only the direct-to-reverberant ratio is left
4. **Tiled bathroom or carpeted bedroom** — hard rooms ring long and bright, soft rooms short and dull
5. **Spoken or whispered** — a whisper has no fundamental at all
6. **Original, or a recording of a recording** — two room responses stacked
7. **Phone line or room speaker** — band-limited at both ends, or only at the bottom
8. **Glass or plastic** — stiffness sets how long a tap rings for

## How it works

Every sound is synthesised in the browser at run time. A sawtooth through three formant resonators makes the voice, filtered noise makes the whisper, generated impulse responses make the rooms, and summed modal decays make the taps. There isn't a single recorded sample in the project.

Both clips in every pair are normalised to the same peak, so loudness is never the clue.

After you answer, the reveal draws the evidence: an averaged spectrum for the puzzles about frequency, and a loudness-over-time curve for the ones about decay, with a small hand-rolled FFT doing the work.

## Running it

One file, no build, no dependencies, no network. Open `index.html` in anything.

**Use headphones or proper speakers.** Puzzle 1 is about frequencies a phone speaker cannot reproduce, so playing it through one makes that puzzle unanswerable.

## Credits

Puppet troupe artwork by the repo owner. Everything else is code.
