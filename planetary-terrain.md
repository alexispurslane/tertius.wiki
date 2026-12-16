# Planetary terrain: cooked cube-sphere quadtrees from surface to orbit

This page records the settled design for planetary terrain in Tertius, chosen on 2026-12-16. It covers the offline cook, the shared height sampler, surface placement, physics collision streaming, close-up 3D rendering, and the orbital sphere transition. Related design pages are [[Asset pipeline|asset-pipeline]], [[The atmosphere: a painted sky, haze and a sun tint per planet|atmosphere]], and [[Numeric frames|numeric-frames]]. It also builds on [[Complete ghosts between semantic frames|complete-ghosts]] and [[Queries and sensors|queries-and-sensors]]. [ARCHITECTURE.md](https://github.com/alexispurslane/tertius/blob/main/ARCHITECTURE.md) becomes the binding description once the code lands.

## Goal

A planet wraps an externally modeled terrain map onto a planet-sized sphere and acts as one continuous body from ground level to deep space:

- Up close, characters walk on curved terrain, ships land with child ghosts under their hatches, and pads sit at exact surface elevations and angles.
- Distant groups of physics bodies on opposite hemispheres simulate at the same time with full collision detail. They keep that detail while the camera watches another hemisphere or orbits far above the planet.
- Once camera altitude rises well above the planet's tallest peaks, the renderer removes all 3D terrain geometry. It draws a smooth sphere with albedo, roughness, and a terrain-derived normal map.
- As the camera moves farther away, those orbital texture and normal maps step down through discrete resolution tiers and free unused high-resolution VRAM.

## Settled rules (User, 2026-12-16)

1. Sphere mapping and cooked archive: an offline cooker resamples external terrain maps into one sparse 6-face tangent-warped cube-sphere archive (`.terrain`). Accepted inputs are equirectangular maps, 6-face cube maps, and regional high-resolution stamps. Each cooked tile holds a pre-filtered height grid plus BC7 albedo, BC7 metallic-roughness, and BC5 terrain-derived normal maps.
2. Close-up 3D mesh and ray scene: the renderer walks a camera-driven quadtree of double-anchored spherical patches into a pooled vertex buffer. Stitched index buffers close all LOD borders. `RayScenePass` caches one static bottom-level acceleration structure (BLAS) per active near patch.
3. Physics collision ownership: the simulation streams hidden internal static entities that carry ordinary `MeshShapeDesc` patches at the sync point. This path uses Jolt child ghosts, numeric frames, internal edge removal, and contact events without edits to `JoltPhysicsBackend`.
4. Distant physics at the same time: the physics collider tree and the visual render tree are separate readers of the same cooked tile pyramid. The physics tree reads only non-static bodies, child-frame bubbles, and physics queries. It never reads `World.Camera`. Active leaf colliders stay live even after the visual 3D mesh turns off in orbit. Empty regions spawn zero collider bodies so giant static bounding spheres never capture orbiting ships in `NumericFrameRules`.
5. Far-altitude switch and resolution steps: across an altitude band scaled to the planet's tallest peak (`4 * h_max` to `8 * h_max`, with hysteresis), 3D radial displacement morphs to `0`. Surface normals blend into the baked macro BC5 normal map over the same band. Above `A_far`, all 3D visual patches unload. The 6 smooth cube faces then stream discrete orbital texture and normal-map tiers in VRAM as projected screen diameter shrinks.
6. Close-up detail beyond global map texels: external maps only, with zero procedural height noise. Smooth interpolation of the global map combines with optional high-resolution regional external stamps cooked into deeper sparse quadtree subtrees. Tiled visual micro-detail maps add short-range surface grain with no collision offset.
7. Distant mountain sun shadows: keep `SunShadowPass`'s 2 km ray reach for this first epic. Track mountain sun shadows beyond 2 km as a separate follow-up.
8. Rollout order: build and test the system on a dedicated high-relief test planet first, with an external global heightmap and a regional landing-site stamp. Upgrade Earth in `earth-system` and `demo-surface` as the final step of the epic.

## Terms

| Term | Quantity, units, and frame of reference |
|---|---|
| Planet turning frame | The semantic frame centered on the planet that turns with its ground (such as `earth-surface`). All terrain directions, anchors, and poses use this frame's axes. |
| Mean sphere radius `R` | Distance in m from the planet turning frame origin to the zero-elevation datum sphere (`double`). |
| Terrain elevation `h(d)` | Signed radial height in m above or below `R` along unit direction `d` in the planet turning frame, bounded in `[h_min, h_max]`. |
| Surface point `p(d)` | Exact 3D point `(R + h(d)) * d` in m in the planet turning frame (`Double3`). |
| Cube face `f` | One of six square faces (`0..5`, ordered `+X, -X, +Y, -Y, +Z, -Z`) of the cube inscribed in the unit sphere. |
| Tangent-warped coordinates `(u, v)` | Normalized coordinates in `[0, 1]^2` on face `f`, mapped through `tan((2u - 1) * pi / 4)` before sphere normalization to keep texel areas uniform. |
| Tile key `(f, L, x, y)` | Unique quadtree address: cube face `f` in `0..5`, level `L` from `0` (whole face) to `maxLevel`, and grid indices `x, y` in `0..(2^L - 1)`. |
| Tile elevation bounds `[tile_h_min, tile_h_max]` | Exact minimum and maximum terrain elevation in m across the cooked subtree rooted at `(f, L, x, y)`. |
| Geometric error `e_geom` | Maximum vertical distance in m between a parent tile's coarse triangulated surface and all descendant samples in its subtree (`0` at cooked leaves). |
| Local patch anchor `c` | A `Double3` reference point on the tile surface in the planet turning frame. Each tile stores `float3` vertices relative to `c` so vertex steps stay sub-millimeter. |
| Camera altitude `a` | Distance in m from the mean sphere radius `R` to the eye, `|eye| - R`, in the planet turning frame. |
| Morph band `[A_fade, A_far]` | Altitude range in m where 3D radial displacement scales from `1` to `0` while shading shifts to the baked orbital normal map. |
| Orbital resolution tier | One discrete pre-cooked power-of-two resolution of the 6 cube faces (`2048, 1024, 512, 256` texels per face) streamed into VRAM by projected diameter in pixels. |
| Regional stamp | An optional high-resolution external height, albedo, and roughness map over a bounded region, feathered into the global map at cook time as deeper sparse leaves. |

## Systems model

One cooked pyramid feeds three runtime flows: deterministic surface placement, camera-independent physics colliders, and camera-driven visual rendering.

```mermaid
flowchart TD
    Ext["External maps (global + optional regional stamps)"] --> Cook["Offline terrain cook (tools/)"]
    Cook --> Archive["Baked sparse .terrain archive (6 cube faces, N x N heights, BC7 + BC5)"]
    Archive --> Sampler["TerrainSampler (Tertius.Core): p(d) = (R + h(d)) * d"]

    Sampler --> Pos["Surface placement API (SurfacePose, ToGeodetic)"]
    Sampler --> PhysTree["Physics collider tree (Tertius.Simulation, body and bubble driven)"]
    Sampler --> VisTree["Visual render tree (Tertius.Rendering, camera driven)"]

    PhysTree --> Colliders["Hidden static MeshShapeDesc leaf entities (no RenderData)"]
    PhysTree --> Query["PhysicsQueryRunner long-range ray/shape fallback"]

    VisTree --> Near3D["a < A_far: pooled 3D patches + stitched indices + static BLASes"]
    VisTree --> FarOrb["a >= A_far: 6 smooth cube faces + VRAM-streamed orbital tiers"]
    Near3D -->|"morph band [A_fade, A_far]"| FarOrb
```

Each module keeps clear ownership boundaries that match `ARCHITECTURE.md`:

| Box | Module | Stock or decision owned |
|---|---|---|
| Offline terrain cooker | `tools/` | Resamples external maps and regional stamps into one sparse `.terrain` archive, computes subtree bounds and `e_geom`, and encodes BC7 and BC5 textures. |
| Terrain math and sampler | `Tertius.Core` | Cube-sphere projection, tile keys, shared triangulation rule, exact `TerrainSampler`, `SurfacePose`, and `ToGeodetic`. |
| Terrain archive reader | `Tertius.Assets` | Opens `.terrain` archives, validates headers and tile indices, streams height tiles on demand, and decodes DDS textures through `CookedTexture`. |
| Physics collider streamer | `Tertius.Simulation` | Tracks terrain-bearing frames, sweeps non-static bodies and child bubbles against `[tile_h_min, tile_h_max]`, manages hidden static leaf entities, and resolves long-range terrain queries. |
| Visual terrain renderer | `Tertius.Rendering` | Runs the camera-driven visual quadtree, `TerrainGeometryPool`, stitched index buffers, static patch BLASes in `RayScenePass`, morph transition, and streamed orbital textures in `TextureStore`. |
| Jolt backend | `Tertius.Physics` | Holds no terrain code. Simulates the streamed static `MeshShapeDesc` leaf bodies through existing static body, ghost, internal edge removal, and numeric-frame paths. |

### Core invariants

1. Single height authority: `SurfacePose`, Jolt leaf `MeshShapeDesc` builders, visual leaf mesh builders, and offline normal baking all read the same tile heights and triangulation rule.
2. Bit-exact borders: adjacent tiles at the same level store the exact same IEEE-754 `float32` height bits along shared edges, cube-face seams included. Adjacent patches never crack or step vertically.
3. Camera independence in simulation: `World.Tick` reads nothing from `World.Camera`. Camera cuts, hemisphere jumps, or climbs to orbit leave `EntityTable`, active collider leaves, `PhysicsStepContext`, and `WorldHash` bit-for-bit unchanged.
4. Zero empty-region static anchors: the simulation spawns static `MeshShapeDesc` entities only at leaf tiles within swept reach of a live non-static body or child-frame bubble. Empty continents hold zero Jolt bodies, so large static bounding spheres never pull orbiting ships into `NumericFrameRules` anchors.
5. Exact leaf match: when a visual leaf tile `(f, leafLevel, x, y)` and a physics collider leaf tile `(f, leafLevel, x, y)` are both active, they match bit for bit. Both use the same `Double3` local patch anchor, the same height samples, and the same quad diagonal split.

## Cube-sphere parameterization and vertex math

A UV sphere pinches meridians to zero width at the poles, where `demo-surface` sits. A tangent-warped 6-face cube-sphere removes pole singularities and limits area distortion to about 1.08x across the sphere.

### Face bases

Each face `f` defines an orthonormal right-handed basis `(right, up, normal)` in planet turning frame axes. Triangles wound along `(u, v)` increasing along `(right, up)` face outward counterclockwise:

| Face `f` | Name | `normal` | `right` (`+u`) | `up` (`+v`) |
|---|---|---|---|---|
| 0 | `+X` | `(+1, 0, 0)` | `(0, 0, -1)` | `(0, +1, 0)` |
| 1 | `-X` | `(-1, 0, 0)` | `(0, 0, +1)` | `(0, +1, 0)` |
| 2 | `+Y` | `(0, +1, 0)` | `(+1, 0, 0)` | `(0, 0, -1)` |
| 3 | `-Y` | `(0, -1, 0)` | `(+1, 0, 0)` | `(0, 0, +1)` |
| 4 | `+Z` | `(0, 0, +1)` | `(+1, 0, 0)` | `(0, +1, 0)` |
| 5 | `-Z` | `(0, 0, -1)` | `(-1, 0, 0)` | `(0, +1, 0)` |

### Forward and inverse sphere mapping

All coordinate math runs in `double`:

```csharp
double s = Math.Tan((2.0 * u - 1.0) * (Math.PI * 0.25));
double t = Math.Tan((2.0 * v - 1.0) * (Math.PI * 0.25));
Double3 d = (face.Normal + face.Right * s + face.Up * t).Normalized();
```

where

- `u`, `v` = face coordinates in `[0, 1]` for face `f`.
- `s`, `t` = tangent-warped cube coordinates in `[-1, +1]`.
- `face.Normal`, `face.Right`, `face.Up` = the unit basis vectors of face `f` in the planet turning frame.
- `d` = the unit direction on the sphere in the planet turning frame.

The inverse map `UnitDirectionToFaceUV(Double3 d)` chooses the dominant axis of `d` with deterministic tie-breaking by lowest face index. It divides the two minor components by the dominant component's magnitude to recover `(s, t)`. Then it maps back through `u = 0.5 + (2.0 / Math.PI) * Math.Atan(s)` and `v = 0.5 + (2.0 / Math.PI) * Math.Atan(t)`.

### Tile vertex layout, local anchor, and triangulation

Every tile `(f, L, x, y)` covers face coordinates:

- `u` from `x / 2^L` to `(x + 1) / 2^L`
- `v` from `y / 2^L` to `(y + 1) / 2^L`

Each tile holds an `N x N` height grid with `N = 65` (`64 x 64` quads per tile, 1 shared border sample on each edge). The tile's local patch anchor `c` sits at the tile midpoint:

```csharp
Double3 dCenter = FaceUVToDirection(f, (x + 0.5) / (1 << L), (y + 0.5) / (1 << L));
Double3 anchor = dCenter * (radius + 0.5 * (tileMinH + tileMaxH));
```

where

- `dCenter` = the unit direction of the tile's midpoint in the planet turning frame.
- `radius` = the planet's mean sphere radius `R`, in m.
- `tileMinH`, `tileMaxH` = the tile's cooked `[tile_h_min, tile_h_max]` elevation bounds, in m.
- `anchor` = the `Double3` local patch anchor `c` in the planet turning frame.

For each grid sample `(i, j)` in `0..64` with cooked elevation `h` (in m):

```csharp
Double3 worldPoint = d * (radius + h);
Vector3 localPosition = (worldPoint - anchor).ToVector3();
```

At Earth's radius (`6,371 km`), a level-14 leaf tile spans about `610 m` across. There `|localPosition| <= 432 m` and float32 precision stays at `0.03 mm`, compared to `0.5 m` in planet-centered float32. Every quad `(i, j)` splits along the fixed diagonal `(i, j) -> (i + 1, j + 1)` in both physics and visuals. Every barycentric query in `TerrainSampler` thus hits the exact triangle plane in Jolt and Vulkan.

## Cooked terrain archive and offline cook

An offline Python tool under `tools/` cooks external source files into one self-contained `.terrain` archive. It shares the BC7 and BC5 encoder pipeline in `tools/blue-danube-assets/textures.py`.

### Source manifest

Content authors give a JSON sidecar that names the external maps:

```json
{
  "radius": 6371000.0,
  "global": {
    "projection": "equirectangular",
    "height": "earth_etopo1.png",
    "metersPerUnit": 1.0,
    "offsetMeters": -11000.0,
    "albedo": "earth_albedo.png",
    "roughness": "earth_roughness.png",
    "targetLevel": 6
  },
  "stamps": [
    {
      "name": "north-pole-pad-region",
      "centerLatDeg": 90.0,
      "centerLonDeg": 0.0,
      "extentMeters": [8192.0, 8192.0],
      "featherMeters": 512.0,
      "height": "pad_site_height.exr",
      "albedo": "pad_site_albedo.png",
      "roughness": "pad_site_roughness.png",
      "targetLevel": 13
    }
  ],
  "microDetail": {
    "albedo": "regolith_detail_albedo.dds",
    "normal": "regolith_detail_normal.dds",
    "roughness": "regolith_detail_roughness.dds",
    "tileMeters": 8.0,
    "fadeStartMeters": 60.0,
    "fadeEndMeters": 240.0
  }
}
```

where

- `radius` = the mean sphere radius `R`, in m.
- `global` = the planet-wide external heightmap (`16-bit PNG`, `float32 EXR`, or 6-face cubemap), its height scale (`heightMeters = raw * metersPerUnit + offsetMeters`), albedo and roughness maps, and the global leaf level `targetLevel` that matches the native texel spacing.
- `stamps` = optional list of high-resolution external regional maps stamped onto surface sites and feathered over `featherMeters` with a C1 smoothstep blend. The cooker builds deeper quadtree nodes only for tiles that intersect a stamp footprint.
- `microDetail` = optional tiled surface textures blended at short camera range for visual grain only, with zero collision offset.

### Bottom-up pyramid baking

Offline bottom-up height baking stops narrow ridges from popping in and out as coarse grid vertices move past them. The cook runs in four deterministic stages:

1. Leaf sampling: sample each cooked leaf tile `(f, leafLevel, x, y)` onto its `65 x 65` tangent-warped grid in doubles with bicubic filtering of the global source map and any feathered regional stamp. Store heights directly in IEEE-754 `float32` meters so sea-level slopes hold micrometer precision and 30 km mountains hold millimeter precision.
2. Canonical border unification: on every shared edge between two tiles at the same level, copy the canonical tile's exact `float32` border bits onto its neighbor. This rule covers all 12 cube-face edges and 8 cube corners so shared borders hold the same bits everywhere on the sphere.
3. Bottom-up parent downsampling: for each level `L` from `maxLevel - 1` down to `0`, build every parent tile `(f, L, x, y)` from its four children `(f, L + 1, 2x..2x+1, 2y..2y+1)`:
   - Interior samples apply a symmetric low-pass filter to the child samples to suppress ridge aliasing.
   - Edge and corner samples take exact canonical boundary heights so parent-to-child stitching keeps border agreement.
   - `tile_h_min` and `tile_h_max` take the exact min and max across all four children.
   - `e_geom` stores the maximum radial difference in m between the parent's `65 x 65` triangulated surface and all child samples, plus the largest child `e_geom`. As a result, parent error is monotonic and never smaller than child error.
4. Material and normal-map baking:
   - Compute physical tangent-space normals directly from the finest cooked heightfield slopes in spherical meters. Read a 1-texel cross-face halo so cube edges show zero normal seams.
   - Downsample albedo in linear light, roughness linearly, and normals to the unit mean vector (the rule of `textures.py`). Encode each tile's maps to BC7 sRGB (albedo), BC7 UNORM (metallic-roughness), and BC5 UNORM (normal).
   - Emit the top orbital face tiers (`2048, 1024, 512, 256` per face) for the 6 root cube faces in the same BC7 and BC5 DDS format.

### Archive binary layout

The `.terrain` file is a flat random-access binary archive. The runtime seeks straight to needed tiles without loading the whole planet into RAM:

| Section | Contents |
|---|---|
| Header | Magic, format version, content SHA-256 digest, `R`, global `[h_min, h_max]`, `maxLevel`, tile grid size `N` (`65`), orbital tier count, and byte offsets to every directory table. |
| Quadtree node table | Compact dense array of all sparse nodes: `TileKey`, child indices (`-1` for a cooked leaf), `tile_h_min`, `tile_h_max`, `e_geom`, and payload byte offsets and lengths. Loaded once on open (about 40 bytes per node, so 100,000 sparse tiles take 4 MB). |
| Orbital tier table | For each orbital tier and each of the 6 faces: resolution, DDS byte offset, and byte length for albedo, roughness, and normal maps. |
| Tile payload blocks | Per-tile deflate-compressed `65 x 65` `float32` height grid (about 4 to 6 KB each) and cooked BC7 and BC5 DDS tile textures. |

## Surface placement and height sampling (`Tertius.Core`)

`Tertius.Core` owns the pure terrain math and query interface. Scenes, components, simulation collision streaming, and tests all call the same surface rules without referencing `Tertius.Assets` or `Tertius.Rendering`.

```csharp
public readonly record struct TerrainSample(double Elevation, Double3 Normal, byte LeafLevel);

public readonly record struct GeodeticCoord(
    double LatitudeRad,
    double LongitudeRad,
    double AltitudeAboveMeanRadius,
    double AltitudeAboveTerrain
);

public interface ITerrainSampler
{
    double Radius { get; }
    double MinElevation { get; }
    double MaxElevation { get; }

    TerrainSample Sample(Double3 unitDirection);
    Double3 SurfacePoint(Double3 unitDirection, double heightAboveTerrain = 0);
    DPose SurfacePose(
        double latitudeRad,
        double longitudeRad,
        double headingRad = 0,
        double heightAboveTerrain = 0,
        bool alignToSlope = false
    );
    GeodeticCoord ToGeodetic(Double3 positionInPlanetFrame);
}
```

where

- `Sample(unitDirection)` = locates the finest cooked leaf tile `(f, leafLevel, x, y)` that holds `unitDirection`. It evaluates the exact quad triangle with diagonal `(i, j) -> (i + 1, j + 1)` and returns the triangle elevation in m and triangle normal in the planet turning frame.
- `SurfacePoint(...)` = returns `(Radius + sample.Elevation + heightAboveTerrain) * unitDirection` in m.
- `SurfacePose(...)` = places an object at `(latitudeRad, longitudeRad)` at exact leaf-triangle elevation plus `heightAboveTerrain` (in m). Its `+Y` axis points along radial up (`unitDirection`) when `alignToSlope` is false, or along the terrain normal when `alignToSlope` is true. Its `-Z` axis points along `headingRad` clockwise from local north. At the north pole (`+Y`), `headingRad = 0` aligns `-Z` with planet `-Z` so `demo-surface` keeps its existing pad axes.
- `ToGeodetic(...)` = converts any `Double3` in the planet turning frame into latitude and longitude (in rad), altitude above `R` (in m), and height above the terrain triangle below it (in m).

Because `Sample` evaluates the exact leaf triangle plane, an entity spawned through `SurfacePose(..., heightAboveTerrain: 0)` sits flush on the Jolt collision mesh with zero gap or sink.

## Physics collision streaming (`Tertius.Simulation`)

The simulation owns terrain collision through ordinary static `MeshShapeDesc` entities. `JoltPhysicsBackend` needs zero terrain code.

### Attachment to a planet frame

A planet's turning semantic frame carries an optional `ITerrainCollisionSource` registered on `World` for that `FrameHandle`, beside the frame's `GravityField` and `MediumField`. No camera or render handle touches this store.

### Deterministic sync-point streaming

One choke-point method, `TerrainCollisionManager.Update`, runs deterministically in the sync point before `FrameTree.UpdateNumericFrames` and before the physics change batch reaches Jolt.

1. Gather attractors in the planet turning frame, in entity slot order:
   - Every live non-static body (dynamic rigid body, kinematic body, or character) in that frame or in any numeric frame below it.
   - Every semantic child frame whose parent is the planet turning frame (such as a landed shuttle whose bubble overlaps the ground).
2. Compute each attractor's swept bounding sphere in the planet turning frame:
   - For a body: center `p + 0.5 * v * T` and radius `boundingRadius + 0.5 * |v| * T + Margin`, with lookahead `T = 2.0 s` (the 2-second merge lookahead of `NumericFrameRules`) and `Margin = 16.0 m`.
   - For a child frame bubble: center at the frame origin and radius `maxBubbleRadius + contentExcess + 0.5 * |v| * T + Margin`.
   - Fast radial reject: skip any attractor whose sphere lies outside `[R + h_min, R + h_max]`. One length comparison skips every orbiting ship at 400 km altitude.
3. Traverse the cooked node table in RAM in deterministic `(f, L, x, y)` order for each remaining attractor. Skip any node whose tight spherical wedge over `[R + tile_h_min, R + tile_h_max]` misses the swept sphere. Mark every reached cooked leaf tile `(f, leafLevel, x, y)` as required at the current tick.
4. Spawn missing required leaves in sorted `TileKey` order:
   - Build the exact `MeshShapeDesc` from the tile's `65 x 65` height grid relative to its `Double3` local patch anchor `c`.
   - Spawn an internal static entity (`EntityFlags.Internal`, `BodyMotion.Static`, `CollisionGroups = Solid`, `Render = null`) at `DPose(c, DQuaternion.Identity)`.
   - Cache built `MeshShapeDesc` objects in a bounded LRU keyed by `TileKey` so brief border hops reuse the native Jolt `MeshShape` reference.
5. Evict idle leaves deterministically:
   - Queue any active leaf for destruction in sorted `TileKey` order after it stays unrequired for `CooldownTicks` whole ticks (`TickRate` ticks = `1.0 s`, the split-clock duration of `NumericFrameRules`).
   - A sleeping dynamic body is still a live non-static body in step 1, so its leaf stays required while the body rests there. A resting group on the far side of the planet never loses its ground and never wakes unexpectedly.

### Interaction with existing Tertius physics

- Landed ship child ghosts: each active terrain leaf is a static plain body in `earth-surface`. Jolt's ghost pass (`ARCHITECTURE.md`, "Ghosts") places static child ghosts of the 1 to 4 leaves under a landed shuttle's bubble into the shuttle's physics system. Characters walk out the hatch straight onto curved planetary terrain with zero new ghost code.
- Numeric frames and super-Earths: empty continents hold zero static entities, so orbiting ships never link to giant static anchors. On a giant planet (`R >= 2^23 m`), distant surface groups form independent `Resting` numeric frames around their own local leaf patches.
- Internal entity hygiene: `EntityFlags.Internal` hides terrain collider entities from gameplay `EntityQuery` results and default state dumps. `Collision` events and `RayCast` hits report the planet frame's owner entity as the hit target so gameplay scripts see the planet rather than an internal tile handle.
- Long-range physics queries: in step 9 of the sync point, `PhysicsQueryRunner` runs normal Jolt queries first. It then tests the query ray or shape against the cooked `[tile_h_min, tile_h_max]` pyramid of any terrain-bearing frame along the path. For any intersected leaf without an active Jolt body, the runner intersects its exact leaf triangles directly and keeps the closer hit. A ray cast from 50 km up aimed at an empty mountain ridge hits the exact ridge without spawning collider bodies.

## Visual quadtree, morph transition, and orbital sphere (`Tertius.Rendering`)

All visual terrain LOD lives inside `Tertius.Rendering` as view state. `RenderSnapshot` carries a `List<RenderTerrain>` built in step 11 beside `RenderAtmosphere` and `Instances`:

```csharp
public readonly record struct RenderTerrain(
    TerrainId Terrain,
    long FrameId,
    Double3 CenterInHome,
    Double3 PreviousCenterInHome,
    DQuaternion Rotation,
    DQuaternion PreviousRotation,
    ushort ChainDepth,
    RenderFlags Flags
);
```

where

- `Terrain` = handle registered on `IRenderResources` for the loaded `.terrain` visual asset.
- `FrameId` = the planet turning frame's id, which ties temporal state across ticks.
- `CenterInHome`, `PreviousCenterInHome` = the planet turning frame origin in the camera's physics home, in m (`Double3`), for double-precision interpolation.
- `Rotation`, `PreviousRotation` = the planet turning frame axes in the camera's frame axes (`DQuaternion`).
- `ChainDepth` = environment map depth of the planet turning frame.
- `Flags` = always includes `RenderFlags.Visible | RenderFlags.Celestial | RenderFlags.NoImpostor` (plus `RenderFlags.CastsShadow` when it casts shadows).

### Altitude states and hysteresis

For each `RenderTerrain`, the renderer computes interpolated camera altitude `a = |eyeInPlanet| - R` in doubles. Two thresholds derive directly from the planet's cooked maximum peak height `h_max`, floored by `MinPeakScale = 500 m` so flat moons still keep a clean transition band:

```
H_ref  = max(h_max, 500 m)
A_fade = 4 * H_ref
A_far  = 8 * H_ref
```

A `±2%` hysteresis band around `A_far` stops single-frame mode flaps when a craft hovers right at `A_far`:

| Camera altitude `a` | Visual mode | Displacement factor `m` | 3D patches and terrain BLASes |
|---|---|---|---|
| `a < A_fade` | Full 3D terrain | `1.0` | Active quadtree patches + near static BLASes |
| `A_fade <= a < A_far` | Morph band | `smoothstep(A_far, A_fade, a)` | Coarse patches flatten toward `R` while normals blend to macro BC5 |
| `a >= A_far` | Far orbital sphere | `0.0` | Unloaded completely (0 patches, 0 terrain BLASes), 6 smooth cube faces active |

On Earth (`h_max = 8,849 m`), `A_fade = 35.4 km` and `A_far = 70.8 km`. On Mars (`h_max = 21,900 m`), `A_fade = 87.6 km` and `A_far = 175.2 km`. Orbital stations such as Blue Danube's 400 km station sit in far orbital mode with zero 3D terrain cost, while ground and climb scenes fly through real 3D relief.

### Close-up 3D quadtree and pooled geometry

While `a < A_far`, `TerrainRenderer` traverses the cooked node table from the 6 root faces:

1. Visibility cull: test each node's tight spherical-wedge bounding volume over `[R + tile_h_min, R + tile_h_max]` against the view frustum and the planet's horizon cone. The horizon test uses `R + tile_h_max` conservatively so tall peaks over the horizon never cull early.
2. Split test: compute projected screen-space error `e_px = (e_geom / distToBounds) * (renderHeight / (2 * tan(fovY / 2)))`. Split any non-leaf node where `e_px > 1.0 px`, and split neighbors as needed for 2:1 balance so adjacent drawn patches differ by at most 1 level.
3. Pooled vertex slots (`TerrainGeometryPool`): terrain patches allocate fixed-size vertex slots (`65 x 65 = 4,225` vertices, about 203 KB per slot at 48 bytes per vertex) from one pooled GPU vertex buffer with a deferred free list. `DeferredReleases` waits `FramesInFlight` frames before a slot returns to the free list. A steady view uploads zero vertices per frame. Typical ground-to-horizon views hold 150 to 300 active patches (30 to 60 MB).
4. Crack-free stitched index buffers: 16 immutable shared index buffers cover all 4-bit combinations of tile edges that meet a coarser neighbor at level `L - 1`. Each buffer collapses odd boundary vertices onto the coarser edge. Zero cracks open at LOD seams, and no hidden skirt triangles pollute shadows or ray queries.
5. Double-precision transforms and exact motion vectors: each patch builds its `GpuInstance` translation in doubles from `CenterInHome` and its local patch anchor `c`, then narrows to `float3`. Its previous-frame row transforms the same anchor through `PreviousCenterInHome` and `PreviousRotation`. Fixed planet-space vertices give FSR 3.1 and temporal screen probes exact zero-drift motion vectors.
6. Depth ranges: each patch enters Near (`5 cm` to `2 km`), Middle (`2 km` to `2,000 km`), or both when it crosses `2 km`, through Tertius's existing depth-range batching.
7. Ray scene integration (`RayScenePass`): patches whose bounding spheres come within `2 km` of the eye build cached static BLASes keyed by `(TerrainId, TileKey)`. Those BLASes serve sun ray shadows, local ray shadows, screen probes, and glossy reflections. Evicted patches retire their BLASes through `DeferredReleases`.
8. Close-up surface grain: when a planet defines `microDetail`, the fragment stage blends tiled world-space micro-albedo, micro-roughness, and RNM-blended micro-normal maps across `[fadeStartMeters, fadeEndMeters]`. Ground surfaces stay crisp at eye height without invented collision bumps.

### Smooth morph transition

Across `[A_fade, A_far]`, each terrain vertex carries its displaced position `p_3d = (R + h) * d - c` and its reference sphere offset `p_sphere = R * d - c`. The vertex stage blends the two by `m`:

```glsl
vec3 morphedLocal = mix(sphereLocalPosition, displacedLocalPosition, morphFactor);
```

where

- `sphereLocalPosition` = `(R * d - c)` in m, the vertex projected onto the smooth reference sphere relative to local patch anchor `c`.
- `displacedLocalPosition` = `((R + h) * d - c)` in m, the full 3D terrain vertex relative to `c`.
- `morphFactor` = `m`, which falls smoothly from `1.0` at `A_fade` to `0.0` at `A_far`.

In the fragment stage, each tile's pre-baked BC5 normal map holds the full high-resolution slope shading relative to the sphere tangent frame. As `m` falls from `1` to `0`, vertex slope fades out while the BC5 normal map carries all topographic shading. Mountain lighting stays continuous as the mesh flattens into the orbital sphere.

### Stepped orbital sphere and VRAM-streamed texture tiers

Once `a >= A_far`, the renderer releases all 3D patch pool slots and terrain BLASes. It then draws the 6 smooth cube-sphere root faces (`64 x 64` quads per face, `49,152` triangles total, zero pole pinch) in the Middle and Far depth ranges.

The active orbital resolution tier follows the planet's projected diameter `D_px` on screen, with `±10%` hysteresis between steps:

| Projected planet diameter `D_px` | Active resolution per cube face | Equivalent global width | Approximate VRAM (6 faces, BC7+BC7+BC5) |
|---|---|---|---|
| `D_px > 1,024 px` | Tier 0 (`2048 x 2048`) | `8,192 x 4,096` | ~96 MB |
| `512 < D_px <= 1,024 px` | Tier 1 (`1024 x 1024`) | `4,096 x 2,048` | ~24 MB |
| `256 < D_px <= 512 px` | Tier 2 (`512 x 512`) | `2,048 x 1,024` | ~6 MB |
| `D_px <= 256 px` | Tier 3 (`256 x 256`) | `1,024 x 512` | ~1.5 MB |

To reclaim VRAM on step-down, `TextureStore` adds replaceable streamed texture slots through `DescriptorBindingSampledImageUpdateAfterBind`, which `VulkanDevice` already enables in Vulkan 1.2. On a tier change, the renderer stages the new tier's 6 face DDS maps from the `.terrain` archive into new `GpuImage` objects. It updates the 6 bindless slots on the next submission and retires the old `GpuImage` objects through `DeferredReleases` after `FramesInFlight` frames finish.

## Portable Vulkan

- The design needs no new Vulkan device features or extensions. `VulkanDevice.cs` already enables `DescriptorBindingSampledImageUpdateAfterBind`, `BufferDeviceAddress`, `TextureCompressionBC`, `MultiDrawIndirect`, and optional `VK_KHR_ray_query` and `VK_KHR_acceleration_structure`.
- All morph weights, horizon cosines, and tangent-frame normalizations guard their domains as `ARCHITECTURE.md`, "Portable Vulkan" specifies, so no NaN arises in shaders.
- On devices without hardware ray queries (such as `lavapipe`), close-up terrain draws through `ShadowPass` cascades and `GeometryPass` with `RayScenePass` off.

## Rollout phases and verification

1. Core cube-sphere math, `.terrain` archive format, offline cooker, and `TerrainSampler` placement API (`Tertius.Core`, `Tertius.Assets`, `tools/`).
   - Property tests check `FaceUVToDirection` and `UnitDirectionToFaceUV` round-trip precision across all 6 faces, edges, and corners.
   - Property tests check bit-exact shared border heights across cube seams, monotonic `[tile_h_min, tile_h_max]` and `e_geom` bounds, and exact height agreement between `TerrainSampler.Sample` and built leaf triangle planes.
2. Physics collider streaming and long-range queries (`Tertius.Simulation`) on a dedicated high-relief test planet with a regional landing-site stamp (`Tertius.Demo`).
   - BDD scenarios test characters walking on curved slopes, crates resting on hills, and landed ships receiving static child ghosts under their hatches.
   - BDD scenarios test full-precision collision on two opposite hemispheres at the same time while the camera orbits at `50,000 km`. They also test zero `WorldHash` drift under camera cuts and long-range `RayCast` hits over empty continents.
   - A stateful model checker tests collider spawn, cooldown eviction, internal entity hiding, and numeric-frame non-capture invariants under randomized body motion.
3. Visual quadtree, `TerrainGeometryPool`, stitched index buffers, `RayScenePass` static BLASes, and micro-detail (`Tertius.Rendering`).
   - Render and ray tests check zero cracks across all 16 stitched edge masks and exact leaf vertex agreement with physics meshes. They also test sun and local ray shadows on hills within `2 km`, diffuse screen-probe bounce off sunlit terrain, and retry safety on thrown frame recordings.
4. Smooth altitude-band morph, dynamic `TextureStore` tier streaming, and stepped orbital sphere (`Tertius.Rendering`).
   - Render and memory tests check smooth displacement fade across `[A_fade, A_far]` and zero 3D patches or terrain BLASes above `A_far`. They also check hysteresis stability at `A_far` and VRAM release on orbital tier step-down.
   - Headless film QA records a continuous ascent from ground level through the morph band out to `50,000 km` and inspects for pops, seams, and shimmer.
5. Earth unification (`Tertius.Demo`, `tools/blue-danube-assets/`): migrate Earth in `earth-system` and `demo-surface` onto the cooked `.terrain` pipeline. Remove `EarthMeshRadius = EarthRadius - 1` and the floating north-pole slab workaround, test all Blue Danube films and snapshot baselines, and update `ARCHITECTURE.md`.

## Known limits and deferred work

- Distant mountain sun shadows beyond `2 km`: `SunShadowPass` keeps its `2 km` ray reach in this epic. Sunlit valleys more than `2 km` from a blocking ridge wait for a follow-up ticket.
- Caves, overhangs, and terrain excavation: heightfields hold one radial height per direction. Tunnels, overhangs, and structures remain ordinary meshes or child frames placed on the terrain.
- Procedural micro-displacement: excluded by settled rule 6. Outside regional external stamps, close-up ground uses bicubic height interpolation plus tiled visual micro-detail maps.
- Ocean surface physics: water regions (`h = 0`) render with cooked ocean albedo and roughness. Buoyancy and wave meshes are separate future work.
