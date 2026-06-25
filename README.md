# Driftfield

An interactive **generative flow-field studio** in the browser. Thousands of
particles drift along a noise-driven vector field, painting organic, ever-shifting
artwork. Tune it live, bend the field with your cursor, and export the result as a
high-resolution PNG.

**Live:** https://byfproger.github.io/driftfield/

![Driftfield](preview.png)

## Features

- **Real-time flow field** — particles follow a multi-octave value-noise field
  rendered on `<canvas>` at 60fps.
- **Cursor interaction** — move the mouse to locally bend the field; particles
  swirl around the pointer.
- **Live controls** — particle count, flow scale, speed, trail length, line width.
- **Five hand-tuned palettes** — Ember, Aurora, Bloom, Mono, Ocean.
- **Randomize / new field** — reseed the noise for an entirely new composition.
- **Export PNG** — save the current canvas at full resolution.
- **Zero dependencies** — value noise, rendering and UI are all hand-written
  vanilla JS in a single file. No build step.

## How it works

The field is a function `θ = noise(x·s, y·s) · 3π` that maps every point to an
angle. Each particle reads the angle beneath it, steps in that direction, and
draws a short stroke from its previous position — so the trails *are* the
streamlines of the field. A faint per-frame fade of the background creates the
painterly build-up instead of hard lines.

The noise is a self-contained smoothed value-noise implementation (Fisher–Yates
permutation table + quintic fade + bilinear interpolation), so the whole thing
runs with no libraries.

```
θ(x,y) = noise(x·scale, y·scale) · 3π        // field angle
v       = (cos θ, sin θ) · speed             // particle velocity
```

The cursor adds a local rotational term within a radius, falling off linearly to
the edge of its influence.

## Run

It's a single static file — just open it:

```bash
# any static server, or open index.html directly
npx http-server . -p 5184
```

## Tech

`HTML5 Canvas` · `Vanilla JS` · `Custom value noise` · `requestAnimationFrame`

No frameworks, no build, ~300 lines.
