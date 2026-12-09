# pavukweb — the sphere gallery

One file (`index.html`), Three.js, no build step. Two stages:

- **Outer** — four glass spheres floating in a void, each a portfolio cluster
  (Music Videos, Photo/Editorial, Commercial, Archive, Zine). Click one, fly in.
- **Inside** — you're standing inside that sphere. Every project still/photo
  is a curved panel wrapped onto its inner surface. Drag to look around.

Everything below is *why* it's built this way, not what the code does —
read the code for that, it's commented at the "non-obvious" level, not the
tutorial level.

## The core idea: one continuous sphere, not a carousel

All panels across all clusters live on **one shared ring**, positioned on a
real sphere (yaw + latitude), not stacked on a single equatorial band. A
79-panel single ring was the original approach and it broke immediately for
the Zine cluster (61 stills) — jammed edge to edge, no room to breathe.

Panels are distributed across 7 latitude rows, equator-out, each row sized
roughly by `cos(lat)` (a row near a pole holds fewer panels than one at the
equator — same logic as lines of longitude converging). Poles stay bare:
that's deliberate, it reads as open sky through the wireframe cage, and
panel geometry gets ugly if you try to wrap it that tight anyway.

"Entering" a cluster just orients you to face that cluster's first panel.
You can keep scrolling past a cluster's boundary into the next one — it's
one continuous gallery, clusters are just neighborhoods in it.

## Navigation: a quaternion, not two Euler angles

First pass used two scalars — `nav.rot` (yaw) and `nav.pitch` (pitch) —
written straight to `ring.rotation.y` / `ring.rotation.x` every frame. Looked
fine near the equator. Once you'd dragged far enough to pitch away from it,
horizontal drags stopped tracking the cursor — classic gimbal symptom: two
stacked rotations don't commute, so "drag right" meant something different
depending on how far you'd already dragged up.

Fixed by replacing both scalars with one `THREE.Quaternion` (`navQ`). Each
drag rotates it around whichever axis is perpendicular to the drag vector,
applied in world space regardless of current orientation (classic virtual
trackball). Drag right, the surface under your cursor goes right — always,
no matter how you're oriented. Momentum (`navV`, an angular velocity vector)
and the "snap to the centered panel when you stop" behavior are both
quaternion slerps now, for the same reason.

Each panel has one fixed fact about it: `userData.dir0`, its unit direction
on the sphere. Distance-from-center (what decides which panel is "active"
and how zoomed-in anything looks) is a real geodesic angle —
`dir0.applyQuaternion(navQ).angleTo(FORWARD)` — not a flattened yaw/lat
sum. The flattened version was the reason vertical drags used to not zoom
the hero in properly: a sparse polar row could sit 20°+ off in yaw from
dead-ahead, and a naive "yaw distance + lat distance" never collapsed to
zero there.

## Hero / focus curves

Two separate smoothstep falloffs off the same angular distance:

- `vis` (wide curve, `L.fVis`) — how lit a panel is. Generous reach, so the
  periphery is visibly part of the same space.
- `hero` (tight curve, `L.fHero`) — how big/close it is. Narrow, so only
  the thing you're actually centered on inflates.

Different curves because one shared curve either grows the neighbours into
the hero's size (if wide) or buries the whole periphery in black (if
narrow). The hero panel is pulled toward camera (`HERO_PULL`) and solved to
fill ~86% of a landscape frame / ~97% of a portrait one — it should read as
the thing you're looking at, not a tile among equals.

## Panels are curved, not flat

Each panel's vertex shader places its corners by `(yaw, lat, angular half
size)`, not by a position/rotation matrix — so a panel off to the side
genuinely curves away from you along the sphere's own surface, instead of
being a flat rectangle rotated to face you. That curvature is the entire
reason the inside reads as "a sphere you're standing inside" instead of "a
grid wrapped onto a ball."

## Glass shell

A second sphere, slightly larger than the panel ring, back-face only,
additive blend, one draw call. Fresnel-driven: invisible dead ahead,
visible at the grazing edges of your vision — a seam grid in both yaw and
latitude (the mullions between panels), plus a specular glint that only
lights up where a seam already is (`reflect(-view, normal)` dotted against
a fixed fake light direction, masked by the seam term). Glint-everywhere
reads as haze; glint-at-the-joints reads as polished glass.

## Per-cluster tuning lives in data, not code

`CLUSTERS[]` holds three config blocks per sphere — `mat` (outer sphere
shader: grain, scanlines, grid, clarity…), `panel` (per-panel glitch:
chroma split, tracking band, clarity/bloom), `glass` (seam/streak/fresnel
amount). Same shaders for every cluster, branched entirely by uniforms —
one shader compile instead of five, and it's what lets the clusters read as
different "tapes" without different code paths. There's a live tuner built
in (small `?`-triggered panel) for dialing these per sphere without
touching the file.

## Performance notes, for whoever's editing this next

- Everything placement-related (`SKY` layout, each panel's `dir0`) is
  computed **once** at load. The only per-frame cost is a quaternion
  rotation and a dot product per panel (~79 of them) — negligible, nowhere
  near the cost of a single texture sample.
- Scratch `Vector3`/`Quaternion` objects (`_q`, `_v`, `_euler`) are
  module-level and reused every frame — don't add `new THREE.Vector3()`
  inside `tick()` or a per-panel loop, it'll GC-thrash for no reason.
  Same goes for any new per-frame math you add here.
- `frustumCulled = false` on panels/glass is intentional — the geometry's
  position is written entirely in the vertex shader, so three.js's
  bounding-sphere test has nothing real to check. The manual angle-based
  cull in `tick()` (`ang < 1.7`) replaces it, and it's cheaper.
- The outer-stage sphere shaders and the inner-stage panel/glass shaders
  are each one compiled program shared across every instance, branched by
  per-instance uniforms. If you're tempted to give one cluster a truly
  different look (not just different numbers), that's a new shader
  variant, not a tweaked uniform — know that it's a second compile before
  you reach for it.

## Working on this

The `studio.md` agent in this repo is the one both of us should be running
when we touch this file — it's the "say the taste call out loud, run it
before claiming it works, personal-project energy" agent, not a generic
coding assistant. Point your tool at it instead of starting from scratch.
