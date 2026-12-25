# Harmonica Bend Trainer: no F, no A

A free online **harmonica trainer** for the 10-hole diatonic harmonica (blues harp). Practise **bending notes** with a live pitch trace from your microphone, and learn **songs and chords** from harmonica tabs, solfège or chord names. It runs in the browser: no install, no sign-up, nothing recorded.

**▶ [Open the trainer](https://mehmetemreak.github.io/bend-trainer/)** · [Tutorial](TUTORIAL.md) · [Handoff notes](HANDOFF.md) · [Türkçe](#türkçe-mızıka-armonika-bend-çalışma-aracı)

![Harmonica bend trainer showing a live pitch trace on a bent F, hole 2 draw, above an on-screen C harmonica whose reeds and bends are mapped to the computer keyboard](docs/screenshot.png)

## Features

- **Harmonica bend practice:** pick any bend, hear it, hold it, or loop "listen, then your turn" and see how long you stayed on pitch.
- **Harmonica tuner for bends:** your pitch is drawn against the target note as you play.
- **Learn songs from tabs:** paste harmonica tab, do re mi, note names or chords. The page plays each line, then waits for every note.
- **Chord practice:** C, F, G7, Em and Dm drills, and a 12-bar blues in cross harp.
- **Every harp key** from G to F♯, with **match my harp** to tune the page to your own reeds.
- **Computer keyboard harmonica:** the four keyboard rows are the four rows of the harp.
- **Themes:** auto, light, dark, sepia and blues.

## How to bend notes on a harmonica

A bend comes from the shape of your mouth, not from force. Pull your tongue back and down, moving from "ee" towards "oh", and breathe gently. Start with hole 4 draw, a half step down. The [tutorial](TUTORIAL.md) takes it act by act.

## Songs and chords

Switch to **songs**, choose a piece or paste your own, and press `Enter`. The page plays a line, then waits for each of your notes, from your harp through the mic or from the keys. After the last line you play the whole piece without the demo.

Paste one phrase per line:

| You have | Example |
| --- | --- |
| Harmonica tab | `4 -4 5 -3''` |
| Solfège | `do re mi fa sol` |
| Note names | `E4 D4 C4`, or tick "letters are notes" |
| Chords | `C G Am F` |

- In tab a bare number blows and `-` draws. `'` bends a half step, `''` a whole step. A lone `-` holds the note before it.
- Tab carries no rhythm, so every note is one beat.
- Chord names above a tab line are shown over its notes. Chords alone are taught as neighbouring holes, or note by note where the harp has no such chord.
- For named notes and chords the page says when another harp would need fewer bends.

## Your harp

The defaults suit a **Hohner Special 20 in C**: harp C and A = 443 Hz. Hold it with the hole numbers facing up and hole 1 on the left. Press **match my harp** and blow gently into hole 4: the page sets A from your own reed.

## Keyboard controls

| Keys | Action |
| --- | --- |
| `1` to `0`, `Q` to `P` | Blow and draw, holes 1 to 10 |
| `A` to `;`, `Z` to `/` | Half-step and whole-step bends |
| `Shift` + `C` | Step-and-a-half bend on 3 draw |
| `Space` | Hold the target note |
| `Enter` | Practise the bend, or start the song lesson |
| `Shift` + `M` | Microphone on or off |
| Arrows, `[` `]`, `Esc` | Move the target, change harp key, stop |
| `-` `=` | Tempo, in songs |

Keys are matched by physical position. On a Turkish Q keyboard, `[` `]` are `ğ` `ü`, `;` is `ş`, and `/` is the full-stop key. With a mouse or a finger, hold a cell to play it, or drag a reed downward to bend it.

## FAQ

**Which harmonica do I need?** Any 10-hole diatonic. Choose its key on the page.

**Is my audio recorded?** No. Pitch is analysed in your browser and no audio leaves it. The page loads two fonts from Google Fonts.

**Can the microphone hear chords?** No. In a chord step it accepts any one note of the chord.

**Does it work on a phone?** You can play it by touch. The microphone on phones has not been tested yet.

## Run it locally

The whole thing is one file, `index.html`, with no build step. The microphone needs `https` or `localhost`:

```sh
python3 -m http.server 8000
```

Then open <http://localhost:8000>.

## Türkçe: mızıka (armonika) bend çalışma aracı

Tarayıcıda çalışan ücretsiz bir **mızıka çalışma aracı**: **nota bükme (bend)** alıştırması, mikrofonla canlı perde takibi, tab, do re mi ya da akor yapıştırıp **parça öğrenme** ve akor alıştırmaları. Varsayılan ayarlar **Hohner Special 20 do majör** mızıkaya göredir. Arayüz İngilizcedir. [Aracı aç](https://mehmetemreak.github.io/bend-trainer/).
