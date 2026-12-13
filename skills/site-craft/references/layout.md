# Layout

## No cards

Cards are what generated pages look like: a grid of rounded boxes with an icon, a heading and two
lines. Don't. Text sits directly on the image or beside the object. Specs go in a hairline table
or a row of big numbers with small labels. Groups are separated by space and rules, not boxes.

The only boxes allowed are real objects: a ticket, a form, a receipt, a glass panel over a sky. Each
of those should look like the thing it is.

## Text on the image

- A soft radial shadow behind each block (not a rectangle), plus a light text-shadow. See
  [one-image-camera.md](one-image-camera.md).
- Darken the image where the text goes with a gradient layer, not the whole image.
- Never put a dark overlay over the whole photo to "fix" contrast. Move the text or change the crop.

## The stage

- Sticky, full-bleed, `height: 100svh`, the copy scrolls over it.
- Copy alternates left, right and centre, max 36ch wide, and leaves the subject visible.
- With a 3D object, move the object with `setViewOffset` instead of moving the text.

## Edges and rhythm

- Page gutter `clamp(16px, 7cqw, 120px)`. Sections 105 to 120svh tall for story beats.
- Nav: brand left, 3 to 4 short links, one action. Transparent over the hero, small type.
- A small scroll cue in the first screen ("Scroll slowly ↓").

## Phones (390px)

- Not just stacked. Decide where the subject goes (top half, behind the text at low opacity, or
  between beats) and set phone cues and shots for it.
- Everything left-aligned, headlines still huge (`clamp` floor of 48 to 64px), 44px tap targets.
- No sideways scroll, ever. Check with `document.documentElement.scrollWidth > innerWidth`.
