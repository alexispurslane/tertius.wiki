# Dynamic diffuse lighting and rough reflections

**Since #191 (2026-12-09, epic #111).** The outer grid's border takes the environment map's far light along each of the 32 directions. A pixel up to 5 m from the camera takes its diffuse light from the volume alone, and a pixel beyond 8 m takes the map's. See [near-and-far-light](near-and-far-light).

On 26 November 2026, the project selected a directional light volume for local diffuse bounce and broad reflections throughout the game. The glossy screen tracer supplies detailed reflections. The decision follows the moving red reflector and moving emissive panels in [issue #18](https://github.com/alexispurslane/tertius/issues/18).

| Surface or region | Source of indirect light |
|---|---|
| Opaque or cutout diffuse surface up to 5 m from the camera, on the axis where the surface lies farthest | The volume alone: the light of its planes, and the far light that enters at the outer border and the sweeps carry inward (#191) |
| Diffuse surface in the map's fade (5 to 8 m) | A mix of the volume and the map's irradiance. The map's share rises on a smoothstep curve |
| Broad reflection | Directional light from the volume, weighted toward the reflected view direction, up to 5 m, and the map's specular light beyond 8 m, with the same fade between them. The two disagree (#112, acceptance criterion 5) |
| Glossy reflection | The screen tracer with blue-noise sampling, bright-surface steering, motion-compensated history, volume transmission on off-screen misses, and volume indirect light on on-screen hits. At the default thresholds its share falls from full at roughness 0.40 to zero at 0.50 |
| Diffuse surface beyond 8 m | The map's irradiance from its full store, as before #191 |

Three grids have cell widths of 0.25, 0.5 and 1 m. Each receiver uses a reach of 16 cells per axis. The two inner grids store 16 cells per axis. The outer grid stores 18, including one guard cell on every face ([issue #25](https://github.com/alexispurslane/tertius/issues/25)). The grids follow the camera in whole cells aligned with its reference frame.

The outer receiver weight follows the continuous camera position. It fades from full at 6.5 m to zero at 7.5 m, measured along the axis where the surface is farthest from the camera. Its normal offset and interpolation footprint fit inside the guard at every grid snap. Until #191, diffuse light, broad reflections and environment transmission shared this weight. Since #191, diffuse light and broad reflections use the map's fade from 5 to 8 m while the border carries the far light, and the environment transmission keeps this weight. The inner grids keep their previous snapped weights. Lighting groups remain aligned to the grid center, so the outer guard adds partial groups without moving the central groups.

At 1920 × 1080 on the Linux RTX 2000 Ada, five paired hallway runs measured +0.166 ms (2.6%) in the median sum of GPU pass times per frame and +0.170 ms in p95. The light-volume pass grows by 0.111 ms. The buffer grows by 1,903,360 bytes to 15,291,200 bytes. The hallway nose-wall drop at frames 1064–1065 falls from 16.13 to 0.59 levels on the 0–255 display-luma scale. Remaining environment-map steps are tracked by [issue #26](https://github.com/alexispurslane/tertius/issues/26). [Report and matched films](https://github.com/alexispurslane/tertius/tree/main/docs/research/outer-grid-guard).

Each draw gathers geometry, including surfaces behind the camera. Projected area and orientation determine how much light an occupied cell intercepts. Direct lighting and shadows are shared by similarly oriented surfaces in each group of 4 × 4 × 4 cells. Each cell keeps its own color and emission.

Before transport, both per-surface emission and cell diffuse radiance pass through a saturation-based restraint (`restrainNeutral` in `volume.glsl`). Until #191 it scaled low-saturation sources down to 2% (`smoothstep(0.58, 0.78, saturation)`) and kept saturated colored sources at full strength. Since #191 the volume owns the near diffuse light, so every surface keeps its whole bounce and the restraint is the identity. Because the factor depends only on RGB saturation, it preserves hue and stays independent of camera exposure. Emission packs with divisor `4.0` instead of `16.0` so dim colored displays keep precision.

Two sweeps propagate light from the lit surfaces and include a further diffuse reflection. When the first sweep lights another surface, the last step samples the upwind neighbor across all three cell faces. Sampling a grazing neighbor in the same layer let sunlight from a thin roof reach the enclosed cabin floor. The grid uses the current scene on the first draw after a cut. It needs no bake, authored enclosure or diffuse ray history. The renderer runs the volume before the screen tracer and enables it by default. The comparison switch is `TERTIUS_LIGHT_VOLUME=0`.

Small geometry can fall between coverage samples. A representative lighting sample can average across a shadow boundary. Spatial interpolation and the 32 transport directions limit how much reflected detail the volume preserves. Source surfaces contribute diffuse reflection and emission. Direct shadows still use the existing shadow system.

Five alternating gray-box deck runs on the Linux RTX 2000 Ada at 1920 × 1080 output (excluding the headless PCIe capture readback) measured these median GPU frame spans:

- Legacy traced diffuse and rough rays (`860685c71`): 8.064 ms (124.0 FPS)
- Glossy screen tracer alone (`b0566f5b8`): 5.696 ms (175.6 FPS, -2.368 ms vs legacy)
- Directional light volume with glossy screen tracer: 6.836 ms (146.3 FPS, -1.229 ms or -15.2% vs legacy, +1.140 ms vs glossy alone)

In that run, the directional light volume pass took 0.911 ms, composite rose by 0.106 ms over glossy alone, and screen-tracer reads added 0.132 ms across `ray plan`, `light pyramid` and `reflection rays`. Removing legacy `filter indirect diffuse`, `diffuse rays` and `accumulate indirect diffuse` saved 2.176 ms. A separate full-art cabin measurement counted 492 direct-light evaluations from 52,216 accepted geometry samples in one view.

On the 1:41 second-cut cockpit shot at fixed exposure `6.0043726` stops, the saturation restraint drops the sloped canopy cool patch from the initial grid's washed-out `(165, 161, 145)` to `(40.4, 37.0, 30.6)` (against previous production's speckled `(49.1, 51.8, 49.0)`), while preserving the lower-edge cyan tint `(47.9, 50.8, 46.9)` and removing the rough-ray speckles.

The older proposals for diffuse screen-space ray reuse, receiver-history reconstruction and diffuse denoising are historical. [Glossy screen tracer](https://github.com/alexispurslane/tertius/issues/16) · [Original rough-surface grain report](https://github.com/alexispurslane/tertius/issues/5)
