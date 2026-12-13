# Dither and ASCII canvases

Both turn a photo into a print or a terminal. Both are drawn once per size, then only composited
or masked per frame. Never re-dither on scroll.

Live: [ascii-summit](https://ui.zhaoandrew.me/site-ascii-summit) ·
[ascii-city](https://ui.zhaoandrew.me/site-ascii-city) ·
[dither-records](https://ui.zhaoandrew.me/site-dither-records) ·
[dither-meadow](https://ui.zhaoandrew.me/site-dither-meadow) ·
components [dither-lens](https://ui.zhaoandrew.me/dither-lens) and
[ascii-spring-image](https://ui.zhaoandrew.me/ascii-spring-image)

## Sampling (shared)

```ts
const small = document.createElement("canvas")
small.width = cols; small.height = rows
const sx = small.getContext("2d", { willReadFrequently: true })!
sx.imageSmoothingQuality = "high"
coverDraw(sx, img, cols, rows)                 // same cover math as the visible <img>, so they line up
const px = sx.getImageData(0, 0, cols, rows).data
const lum = (i: number) => (.2126 * px[i] + .7152 * px[i + 1] + .0722 * px[i + 2]) / 255
```

If `getImageData` throws (a cross-origin image without CORS), show the plain photo instead of nothing.

## Ordered dither (Bayer 8x8)

```ts
const BAYER = Array.from({ length: 64 }, (_, i) => {
  const x = i & 7, y = i >> 3; let v = 0
  for (let b = 0; b < 3; b++) {
    const xb = (x >> b) & 1, yb = (y >> b) & 1
    v |= (((xb ^ yb) << 1) | yb) << (2 * (2 - b))
  }
  return (v + .5) / 64
})
// levels = palette.length - 1, palette sorted dark to light
const level = Math.min(levels, Math.floor(l * levels + BAYER[(y & 7) * 8 + (x & 7)]))
```

## Error diffusion

Floyd-Steinberg for photos (serpentine: flip direction on odd rows, so there are no diagonal
worms), Atkinson for a crisper, higher-contrast look (spreads 6/8 of the error, which blows out
highlights nicely). Stretch contrast first: take the 1.5% and 98.5% luminance quantiles as black
and white.

## Show it pixel-sharp

```css
canvas { image-rendering: pixelated; width: 100%; height: 100%; }
```

Draw at 1/3 to 1/8 of the CSS size and let the browser scale it up with smoothing off. Two inks per
image (a dark and a paper colour from the brand) look more designed than the full palette.

## ASCII

```ts
const RAMP = " .:-=+*#%@"                                  // dark to light; reverse it on light grounds
const cell = Math.min(11, Math.max(6, width / 140))         // CSS px
const cw = Math.round(cell * dpr), ch = Math.round(cw * 1.65)
const glyph = RAMP[Math.round(Math.pow(t, .85) * (RAMP.length - 1))]
```

- Sample at the cell's aspect (`sx.scale(1, cw / ch)` before drawing), or the picture stretches.
- **Glyph atlas:** draw each character once into an offscreen canvas. Per cell, copy from the
  atlas. Far faster than `fillText` per cell.
- **Colour:** draw the atlas mask, then draw the small colour grid scaled up with
  `globalCompositeOperation = "source-in"`. Each glyph takes its photo colour.
- **Bloom:** a blurred copy drawn back with `"lighter"` at alpha 0.5.
- **Structure beats brightness:** weight glyphs by local gradient strength
  (`value = lum * (.08 + .92 * structure)`), so flat sky goes sparse and edges stay dense. For
  contours, use `- | / \` chosen by the gradient's direction.
- Load the mono font before drawing (`await document.fonts.load('12px "Space Mono"')`, raced against
  a 1.5s timeout).

## Moving it cheaply

- **Reveal by mask, not redraw.** Move a CSS `mask-image` gradient over a finished canvas with a
  custom property (`--l`) tied to scroll. ascii-summit draws the mountain once and only slides a
  mask.
- **Lens:** keep the original photo underneath, and cut a soft hole into the ASCII layer with
  `destination-out` and a radial gradient at the pointer. Or put the clean image on top with
  `clip-path: circle(r at x y)`. Ease the pointer (`k = .16`) and stop the rAF when the gap is
  under 0.3px.
- **Springs:** per-glyph offsets with a spring (k 140, damping 11), pushed by the pointer and by
  click ripples. Stop the loop when total energy drops under 0.05.
- **Hover wipe:** `clip-path: inset(0 0 100% 0)` with `transition: .72s steps(9, end)` makes a
  stepped, terminal-like wipe.

## Pausing

IntersectionObserver plus `document.hidden`. Redraw only on width changes (ignore height-only
resizes from mobile URL bars), debounced ~200ms.
