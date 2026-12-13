# Camera ride along a spline

For journeys: a bike route, a fibre-optic cable, a river, a train line, the inside of a product. The
camera rides a 3D curve as you scroll, and the copy appears at stops along the way.

Live: [fibre-ride](https://ui.zhaoandrew.me/site-fibre-ride) (a ride down a fibre-optic cable,
loops and corkscrew included)

## The path

```ts
const path = new THREE.CatmullRomCurve3([
  new THREE.Vector3(0, 2, 40), new THREE.Vector3(6, 1, 18), new THREE.Vector3(-4, .5, 0),
  new THREE.Vector3(3, 3, -22), new THREE.Vector3(0, 8, -48),
], false, "centripetal")                 // centripetal: no cusps or overshoot at tight corners
const LEN = path.getLength()
```

Use `getPointAt(u)` and `getTangentAt(u)` (arc-length), not `getPoint(t)`, or the speed changes on
every segment.

## Bake the ride once

Don't compute frames on the fly. At load, sample the curve a few hundred times into flat arrays
(position, up, look target), then each frame just interpolates between two samples.

```ts
// parallel-transport frames: carry the "up" vector along the curve instead of using Frenet frames,
// which flip at inflections and spin wildly through loops
const T = [], N = [], P = []
for (let i = 0; i <= n; i++) { P.push(path.getPointAt(i / n)); T.push(path.getTangentAt(i / n).normalize()) }
N.push(new THREE.Vector3(0, 1, 0).projectOnPlane(T[0]).normalize())
const q = new THREE.Quaternion()
for (let i = 1; i <= n; i++) {
  q.setFromUnitVectors(T[i - 1], T[i])
  N.push(N[i - 1].clone().applyQuaternion(q).projectOnPlane(T[i]).normalize())
}
```

- **Speed profile:** give each sample a speed (slow at the view, fast on the straight), integrate
  time as `tau[i] = tau[i - 1] + ds / speed`, and map scroll to time instead of distance. The ride
  then brakes into the good bits on its own.
- **Lean into turns:** take the change in tangent over a few samples as acceleration, keep only the
  sideways part (remove the components along `up` and the tangent, so crests and dips don't pitch),
  cap its length at ~0.9 and add it to `up`. Up never flips.
- **Look ahead:** aim at the point a fixed distance further along (`s + 6` units), or along a second,
  hand-made look curve for shots where the camera should glance sideways.

## Ride it

```ts
let s = 0
function frame(dt: number) {
  const want = scrollProgress()                        // 0..1 over the ride section
  s += (want - s) * (1 - Math.exp(-dt * 4))            // damped, so a flick of the wheel glides
  const k = s * (n - 1), i = Math.floor(k), f = k - i
  camera.position.fromArray(pos, i * 3).lerp(tmp.fromArray(pos, i * 3 + 3), f)
  camera.up.fromArray(up, i * 3).lerp(tmp.fromArray(up, i * 3 + 3), f).normalize()
  camera.lookAt(look2.fromArray(look, i * 3).lerp(tmp.fromArray(look, i * 3 + 3), f))
}
```

Looking a fixed distance ahead (rather than along the tangent) gives a smooth, human-feeling camera.
Speed lines, FOV and fog density can all read the baked "drop" (how steeply the track falls) for a
rush on the descents.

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
