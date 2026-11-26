# Dynamic diffuse lighting and rough reflections

On 26 November 2026, the project selected a directional light volume for local diffuse bounce and broad reflections throughout the game. The glossy screen tracer supplies detailed reflections. The decision follows the moving red reflector and moving emissive panels in [issue #18](https://github.com/alexispurslane/tertius/issues/18).

| Surface or region | Source of indirect light |
|---|---|
| Opaque or cutout diffuse surface near the camera | Incoming light propagated from live geometry, plus the environment through the remaining open directions |
| Broad reflection | Directional light from the volume, weighted toward the reflected view direction |
| Glossy reflection | The screen tracer with blue-noise sampling, bright-surface steering and motion-compensated history. At the default thresholds its share falls from full at roughness 0.40 to zero at 0.50 |
| Outside the outer grid | The environment lighting already available to the surface |

Three camera-centered grids cover cubes of 4, 8 and 16 m. They follow the camera in whole cells aligned with its reference frame. Each draw gathers geometry, including surfaces behind the camera. Projected area and orientation determine how much light an occupied cell intercepts. Direct lighting and shadows are shared by similarly oriented surfaces in each group of 4 × 4 × 4 cells. Each cell keeps its own color and emission.

Two sweeps propagate light from the lit surfaces and include a further diffuse reflection. When the first sweep lights another surface, the last step samples the upwind neighbor across all three cell faces. Sampling a grazing neighbor in the same layer let sunlight from a thin roof reach the enclosed cabin floor. The grid uses the current scene on the first draw after a cut. It needs no bake, authored enclosure or diffuse ray history. The candidate renderer enables the volume by default. The comparison switch is `TERTIUS_LIGHT_VOLUME=0`.

Small geometry can fall between coverage samples. A representative lighting sample can average across a shadow boundary. Spatial interpolation and the 32 transport directions limit how much reflected detail the volume preserves. Source surfaces contribute diffuse reflection and emission. Direct shadows still use the existing shadow system.

Five matched gray-box deck runs on the Linux RTX 2000 Ada at 1920 × 1080 output measured 5.605 ms median GPU frame time with glossy reflections alone and 6.640 ms with the corrected volume (+1.035 ms). A separate full-art cabin measurement counted 492 direct-light evaluations from 52,216 accepted geometry samples in one view. These measurements document the cost of the selected implementation.

The older proposals for diffuse screen-space ray reuse, receiver-history reconstruction and diffuse denoising are historical. [Glossy screen tracer](https://github.com/alexispurslane/tertius/issues/16) · [Original rough-surface grain report](https://github.com/alexispurslane/tertius/issues/5)

The production color treatment is still open in [pull request #19](https://github.com/alexispurslane/tertius/pull/19). The 1:41 second-cut shot showed excessive neutral light on the sloped canopy. The restrained-color trial restores a cyan reflection along the edge while the warm patch remains faint. [Matched canopy videos and trial shader](https://github.com/alexispurslane/tertius/pull/19#issuecomment-7204941061)
