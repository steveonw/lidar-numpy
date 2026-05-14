# scene_lens

**Multi-lens analytic raycaster with attention-weighted fusion. Pure numpy + Pillow. Built to verify whether 3D scenes contain what they claim to contain.**

~1350 lines of Python. No GPU, no Three.js, no neural networks. Drops into any sandboxed environment with `numpy` and `Pillow` available.

![Three canonical views of the same evidence](assets/cover_three_views.png)

*Same evidence, three windows.* Eight pinhole cameras fire around a scene and capture sparse point evidence. That same evidence is then reprojected through three different canonical lens types — a standard pinhole hero view, a 360° equirectangular panorama, and an orthographic top-down floor plan. Below each view is its confidence heatmap, showing where multiple source cameras agreed.

## What it is

A tiny diagnostic perception engine. It was built to answer one question: if a procedural generator (or an LLM agent) produces a 3D scene description — positions and rotations of boxes, cylinders, spheres, or triangle meshes — how do you know the scene came out the way you intended?

The answer here is: fire sparse ray bursts at the scene, fuse the evidence with attention-style confidence weighting, and produce images that a human (or another program) can actually read.

It sits between two extremes:

- *Spatial validators* (cheap, non-visual): check for collisions and bounds, but tell you nothing about how the scene looks.
- *Full game-engine renders* (expensive, photoreal): require a browser, Three.js, GPU, screenshots. Overkill when you just want to verify geometry.

`scene_lens` lives in between. It produces real images of the scene — depth-coded, shaded, or fused across multiple viewpoints — using only `numpy` and `Pillow`. It runs in sandboxed Python environments with no native dependencies.

## Quick start

```bash
pip install -e .
python examples/lens_gallery.py
python examples/fusion_three_views.py
python examples/triangle_mesh_demo.py
```

Minimal usage:

```python
import numpy as np
from scene_lens import Camera, fire_burst, render_burst, fuse_bursts_attention
from scene_lens.demo_scene import build_demo_scene

prims = build_demo_scene()

# Fire a single pinhole burst
cam = Camera(
    position=np.array([6, 3, 6]),
    target=np.array([0, 1, 0]),
    fov_deg=45, lens="pinhole",
    width=400, height=300,
)
burst = fire_burst(cam, prims, n_samples=20000, seed=42)
render_burst(burst, mode="shaded").save("hero.png")

# Or fire from many angles and fuse into a single confidence-weighted image
bursts = []
for i in range(8):
    ang = i * 2 * np.pi / 8
    c = Camera(
        position=np.array([7 * np.cos(ang), 2.5, 7 * np.sin(ang)]),
        target=np.array([0, 1.5, 0]),
        fov_deg=45, lens="pinhole",
        width=480, height=320,
    )
    b = fire_burst(c, prims, n_samples=20000, seed=100 + i)
    b.pilot_score = 0.7
    bursts.append(b)

canonical = Camera(
    position=np.array([6, 4, 6]),
    target=np.array([0, 1.5, 0]),
    fov_deg=45, lens="pinhole", width=600, height=400,
)
color, confidence = fuse_bursts_attention(bursts, canonical, tile=2, alpha_gain=1.5)
color.save("fused.png")
confidence.save("confidence.png")
```

Triangle meshes work the same way through a `Scene` container:

```python
from scene_lens import Scene, cast_rays, load_stl

mesh = load_stl("model.stl", color=(0.5, 0.7, 0.9), piece_id=1)
scene = Scene(primitives=existing_prims, meshes=[mesh])

# cast_rays accepts a Scene directly; BVH built lazily on first cast
t, color, normal, pid = cast_rays(origins, dirs, scene)
```

## Lens gallery

Each lens type answers a different verification question.

![Lens gallery on a demo scene](assets/lens_gallery_demoscene.png)

| Lens | Best at catching |
|---|---|
| `pinhole` | Position, proportion, normal-direction errors |
| `telephoto` | Fine detail at distance |
| `fisheye` | Unsealed rooms, peripheral occlusion, "is this enclosed" |
| `orthographic` (top-down) | Scale, axis alignment, layout, exact dimensions |
| `orthographic` (side) | Heights, vertical alignment, floating objects |
| `equirectangular` | 360° context, "what's around me" gaps |

Plus a `cubemap_cameras()` helper that returns 6 perpendicular pinholes for full-sphere coverage from one point.

## Architecture

```
ray generators ──→ cast_rays ──→ Burst ──→ project (lens-aware) ──→ fuse ──→ image + confidence
       ↑                                          ↑
   LENS_REGISTRY                          LENS_PROJECTORS
```

The pipeline is symmetric on both ends. Each lens has a forward ray generator (where do rays come from?) and an inverse projector (where do world points land on the image plane?). The downstream code — intersection, fusion, rendering — doesn't care which lens was used; it operates on `(origins, dirs, depths, colors, normals)` tuples.

