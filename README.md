# bend-trainer

A bend trainer for the ten-hole diatonic harmonica. Your computer keyboard plays the reeds and their bends, and your microphone shows how close your own harp gets.

- [Tutorial](TUTORIAL.md): five acts and a boss fight.
- [Handoff](HANDOFF.md): how it is built, what is tested and what is next.

The whole thing is one file, `index.html`, with no build step. It loads two fonts from Google Fonts. The page is titled "no F, no A", after the two notes that holes 1 to 4 of a C harp leave out.

## Run it

**On the web:** switch on GitHub Pages (Settings → Pages → Deploy from a branch → `main`, `/ (root)`). The trainer then lives at <https://mehmetemreak.github.io/bend-trainer/>.

**Locally:** the microphone needs `https` or `localhost`.

```sh
python3 -m http.server 8000
```

Then open <http://localhost:8000>.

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
