# bend-trainer

A bend trainer for the ten-hole diatonic harmonica. Your computer keyboard plays the reeds and their bends, and your microphone shows how close your own harp gets.

The whole thing is one file, `index.html`, with no build step. It loads two fonts from Google Fonts. The page is titled "no F, no A", after the two notes that holes 1 to 4 of a C harp leave out.

## Run it

The microphone needs `https` or `localhost`:

```sh
python3 -m http.server 8000
```

Then open <http://localhost:8000>. GitHub Pages (Settings → Pages → deploy from `main`) also works.

Audio is analysed in the browser. Nothing is recorded or sent.

## Controls

| Keys | Action |
| --- | --- |
| `1` to `0`, `Q` to `P` | Blow and draw, holes 1 to 10 |
| `A` to `;`, `Z` to `/` | Half-step and whole-step bends |
| `Shift` + `C` | Step-and-a-half bend on 3 draw |
| `Space` | Drone the target note |
| `Enter` | Loop: listen, then your turn (timed with the mic on) |
| `Shift` + `M` | Microphone on or off |
| Arrows, `[` `]`, `Esc` | Move the target, change harp key, stop |

Keys are matched by physical position, so the four keyboard rows act as harp rows. On a Turkish Q keyboard, `[` `]` are `ğ` `ü`, `;` is `ş`, and `/` is the full-stop key.

With a mouse or a finger, hold a cell to play it, or drag a reed downward to bend it.

## Tutorial

Finish line: hold each bend on your own harp for 1.5 seconds, three rounds running. Take one act per sitting, 10 to 15 minutes, in daylight.

### Set up once

1. Open the page on a desktop and click it, so it receives your keys.
2. Choose your harp's key, stamped on its cover.
3. Press `Shift` + `M` and allow the mic.
4. Tap `R` to target 4 draw (hole 4, breathing in), then play it. If your harp reads high, raise A; if low, lower it.

### How a bend works

A bend comes from the shape of your mouth, not from force. Pull your tongue back and down, moving from "ee" towards "oh". If the reed chokes, ease off: forcing can knock it out of tune.

Get a clean single note first. If two holes sound, the bend will not come.

### How to run an act

1. Tap the bend's key once. It plays the target and selects it.
2. Press `Enter`. Listen, then answer with your harp on "your turn".
3. Pass when the reported hold reads 1.5 s or more, three rounds running. `Esc` stops.

### The acts

| Act | Bend on a C harp | Keys | What to expect |
| --- | --- | --- | --- |
| 1 | 4 draw, ½ step (D♭) | `F` | The usual first bend |
| 2 | 1 draw, ½ step (D♭) | `A` | Same move on a lower, slower reed |
| 3 | 2 draw, ½ and 1 step (G♭, F) | `S`, `X` | Your first F |
| 4 | 3 draw, ½, 1 and 1½ (B♭, A, A♭) | `D`, `C`, `Shift` + `C` | The stubborn one |
| 5 | 6 draw (A♭), then 8 to 10 blow | `H`, then `K` `L` `;` `/` | Blow bends: smaller mouth, very light breath |

### Boss fight

Play the bottom octave with both missing notes bent in: `1 −1 2 −2″ −2 −3″ −3 4`. A minus means draw and ″ means a whole-step bend. You win when all eight sound clean in one run.

Other harp keys use the same holes and moves; only the note names change.

## How it works

- Harp model: blow, draw and bends of ½, 1 and 1½ steps, in any of 12 harp keys.
- Sound: synthesized with Web Audio; no samples.
- Pitch detection: the YIN method, roughly 150 to 3300 Hz. "On pitch" means within 15 cents of the target.
- Saved in your browser: harp key, reference A and target.
- A defaults to 442 Hz, since many harmonicas are tuned above 440.
- The mic is ignored while the page is making sound, and for 0.4 s after.
- The headline crosses out only for a bend you make yourself, on your harp or by dragging a reed.

## Status

Tested in headless Chromium only: spot-checked key pitches, a synthetic F heard and timed through a fake microphone, drag bends, three screen widths and dark mode.

Not yet tested: a real harmonica with a real microphone, Safari, a Turkish keyboard and touch on a real phone.

Next, in order:

1. Real-harp test: press `Shift` + `M`, tap `R`, hold 4 draw, and watch whether the line stays steady.
2. Fix what that shows.
3. Optional: a looser "on pitch" window, such as ±25 cents, for early practice.
