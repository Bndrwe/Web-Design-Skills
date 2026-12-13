# Procedural impasto painting

A canvas that paints itself in thick, directional strokes: sky in swirls, street in perspective,
halos around lamps. It's a few thousand quadratic curves, laid down over about a second.

Live: [impasto-night-city](https://ui.zhaoandrew.me/site-impasto-night-city) ·
[impasto-sunset](https://ui.zhaoandrew.me/site-impasto-sunset) ·
[one-frame-painting](https://ui.zhaoandrew.me/site-one-frame-painting)

## Seeded, always

```ts
const mulberry32 = (a: number) => () => {
  a = (a + 0x6d2b79f5) | 0
  let t = Math.imul(a ^ (a >>> 15), 1 | a)
  t = (t + Math.imul(t ^ (t >>> 7), 61 | t)) ^ t
  return ((t ^ (t >>> 14)) >>> 0) / 4294967296
}
```

Same seed, same painting on every visit and every resize. It also keeps `Math.random` out of render.

## The scene

Two options:

1. **Sample a picture:** draw a small reference image (your scene, or a generated one) and read
   colours from it. Keep a second "region" canvas that encodes what each pixel is (sky, wall,
   water) in its red channel, so strokes know how to behave.
2. **A scene function:** `scene(u, v) → { colour, angle, length, width, layer }`. Sun discs, swirl
   centres, cypress flames, all as maths. Best for something abstract like a sunset.

Paint an underlayer first: the reference blurred and stretched to full size, so gaps between strokes
are never white.

## A stroke

```ts
function stroke(x: number, y: number, a0: number, a1: number, len: number, w: number, c: RGB) {
  const mx = x + Math.cos(a0) * len * .5, my = y + Math.sin(a0) * len * .5
  const ex = mx + Math.cos(a1) * len * .5, ey = my + Math.sin(a1) * len * .5
  const pass = (dx: number, dy: number, col: string, width: number) => {
    ctx.beginPath(); ctx.moveTo(x + dx, y + dy); ctx.quadraticCurveTo(mx + dx, my + dy, ex + dx, ey + dy)
    ctx.strokeStyle = col; ctx.lineWidth = width; ctx.stroke()
  }
  ctx.lineCap = "round"
  pass(w * .18, w * .22, rgba(darken(c, .35), .55), w)        // shadow, down-right
  pass(0, 0, rgb(c), w)                                       // body
  pass(-w * .12, -w * .15, rgba(mix(c, WARM_WHITE, .45), .8), w * .3)   // ridge highlight, up-left
}
```

The offset shadow and highlight fake the paint's relief. No normal maps needed.

## Direction

- Sky: follow a flow field (curl of value noise) plus a few vortices, each turning strokes around
  its centre with a Gaussian falloff.
- Ground and streets: radial lines toward the vanishing point.
- Lights: concentric rings that alternate two yellows.
- Sample the angle at the start and at the stroke's midpoint so strokes bend. Flip the end angle if
  it points backwards (`if (Math.cos(a1 - a0) < 0) a1 += Math.PI`).

## Colour

Sample with ±half a brush of jitter, pull 25 to 35% toward the nearest colour in a fixed palette of
8 to 12 paint colours, then add a little noise per channel. Boost saturation ~1.2x. The palette is what
makes it look like paint and not a blurred photo.

## The stroke budget

```ts
const bw = Math.max(3, W / 120)                     // base brush width
const N0 = Math.round((W * H) / (bw * bw * 2.6))    // coarse pass; then 1.4x at .62 size, .9x at .4 size
// or for a scene function: n = Math.min(9000, Math.round(W * H / (S * .015) ** 2 * density))
```

- Cap the canvas at ~2.4 megapixels and DPR 1.5. Paint is soft; nobody can tell.
- Time-slice. One shared rAF pump, ~7ms per frame for every visible painting, check the clock every
  16 strokes:

```ts
function pump() {
  const t0 = performance.now()
  for (const job of queue) {
    while (job.i < job.n) {
      job.paint(job.i++)
      if ((job.i & 15) === 0 && performance.now() - t0 > 7) return void requestAnimationFrame(pump)
    }
    queue.delete(job)
  }
  if (queue.size) requestAnimationFrame(pump)
}
```

- Sort strokes by layer so foreground paint lands last.
- Cache finished paintings by size and options (a Map of 8) so returning to a size is instant.
- Reduced motion: paint synchronously, show the finished picture.
- Start painting when it scrolls within ~240px (IntersectionObserver). Repaint only when the width
  changes by 2px or more.

## Finishing

A canvas-texture overlay (`mix-blend-mode: soft-light`, opacity ~0.25) and a few CSS glows over
the lamps (positions returned from the painter as rounded percentages) with a slow flicker.
