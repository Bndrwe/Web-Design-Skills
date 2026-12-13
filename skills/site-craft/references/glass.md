# Glass, done right

Glass only works when there is something rich behind it and very little glass on top. One layer of
panels over a moving sky. Never glass on glass, never glass on a flat colour.

Live: [glass-aurora](https://ui.zhaoandrew.me/site-glass-aurora)

## The panel

```css
.glass {
  --blur: 22px; --sat: 170%; --tint: rgb(16 22 48 / .34);
  position: relative; isolation: isolate; border-radius: 28px;
  background:
    linear-gradient(140deg, rgb(255 255 255 / .16), rgb(255 255 255 / .04) 45%, rgb(255 255 255 / .08)),
    var(--tint);
  backdrop-filter: blur(var(--blur)) saturate(var(--sat));
  -webkit-backdrop-filter: blur(var(--blur)) saturate(var(--sat));
  box-shadow:
    inset 0 1px 0 rgb(255 255 255 / .28), inset 0 -1px 0 rgb(255 255 255 / .06),
    0 30px 60px -24px rgb(2 4 18 / .7), 0 10px 24px -10px rgb(2 4 18 / .45);
}
```

Thinner blur needs a darker tint to stay readable: 14px blur with 0.46 tint, 32px blur with 0.42.

## The rim

A 1px gradient border that is brighter where the light comes from:

```css
.glass::before {
  content: ""; position: absolute; inset: 0; border-radius: inherit; padding: 1px; pointer-events: none;
  background: linear-gradient(150deg, rgb(255 255 255 / .7), rgb(255 255 255 / .12) 35%, transparent 60%, rgb(197 139 255 / .45));
  mask: linear-gradient(#000 0 0) content-box exclude, linear-gradient(#000 0 0);
}
```

## The sheen

```css
.glass::after {
  content: ""; position: absolute; inset: 0; border-radius: inherit; pointer-events: none;
  background: radial-gradient(420px circle at var(--mx, 18%) var(--my, 0%), rgb(255 255 255 / .16), transparent 60%);
}
```

Write `--mx`/`--my` from `pointermove`, once per animation frame.

## Behind it

A photo knocked back (`filter: brightness(.6) saturate(1.25)`), a few big blurred colour blobs with
`mix-blend-mode: screen` drifting over 40 to 60 seconds, a veil gradient for contrast. The blur
needs that movement and colour to have anything to show.

## Keeping it readable

- Dark tint at 0.34 to 0.46 under all text, plus `text-shadow: 0 1px 18px rgb(4 6 24 / .8)` on big type.
- Inner cells (stats, inputs) get their own darker fill, not more blur.
- Count the panels: three or four on a screen at most. A big glass panel is a lot of GPU work on
  every frame that something behind it moves.

## Fallbacks

```css
@supports not (backdrop-filter: blur(1px)) { .glass { background: #18214a; } }
@media (prefers-reduced-transparency: reduce) { .glass { backdrop-filter: none; background: #141c42; } .glass::after { display: none; } }
```
