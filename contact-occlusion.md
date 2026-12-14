# Contact occlusion

This page is the design record of [#70](https://github.com/alexispurslane/tertius/issues/70): the screen pass that darkens the diffuse indirect light in creases and contacts smaller than a cell of the light volume. Pull request [#71](https://github.com/alexispurslane/tertius/pull/71) builds it. `ARCHITECTURE.md`, "Contact occlusion", is the binding description of the code. The light volume that the pass works beside is [[Dynamic diffuse lighting and rough reflections|directional-light-volume]].

## The problem

The light volume gives all the diffuse indirect light (#18). Its finest cells are 0.25 m wide, so it cannot show a shadow smaller than a cell. Before this pass, a crate did not sit on the floor, and the gap under a console was as bright as the open floor. The five screen-space ambient occlusion passes left the engine on 2026-11-04 (8479b615d), and the diffuse screen rays on 2026-11-26 (#16, 775bb468a). Nothing else gave small-scale occlusion of indirect light.

## Terms

- The **open share** of a pixel is the share of its diffuse indirect light that reaches its surface point after geometry within the radius blocks its part. Each direction above the surface counts with its cosine to the surface's geometric normal. It runs from 0 (all blocked) to 1 (nothing blocks).
- The **radius** is the world distance around the surface point inside which geometry counts as a blocker: 0.25 m, one finest cell of the light volume. The volume blocks light at larger distances.
- A **slab** is one texel of the pixel slabs (`pixel_slab.comp`), the depth pyramid's finest level before #256: an interval of inverse view depth, front and back, that counts as solid. The back comes from the back-face pass.
- A **slice** is the plane through the surface point that holds one screen direction and the view ray.
- A **draw** is one rendered frame since the last reset of the histories.

## The design

One compute dispatch, `contact_occlusion.comp`, runs once per render pixel after the pixel slabs. It does the horizon integral of GTAO (Jimenez and others, 2016, "Practical Realtime Strategies for Accurate Indirect Occlusion"), in six steps, chosen for a small radius and a renderer without a denoiser.

1. **Slices.** Each pixel walks 2 slices per draw, spread evenly over half a turn from the blue noise's angle, so the angles turn in every draw. `RendererOptions.ContactOcclusionSlices` sets the count from 1 to 4.
2. **Steps.** Each side of a slice takes 4 steps, at the squares of evenly spaced fractions of the radius on the screen, from a blue-noise offset. Each step reads one slab of the finest level. A step keeps the steepest direction from the point to the part of the slab within the radius.
3. **The ratio.** The pass integrates the cosine over the arc between the two horizons of each slice in closed form, sums the slices, and divides by the same sum without blockers. So an open pixel gets exactly 1, whatever angles the noise gives. The paper's plain average is not 1 on an open surface for a finite number of slices, which would darken every open wall a little.
4. **The tangent cut.** A step cuts its slab with the slab texel's tangent plane along the slice's own ray, so a flat surface's slab lies on its own tangent. A blocker within 0.002 × view depth of the point's own tangent plane counts as that plane, and the others sink by that tolerance. Without the cut and the tolerance, a flat floor seen at a grazing angle blocked up to 14 % of its own light, because its neighbors' slabs stood above its plane. The cut alone keeps both test floors open, axis-aligned and tilted. The tolerance is for curved meshes with smooth normals ([#81](https://github.com/alexispurslane/tertius/issues/81)). Such a mesh is flat on each facet, but its normals lean toward the facet's corners, so a facet rises above the tangent plane of a point near a corner. On a sphere of 12 segments and 6 rings, 9 % of the pixels keep less than 0.99 of their light with the tolerance, and 66 % without it, in a lattice of the facets.
5. **The edge.** A blocker's weight falls to 0 over the last 20 % of the radius, so a blocker that crosses the radius fades instead of popping. The falloff also gives a slab whose front lies outside the radius almost no weight, because the line from the point enters that slab at the radius. So a thin pole in front of a far wall leaves no dark halo on the wall, whatever the pole's back gives: the mutant that gives every slab an endless back survived every test (mutant S08 in the research record).
6. **The history.** The pass blends the share into a history of at most 8 draws, reprojected through the four taps of the surface test with `HISTORY_READER`, the accumulator's tap rule. A pixel without history takes the new share alone. The share does not go through the accumulator, `TemporalSignal`: that keeps a sample, two fast histories and a slow history of light per part in a pass of its own, rescales them by the exposure and clamps one into the other's box. A share from 0 to 1 needs none of that, so its blend stays in the dispatch that computes it.

The composite multiplies only the diffuse indirect light by the open share: the environment's light and the light volume's, after `applyLightVolume`. Direct light keeps its shadow maps, glossy reflections keep the screen tracer, and emitted light does not change. Without the screen tracer there are no pixel slabs, no pass and no change.

### The images and their coherence

The pass owns three RG16F images at the render size: R holds the share, G the history's length in draws. Two are the histories of the two parities of the drawn frames. The third is the open share, which the composite reads, because the composite's one light set cannot follow the parity. Three facts must stay true together:

- Every image has the size of the render targets.
- The three images are distinct: the dispatch reads one history while it writes the other and the open share.
- The composite's light set binds the pass's current open share.

The set of each parity binds the other parity's history to read, its own to write, and the open share. `ContactOcclusionPass.Create` writes all of them in one place, and the render tests check them by their effect: the review of #71 removed a stored record of them, which only compared the writes with a copy made beside them. A resize recreates the three images, so the renderer resizes the pass before the composite, which then binds the new open share. `ContactOcclusionPass.AssertInvariants` and `CompositePass.AssertInvariants` check the three facts on demand, and the Debug build checks them as contracts after each resize and before each record. The renderer makes the pass exactly when the composite's constant `contactOcclusionOn` is on.

## Choices and why

| Choice | Why |
|---|---|
| Radius 0.25 m | One finest cell of the light volume. The volume blocks the larger distances, so a larger radius would count their blockers twice. A radius that follows the cell size of the grid that the pixel reads is the next step if far pixels lack contact shadows. |
| The finest level only, 4 steps | A small radius covers few pixels, so the finest level reaches it in a few reads. The paper's large radius needed coarse levels. |
| 2 slices per draw | 0.454 ms on the Linux GPU, inside the 0.5 ms of criterion 5. 1 slice took 0.254 ms and flickered more in the creases after the camera stops (table below). The rule of the brief was: 2 slices if they cost 0.5 ms or less on Linux. |
| A history of 8 draws | A contact shadow fades within 24 draws after its blocker moves away (test). A longer history of 32 draws for a still pixel was tried and dropped: it did not bring the crease flicker to `main`'s level (table below). |
| The ratio estimator | An open flat wall keeps an open share of 1: the least share measured on one was 0.99951. |
| Multiply only the diffuse indirect light | The issue's scope. Specular occlusion is left out on purpose. |

## Measured

### Cost on the Linux GPU

One cloud job, `cf5bd01f-098d-44aa-a061-1093cb018567-u2`, on the RTX 2000 Ada: the gray box of demo-exit's deck from frame 399, 120 frames at 1920 × 1080, 5 runs per tree. The worker has no cooked art, so the job used `--gray-box`. The job ran 377 s and was counted at $0.0714.

| Tree | Commit | Frame span, median of runs | Contact occlusion pass | Composite |
|---|---|---|---|---|
| `main` | c0b1d63bf | 9.100 ms | none | 0.324 ms |
| 1 slice | a0ce17d48 (a scratch commit, the default set to 1) | 9.380 ms (+0.280) | 0.2536 ms | 0.329 ms |
| 2 slices | e515aa7b5 | 9.582 ms (+0.482) | 0.4542 ms, runs 0.453 to 0.456 | 0.329 ms |

The first run of each branch tree was slower (10.045 ms and 10.246 ms), so the spread between runs was 0.69 ms on both branch trees against 0.038 ms on `main`. Every run of each branch tree was slower than every run of `main`. The Mac's trace of the first prototype gave 1.2 ms, as information only: only the Linux GPU's time decides a cost question (the user, 2026-11-29).

### Flicker and grain on the Mac

A walk through the cabin of the orbit scene at 1920 × 1080 under the dynamic render scale, with a frame time target of 16.67 ms. `main` c0b1d63bf logged its render size for each draw, every variant replayed those sizes, and the exposure stayed at 4.245 stops. The numbers come from the 50 frames after the camera stops (frames 340 to 389). The flicker of a pixel is its standard deviation over those frames divided by its mean, in linear luminance. The crease pixels are those at least 5 % darker on the 2-slice branch than on `main`: 2.1 % of the image.

| Variant | Crease flicker | Whole-image flicker | Crease level against `main` |
|---|---|---|---|
| `main` | 2.307 % | 1.383 % | 1.000 |
| 2 slices | 2.859 % | 1.397 % | 0.798 |
| 1 slice | 3.058 % | 1.402 % | 0.803 |
| 1 slice, still history of 32 | 2.734 % | 1.394 % | 0.799 |
| 2 slices, still history of 32 | 2.697 % | 1.393 % | 0.796 |

The grain of the open share itself, seen as an image at 0 stops (the spatial high-pass of 5 × 5 pixels over the pixels with a share below 0.98, divided by the open level): 0.04774 with 2 slices, 0.04771 with 1 slice, 0.04764 with 1 slice and the longer history. The view shows no visible grain in either slice count.

### Where the share falls below 1

On demo-exit's deck at frame 399 (Mac, 2 slices, no upscaling), 1.91 % of the pixels have an open share below 0.98: 0.92 % from 0.9 to 0.98, 0.60 % from 0.7 to 0.9 and 0.39 % below 0.7. Of those pixels, 41 % are in the corners and the base of the booth, 17 % at the ramp and its floor strip, and 6 % at the crates. The rest are on thin edges of ceiling fittings and rails. The open walls and floors stay at 0.98 or more. On the wheel terminal, 3.09 % of the pixels are below 0.98, and on the stack 2.33 %.

### Tests

`ContactOcclusionRenderTests` holds the acceptance tests of #70, each for 1 and 2 slices where the slice count matters:

- A floor point at the foot of a box receives less diffuse indirect light, under the ambient light and under an emitter of the light volume. An open floor point receives the same as on `main`.
- A box 0.30 m from a floor point, farther than the radius but within twice it, does not darken the point. A flat floor seen at a grazing angle keeps all its light, also when it is tilted by 2° off the world's axes. A thin pole in front of a far wall leaves no dark halo on the wall.
- The foot of a box darkens alike with the view rolled 35° each way. One slice and two slices walk different directions in a draw.
- Direct light, glossy reflections and emitted light at the foot of a box are unchanged. With the screen tracer off, the image equals `main`'s.
- An open flat wall has an open share of 1, at 164 × 124, a size that is no multiple of the 8 × 8 workgroups. A resized renderer draws the same contacts as a fresh one of its size. A slice count outside 1 to 4 is refused when the renderer is made.
- The history, filmed one draw per frame at 60 frames a second: a contact shadow fades within 24 draws after its blocker moves away (0.08887 against `main`'s 0.09005), and a still contact shadow's share changes by 0.0058 on average from one draw to the next.

### Hardening

The research record is `docs/research/contact-occlusion/README.md` in the repository.

- Coverage of the changed lines against `main`: 223 of 226 lines and 47 of 68 branches. The three uncovered lines are error paths that no test device reaches.
- 39 mutants through `tools/mutate.py`: 27 killed, 3 equivalent and 9 judgment calls, each with its reason in the record. The first run found that the contact tests' films never set the snapshot's time, so each draw counted as a still and reset every history. The films now step one frame per draw.
- The faceted sphere of [#81](https://github.com/alexispurslane/tertius/issues/81) kills two of the three mutants of the plane tolerance: no tolerance, and no sink. The third, a tolerance that still sinks its blockers but is no plane, darkens 1.3 to 1.5 times as many of the sphere's pixels and stays a judgment call.

## Limits

- The pass sees only what the screen shows, plus the back sides that the back-face pass supplies. A blocker outside the view, or hidden behind nearer geometry, does not darken a pixel.
- It sees no geometry farther than 0.25 m.
- A blocker counts only by the part of it that the screen shows within the radius, weighed where the line from the point enters it. So a blocker whose visible front lies outside the radius does not darken a point even where its body reaches inside: a floor point 5 cm behind a thick column gets no contact shadow. Issue [#84](https://github.com/alexispurslane/tertius/issues/84) weighs the best point inside the radius instead.
- It removes the blocked share of the light, and it adds back no light for what the blocker itself reflects. Lost light is acceptable by the rendering goal.
- Specular light is not occluded.
