# Web Design Skills

**site-craft** is the skill I use to build every site on [andrui](https://ui.zhaoandrew.me). Give it
to your coding agent and the next landing page it makes has a main element, a verb, a real font
pairing and copy that sounds like somebody wrote it, and it gets checked at 60fps before it's called
done.

<p>
  <a href="https://ui.zhaoandrew.me/site-one-frame-painting"><img src="media/one-frame-painting.webp" width="49%" alt="One painting as the whole page, scroll walks the camera through it"></a>
  <a href="https://ui.zhaoandrew.me/site-live-lens"><img src="media/live-lens.webp" width="49%" alt="A live 3D lens that turns and comes apart as you scroll"></a>
  <a href="https://ui.zhaoandrew.me/site-one-frame-desert"><img src="media/one-frame-desert.webp" width="49%" alt="One photo of dunes, pushed into from gold light to night"></a>
  <a href="https://ui.zhaoandrew.me/site-blender-hourglass"><img src="media/blender-hourglass.webp" width="49%" alt="A rendered hourglass turned by scroll"></a>
  <a href="https://ui.zhaoandrew.me/site-impasto-night-city"><img src="media/impasto-night-city.webp" width="49%" alt="A street that paints itself stroke by stroke"></a>
  <a href="https://ui.zhaoandrew.me/site-live-turntable"><img src="media/live-turntable.webp" width="49%" alt="A live record player, hold to drop the needle"></a>
  <a href="https://ui.zhaoandrew.me/site-dither-meadow"><img src="media/dither-meadow.webp" width="49%" alt="A dithered hill you dive into on scroll"></a>
  <a href="https://ui.zhaoandrew.me/site-blackletter-fair"><img src="media/blackletter-fair.webp" width="49%" alt="A print fair poster in blackletter and overprinted ink"></a>
</p>

Every one of those is live. Click one, scroll it to the end, then read the recipe that built it.

## What's in it

One skill, [`skills/site-craft`](skills/site-craft/SKILL.md), with a short core file and a folder of
references the agent opens when it needs them.

- **Direction.** One main element, one verb, the first second, three mood words, one style plus one accent.
- **Recipes, with code and a live example each:**
  - [one image as the whole page](skills/site-craft/references/one-image-camera.md), with clamped cover-pan math, CSS scroll timelines and a rAF fallback
  - [one live three.js object](skills/site-craft/references/live-3d-object.md), with a scroll cue list, PMREM studio light, exploded view, hold-to with Web Audio, blueprint mode, adaptive DPR and dispose-offscreen
  - [a camera ride along a spline](skills/site-craft/references/camera-ride.md)
  - [Blender, headless](skills/site-craft/references/blender-pipeline.md), to a GLB or a transparent turntable frame sequence
  - [generated imagery](skills/site-craft/references/generated-imagery.md) with Nano Banana / Gemini image: prompt patterns, no people, no logos
  - [dither and ASCII](skills/site-craft/references/dither-ascii.md) canvases
  - [procedural impasto painting](skills/site-craft/references/impasto.md) with a stroke budget
  - [kinetic type](skills/site-craft/references/kinetic-type.md): velocity marquees, split letters, scramble, text on a path
  - [glass](skills/site-craft/references/glass.md) that stays readable
- **[Typography](skills/site-craft/references/typography.md).** A different Google Fonts pair for every site, the pairings that worked, and the defaults that are banned.
- **[Copy](skills/site-craft/references/copy.md)** that's specific and original. No lorem, no "elevate".
- **[Layout](skills/site-craft/references/layout.md).** No cards. Text sits on the image.
- **[60fps](skills/site-craft/references/performance.md).** Transform and opacity only, pause offscreen, a real still for reduced motion.
- **[Bugs I keep fixing](skills/site-craft/references/bugs.md).** `:where()` resets, trig in SVG vs hydration, `overflow-x: clip` around sticky, no `Date` or `Math.random` in render, aspect-ratio shrinking sticky stages.
- **[Checks](skills/site-craft/references/checks.md).** Screenshots at 1440 and 390 across 8 scroll positions, overflow, broken-image and invisible-text checks, and no claiming a check that didn't run.

## Install

**Claude Code**, for every project:

```sh
npx degit Bndrwe/Web-Design-Skills/skills/site-craft ~/.claude/skills/site-craft
```

or just for one project:

```sh
npx degit Bndrwe/Web-Design-Skills/skills/site-craft .claude/skills/site-craft
```

No degit? Clone the repo and copy the `skills/site-craft` folder into `~/.claude/skills/` or your
project's `.claude/skills/`. It's a standard [Agent Skills](https://agentskills.io) folder
(`SKILL.md` with `name` and `description`, plus `references/`), so it works in any tool that reads
them. For tools that don't, paste `SKILL.md` into your rules file and keep `references/` next to it.

Then ask for a site the way you'd ask a person: *"a landing page for a ceramics studio in Margate,
one bowl on the wheel, calm"*. The skill kicks in on its own.

## Optional: the andrui MCP

The [andrui MCP server](https://ui.zhaoandrew.me/mcp-setup) is free, keyless, and serves this same
skill as `site-craft`, first in its default design pack. Its `design_brief` tool also points your
agent at the andrui sites that use the technique it needs, and at 1,000+ components and sites it can
install or rebuild.

The skill works fully without it. When the server is available, the skill starts with
`design_brief` and runs `deslop_check` before delivery. If the server is missing or a call fails,
it falls back on its own: it writes the direction itself, builds from the recipes in the skill, and
runs the de-slop checklist by hand. Private work always stays local.
The [3D modelling guide](skills/site-craft/references/modelling-3d.md) covers geometry, pivots,
materials, instancing and fitting the camera on phones.

```sh
claude mcp add --transport http andrui https://ui.zhaoandrew.me/mcp
```

Setup for Cursor, VS Code, Windsurf and Claude Desktop: [ui.zhaoandrew.me/mcp-setup](https://ui.zhaoandrew.me/mcp-setup).

## License

MIT. Use it, fork it, ship sites with it.
