# Screen-probe continuity and corners

This document defines the unified two-level radiance cache upgrade for `ScreenProbePass` on top of `#345` (hash-grid rays by demand), `#377` (young-probe SH smoothing), `#401` (causal FSR reactivity), and `#403` (moved-hit diffuse impact).

## Overview

Tertius evaluates diffuse indirect light and rough reflections through a two-level radiance cache owned by `ScreenProbePass`:

- Level 1 is the screen-probe grid (`16 x 16` render-pixel tiles, 64 octahedral radiance cells per probe, projected to band 0 to 2 spherical harmonics).
- Level 2 is the world-space hash-grid cache (`probe_cache.glsl`), storing multi-bounce irradiance per quantized surface cell across power-of-two distance shells.

When a camera walks down a smooth hallway or looks across 90-degree corners, four discontinuities appear:

1. Walking across power-of-two distance shells (`CacheCellPerMeter = 1/16`) lands probe rays on unanchored cache cells that return `0.0` for one frame and then 1-sample noise, and adjacent cells jump with no spatial interpolation.
2. Screen probes trace fresh every frame and read last frame's ray-steering importance (`THE RAYS' SHARE`) at the same screen tile index rather than reprojecting with motion.
3. Each `16 x 16` tile holds at most one probe at a random jittered pixel, so a corner tile hops between wall and ceiling each frame while `probesKept` bilinearly mixes that random pixel's contact occlusion across corners without plane weights.
4. Once a pixel reaches `age >= 47`, zero spatial denoising runs even if temporal variance spikes during motion.

This design keeps `ScreenProbePass` as the single owner of both stocks, preserves `#379`'s retry-safe `Carried` frame state and deterministic GPU execution, runs on desktop Linux Vulkan (RADV, NVIDIA, ANV) and lavapipe with no new device features, and splits into four shippable outcomes inside the `8.6 ms` frame budget on `aleph`.

## Level 2 hash-grid continuity and coplanar pooling

Target issue: `#404` (Wave 1).

Three rules remove cold-shell drops, hard voxel seams, and far-wall drift without adding per-ray guard rays or temporal lag:

