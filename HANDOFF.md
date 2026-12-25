# Handoff

The trainer works in a headless test browser and has not yet heard a real harmonica.

| Item | Detail |
| --- | --- |
| Source | `index.html` in this repository; no build step |
| Live page | GitHub Pages from `main`, once switched on: <https://mehmetemreak.github.io/bend-trainer/> |
| Permission | Microphone, asked on first use; audio stays in the browser |
| Other copy | A private claude.ai version also exists. The two do not sync, so treat this repository as the source |

To resume with Claude, start a session with this repository and say what to change.

## How it is built

- Harp model: blow, draw and bends of ½, 1 and 1½ steps, in any of 12 harp keys.
- Keyboard: keys are matched by physical position, so keyboard rows act as harp rows.
- Sound: synthesized in the browser with Web Audio; no samples.
- Pitch detection: the YIN method, roughly 150 to 3300 Hz. "On pitch" means within 15 cents of the target.
- Saved in the browser: harp key, reference A and target.

## Decisions worth keeping

- The headline crosses out only for a bend you make, by real harp or dragged reed.
- The mic is ignored while the page makes sound, and for 0.4 s after.
- A defaults to 442 Hz, since many harmonicas are tuned above 440.
- "No F, no A" is true of holes 1 to 4 only. Holes 5 and 6 draw give them unbent.

## Tested

In headless Chromium only:

- Spot-checked keys sound at the right pitch.
- A synthetic F through a fake microphone was heard and timed.
- Dragging a reed reaches F and A.
- Phone, side-panel and desktop widths, and dark mode.

## Not tested

- A real harmonica in a real room.
- The GitHub Pages copy and its microphone prompt.
- A Turkish keyboard, Safari, or a real thumb on a phone.

## Next, in order

1. **Real-harp test.** First step: press `Shift` + `M`, tap `R`, hold 4 draw on your harp, and watch whether the line stays steady.
2. **Fix what it shows.** First step: say "jumps", "silent" or "reads high".
3. **Optional, a looser window.** First step: ask for ±25 cents while you are still learning.
