# Spirograph Studio

*A tactile, paper-and-ink take on the classic geared drawing toy.*

**Orbis Drafting Co. — Plate No. 7**

A standalone, dependency-free HTML page that renders a progressive hypotrochoid
(spirograph) on a circular drafting plate. A ghosted mechanism of ring, wheel and
pen rolls across the paper, laying down a curve line by line until the rosette
closes on itself. Multiple ink layers overprint with a multiply blend, producing
rich, printerly rosettes on warm drafting paper.

## Run it

No build step, no dependencies. Open the file directly:

```bash
xdg-open index.html   # Linux
open index.html       # macOS
```

Or serve it:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Controls

| Control | Range | Effect |
|---|---|---|
| Ring teeth | 40–144 | Outer fixed gear (R) |
| Wheel teeth | 12–100 | Rolling gear (r) |
| Pen hole | 0.10–1.00 | Pen offset as a fraction of r (d) |
| Drawing speed | 1–10 | Radians drawn per frame |

- **Ink swatches** — pick one of five inks (vermilion, prussian, viridian, saffron, plum).
- **Pause / Resume** — freeze the plotter.
- **New layer** — commit the current curve and start a fresh one on top.
- **Surprise me** — random geometry and ink.
- **Fresh paper** — clear everything.

## How it works

The curve is a hypotrochoid:

```
x = (R - r)·cos(t) + d·cos(((R - r) / r)·t)
y = (R - r)·sin(t) - d·sin(((R - r) / r)·t)
```

- Two stacked canvases sized to `devicePixelRatio`: a **persistent art canvas**
  (the ink) and an **overlay canvas** redrawn every frame (ring teeth, rolling
  wheel with counter-rotating spokes, pen arm and coloured pen tip).
- Drawing advances in small steps with `multiply` compositing so overlapping inks
  deepen where they cross.
- The curve stops automatically when it closes after `r / gcd(R, r)` loops.
- Layers are re-rendered on resize so drawings survive layout changes.
- `prefers-reduced-motion` completes the drawing almost instantly and removes
  transitions.

## Palette & type

Warm drafting paper `#f6f1e7` with a faint 24px graph-paper grid, ink navy
`#1d2433`, muted brown-grey `#7a7262`, tan rules `#d8ccb4`. Geometric sans for
headings and controls, monospace for numeric readouts and plate labels.

---

Generated as a coding-capability demo. Single file, zero dependencies.