1. **Cascade parent fallback:** When `cachedIrradiance` in `probe_cache.glsl` looks up cell level `L` and finds it unanchored or younger than `CacheWarmSamples` (for example 4 samples), it still registers the claim or demand on level `L` while reading the warm irradiance from parent level `L + 1` (`2 * cellSize`, same `side`, `slot 0..1`) if anchored and visible through `cacheSees`. Walking across power-of-two distance shells never drops to `0.0`.
2. **Stochastic tangent-plane jitter:** Before calling `cacheKey`, a probe ray jitters its hit point along the hit surface's tangent plane by `±0.5 * cellSize` using the ray's deterministic per-frame hash (keeping the existing single `cacheSees` guard ray from the unjittered hit point to the chosen cell's anchor, so thin walls never leak). Across 64 rays, the `5 x 5` probe gather, and temporal blending, this yields continuous bilinear filtering across cells for zero extra guard rays.
3. **Coplanar neighbor pooling in `screen_probe_cache_reduce.comp`:** After reducing this frame's rays for an updating cell (or in a tiny follow-up read over active cells), pool the cell's irradiance with its same-level, same-side coplanar tangent neighbors (4 or 8 neighbors in the cell's tangent plane, gated by `CacheAnchored`, matching normal, and coplanar anchor offset within a fraction of `cellSize` or `cacheSees` visibility). Pooling runs once per updating cell rather than per probe ray, lifting far-wall SNR without lengthening `CacheMaxSamples` or adding lag to partial lamp switches (`Take A`) or slow Earth ramps (`Take B`).

State ownership stays inside `CacheTable` (double-buffered `light[2]` parity). Reading neighbors from the settled parity or staging pooled output into the write parity keeps GPU reduction strictly deterministic.

## Level 1 64-cell probe temporal reuse

Target: Wave 1 (parallel with `#404`).

Follows the screen-probe temporal reprojection model of AMD GI-1.0 (Boisse and others, 2022, Capsaicin MIT), adapted to Tertius's deterministic buffers and `#403`/`#277` motion rules:

1. **Probe reprojection:** Each tile's placed probe (`r` in `probeRecords`) reprojects its pixel `r.pixel` via `motionTarget` into last frame's probe grid (`lastRecords`), checking the `2 x 2` or `3 x 3` candidate tiles around the reprojected tile for the closest coplanar previous probe (matching view-scaled tangent plane distance and geometric normal, plus `inLastAxes` frame-turn rotation across hand-offs).
2. **Motion-reprojected ray steering:** `screen_probe_trace.comp` reads `last` cell radiance from the reprojected previous probe instead of the same screen tile index `index`, so `THE RAYS' SHARE` and `#403`'s `lastLum` follow moving surfaces accurately across walks and turns.
3. **64-cell temporal radiance blend:** After tracing this frame's 64 rays (and before `screen_probe_filter.comp` and `screen_probe_harmonics.comp`), blend each probe's 64 octahedral radiance cells with the matched previous probe's cells (rotated by `frame.previousTurn` when axes turn) using a bounded hysteresis cap (for example `ProbeHistoryCap = 6` to `8` frames), with strict per-cell motion clamping:
   - Any cell marked moved (`movedMaskOf`) or exceeding a per-cell luminance jump resets or drops its probe weight to 1 frame immediately, preventing trails on moving rough reflections and sliding shadows.
   - Maintain a compact per-probe cell history count (or per-probe history length) in `ScreenProbePass` double-buffered probe storage (`+3.7 MiB` at 2/3 of 1080p for ping-ponged history cells), cleared on `Clear()` and committed via `Carried` in `Drew()`.
   - Keep `RawCells` (`FilterPasses == 0` / test diagnostic) cleanly defined so unit tests that inspect single-frame raw probe rays stay exact.

## Corners and adaptive probes

Target: Wave 2 (after 64-cell probe temporal reuse merges).

1. **Plane-aware `probesKept`:** Remove the un-plane-weighted bilinear `keptShares` texture lookup in `screen_probe_integrate.comp`. Store each probe's contact-occlusion `keptShare` alongside its probe record (or sample `keptShares` by probe index `n` inside `addProbe`, weighted by the probe's own plane and tent weight). A probe on a wall then contributes its kept share only to wall pixels, never dividing ceiling pixels across a 90-degree crease.
2. **Adaptive corner probes:** After `screen_probe_place.comp` places the regular `16 x 16` base grid (`baseCount = probesX * probesY`), run a lightweight classification pass over render pixels (or 4x4 sub-tiles) to find tiles whose pixels fail plane/normal weight against the `3 x 3` base probes. Spawn extra probes in a deterministic overflow list (capped at `25 %` of `baseCount`, recorded in a compact per-tile linked offset or fixed 2-to-4-slot tile index table so `screen_probe_integrate.comp` visits them cleanly without atomics race nondeterminism).
   - Adaptive probes run through the exact same trace, temporal blend, harmonics, and integration paths as base probes (one unified probe model, no parallel shading path).
   - Corner tiles that straddle a wall and ceiling then carry a local probe on both surfaces, removing corner extrapolation gaps.

## Variance-gated probe SH smoothing

Target: Wave 2 (after `#404` and 64-cell probe temporal reuse merge).

Extends `#377`'s overlapped separable local linear SH filter (`screen_probe_harmonics_young.comp`, `+0.005 ms` on deck) with zero always-on per-pixel blur:

- Pack a tile's peak or pooled temporal variance (`l.noise` or box-cut activity from `lastCounts`) alongside minimum pixel age when writing `harmonics` in `screen_probe_harmonics.comp`.
- Compute `extra` filter reach from the larger of the young-age reach (`#377`) and a variance-gated reach that stays `0` on calm settled tiles (preserving `#377`'s one-scalar early-out and full shading sharpness) and rises softly only where temporal variance spikes during motion.
- Calibrate against the post-Wave-1 hallway walk and settled-scene bars so settled scenes remain bit-calm and sharp bounce pools keep their contrast.