### What earns the word "attention"

1. **Source-direction confidence.** Each hit's weight depends on how head-on the original ray struck the surface. A grazing hit counts less than a perpendicular one.
2. **Multi-source agreement.** Tiled accumulation across viewpoints means consensus pixels saturate `1 - exp(-α·Σw)` into bright color, while isolated noise stays dim.
3. **Confidence as first-class output.** Every fusion call returns both the color image AND a per-pixel confidence map (viridis colormap). The map is the diagnostic — it tells you which parts of the geometry to trust.

### What's in the engine (v0.2.1)

- **Analytic primitives**: box, cylinder, sphere — closed-form intersection.
- **Triangle meshes**: vectorized Möller-Trumbore; load STL files with `load_stl`.
- **Two-level BVH**: top-level over scene items, per-mesh internal BVH over triangles. Built lazily on first cast.
- **Five lens types**: pinhole, telephoto, fisheye, orthographic, equirectangular — each with forward generation and inverse projection.
- **Attention fusion**: multi-view evidence accumulation with confidence weighting.
- **Adaptive view selection**: `pilot_and_prune` fires low-sample probes, keeps the top-K viewpoints by coverage.

See [CHANGELOG.md](CHANGELOG.md) for the full version history.

![Triangle mesh demo](assets/v02_triangle_mesh_demo.png)
*Mixed scene: analytic sphere (red), cylinder (brown), ground plane, and a triangle-mesh icosphere (blue, faceted) — all rendered through the same pipeline.*

## What it doesn't do

Honest about scope:

- **No global illumination, shadows, reflections, transparency.** It's a verification tool, not a renderer for beauty shots.
- **No real-time.** Pure numpy on CPU sustains ~100k rays/sec on cabin-sized scenes. Useful for diagnostic frames, not interactive viewing.
- **No GUI, no scene editor.** Builds primitives programmatically or accepts structured output via `primitives_from_scene`. STL is the only file format.
- **Sample-aware, not occlusion-aware.** Canonical fusion projects evidence into the view but does *not* re-test visibility from the canonical camera. A point can show through a wall if the wall isn't in the source captures. This is intentional — the fused view shows "what's known," not "what would be physically rendered."
- **No per-vertex shading on meshes.** Each triangle gets its face normal; no smooth Phong/Gouraud yet. Adequate for diagnostic renders.

## When to use this

- LLM agents that generate scene specs and need a self-critique loop.
- Procedural generation pipelines that want a sanity check before expensive rendering.
- Robotics simulation when you need synthetic lidar without a heavy stack.
- Photogrammetry sanity-checks: render expected primitives, compare to real photos.
- Teaching: the entire pipeline (raycasting, BVH, multi-view fusion, confidence visualization) is ~1350 lines of legible Python.

## When NOT to use this

- Photorealistic rendering — use Blender, Three.js, anything else.
- Real-time interactive 3D — use a real engine.
- Production graphics — this is a diagnostic tool, not a renderer.
- Anything that needs PBR materials, animation, or smooth-shaded meshes.

## Testing

```bash
PYTHONPATH=. python tests/test_intersections.py
PYTHONPATH=. python tests/test_v02.py
```

51 tests total:
- 20 known-answer intersection tests (box, cylinder, sphere)
- 31 v0.2 integration tests (triangle intersection, BVH correctness, scene casting, mesh casting, STL roundtrip)

Both should output `N passed, 0 failed`.

## Standalone single-file version

For sandbox environments where installing a package isn't an option, the entire engine is also available as a single file: [`lidar_lenses.py`](lidar_lenses.py) (~1350 lines). Drop it into any directory with `numpy` and `Pillow` available, and `import lidar_lenses`. The standalone is regenerated from the package's `core.py` + `lenses.py` so the two stay in sync.

## How this was built

The architecture grew through six rounds of build-and-critique iteration in which four AI models (Claude, GPT, Gemini, Grok) pointed out real bugs and architectural gaps. The pattern is documented in `CHANGELOG.md` and worth naming here because it's part of the artifact:

The algorithm was *mathematically correct* at most steps from v1 onward. What changed across versions was (a) the **operating point** of nonlinearities (e.g., the tile accumulator that finally pushed `Σw` into the saturating range of `1 - exp(-Σw)` — same equation, different sampling regime), and (b) the **completeness** of abstractions (the inverse-projector registry that closed the symmetry; the per-ray origins field that made fusion lens-agnostic on the source side).

Most "this should work" failures in geometry code turn out to be calibration failures or hidden assumptions, not math failures. The test suite is the antidote — write known-answer tests early, and bugs surface in minutes instead of hours.

## License

[MIT](LICENSE).
