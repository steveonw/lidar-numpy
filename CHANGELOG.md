# Changelog

All notable changes to this project are documented here. The format is based on
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [0.2.1] — 2026-05-13

Cleanup pass after external review. No new features; only safety, clarity,
and dead-code removal.

### Removed
- `stratified_rays` — replaced by the lens registry's `rays_pinhole` etc.
- `pinhole_frustum_planes`, `aabb_outside_frustum`, `cull_scene_to_frustum` —
  the BVH already culls regions no rays could reach; the explicit frustum
  pass was a feature with unclear value and pinhole-only scope.
- The legacy `fire_burst` from `core.py` that called `stratified_rays`. The
  lens-aware `fire_burst` from `lenses.py` is now canonical.
- The `hasattr` fallback in `_burst_world_points` — every `Burst` since
  v0.2.0 stores its `origins` field; the fallback could not fire.

### Changed
- `_basis` (in `lenses.py`) and `_camera_basis` (in `core.py`) merged into a
  single `_camera_basis` with the more robust gimbal-lock fallback (handles
  the case where `cam.up` is along Z).
- `Mesh.__post_init__` now caches `_tri_v0`, `_tri_e1`, `_tri_e2` arrays
  once per mesh instead of recomputing them on every ray cast.
- `ray_triangle_batch` now chunks internally when `R*T > 10M` to keep peak
  memory below ~250 MB regardless of input size. Protects external callers
  from accidentally allocating multi-GB arrays on big meshes.

### Stats
- Standalone single-file went from 1445 to 1353 lines (92 lines of
  dead/duplicate code removed).
- 51 tests passing (20 intersection + 31 v0.2 integration).

## [0.2.0] — 2026-05-13

Triangle meshes and acceleration structures. Broadens scope from
"primitive scenes only" to "any 3D model."

### Added
- `Mesh` dataclass holding triangle vertices, faces, face normals, and an
  internal BVH built lazily on first ray cast.
- `ray_triangle_batch` — vectorized Möller-Trumbore intersection. Pure
  numpy via `np.cross` and `np.einsum`.
- `Scene` container holding primitives + meshes + cached top-level BVH.
  `cast_rays` accepts a `Scene` directly, or a bare list of primitives
  for backwards compatibility (auto-wraps if ≥ 8 primitives).
- `BVHNode` + `build_bvh` — two-level BVH (scene-level over items, plus
  per-mesh internal BVH over triangles). Lazy construction. Median-split
  on longest axis. `max_leaf=4` for primitives, `max_leaf=8` for meshes.
- `load_stl(path)` — binary and ASCII STL auto-detected via a "facet
  normal" landmark scan.
- `examples/triangle_mesh_demo.py` — icosphere mesh alongside analytic
  primitives, plus a BVH speedup benchmark.

### Fixed (during test-driven build)
- Zero-extent AABB rejection. Coplanar triangles have AABBs with zero
  extent in one axis, and the BVH slab test `t_far > t_near` falsely
  rejected tangent rays. Changed to `>=` in `_bvh_aabb_test_batch`.
- Binary STL unpack format/slice mismatch. The format string said `<12f`
  (12 floats) but only 9 vertex floats live in each triangle slot;
  format and slice now agree (`<9f` and `[off+12:off+48]`).

## [0.1.0] — 2026-05-13

First public release. Lens-symmetric pipeline; pure numpy + Pillow.

### Added
- Analytic intersection: box, cylinder, sphere (slab method, both-roots
  cylinder test with cap fallback, quadratic sphere).
- `Camera` and `Burst` dataclasses.
- Five lens types with forward ray generators: `pinhole`, `telephoto`,
  `fisheye` (equidistant), `orthographic`, `equirectangular`. Plus
  `cubemap_cameras()` helper for 6-face full-sphere coverage.
- Parallel `LENS_PROJECTORS` registry for inverse projection (world point
  → image pixel) — closes the symmetry so fusion onto any canonical
  lens type works.
- `fuse_bursts_attention` — multi-source evidence fusion with weights
  `view_align × depth_certainty × pilot_score`, tile-resolution
  accumulation, and `1 - exp(-Σw)` saturation. Returns color image plus
  per-pixel confidence heatmap (viridis).
- `pilot_and_prune` — adaptive view selection: fire low-sample pilot
  bursts from many candidates, keep the top-K by coverage × unique
  pieces.
- 20 known-answer intersection tests.

### Multi-round iteration history
The architecture was shaped by six rounds of build-and-critique
iteration with four AI models. Documented in `README.md` under
"How this was built."
