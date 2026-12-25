# bend-trainer

A bend trainer and song teacher for the ten-hole diatonic harmonica. Your computer keyboard plays the reeds and their bends, and your microphone hears your own harp.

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

## Your harp

The defaults suit a Hohner Special 20 in C: harp C and A = 443 Hz. Hold it with the hole numbers facing up and hole 1 on the left. Press **match my harp** and blow gently into hole 4: the page sets A from your own reed.

## Songs

Switch to **songs**, choose a piece or paste your own, and press `Enter`. The page plays a line, then waits for each of your notes, from your harp through the mic or from the keys. After the last line you play the whole piece without the demo.

Paste one phrase per line:

| You have | Example |
| --- | --- |
| Tab | `4 -4 5 -3''` |
| Solfège | `do re mi fa sol` |
| Note names | `E4 D4 C4`, or tick "letters are notes" |
| Chords | `C G Am F` |

- In tab a bare number blows and `-` draws. `'` bends a half step, `''` a whole step. A lone `-` holds the note before it.
- Tab carries no rhythm, so every note is one beat.
- Chord names above a tab line are shown over its notes. Chords alone are taught as neighbouring holes, or note by note where the harp has no such chord.
- For named notes and chords the page says when another harp would need fewer bends.

In songs, `←` `→` step, `↑` `↓` change line, and `-` `=` set the tempo.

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
