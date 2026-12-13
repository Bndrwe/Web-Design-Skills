# Blender, headless: a GLB or a transparent turntable

Two ways to get a real object onto a page. A **GLB** if the page needs it live (pointer, hold,
explode). A **frame sequence** if it only needs to turn: it looks like a Cycles render because it
is one, and it costs no WebGL.

Live: [blender-hourglass](https://ui.zhaoandrew.me/site-blender-hourglass) (48 transparent frames,
turned by scroll) · [live-laptop](https://ui.zhaoandrew.me/site-live-laptop) (a GLB with its screen
material swapped at runtime)

## Run it without the UI

```sh
blender -b -P scene.py -- still 0        # one test frame into preview/
blender -b -P scene.py -- render         # the whole turn
DEVICE=CPU SAMPLES=48 PCT=50 blender -b -P scene.py -- render   # quick draft
```

## Scene setup that holds up

```python
import bpy, os, math
bpy.ops.wm.read_factory_settings(use_empty=True)
sc = bpy.context.scene
sc.render.engine = "CYCLES"
prefs = bpy.context.preferences.addons["cycles"].preferences
for backend in ("METAL", "OPTIX", "CUDA", "HIP"):          # first GPU backend that works
    try:
        prefs.compute_device_type = backend
    except TypeError:
        continue
    prefs.get_devices()
    if any(d.type != "CPU" for d in prefs.devices):
        for d in prefs.devices: d.use = d.type != "CPU"
        sc.cycles.device = "GPU"; break

sc.render.resolution_x, sc.render.resolution_y = 960, 1200   # 4:5 reads well beside copy
sc.render.film_transparent = True                            # alpha, so the page owns the background
sc.view_settings.view_transform = "AgX"
sc.cycles.samples = int(os.environ.get("SAMPLES", "96"))
sc.cycles.use_adaptive_sampling = True; sc.cycles.adaptive_threshold = .02
sc.cycles.use_denoising = True
sc.render.image_settings.file_format = "PNG"; sc.render.image_settings.color_mode = "RGBA"
sc.render.use_overwrite = False; sc.render.use_placeholder = True   # re-runs resume where they stopped
```

- Look shader nodes up by type (`n.type == "BSDF_PRINCIPLED"`), never by name. Names change
  with language and version.
- Light like a product shoot: one big soft area light as key, a long thin strip for the edge, a
  cool rim from behind. Turn the object, not the camera, so reflections slide across it.

## The turntable

```python
N = 48
sc.frame_start, sc.frame_end = 0, N - 1
pivot = bpy.data.objects["Pivot"]          # an empty the object is parented to
pivot.rotation_euler = (0, 0, 0); pivot.keyframe_insert("rotation_euler", frame=0)
pivot.rotation_euler = (0, 0, math.tau); pivot.keyframe_insert("rotation_euler", frame=N)
for fc in pivot.animation_data.action.fcurves:
    for k in fc.keyframe_points: k.interpolation = "LINEAR"   # constant speed, seamless loop
sc.render.filepath = "//turn/turn-##"
bpy.ops.render.render(animation=True)
```

Keyframe the full turn at frame N and render 0..N-1, so frame N (= frame 0) is never drawn twice.

Encode to WebP with alpha, about 60KB a frame:

```sh
for f in turn/turn-*.png; do cwebp -q 82 -alpha_q 90 -m 6 "$f" -o "${f%.png}.webp"; done
```

## Playing frames in the page

```ts
const FRAMES = 48, HERO = 4
const src = (i: number) => `/media/hourglass/turn-${String(i).padStart(2, "0")}.webp`
const imgs: HTMLImageElement[] = []
for (const i of [HERO, ...Array.from({ length: FRAMES }, (_, i) => i).filter(i => i !== HERO)]) {
  const im = new Image(); im.decoding = "async"; im.src = src(i)
  im.onload = () => { if (i === want() || last < 0) draw(i) }
  imgs[i] = im
}
const want = () => reduce ? HERO : ((Math.round(p * FRAMES * 2) + HERO) % FRAMES + FRAMES) % FRAMES
function draw(i: number) {
  const im = imgs[i]; if (!im?.complete || i === last) return
  ctx.clearRect(0, 0, cv.width, cv.height); ctx.drawImage(im, 0, 0, cv.width, cv.height); last = i
}
```

- The hero frame loads first, the rest after. If a frame isn't loaded yet, draw the nearest loaded one.
- Canvas backing store at the render size (960x1200); size it in CSS with an explicit height and
  `width: auto`.
- Two full turns over the page's scroll feels right. A slow idle drift (`performance.now() / 260`)
  makes it feel alive even when nobody scrolls; turn that off under reduced motion.

## GLB route

Export with `bpy.ops.export_scene.gltf(filepath="model.glb", export_format="GLB", export_apply=True)`.
Name materials clearly in Blender ("Screen", "Aluminium") so the page can find and replace them.
In three.js, a `CanvasTexture` on a glTF mesh needs `flipY = false`. Keep it under ~3MB and compress
with Draco or meshopt if it's bigger.
