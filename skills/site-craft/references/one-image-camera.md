# One image, whole page, scroll camera

One picture fills a sticky stage. As you scroll, a virtual camera pans and zooms across it, and the
copy rises over it in beats. It feels like a short film for the cost of one image.

Live: [one-frame-painting](https://ui.zhaoandrew.me/site-one-frame-painting) ·
[one-frame-desert](https://ui.zhaoandrew.me/site-one-frame-desert) ·
[one-frame-city](https://ui.zhaoandrew.me/site-one-frame-city) ·
[dither-meadow](https://ui.zhaoandrew.me/site-dither-meadow)

## The picture

- Wide and detailed, 1600 to 2400px on the long side, served as WebP from your own project. You'll
  zoom up to 3x into parts of it, so it needs things to find: a tower, a boat, a figure-free path.
- Plan the shots on the image before code: list 6 to 12 points of interest as fractions (0..1) of
  width and height, and the zoom for each.

## Stage

```css
.site { overflow-x: clip; container-type: inline-size; }     /* clip, not hidden: sticky survives */
.run  { position: relative; view-timeline: --run block; }
.stage {
  position: sticky; top: 0; height: 100svh; margin-bottom: -100svh;
  overflow: clip; container-type: size;                       /* cqw and cqh for the plate math */
}
.beats { position: relative; z-index: 1; }
.beat  { min-height: 115svh; display: grid; padding: 16svh 7cqw; }
```

The negative margin lets the copy scroll over the stage without a second wrapper.

## Clamped cover-pan math

The plate is the image at `object-fit: cover` size. To aim at a point `f` (0..1) with zoom `S`, offset
by `-S * (f - 0.5) * plate`, then clamp so no edge of the plate ever shows:

```ts
// image is 1536x864 (aspect 1.7778). Plate = cover size plus a hair of bleed, in stage units.
const PW = "max(100.5cqw, 177.78cqh)"
const PH = "max(100.5cqh, 56.25cqw)"
const r3 = (n: number) => Math.round(n * 1000) / 1000

function axis(S: number, f: number, full: string, view: string) {
  const lim = `(${S} * ${full} - ${view}) / 2`               // furthest you can slide at this zoom
  return `clamp(-1 * ${lim}, ${r3(-S * (f - 0.5))} * ${full}, ${lim})`
}

type Shot = [at: number, zoom: number, fx: number, fy: number]
const SHOTS: Shot[] = [[0, 1.04, .5, .5], [.22, 1.6, .7, .35], [.5, 3, .42, .94], [1, 1, .5, .5]]

const keys = SHOTS.map(([at, S, fx, fy]) =>
  `${r3(at * 100)}%{scale:${S};translate:${axis(S, fx, PW, "100cqw")} ${axis(S, fy, PH, "100cqh")}}`).join("")
const css = `@keyframes cam{${keys}}
.plate{position:absolute;left:50%;top:50%;width:${PW};height:${PH};translate:-50% -50%}
.cam{will-change:translate,scale;animation-timing-function:cubic-bezier(.45,0,.55,1)}`
```

Doing it in JS instead (if the image size is only known after load):

```ts
const s0 = Math.max(Vw / Iw, Vh / Ih)                 // cover scale
const bw = Iw * s0, bh = Ih * s0
const pose = ({ x, y, k }) => ({
  tx: Math.min(0, Math.max(Vw - bw * k, Vw / 2 - x * bw * k)),
  ty: Math.min(0, Math.max(Vh - bh * k, Vh / 2 - y * bh * k)),
  k: Math.max(1, k),
})
// write each pose to --x0, --y0, --s0 ... and reference them from the keyframes; recompute on ResizeObserver
```

If you'd rather not clamp, overscale: a minimum zoom of 1.14 lets you pan ±7% safely.

## Drive it with scroll (CSS first)

```css
@supports (animation-timeline: view()) {
  @media (prefers-reduced-motion: no-preference) {
    .cam   { animation: cam linear both; animation-timeline: --run; animation-range: contain 0% contain 100%; }
    .beat > * {
      animation: rise linear both, leave linear forwards;
      animation-timeline: view(), view();
      animation-range: entry 5% cover 40%, exit 35% exit 100%;
    }
  }
}
@keyframes rise  { from { opacity: 0; transform: translateY(9svh) } to { opacity: 1; transform: none } }
@keyframes leave { to   { opacity: 0; transform: translateY(-7svh) } }
```

Light changes are extra layers on the stage (gold wash, dusk, night, stars) with their own keyframes
on the same timeline. Opacity only.

## rAF fallback, same keyframes

Where scroll timelines are missing, pause the same animations and scrub them with a negative delay.
One set of keyframes serves both paths:

```ts
useEffect(() => {
  const el = root.current!
  if (CSS.supports("animation-timeline: view()") || matchMedia("(prefers-reduced-motion: reduce)").matches) return
  el.classList.add("js")                 // .js .cam { animation: cam 1s linear both paused; animation-delay: calc(var(--p) * -1s) }
  let raf = 0, live = false
  const tick = () => {
    raf = 0
    const r = el.getBoundingClientRect(), span = r.height - innerHeight
    el.style.setProperty("--p", (span > 0 ? Math.min(.9999, Math.max(0, -r.top / span)) : 0).toFixed(4))
  }
  const onScroll = () => { if (live && !raf) raf = requestAnimationFrame(tick) }
  const io = new IntersectionObserver(([e]) => { live = e.isIntersecting; onScroll() })
  io.observe(el)
  addEventListener("scroll", onScroll, { passive: true, capture: true })
  return () => { io.disconnect(); removeEventListener("scroll", onScroll, { capture: true }); cancelAnimationFrame(raf) }
}, [])
```

Clamp to 0.9999 so the delay never lands exactly on the end, where some engines snap back.

## Copy over the picture

- No cards. Behind each text block, a soft radial shadow so it reads on any part of the image:

```css
.beat > div { position: relative; isolation: isolate; max-width: 36ch; }
.beat > div::before {
  content: ""; position: absolute; inset: -30% -22%; z-index: -1; pointer-events: none;
  background: radial-gradient(closest-side, #02040bb0, #02040b55 55%, transparent);
}
.beats :is(h1, h2, p) { text-shadow: 0 1px 2px #000c, 0 0 24px #0009; }
```

- Alternate left, right, centre. Every third or fourth beat is one huge line alone.
- Under 640px container width, everything goes left and the radial gets smaller.

## Extras that land

- A second rendering of the same picture (dithered, ASCII, painted) drawn once per resize, revealed
  by a curtain wipe on the same timeline. dither-meadow and one-frame-city do this.
- Hide canvases until drawn: `.stage:not([data-drawn]) canvas { visibility: hidden }`.

## Reduced motion

Skip the camera. Show the plate at a good fixed framing (zoom 1.03 on the best part), all beats
visible, no smoothing.
