# Camera ride along a spline

For journeys: a bike route, a fibre-optic cable, a river, a train line, the inside of a product. The
camera rides a 3D curve as you scroll, and the copy appears at stops along the way.

Live: the cue blending in [live-laptop](https://ui.zhaoandrew.me/site-live-laptop) uses the same
damping. A dedicated ride site is coming to andrui.

## The path

```ts
const path = new THREE.CatmullRomCurve3([
  new THREE.Vector3(0, 2, 40), new THREE.Vector3(6, 1, 18), new THREE.Vector3(-4, .5, 0),
  new THREE.Vector3(3, 3, -22), new THREE.Vector3(0, 8, -48),
], false, "centripetal")                 // centripetal: no loops or overshoot at tight corners
const LEN = path.getLength()
```

Use `getPointAt(u)` and `getTangentAt(u)` (arc-length), not `getPoint(t)`, or the speed changes on
every segment.

## Ride it

```ts
let u = 0
function frame(dt: number) {
  const want = scrollProgress()                       // 0..1 over the ride section
  u += (want - u) * (1 - Math.exp(-dt * 4))           // damped, so a flick of the wheel glides
  const pos = path.getPointAt(u)
  const ahead = path.getPointAt(Math.min(1, u + 18 / LEN))   // look ~18 units ahead, not at the tangent
  camera.position.copy(pos).add(sway(u))              // tiny sine sway, 0.05 to 0.2 units
  camera.up.lerp(bank(u), .1)                         // lean into turns from the tangent's change
  camera.lookAt(ahead)
}
const bank = (u: number) => {
  const a = path.getTangentAt(Math.max(0, u - .01)), b = path.getTangentAt(Math.min(1, u + .01))
  const turn = a.clone().cross(b).y                    // sign tells left or right
  return new THREE.Vector3(Math.sin(-turn * 6), 1, 0).normalize()
}
```

Looking a fixed distance ahead (rather than along the tangent) gives a smooth, human-feeling camera.

## Stops

```ts
const STOPS = [{ id: "start", u: 0 }, { id: "ridge", u: .34 }, { id: "harbour", u: .71 }, { id: "end", u: 1 }]
```

Each stop maps to a section of copy. Give the camera time to arrive: hold the progress flat over
the first 20% of each section with a stepped easing, so the visitor reads while the view rests.

## World

- Build the world along the curve, not everywhere: instance markers, posts or particles at
  `getPointAt(i / N)` with small offsets. `InstancedMesh` for anything repeated.
- Fog (`scene.fog = new THREE.FogExp2(color, .018)`) hides the end of the world and sets the mood
  in one line.
- A `TubeGeometry` along the same curve gives a visible track, cable or river for free.

## Rules

- Never let the camera pass through geometry. Check clearance along the path once, at load.
- Phones get a shorter path or a wider FOV, not the same ride squeezed.
- Reduced motion: no ride. Show stills at each stop, or a top-down map with the route drawn.
- Same render-on-demand, adaptive DPR and dispose-offscreen rules as
  [live-3d-object.md](live-3d-object.md).
