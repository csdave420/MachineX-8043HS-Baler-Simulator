# Simulator source code

The code of version 1.0.0. The whole simulator is one page, [`index.html`](index.html): the look, the drawing and the logic. Comments in the file mark where each part starts.

| Part | What it does |
| --- | --- |
| `FAULTS` and `REPAIRS` | The fault drills: what goes wrong, what cures it, and the page in the manual. |
| `operator actions`, `plunger`, `tie cycle` and `automatic sequence` | How the baler behaves. |
| `one PLC scan` and `process messages` | The interlocks, and the messages on the Baler Status page. |
| `every limit switch and infrared eye` and `PLC points` | Names, addresses and manual pages. |
| `the panel` and `touchscreen` | The switches, the lights and the screens. |
| `around the machine` | Doors, guards, lockout and repairs. |
| `lessons` | The steps of each lesson, and what counts as done. |
| `the machine` | Draws the side view and the end view of the tier. |
| `sound` and `main loop` | The sounds, and the clock that runs it all, 60 steps a second. |

## Build it
There is nothing to compile. Change `index.html` and open it in a browser.

To test from the browser's console, `baler.S` holds the state of the machine and `baler.tick(10)` moves it on by 10 seconds.

To make the zip you need Python. Run this command in this folder:

```
python -m zipfile -c BalerSimulator.zip index.html
```

The `index.html` inside is identical to the one in `builds/1.0.0`. The zip's own SHA-256 differs, because a zip also stores dates.

The manual and the photos of the panel are not in this repository.
