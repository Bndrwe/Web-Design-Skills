# Generated imagery (Nano Banana / Gemini image)

When the user has no photography, a generated image is better than a stock photo, and far better
than a grey box. Most of the one-image sites started as a single generated frame.

Live: [one-frame-desert](https://ui.zhaoandrew.me/site-one-frame-desert) ·
[one-frame-painting](https://ui.zhaoandrew.me/site-one-frame-painting) ·
[blender-hourglass](https://ui.zhaoandrew.me/site-blender-hourglass) (the workshop behind the object)

## Calling it

```ts
import { GoogleGenAI } from "@google/genai"
import { writeFileSync } from "node:fs"

const ai = new GoogleGenAI({ apiKey: process.env.GEMINI_API_KEY })
const res = await ai.models.generateContent({
  model: process.env.IMAGE_MODEL ?? "gemini-2.5-flash-image",
  contents: prompt,
  config: { imageConfig: { aspectRatio: "16:9" } },
})
for (const part of res.candidates?.[0]?.content?.parts ?? [])
  if (part.inlineData?.data) writeFileSync("plate.png", Buffer.from(part.inlineData.data, "base64"))
```

Model names change; check the current image model before you run it. Convert to WebP and keep the
PNG out of the build: `cwebp -q 80 -m 6 plate.png -o public/media/plate.webp`.

## Prompt pattern

Write it like a shot list, in this order:

1. **Subject and place:** "Rolling sand dunes in the Sahara".
2. **Time and light:** "late afternoon, low sun from the left, long shadows".
3. **Lens and framing:** "telephoto compression, 85mm, wide panorama with empty sky in the upper
   third for a headline".
4. **Medium:** "photograph, fine grain", or "thick oil impasto in the style of post-impressionist
   night scenes", or "Studio-Ghibli-like painted background" (describe the look; never name a
   living artist).
5. **Palette:** "burnt orange, bread-crust brown, dusty violet shadows".
6. **Exclusions, every time:** "no people, no faces, no hands, no text, no letters, no logos, no
   watermark, no signature".

The negative space line matters: ask for room where the headline will go.

## Rules

- **No people.** Generated faces and hands are what make a page look fake, and they read as "happy
  customers" that don't exist. Show places, objects, materials, light.
- **No logos or real brands**, and no real products passed off as the client's.
- Generate wider than you need (16:9 or 21:9) for a scroll camera, and check the detail at 3x zoom
  on the spots you plan to visit.
- For an object to drop into a 3D or Blender scene, ask for "isolated on a plain mid-grey seamless
  background, soft studio light" and cut it out afterwards.
- Edit, don't reroll: send the image back with "keep everything, remove the path on the left".
- Tell the user which images are generated. Never present one as a photo of their real place.
