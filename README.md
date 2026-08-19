# GenLayer Spinner — Self-Drawing Mark

An animated loading spinner built on the GenLayer mark, for the Portal's
loading pages and loading states.

**Live demo:** `<https://spinner-draw.vercel.app/>`

The outline writes itself with an orange tip leading the stroke, holds
briefly at completion, then unwrites and repeats. One continuous line and one
solid core — which is what keeps the mark legible at the smallest sizes.

Colour carries the motion: the leading tip is GenLayer orange while the body
of the stroke follows the surrounding text colour.

---

## Files

| File | Purpose |
|---|---|
| `spinner-draw.svg` | The standalone asset. Self-contained, ~1.4 KB, no dependencies. |

---

## Usage

### Inline (recommended)

Copy the `<svg>` from the file. The stroke inherits `currentColor`, so it
follows the surrounding text colour and needs no light/dark variant:

```html
<span style="color: var(--text-primary)">
  <svg width="24" height="25" viewBox="0 0 100 104"
       role="img" aria-label="Loading">…</svg>
</span>
```

### As a file

```html
<img src="spinner-draw.svg" width="24" height="25" alt="Loading">
```

Used this way the mark cannot inherit `currentColor`, so `spinner-draw.svg`
carries its own `--ink` value and switches it under
`prefers-color-scheme: dark`. It works standalone on both backgrounds.

---

## Design notes

**One asset, both backgrounds.** The stroke uses `currentColor` inline, or a
media-query-driven `--ink` when standalone. No second file, no inverted
variant.

**Colour carries the motion, not the shape.** Only the leading tip of the
stroke is orange; the mark itself is never colour-dependent, so legibility
never rests on the accent passing contrast on an unknown background.

**Readable at 24px.** A single continuous stroke with no fine detail. The
draw timing uses `pathLength="100"`, so it stays exact regardless of the
path's real geometry — swap in the official logo path and the timing does not
need retuning.

**Reduced motion is handled.** Under `prefers-reduced-motion: reduce` the
animation rests on the fully drawn mark rather than a half-drawn frame.

**Accent colour** is `#F5601F`, defined once as `--accent`.

---

## Technical

- Pure SVG plus CSS keyframes. No JavaScript, no runtime, no build step.
- About 1.4 KB uncompressed.
- Seamless 1.6s loop: draw, hold, unwrite.
- `viewBox="0 0 100 104"` — scales to any size.
- Carries `role="img"` with `aria-label="Loading"`.

---

## Licence

Released for GenLayer to use across the Portal.
