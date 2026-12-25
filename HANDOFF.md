# Handoff

Status: closed on 2026-12-25 with one open item, a test on a real harmonica. So far it has only run in a headless test browser.

| Item | Detail |
| --- | --- |
| Source | `index.html` in this repository; no build step |
| Live page | <https://mehmetemreak.github.io/bend-trainer/>, GitHub Pages from `main` |
| Permission | Microphone, asked on first use; audio stays in the browser |
| Other copy | A private claude.ai version also exists. The two do not sync, so treat this repository as the source |

To resume with Claude, start a session with this repository and say what to change.

## How it is built

- Harp model: blow, draw and bends of ½, 1 and 1½ steps, in any of 12 harp keys.
- Keyboard: keys are matched by physical position, so keyboard rows act as harp rows.
- Sound: synthesized in the browser with Web Audio; no samples.
- Pitch detection: the YIN method, roughly 150 to 3300 Hz. "On pitch" means within 15 cents of the target.
- Saved in the browser: harp key, reference A, target, mode, tempo, theme and your pasted pieces.
- Themes: `data-skin` on the root element (light, dark, sepia, blues). Without it the page follows the viewer's setting.
- Search and link previews: meta tags in `index.html`; the preview picture is `docs/screenshot.png`.
- Songs: each line is read as tab, solfège, note names or chords; mostly-word lines become captions. A note counts when heard within 25 cents for 0.18 s. The same note twice needs a new attack.

## Decisions worth keeping

- The headline crosses out only for a bend you make, by real harp or dragged reed.
- The mic is ignored while the page makes sound, and for 0.4 s after.
- A defaults to 443 Hz, the reference players report for Hohner. **match my harp** measures it from 4 blow.
- The Special 20 uses a compromise temperament, so a few unbent reeds sit some cents off equal temperament. The page does not model this per reed; its tolerances cover it.
- "No F, no A" is true of holes 1 to 4 only. Holes 5 and 6 draw give them unbent.

## Tested

In headless Chromium only:

- Spot-checked keys sound at the right pitch.
- A synthetic F through a fake microphone was heard and timed.
- Dragging a reed reaches F and A.
- A lesson played through by keyboard, and one by fake microphone with a repeated note.
- Tab, solfège, note-name and chord input.
- Phone, side-panel and desktop widths, and dark mode.
- An automated accessibility scan (axe, WCAG 2.1 AA rules) with no findings in both modes and all themes. No screen reader has been tried.

## Not tested

- A real harmonica in a real room, including whether tongued repeats are heard as two notes.
- The microphone prompt on the live page.
- A Turkish keyboard, Safari, or a real thumb on a phone.

## Next, in order

1. **Real-harp test.** First step: press **match my harp** and blow hole 4, then switch to songs, press `Enter` and play line 1 of Ode to Joy. Further changes should come out of this test.
2. **Fix what it shows.** First step: say "jumps", "silent" or "reads high".
3. **Optional, a looser window.** First step: ask for ±25 cents while you are still learning.
