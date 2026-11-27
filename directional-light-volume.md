# Dynamic diffuse lighting and rough reflections

On 26 November 2026, the project selected a directional light volume for local diffuse bounce and broad reflections throughout the game. The glossy screen tracer supplies detailed reflections. The decision follows the moving red reflector and moving emissive panels in [issue #18](https://github.com/alexispurslane/tertius/issues/18).

| Surface or region | Source of indirect light |
|---|---|
| Opaque or cutout diffuse surface near the camera | Incoming light propagated from live geometry, plus the environment through the remaining open directions |
| Broad reflection | Directional light from the volume, weighted toward the reflected view direction |
| Glossy reflection | The screen tracer with blue-noise sampling, bright-surface steering, motion-compensated history, volume transmission on off-screen misses, and volume indirect light on on-screen hits. At the default thresholds its share falls from full at roughness 0.40 to zero at 0.50 |
| Outside the outer grid | The environment lighting already available to the surface |

Three camera-centered grids cover cubes of 4, 8 and 16 m. They follow the camera in whole cells aligned with its reference frame. Each draw gathers geometry, including surfaces behind the camera. Projected area and orientation determine how much light an occupied cell intercepts. Direct lighting and shadows are shared by similarly oriented surfaces in each group of 4 × 4 × 4 cells. Each cell keeps its own color and emission.

Before transport, both per-surface emission and cell diffuse radiance pass through a saturation-based restraint (`restrainNeutral` in `volume.glsl`). It scales low-saturation sources down to 2% (`smoothstep(0.58, 0.78, saturation)`) and keeps saturated colored sources at full strength. Because the factor depends only on RGB saturation, it preserves hue and stays independent of camera exposure. Emission packs with divisor `4.0` instead of `16.0` so dim colored displays keep precision.

Two sweeps propagate light from the lit surfaces and include a further diffuse reflection. When the first sweep lights another surface, the last step samples the upwind neighbor across all three cell faces. Sampling a grazing neighbor in the same layer let sunlight from a thin roof reach the enclosed cabin floor. The grid uses the current scene on the first draw after a cut. It needs no bake, authored enclosure or diffuse ray history. The renderer runs the volume before the screen tracer and enables it by default. The comparison switch is `TERTIUS_LIGHT_VOLUME=0`.

Small geometry can fall between coverage samples. A representative lighting sample can average across a shadow boundary. Spatial interpolation and the 32 transport directions limit how much reflected detail the volume preserves. Source surfaces contribute diffuse reflection and emission. Direct shadows still use the existing shadow system.

Five alternating gray-box deck runs on the Linux RTX 2000 Ada at 1920 × 1080 output (excluding the headless PCIe capture readback) measured these median GPU frame spans:

- Legacy traced diffuse and rough rays (`860685c71`): 8.064 ms (124.0 FPS)
- Glossy screen tracer alone (`b0566f5b8`): 5.696 ms (175.6 FPS, -2.368 ms vs legacy)
- Directional light volume with glossy screen tracer: 6.836 ms (146.3 FPS, -1.229 ms or -15.2% vs legacy, +1.140 ms vs glossy alone)

In that run, the directional light volume pass took 0.911 ms, composite rose by 0.106 ms over glossy alone, and screen-tracer reads added 0.132 ms across `ray plan`, `light pyramid` and `reflection rays`. Removing legacy `filter indirect diffuse`, `diffuse rays` and `accumulate indirect diffuse` saved 2.176 ms. A separate full-art cabin measurement counted 492 direct-light evaluations from 52,216 accepted geometry samples in one view.

On the 1:41 second-cut cockpit shot at fixed exposure `6.0043726` stops, the saturation restraint drops the sloped canopy cool patch from the initial grid's washed-out `(165, 161, 145)` to `(40.4, 37.0, 30.6)` (against previous production's speckled `(49.1, 51.8, 49.0)`), while preserving the lower-edge cyan tint `(47.9, 50.8, 46.9)` and removing the rough-ray speckles.

The older proposals for diffuse screen-space ray reuse, receiver-history reconstruction and diffuse denoising are historical. [Glossy screen tracer](https://github.com/alexispurslane/tertius/issues/16) · [Original rough-surface grain report](https://github.com/alexispurslane/tertius/issues/5)
