# One live 3D object, driven by scroll beats

A single product in three.js sits on a sticky stage. Scrolling moves through a list of camera
"shots", one per section. The object turns, gets closer, explodes into parts, shows labels. One
held button does the product's verb with sound.

Live: [live-lens](https://ui.zhaoandrew.me/site-live-lens) ·
[live-turntable](https://ui.zhaoandrew.me/site-live-turntable) ·
[live-atomizer](https://ui.zhaoandrew.me/site-live-atomizer) ·
[live-laptop](https://ui.zhaoandrew.me/site-live-laptop) ·
[live-object-studio](https://ui.zhaoandrew.me/site-live-object-studio)

## Page shape

```css
.stage { position: sticky; top: 0; height: var(--vh); margin-bottom: calc(-1 * var(--vh)); pointer-events: none; }
.sec   { height: calc(var(--vh) * 2.2); }                 /* each beat gets 2 to 2.5 screens of scroll */
.pin   { position: sticky; top: 0; height: var(--vh); }   /* the copy for that beat stays put while the object moves */
```

Set `--vh` in px from JS (`innerHeight`) so mobile URL bars don't jolt the stage.

## Renderer

```ts
const renderer = new THREE.WebGLRenderer({ canvas, antialias: true, powerPreference: "high-performance" })
renderer.toneMapping = THREE.ACESFilmicToneMapping   // NeutralToneMapping for white products
renderer.toneMappingExposure = 1.08
renderer.outputColorSpace = THREE.SRGBColorSpace
const camera = new THREE.PerspectiveCamera(26, 1, 0.1, 400)   // long lens, product-photo look
```

## A studio, baked with PMREM

Don't light products with point lights. Build a small studio scene out of glowing panels, bake it to
an environment map once, throw the studio away.

```ts
const studio = new THREE.Scene()
studio.add(new THREE.Mesh(new THREE.SphereGeometry(60, 32, 16),
  new THREE.MeshBasicMaterial({ color: 0x0a0908, side: THREE.BackSide })))
const panel = (w: number, h: number, c: THREE.Color, at: [number, number, number]) => {
  const m = new THREE.Mesh(new THREE.PlaneGeometry(w, h), new THREE.MeshBasicMaterial({ color: c, side: THREE.DoubleSide }))
  m.position.set(...at); m.lookAt(0, 0, 0); studio.add(m)
}
panel(26, 18, new THREE.Color(1, .97, .93).multiplyScalar(2.2), [24, 16, 20])   // key softbox (values > 1 = HDR highlights)
panel(3, 34, new THREE.Color(1, .98, .95).multiplyScalar(3.2), [-24, 2, -20])   // strip light
panel(2.2, 30, new THREE.Color(.86, .92, 1).multiplyScalar(2.4), [27, 0, -14])  // cool rim
const pmrem = new THREE.PMREMGenerator(renderer)
const envRT = pmrem.fromScene(studio, 0, 0.1, 200)
pmrem.dispose(); studio.traverse((o: any) => { o.geometry?.dispose(); o.material?.dispose() })
scene.environment = envRT.texture
```

Rotate `scene.environmentRotation.y` with the camera's orbit (and a little with the pointer) so the
highlights slide across the metal as you scroll. That's most of the "expensive" look.

Materials: `MeshPhysicalMaterial` with metalness 1 and roughness 0.06 to 0.3 for metal, `anisotropy`
with a generated brushed map for machined parts, `clearcoat` for lacquer, `sheen` for felt, glass as
reflection only (black, additive, `depthWrite: false`) unless you can afford `transmission`.

## The cue list

```ts
type Shot = { frame: number; polar: number; azim: number; ox: number; oy: number;
              tx: number; ty: number; explode: number; labels: number }
type Cue = { id: string; at: number; shot: Shot }          // id matches <section data-cue="...">
const S = (s: Partial<Shot>): Shot => ({ frame: 92, polar: 8, azim: -30, ox: 0, oy: 0, tx: 0, ty: 0, explode: 0, labels: 0, ...s })

const CUES: Cue[] = [
  { id: "hero",  at: 0,  shot: S({ frame: 108, polar: 12, azim: -38, ox: .2 }) },
  { id: "iris",  at: .5, shot: S({ frame: 40,  polar: 2,  azim: 0, ox: -.18 }) },
  { id: "parts", at: .3, shot: S({ frame: 150, polar: 18, azim: 30, explode: 1, labels: 1 }) },
]
const CUES_PHONE = CUES.map(c => ({ ...c, shot: { ...c.shot, frame: c.shot.frame * .82, ox: 0, oy: .22 } }))
```

Each cue becomes a scroll position (`section.top + at * (section.height - vh)`). Find the two cues
around the current scroll, ease between them, then damp toward that target every frame:

```ts
const damp = (dt: number, k: number) => 1 - Math.exp(-dt * k)
for (const key in want) cur[key] += (want[key] - cur[key]) * (reduce ? 1 : damp(dt, 5))

// frame = millimetres across the short side of the screen; turns size into distance
const dist = cur.frame / 2 / Math.tan(THREE.MathUtils.degToRad(camera.fov) / 2) / Math.min(1, camera.aspect)
camera.position.set(
  cur.tx + Math.sin(az) * Math.cos(pol) * dist,
  cur.ty + Math.sin(pol) * dist,
  Math.cos(az) * Math.cos(pol) * dist)
camera.lookAt(cur.tx, cur.ty, 0)
camera.setViewOffset(w, h, -cur.ox * w, cur.oy * h, w, h)   // slides the subject beside the copy
```

`setViewOffset` is the trick that keeps the object beside the text without moving it in the scene.

## Exploded view

Each part gets a lift vector and an order. Parts leave one after another:

```ts
for (const p of parts) {
  const t = smooth(clamp((explode - (1 - p.order) * .42) / .58))
  p.group.position.copy(p.base).addScaledVector(p.lift, t)
}
```

Labels: project each part's anchor to the screen, split into a left and a right column, push them
apart by ~56px (36px on phones), draw SVG leaders `M x0 y H elbow L px py`. Fade labels in only
once the explode is past 0.6.

## Hold to do the verb, with sound

```tsx
<button
  onPointerDown={e => { e.currentTarget.setPointerCapture(e.pointerId); start() }}
  onPointerUp={end} onPointerCancel={end} onLostPointerCapture={end} onBlur={end}
  onKeyDown={e => (e.key === " " || e.key === "Enter") && !e.repeat && start()}
  onKeyUp={e => (e.key === " " || e.key === "Enter") && end()}
  onContextMenu={e => e.preventDefault()}
  style={{ touchAction: "none", userSelect: "none" }}>Hold to stop down</button>
```

Show progress with an SVG ring (`stroke-dashoffset` from `2πr` to 0). Create the `AudioContext`
inside the first press, never on load:

```ts
let ctx: AudioContext | null = null
let master: GainNode
const unlock = () => {
  if (!ctx) { ctx = new AudioContext(); master = ctx.createGain(); master.gain.value = .55; master.connect(ctx.destination) }
  ctx.resume()
}
const ping = (freq: number, gain: number, dur: number) => {
  const t = ctx!.currentTime, o = ctx!.createOscillator(), g = ctx!.createGain()
  o.frequency.value = freq
  g.gain.setValueAtTime(0, t); g.gain.linearRampToValueAtTime(gain, t + .003); g.gain.exponentialRampToValueAtTime(.0001, t + dur)
  o.connect(g).connect(master); o.start(t); o.stop(t + dur + .05)
}
// a detent click: a 16ms burst of noise through a bandpass at ~3.4kHz, Q 11
// release: cancelScheduledValues, then ramp the gain to .0001 over 250ms and stop the source
```

Sound is a reward, quiet by default, with a mute toggle. Make pitch follow the object (a platter
slowing down winds the chord down with `frequency.setTargetAtTime`).

## Blueprint toggle

```ts
const lines = new THREE.LineBasicMaterial({ color: 0x9fb6ff, transparent: true, opacity: .6 })
const xray = new THREE.ShaderMaterial({ transparent: true, depthWrite: false, blending: THREE.AdditiveBlending,
  side: THREE.DoubleSide, vertexShader, fragmentShader /* fresnel: pow(1. - abs(dot(n, v)), 3.) */ })
const solid = new Map(meshes.map(m => [m, m.material]))
const edges = meshes.map(m => { const e = new THREE.LineSegments(new THREE.EdgesGeometry(m.geometry, 15), lines); e.visible = false; m.add(e); return e })
const blueprint = (on: boolean) => { meshes.forEach(m => (m.material = on ? xray : solid.get(m)!)); edges.forEach(e => (e.visible = on)) }
```

Fade a CSS grid paper in behind the canvas at the same time. Build edges lazily on first use.

## Adaptive DPR

```ts
const LEVELS = [1, .84, .7, .56]; let level = 0, acc = 0, n = 0
function measure(dt: number) {
  acc += dt; n++
  if (acc > 1.5) { if (n / acc < 45 && level < LEVELS.length - 1) { level++; resize() } acc = n = 0 }
}
const dpr = () => Math.min(1.75, devicePixelRatio) * LEVELS[level]   // 1.25 cap on coarse pointers
```

Last resort after the lowest level: switch off bloom, or swap transmission glass for plain alpha.

## Render on demand, dispose offscreen

- Only loop while something is still easing (every damped value has an epsilon). Scroll, pointer and
  resize call `invalidate()`.
- IntersectionObserver with `rootMargin: "160px 0px"`: create the engine when it comes near, and
  dispose it ~700ms after it leaves.
- Compile before showing: `await renderer.compileAsync(scene, camera)`, then fade the canvas in over
  a still of the hero shot.
- Dispose everything you made: every geometry and material in `scene.traverse`, generated textures,
  `envRT`, then `renderer.dispose()` and `renderer.forceContextLoss()`. Close the AudioContext.
- No WebGL: catch the constructor and show the still plus a drawn outline.

## Reduced motion

Snap to the first cue, draw one frame, no loop. The hold still works and still makes its sound.
