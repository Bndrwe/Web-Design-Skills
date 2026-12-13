# Typography

Every site gets its own pair. If two of your sites could swap fonts without anyone noticing, one of
them is wrong.

## The rule

- **A display face with a point of view** for the headline, the wordmark and the one huge line.
- **A quiet text face** for body, nav and buttons.
- **A mono** only if the page has numbers, specs, coordinates or timecodes.
- Load from Google Fonts with `display=swap`, only the weights you use, preconnect to
  `fonts.gstatic.com`. In a component, inject the `<link>` once with a data attribute guard.

## Banned as display faces

Inter, Roboto, Arial, Helvetica, Open Sans, Lato, Montserrat, Poppins, Nunito Sans, Raleway,
system-ui. And go easy on the current defaults: Instrument Serif, Inter Tight and Space Grotesk show up
on every AI-built page now. Use them only when nothing else fits better.

## Pairings that worked on andrui

| Display | Text | Mono / extra | Site and mood |
|---|---|---|---|
| Cormorant (light, italic) | Jost | | one-frame-desert: slow, literary, dusk |
| Gloock | Figtree | Caveat for hand notes | one-frame-painting: thick paint, storybook |
| Familjen Grotesk | Space Mono | | one-frame-city: night, surveillance, grid |
| Bricolage Grotesque | Nunito | Silkscreen | dither-meadow: friendly, pixel, sunny |
| Hanken Grotesk | Hanken Grotesk | Michroma for engravings | live-lens: precise, camera-maker |
| Spectral (italic) | Syne | | live-turntable: warm, evening, hi-fi |
| Italiana | Outfit | Syncopate | live-atomizer: perfume, amber, thin luxury |
| Sora | Sora | DM Mono | live-laptop: cool, machined, quiet |
| Playfair Display (italic) | Sora | | blender-hourglass: workshop, gold, slow |
| Limelight | Josefin Sans | DM Mono | impasto-night-city: jazz, art deco, lamplight |
| Fraunces (SOFT, WONK) | Work Sans | | impasto-sunset: warm, rustic, supper |
| Unbounded | Manrope | | glass-aurora: night sky, techy, wide |
| Syne + Big Shoulders Display | Space Grotesk | | variable-biennale: loud, civic, poster |
| UnifrakturMaguntia | Archivo (condensed) | IBM Plex Mono | blackletter-fair: print fair, punk, ink |
| Bricolage Grotesque (wdth 75) | Bricolage Grotesque | JetBrains Mono | dither-records: record shop, mono print |
| Michroma | Figtree | | engraved, instrument |
| Bodoni Moda | Libre Franklin | | fashion, editorial |
| Young Serif | Karla | | food, warm, homemade |
| Anton or Barlow Condensed | Barlow | | sport, loud, outdoors |
| Newsreader | Geist | Geist Mono | journal, research, calm |
| EB Garamond | Martian Mono | | archive, catalogue |
| Rubik Mono One | Onest | | toys, games, chunky |
| Libre Caslon Condensed | Libre Caslon Text | | heritage, letterpress |

## Choosing one

1. Say the three mood words out loud and find the era or object they point at (an engraved lens
   barrel, a 1920s jazz poster, a pharmacy label).
2. Pick the display face from that world. Serif for warmth and story, grotesque for precision,
   condensed for noise and sport, blackletter or display for a single loud gesture.
3. Pick a text face that disappears next to it: humanist sans under a fancy serif, a soft serif
   under a geometric display.

## The scale

```css
h1 { font-size: clamp(56px, 11vw, 200px); line-height: .9; letter-spacing: -.03em; text-wrap: balance; }
h2 { font-size: clamp(36px, 5vw, 72px); line-height: 1; }
p  { font-size: clamp(16px, 1.35cqw, 19px); line-height: 1.7; max-width: 34em; }
.label { font-size: 11px; letter-spacing: .22em; text-transform: uppercase; }
.num   { font-variant-numeric: tabular-nums; }
```

- Use `cqw` for type that lives inside a component, `vw` for type that belongs to the page.
- One italic word in a roman headline, in the accent colour if anything is.
- Hand-break big headlines (`<br/>`) where the thought breaks, then check the phone.
