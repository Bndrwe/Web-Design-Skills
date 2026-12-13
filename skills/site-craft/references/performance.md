# 60fps

A beautiful page that stutters is an ugly page. These rules come from making ten heavy sites hold
60fps on a mid-range phone.

## What may move

- `transform` (or the individual `translate`, `scale`, `rotate` properties) and `opacity`. Those
  run on the compositor.
- Custom properties that only feed those.
- `filter` and `clip-path` on small elements only.
- Never animate width, height, top, left, margin, box-shadow, a big `backdrop-filter` area or a
  big blur radius. If a design needs it, fake it with a pre-blurred layer and fade between them.
- No CSS `transition` on a property a JS loop also writes. They fight and it judders.

## One clock

- CSS scroll-driven animations first: `animation-timeline: view()` or a named `view-timeline`,
  inside `@supports (animation-timeline: view())` and
  `@media (prefers-reduced-motion: no-preference)`.
- Otherwise one `requestAnimationFrame` loop per page, started from a passive scroll listener and
  only while the section is on screen. Read layout once per frame, then write.
- Damp toward targets with `1 - Math.exp(-dt * k)`, never fixed `lerp(…, .1)`, so speed doesn't
  depend on refresh rate. Clamp `dt` to 1/30.
- Stop the loop when nothing is moving (every eased value within an epsilon). Restart on input.

## Pause offscreen

- IntersectionObserver on every canvas, loop and video. Ambient CSS loops get
  `animation-play-state: paused` when `[data-run="false"]`.
- `visibilitychange`: stop everything when the tab is hidden.
- WebGL: create near the viewport (`rootMargin: "160px 0px"`), dispose ~700ms after leaving.

## Budgets

- Canvas DPR capped at 1.5 to 2, area capped (2.4 to 4.6 megapixels) for paint and ASCII.
- Expensive drawing happens once per size, debounced ~200ms, and only on width change. Per frame
  you composite or move a mask.
- Long work is time-sliced: ~7ms per frame, check the clock every 16 items.
- WebGL: adaptive DPR levels `[1, .84, .7, .56]` stepped down when the average over 1.5s is under
  45fps; then drop bloom or transmission. Compile shaders with `compileAsync` before the first
  visible frame.
- Images: WebP, sized for their slot, `width`/`height` attributes, `fetchPriority="high"` on the hero
  only, `loading="lazy"` below the fold. Frame sequences: hero frame first, then the rest.

## Reduced motion is a design, not an off switch

Under `prefers-reduced-motion: reduce`:

- Scroll cameras show one good framing. Beats are all visible.
- 3D snaps to the first cue and renders one frame.
- Paintings draw instantly. Marquees and scrambles stop on the final text.
- Interactions (hold, toggle, lens) still work. They just don't animate on their own.
- Ken-burns-style stages drop their sticky height so the page is a normal scroll.

Also: `(hover: none)` turns off pointer-only effects, and content is visible without JavaScript
(reveals start visible and only hide once JS is running).
