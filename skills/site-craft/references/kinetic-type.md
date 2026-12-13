# Kinetic type

When there's no picture, the type is the picture. Huge, variable, reacting to scroll and pointer,
still readable by a screen reader.

Live: [variable-biennale](https://ui.zhaoandrew.me/site-variable-biennale) ·
[blackletter-fair](https://ui.zhaoandrew.me/site-blackletter-fair) ·
[kinetic-soda](https://ui.zhaoandrew.me/site-kinetic-soda) (marquees in front of and behind a live can) · components
[elastic-scatter-list](https://ui.zhaoandrew.me/elastic-scatter-list),
[velocity-marquee](https://ui.zhaoandrew.me/velocity-marquee),
[scramble-text](https://ui.zhaoandrew.me/scramble-text),
[path-text](https://ui.zhaoandrew.me/path-text)

## Split letters, accessibly

```tsx
<h1>
  <span className="sr-only">Elastic Ground</span>
  <span aria-hidden="true">
    {[..."ELASTIC"].map((ch, i) => <span key={i} className="l" style={{ "--i": i } as CSSProperties}>{ch}</span>)}
  </span>
</h1>
```

Stagger with `animation-delay: calc(var(--i) * 45ms)`. For a hand-set look, tilt each letter by a
deterministic amount, never random: `rotate: ${((i * 37) % 9 - 4) * .75}deg`.

## Variable weight under the pointer

```css
@property --base { syntax: "<number>"; inherits: true; initial-value: 500; }
.l { font-weight: clamp(400, calc(var(--base) + var(--s, 0) * (800 - var(--base))), 800); }
@keyframes press { from { --base: 500 } to { --base: 800 } }    /* scroll can drive the base weight */
```

One rAF loop measures each letter's distance to the pointer, smoothsteps it inside a radius of
~1.5x the font size, eases each `--s` toward its target (`cur += (t - cur) * .2`), and stops when
everything is within 0.004. `@property` is what makes a custom property animatable on a timeline.

Variable faces worth having: Bricolage Grotesque (opsz, wdth, wght), Fraunces (opsz, SOFT, WONK),
Archivo (wdth 62 to 125), Big Shoulders Display, Syne, Recursive, Anybody.

## Marquee with velocity skew

```ts
let x = 0, boost = 0, skew = 0
function frame(dt: number) {
  boost *= Math.exp(-dt * 2.4)                                   // a flick fades out
  const v = SPEED + boost                                        // px/s
  x += v * dt
  const target = Math.max(-16, Math.min(16, -(v - SPEED) / 90))  // degrees, clamped
  skew += (target - skew) * (1 - Math.exp(-dt * 10))
  const p = ((x % w) + w) % w                                    // wrap by one copy's width
  row.style.transform = `translateX(${-p}px) skewX(${skew}deg)`
}
addEventListener("wheel", e => { boost += e.deltaY * 9 }, { passive: true })
```

Duplicate the content once so the wrap is seamless; measure `w` with a ResizeObserver. Two rows in
opposite directions, opposite skews. A CSS-only version is a `translateX(0 → -30%)` on
`animation-timeline: view()`.

## Scramble

```ts
const GLYPHS = "!<>-_\\/[]{}=+*^?#░▒▓"
// run inside rAF over ~700ms; settled = floor(progress * length)
out = text.split("").map((c, i) => i < settled || c === " " ? c : GLYPHS[(Math.random() * GLYPHS.length) | 0]).join("")
```

Render the real text first (server and first client paint match), scramble only in the effect, keep
`aria-label` on the real string.

## Text on a path

```tsx
<svg viewBox="0 0 1200 200" aria-hidden="true">
  <path id={id} d={d} fill="none" />                {/* d built from rounded points: toFixed(1) */}
  <text><textPath href={`#${id}`} startOffset={offset}>{line.repeat(10)}</textPath></text>
</svg>
```

Measure one repeat (`getComputedTextLength() / 10`), move `startOffset` with scroll and wrap it by
one repeat. Strip colons from `useId()` before using it in `href`.

## Scroll-led type

- Headings that tighten as they arrive: `font-weight 400 → 800`, `letter-spacing -.01em → -.045em`
  over `entry 0% cover 45%`.
- A wordmark sheared on exit: `skewX(-16deg) scale(1.22, 1.08)` over `exit -20% exit 90%`.
- Overprint: a coloured word with `mix-blend-mode: multiply` over black type on paper, nudged a few
  px out of register.
- Fit a wordmark to its row by measuring once and setting `font-size` from the ratio.

## Rules

- Display type only. Body copy never moves.
- Wait for fonts before measuring or drawing to canvas (`document.fonts.load`), or every measurement
  is the fallback font's.
- Reduced motion: final weights, no marquee drift, no scramble.
