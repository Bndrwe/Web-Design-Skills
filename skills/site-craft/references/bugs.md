# Bugs I keep fixing

Each of these has cost me an evening at least once. Check them before you say a page is done.

## 1. Resets that beat your buttons

A reset like `.site a, .site button { color: inherit; background: none }` has specificity (0,1,1).
Your `.btn-primary` has (0,1,0). The reset wins and the button loses its fill.

```css
:where(.site) :where(a, button) { color: inherit; font: inherit; text-decoration: none; background: none; border: 0; }
:where(.site) :where(*, *::before, *::after) { box-sizing: border-box; }
```

`:where()` has zero specificity, so any class you write afterwards wins.

## 2. Trig in SVG breaks hydration

`Math.cos(1.2)` can differ in the last digits between Node and the browser. When it ends up in an
attribute (`cx`, `d`, `transform`, a style), React sees different strings and hydration fails.

```ts
const r1 = (n: number) => Math.round(n * 10) / 10
const r2 = (n: number) => { const v = Math.round(n * 100) / 100; return Object.is(v, -0) ? 0 : v }
<circle cx={r1(110 + 88 * Math.cos(a))} cy={r1(110 + 88 * Math.sin(a))} />
```

Do the same for anything computed at module load from a seeded generator.

## 3. `overflow: hidden` kills sticky

Any ancestor with `overflow: hidden` (or `auto`) becomes the scroll container, and `position:
sticky` sticks to it instead of the viewport, so it never sticks. To stop sideways scroll, use:

```css
.site { overflow-x: clip; }      /* clips without creating a scroll container */
.stage { overflow: clip; }       /* fine on the sticky element itself */
```

Also check `html` and `body`, and wrappers from layouts and preview frames.

## 4. `Date` and `Math.random` in render

Server and client render at different times with different random numbers: mismatched text,
mismatched positions, a hydration error or a flash.

- Use a seeded PRNG (mulberry32) for anything random that renders, and round its output.
- Put real randomness and the current time in `useEffect` or event handlers.
- Render the stable value first (the real text before a scramble, "--:--" before a clock).
- `useId()` for ids, with `:` stripped if it goes into a selector or an SVG `href`.

## 5. `aspect-ratio` shrinking a sticky stage

A stage with `aspect-ratio` plus a width limit gets its height from the ratio, not from
`height: 100svh`, once any min/max constraint kicks in. The sticky area ends up shorter than the
screen and the page shows a gap under it, or the copy overlaps a stage that's half as tall as it
should be. Same thing when a canvas with `aspect-ratio` is the only child and the stage is
`height: auto`.

```css
.stage { position: sticky; top: 0; height: 100svh; aspect-ratio: auto; }
.stage canvas { height: min(84svh, 125cqw); width: auto; aspect-ratio: 4 / 5; }   /* ratio on the media, not the stage */
```

## Smaller ones

- Fonts not loaded before measuring or drawing text to canvas: wait on `document.fonts.load`
  (raced against a timeout) and redraw when they arrive.
- `100vh` on phones jumps with the URL bar: use `svh`, or set a `--vh` px variable once from JS.
- glTF textures you replace need `flipY = false`.
- A model or texture that loads after unmount must be disposed when it arrives.
- Repaint on width change only; height changes on mobile are just the URL bar.
- `toCreasedNormals` and similar helpers can return the same geometry: don't dispose it twice.
- An `AudioContext` created before a user gesture starts suspended. Create it on the first press.
