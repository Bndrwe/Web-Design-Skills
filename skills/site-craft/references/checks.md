# Checks

Build it, then look at it like a visitor would. Screenshots, not vibes.

## Shoot the whole scroll

```js
import { chromium } from "playwright"
const url = process.argv[2]
const browser = await chromium.launch()
try {
  for (const [w, h] of [[1440, 900], [390, 844]]) {
    const page = await browser.newPage({ viewport: { width: w, height: h } })
    const errors = []
    page.on("pageerror", e => errors.push(e.message))
    page.on("console", m => m.type() === "error" && errors.push(m.text()))
    page.on("requestfailed", r => errors.push("failed: " + r.url()))
    await page.goto(url, { waitUntil: "networkidle" })
    const max = await page.evaluate(() => document.documentElement.scrollHeight - innerHeight)
    for (let i = 0; i < 8; i++) {
      await page.evaluate(y => scrollTo(0, y), Math.round(max * i / 7))
      await page.waitForTimeout(500)
      await page.screenshot({ path: `shot-${w}-${i}.png` })
    }
    const report = await page.evaluate(() => ({
      overflow: document.documentElement.scrollWidth > innerWidth,
      brokenImages: [...document.images].filter(i => i.complete && i.naturalWidth === 0).map(i => i.src),
      invisibleText: [...document.querySelectorAll("a, button, h1, h2, p")].filter(e => {
        const s = getComputedStyle(e)
        return e.textContent.trim() && (s.color === s.backgroundColor || s.opacity === "0" && !e.closest("[aria-hidden]"))
      }).map(e => e.textContent.trim().slice(0, 40)),
    }))
    console.log(w, JSON.stringify(report), errors)
    await page.close()
  }
} finally { await browser.close() }
```

Then once more with `reducedMotion: "reduce"` on the page.

## At every shot, ask

- Is the main element in frame and doing its verb? Did anything change since the last shot?
- Can every line be read against what's behind it right now?
- Is anything clipped, overlapping, or sitting on the subject's face?
- Is there a blank screen anywhere (a stage that ended early, a beat with nothing in it)?
- On the phone: is the headline still huge, the subject still visible, the button reachable?

## Before you say it's done

- No console errors, no failed requests, no sideways scroll at 390, 768, 1440 and 1920.
- No broken images, no text the same colour as its background.
- Went through [bugs.md](bugs.md).
- Fix the three worst things you saw, shoot again, compare.

## Be honest

Report what you actually ran: "screenshots at 1440 and 390 across 8 positions, no console errors,
overflow false". If you couldn't run a browser, say so and list what still needs a look. Never
claim a check you didn't run.
