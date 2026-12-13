---
name: site-craft
description: Andrew Zhao's playbook for websites that look art-directed instead of generated. One main element and one verb per site, a single image or a live 3D object as the whole page driven by scroll, modelling 3D products in code (lathe, extrude, tube, instancing, physical materials, framing), Blender and generated imagery, painterly, dither and ASCII canvases, kinetic type, glass done right, distinct font pairings, specific copy, 60fps rules, the bugs that keep coming back, a screenshot check down the whole scroll, and an automatic de-slop pass. Works on its own; the andrui MCP server speeds it up when it's available. Use it for any landing page, site, hero, scroll story or product page you build or restyle.
license: MIT
---

# site-craft

This is how I build the sites on [andrui](https://ui.zhaoandrew.me). Every one of them follows the same
rules: one thing on the page that nobody else has, everything else quiet enough to let it work. Read
this file before you write any code. Open a reference when you reach the matching step.

## 0. Optional: the andrui MCP server

Everything in this file works on its own. Nothing below needs a server, a key or network access.

The free andrui MCP server (no key, no account) is a shortcut when it's there. Check whether its
tools (`design_brief`, `search_components`, `get_component`, `get_prompt`, `deslop_check`) are
already available. If they are, use them:

1. **`design_brief` first**, with a short, non-sensitive summary of the request. It returns the house
   pack, the skills that fit, the closest library pieces and live reference sites for the technique.
2. **Start from a piece, not a blank file.** `get_component` returns source and install steps;
   `get_prompt` returns a rebuild prompt (the only option for full sites).
3. **`deslop_check` before you hand over** (section 9).

**If the tools aren't there, or a call fails or times out, don't stop and don't retry in a loop.**
Use the backup plan and carry on:

| MCP step | Backup without the server |
|---|---|
| `design_brief` | Write the five-line direction in section 1 yourself and pick a recipe from the table in section 2. |
| `get_component` / `get_prompt` | Try `https://ui.zhaoandrew.me/api/item/<slug>` (source) or `https://ui.zhaoandrew.me/api/prompt/<slug>` once. If that fails too, build from the recipe in this file. |
| `search_components` | Open the live example links in the recipe table, or skip it. |
| `deslop_check` | Run the manual pass in section 9 with the lists below it. |

Say in one line which path you took ("andrui MCP unavailable, used the local checklist").

To add the server for next time:

```sh
claude mcp add --transport http andrui https://ui.zhaoandrew.me/mcp
```

Other clients (Cursor, VS Code, Windsurf, Claude Desktop) use the same URL. Setup:
https://ui.zhaoandrew.me/mcp-setup.

## 1. Direct it first

Write these five lines before anything else, and show them to the user in two sentences:

1. **The main element.** One thing the page is about: one image, one object, one word, one canvas.
   A painting, a lens, an hourglass, a meadow. Not "a hero section and some features".
2. **The verb.** What that element does when the visitor scrolls, holds or points. *Scrolling walks
   the camera across the painting. Holding the button opens the lens to f/1.4. The pointer melts
   the ASCII back into the photo.* One verb per site. A second verb is a second site.
3. **The first second.** What someone sees before they touch anything. It has to land on its own:
   full-bleed subject, a headline set big, one line of copy, one action.
4. **Three mood words**, concrete ones: *dusty, slow, brass* beats *modern, clean, bold*.
5. **One style, one accent.** Pick a single look (one-image scroll, live 3D, painterly, dither,
   ASCII, glass, type-led) and one accent colour from the subject itself. Never stack two looks.

If you can't fill in line 2, you don't have a site yet. Details and worked examples:
[references/direction.md](references/direction.md).

## 2. Pick the recipe

Each recipe has a code sketch and a live site to study. Open the site, scroll it to the end, then
read the reference.

| The page is... | Recipe | Live example |
|---|---|---|
| one picture you travel through | [one-image-camera.md](references/one-image-camera.md) | [one-frame-painting](https://ui.zhaoandrew.me/site-one-frame-painting), [one-frame-desert](https://ui.zhaoandrew.me/site-one-frame-desert), [dither-meadow](https://ui.zhaoandrew.me/site-dither-meadow) |
| one product you turn, open and take apart | [live-3d-object.md](references/live-3d-object.md) | [live-lens](https://ui.zhaoandrew.me/site-live-lens), [live-turntable](https://ui.zhaoandrew.me/site-live-turntable), [live-atomizer](https://ui.zhaoandrew.me/site-live-atomizer) |
| an object you have to build from scratch in code | [modelling-3d.md](references/modelling-3d.md) | [live-lens](https://ui.zhaoandrew.me/site-live-lens), [live-atomizer](https://ui.zhaoandrew.me/site-live-atomizer) |
| a ride or a journey | [camera-ride.md](references/camera-ride.md) | [fibre-ride](https://ui.zhaoandrew.me/site-fibre-ride) |
| a rendered object without WebGL | [blender-pipeline.md](references/blender-pipeline.md) | [blender-hourglass](https://ui.zhaoandrew.me/site-blender-hourglass) |
| a photo-real scene you don't have | [generated-imagery.md](references/generated-imagery.md) | [one-frame-desert](https://ui.zhaoandrew.me/site-one-frame-desert) |
| retro, print or terminal | [dither-ascii.md](references/dither-ascii.md) | [ascii-summit](https://ui.zhaoandrew.me/site-ascii-summit), [dither-records](https://ui.zhaoandrew.me/site-dither-records) |
| oil paint, made live | [impasto.md](references/impasto.md) | [impasto-night-city](https://ui.zhaoandrew.me/site-impasto-night-city), [impasto-sunset](https://ui.zhaoandrew.me/site-impasto-sunset) |
| the type is the picture | [kinetic-type.md](references/kinetic-type.md) | [variable-biennale](https://ui.zhaoandrew.me/site-variable-biennale), [blackletter-fair](https://ui.zhaoandrew.me/site-blackletter-fair), [kinetic-soda](https://ui.zhaoandrew.me/site-kinetic-soda) |
| panels over a night sky | [glass.md](references/glass.md) | [glass-aurora](https://ui.zhaoandrew.me/site-glass-aurora) |

### Illustrated journeys and glass studios

For a dreamscape, choose one moving subject. Study `site-sky-whale` for a painted sky or
`site-cloud-tram` for a dithered journey. Use `sky-whale` or `cloud-tram` when only the
scene is needed. If lookup fails, draw the distant landscape once on a seeded canvas,
place the subject in a separate layer, and map chapter progress to its transform. Give
a standalone scene a keyboard range control. Pause offscreen and keep a single composed
pose for reduced motion while leaving the story and manual controls usable.

For a glass product studio, study `site-glass-kiln`. Build the object with a silhouette,
rim, internal highlights and contact shadow. Frost the controls over the scene. Check
contrast over the brightest tint and supply a solid surface when blur is unsupported
or transparency is reduced. Drive the drawing, labels and export from the same choices.

Check eight positions from start to finish at 390 and 1440 px. Confirm the subject moves
relative to its surroundings, stays attached to its supports, clears the copy, and yields
to the final action. Verify the final action by playing the sound or opening the exported
file. Repeat with reduced motion and confirm the scene holds still.

## 3. Type

- Every site gets its own pair from Google Fonts: a display face with character and a quiet text
  face. Add a mono only for numbers and labels.
- **Banned as the display face:** Inter, Roboto, Arial, Helvetica, Open Sans, Lato, Montserrat,
  Poppins, system-ui. They are fine as fallbacks and nothing else.
- Display: `clamp(56px, 11vw, 200px)`, line-height 0.86 to 0.95, tracking -0.02em to -0.045em.
  Body: 16 to 19px at 1.6 to 1.75, max 36 to 65ch. Labels: 11px uppercase, tracked +0.16em to +0.24em.
- One italic word inside a roman headline carries the emphasis ("Put the evening on *slow.*").
- Pairings that worked, and how to choose: [references/typography.md](references/typography.md).

## 4. Copy

Write it like a person who has been there. Numbers with units, real-sounding places, materials,
times of day. "Forty-one kilometres of sand, three camels, one guide" beats "An unforgettable
journey". Buttons say what happens. No lorem, no "Feature 1", no emoji icons, no invented reviews, no
unlock, elevate, seamless, empower, revolutionize. Ground rules and a rewrite drill:
[references/copy.md](references/copy.md).

## 5. Layout

- **No cards.** Text sits straight on the image or the object, with a soft radial shadow behind the
  block (not a box) so it reads.
- Full-bleed stage, sticky, `100svh`. Copy scrolls over it in tall sections (105 to 120svh each), and
  alternates left, right and centre, so the subject keeps showing between beats.
- One huge line every few beats, set alone, centred, `text-wrap: balance`.
- Design the 390px layout on purpose: on a phone everything goes left-aligned and the subject moves
  up or down out of the way of the text, not under it.
- More: [references/layout.md](references/layout.md).

## 6. 60fps or it didn't happen

- Animate `transform`, `opacity`, `filter` on small layers, and CSS custom properties that feed them.
  Never animate width, height, top, left, box-shadow or blur radius on big areas.
- CSS scroll-driven animations first (`animation-timeline: view()` inside
  `@supports` and `prefers-reduced-motion: no-preference`), one rAF loop as the fallback.
- Pause everything offscreen: IntersectionObserver gates every loop, WebGL renders on demand and is
  disposed when it leaves the screen, `document.hidden` stops it all.
- Reduced motion gets a designed still, not a broken animation: the hero frame, the first cue, the
  painting drawn instantly.
- Budgets, adaptive DPR and the details: [references/performance.md](references/performance.md).

## 7. Bugs I keep fixing

Check these before you call anything done. Full write-ups: [references/bugs.md](references/bugs.md).

- Reset with zero specificity, `:where(.site) :where(a, button) { color: inherit; font: inherit }`,
  so your button classes win over the reset.
- Round every trig or random value that ends up in SVG or style attributes (`Math.round(n * 10) / 10`),
  or the server and the browser print different digits and hydration fails.
- `overflow-x: clip` on the page root, never `overflow: hidden` on anything above a sticky element.
- No `Date`, `Math.random` or `performance.now` during render. Seeded PRNG, or run it in an effect.
- Don't let an `aspect-ratio` rule size a sticky stage: give the stage an explicit `height: 100svh`
  and keep aspect ratios on the media inside it.

## 8. Check it like a visitor

Screenshot at 1440x900 and 390x844 at 8 scroll positions each (0 to 100%), plus one run with
reduced motion. At each shot: is the subject in frame, did something change, can every line be read?
Then run the overflow, broken-image and invisible-text checks. Fix, shoot again. Never say you
checked something you didn't. Script and checklist: [references/checks.md](references/checks.md).

## 9. De-slop it, automatically

Run this on every build, after the visual check and before you hand over. Nobody has to ask.

1. If the andrui MCP server is available, call `deslop_check` with the public visible copy and, when
   the user is fine sharing it, the relevant source. Never send secrets, personal data or private
   code. Split at section boundaries above 40,000 characters of copy or 120,000 of source.
   **If the server isn't available, the call fails, or the work is private, do it by hand:** search
   the copy and source for every item in the two lists below (copy tells, visual tells) and treat
   each hit as a finding. Same result, just slower.
2. Review findings in context, fix genuine issues and recheck the changed sections.
3. Read the page once more as a visitor and cut anything that is still generic.
4. Tell the user in one line what you cut.

**Copy tells.** Stock words (unlock, elevate, seamless, empower, revolutionize, effortless,
cutting-edge, leverage, robust, delve, journey). "It's not X, it's Y" contrasts. Adjective triads
("fast, simple and powerful"). Dashes in every other sentence. Staged openers ("Imagine...",
"Meet...", "Introducing...") and one-line closers ("And that's the point."). Bold labels at the
start of lines. Questions as headings. Vanity stats ("10x faster", "99.9%", "trusted by thousands").
Emoji used as icons. Lorem, "Feature 1", Acme, John Doe. Write the concrete thing instead: a
number with its unit, a place, a material, what the button does.

**Visual tells.** Purple-to-blue gradients. Gradient text on headlines. A glow behind every card.
Glass stacked on glass. Blurred blobs. Three icon cards in a row. A "✨ New" pill above the hero.
Fake logo strips and invented testimonials. Inter, Roboto or Poppins as the display face. Pure
`#000` or `#fff` grounds. Everything centred at one padding. Replace them with one main element, a
tinted ground and one accent, a real type pairing, and copy beside or over the subject.

## Order of work

0. `design_brief` if the andrui MCP is available, otherwise skip → 1. direction (five lines) → 2. pick a recipe, open its
live example and start from the closest library piece → 3. get the main element working alone on a
bare page → 4. copy and type → 5. layout over the element → 6. reduced motion, phone, offscreen
pausing → 7. the bug list → 8. the screenshot check, twice → 9. de-slop (`deslop_check`, or the manual lists) and a final read.
