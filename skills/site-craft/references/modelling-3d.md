# Modelling 3D objects in code

Most three.js objects look fake for the same five reasons: wrong proportions, perfectly sharp edges,
one flat material, nothing touching the ground, and a camera that just happened to be there. Fix
those five and a few primitives read as a real product.

Live examples: [live-lens](https://ui.zhaoandrew.me/site-live-lens), [live-atomizer](https://ui.zhaoandrew.me/site-live-atomizer), [live-turntable](https://ui.zhaoandrew.me/site-live-turntable).

### 1. Write the parts list before any code

Find a reference photo and write every part with its real size and its material. Use one unit to one
centimetre, so the numbers come straight off the spec sheet:

```
lens barrel   Ø 7.2 × 9.8 cm   anodised aluminium, black, satin
focus ring    Ø 7.4 × 2.4 cm   rubber, knurled, 96 ribs
front glass   Ø 6.2 cm, 0.4 thick, coated glass, green-magenta reflection
mount         Ø 5.4 × 0.6 cm   chrome, bright
```

Proportions do most of the work. A barrel that's 10% too fat reads as a toy, however good the shading.

### 2. Pick the generator from how the real part is made

| Made by... | Geometry | Use it for |
|---|---|---|
| turning on a lathe | `LatheGeometry(profilePoints, 96)` | bottles, lenses, cups, knobs, nozzles, vases |
| cutting a flat sheet | `ExtrudeGeometry(shape, { depth, bevelEnabled: true, bevelSize, bevelThickness, bevelSegments: 4 })` | plates, keys, badges, logos, phone bodies |
| bending a wire or tube | `TubeGeometry(new CatmullRomCurve3(pts), 200, r, 16)` | cables, handles, frames, springs |
| moulding a block | `RoundedBoxGeometry(w, h, d, 4, radius)` from `three/addons` | housings, buttons, speakers |
| repeating one part | `InstancedMesh(geo, mat, count)` | screws, knurling, keys, grille holes, LEDs |

A lathe profile is just the half cross-section, drawn from the axis outwards. Add two extra points at
each corner to make a bevel, because the highlight lives on the bevel:

```js
// half profile of a lens barrel, x = radius, y = height (cm), bevelled corners
const P = (x, y) => new THREE.Vector2(x, y)
const profile = [
  P(0, 0), P(3.45, 0), P(3.6, 0.05), P(3.6, 0.15),          // bottom face, bevel
  P(3.6, 9.6), P(3.55, 9.75), P(3.4, 9.8),                   // wall, top bevel
  P(3.1, 9.8), P(3.1, 9.2),                                  // step down into the lip
]
const barrel = new THREE.Mesh(new THREE.LatheGeometry(profile, 128), anodised)
```

### 3. No edge is perfectly sharp

Real edges are rounded to between 0.2 and 1 mm, and that thin rounded strip is what catches the
light. Every box becomes a `RoundedBoxGeometry`, every extrude gets a bevel, and every lathe profile
gets bevel points. This one rule does more for realism than any texture.

### 4. Build it as a hierarchy with real pivots

Give each moving part a `Group` whose origin sits at the real hinge or axis: the lid hinge, the focus
ring's axis, the trigger pivot. Scroll beats then animate one rotation or one translation on that
group, and the exploded view is just each group's offset along its own axis.

```js
const lidPivot = new THREE.Group(); lidPivot.position.set(0, 4.2, -3.1)   // the hinge line
body.add(lidPivot); lidPivot.add(lid); lid.position.set(0, 0, 3.1)        // lid hangs off the hinge
// scroll beat: lidPivot.rotation.x = -1.9 * ease(p)
```

### 5. Repetition through instancing, static parts merged

Knurling, screws and grille holes are one `InstancedMesh` each. Static parts that share a material go
into one mesh with `BufferGeometryUtils.mergeGeometries`, which keeps a product under about 30 draw
calls.

```js
const rib = new THREE.BoxGeometry(0.12, 2.2, 0.18)
const ribs = new THREE.InstancedMesh(rib, rubber, 96)
const m = new THREE.Matrix4(), q = new THREE.Quaternion(), up = new THREE.Vector3(0, 1, 0)
for (let i = 0; i < 96; i++) {
  const a = (i / 96) * Math.PI * 2
  q.setFromAxisAngle(up, -a)
  m.compose(new THREE.Vector3(Math.cos(a) * 3.7, 5.2, Math.sin(a) * 3.7), q, new THREE.Vector3(1, 1, 1))
  ribs.setMatrixAt(i, m)
}
```

### 6. Surface detail without image files

A perfectly uniform roughness gives away CG. Generate a small roughness map on a canvas (noise for
cast metal, streaks for brushed metal) and use it with `repeat`:

```js
function streaks(w = 256, h = 256) {
  const c = new OffscreenCanvas(w, h), g = c.getContext("2d")
  g.fillStyle = "#808080"; g.fillRect(0, 0, w, h)
  for (let i = 0; i < 1400; i++) {                       // thin horizontal brush strokes
    g.fillStyle = `rgba(${Math.random() < .5 ? "255,255,255" : "0,0,0"},${0.03 + Math.random() * 0.05})`
    g.fillRect(Math.random() * w, Math.random() * h, 20 + Math.random() * 120, 1)
  }
  const t = new THREE.CanvasTexture(c); t.wrapS = t.wrapT = THREE.RepeatWrapping; return t
}
brushed.roughnessMap = streaks(); brushed.roughnessMap.repeat.set(4, 1)
```

Run this once in an effect, never during render, and dispose the texture on unmount.

### 7. Material presets that read correctly

All of these are `MeshPhysicalMaterial` lit by the PMREM studio from the live-3D recipe. No point lights.

| Material | Settings |
|---|---|
| polished chrome | `metalness 1, roughness 0.05` |
| brushed or anodised aluminium | `metalness 1, roughness 0.3, anisotropy 0.6`, the streak roughness map, a tinted `color` for anodising |
| glossy plastic | `metalness 0, roughness 0.35, clearcoat 0.6, clearcoatRoughness 0.2` |
| matte rubber | `metalness 0, roughness 0.9`, a near-black `color` (`#1a1a1a`, never `#000`) |
| glass | `transmission 1, thickness 0.4, ior 1.5, roughness 0.03`, plus `iridescence 0.3` for a coated lens |
| glazed ceramic | `roughness 0.25, clearcoat 1, sheen 0.3` |
| fabric or felt | `roughness 1, sheen 1, sheenRoughness 0.8, sheenColor` close to the base colour |

Transmission costs one extra render pass. Keep it to one glass part, and fall back to `opacity 0.35`
with `envMapIntensity 2` on weak GPUs.

### 8. Ground it

A floating object looks pasted on. Put a contact shadow under it: a plane with a radial-gradient
texture (black at the centre, clear at the edge), `depthWrite: false`, sized to the footprint and
a few millimetres below. Squash it when the object lifts. This uses a single draw call and avoids a shadow pass.

### 9. Frame it on purpose

Fit the camera to the bounding sphere, then choose a lens like a product photographer would:
a long focal length (`fov` 20 to 30) flattens it into a studio look, a wide one (`fov` 50+) feels
toy-like.

```js
const s = new THREE.Box3().setFromObject(model).getBoundingSphere(new THREE.Sphere())
// Set camera.aspect from the canvas on resize. Fit the narrower axis on phones.
const vertical = THREE.MathUtils.degToRad(camera.getEffectiveFOV()) / 2
const horizontal = Math.atan(Math.tan(vertical) * camera.aspect)
const dist = 1.15 * s.radius / Math.sin(Math.min(vertical, horizontal))
camera.near = Math.max(0.001, dist - 1.5 * s.radius)
camera.far = dist + 3 * s.radius
camera.updateProjectionMatrix()
camera.position.copy(s.center).add(new THREE.Vector3(0.6, 0.35, 1).normalize().multiplyScalar(dist))
camera.lookAt(s.center)
```

### 10. Look at it from four angles before the page

Render the bare object (no page) from the front, the 3/4 view, the top and one close-up detail, and
screenshot each. Compare the silhouette with the reference photo. Then look for:

- gaps or z-fighting where two parts meet (overlap them by 0.01 instead of butting them)
- flipped or faceted normals (`computeVertexNormals()`, or more lathe segments)
- parts that are the same grey (every part needs its own material from the parts list)
- a highlight that never moves (the environment is too flat or the roughness is too high)

### 11. When to stop writing code

Code is right for engineered objects: anything turned, extruded, bent or moulded. For organic shapes
(faces, animals, food, fabric drape, rocks), model or generate a GLB instead and load it with
`GLTFLoader` and Draco. See the Blender recipe.

Budget for a hero object: under 300k triangles, under 30 draw calls, one environment map, textures of
512 px or less, everything disposed when it leaves the screen.
