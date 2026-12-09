# Near and far light

Epic #111. The user chose the model of near and far diffuse light on 2026-11-30, and on 2026-12-09 proposed the two-store capture and the far light at the volume's border. This page extends [environment-map](environment-map), [directional-light-volume](directional-light-volume) and [light-volume-walls](light-volume-walls). `ARCHITECTURE.md` describes the code as it is.

## Goal

The light volume gives a pixel inside its box all of the pixel's diffuse light: the near light that its planes send, and the far light that enters at its outer border. The environment map gives that far light at the border, the diffuse light of a pixel outside the box, and the reflections of rough surfaces. No surface's light counts twice, and the change from the volume to the map shows no band.

## Terms

- **Light volume.** Three nested grids of 0.25, 0.5 and 1 m cells around the camera, with 16, 16 and 18 cells on each axis. Each cell holds planes, and the sweeps carry light along 32 directions through the field.
- **The volume's box.** The outer grid's box, 18 m on each axis, about 9 m from the camera to each side.
- **Border input.** The light that enters the outer grid at its upstream border along one of the 32 directions, with the transmission that enters with it.
- **Transmission.** The field's fourth channel: the share of a direction's line that reaches the border without meeting a plane, from 0 to 1.
- **Far store.** The map's store that holds only the fragments outside the volume's box, as diffuse reflection and glow.
- **Full store.** The map's store that holds every fragment, with highlights. It is today's map.

## Today

The border input is no light with a transmission of 1 (`volume.glsl`):

```glsl
vec4 parentOutgoing(ivec3 c, int level, int direction)
{
    if (level + 1 == Levels)
        return vec4(0, 0, 0, 1);
    ...
```

where `c` is a cell's coordinates in its grid, `level` is the grid (0 is the 0.25 m grid, 2 is the 1 m grid), and `direction` is one of the 32 directions.

A pixel inside the box adds the map's irradiance times one transmission number at its normal (`volume_receive.glsl`):

```glsl
    diffuse = clamp(d.a, 0.0, 1.0) * diffuse + factors.diffuse * max(d.rgb, vec3(0));
```

where

- `diffuse` on the right is the map's diffuse light at the pixel's normal. It holds near and far texels.
- `d.a` is the volume's transmission at the pixel's normal, cosine-weighted over the hemisphere.
- `d.rgb` is the light that the sweeps carried to the pixel from the planes.
- `factors.diffuse` is the surface's diffuse response to the volume's light.

Two faults follow:

1. A near surface's light counts twice where the pixel is open: once in `d.rgb` and once in the map. The gray restraint (`NeutralSourceShare` = 0.02, from #42) partly hides it.
2. The far light is one transmission times a cosine-averaged irradiance. In the orbit cabin, the transmission along the cabin's length multiplies an irradiance that includes the window's sky (#91).

## The model

1. The capture draws each face in two passes with one depth buffer. Pass 1 draws only the fragments outside the volume's box, and its light pass writes the far store. Pass 2 draws the fragments inside the box on top, and its light pass writes the full store.
2. The outer grid's border input in direction d is the far store's light over the cone that d covers, with a transmission of 1.
3. The sweeps carry the far light inward one direction at a time, and the planes block it. The gather of the second round lights the planes with it, so they bounce far light and sky light once.
4. A pixel inside the volume's box takes its diffuse light from the field alone. The term `d.a × map` goes, and gray paint bounces at full share.
5. A pixel outside the box takes the map's irradiance. Which store it reads is open point 2.
6. A rough surface reads its reflection from the full store, corrected for its place (#112). A smooth surface keeps its reflection rays.

**Why a box clip, not a distance per texel.** A border cell behind a near wall needs the light from behind that wall. A cut by distance per texel on the full store gives zero there, because the near wall hides what lies behind it from the eye. Pass 1 draws that light. #74's research variants C and D used the cut by distance.

**What it fixes.**

- No double count: the near light comes from the planes only.
- The far light is directional: each of the 32 directions carries its own far light, so the cabin's length carries the far walls' light and the window carries the sky's (#91).
- The planes bounce far light. Today the field holds none, so the volume misses the sky's bounce. That can be one cause of #111's gap: at full gray share, the volume gave about a third of the map's near light outdoors.
- The far part of the hand-over is continuous: a border cell takes the far light that a pixel just outside the box reads from the map.

## Open points

The measurement (#189) answers points 1 to 3 before the build.

1. **The closed-room leak.** A closed room's walls lie inside the box, so the far store shows the sky through them. A leak in the planes then passes sky light, where today it passes the room's own dim walls as the eye sees them. #184 found 5.5% of the sky in a closed room with `keep` removed.
2. **The source outside the box.** From the eye, the near ground fills most of the lower hemisphere. In the far store those directions show what lies under the ground, so a far wall's lower half would read that light instead of the ground's bounce. The full store shows the near ground, which stands in for the ground near the far wall, as today. The step at the box's edge decides between them.
3. **#91 on the planes model.** Its numbers predate the planes.
4. **Stale faces.** A face can be up to six frames old, and the box snaps with the camera, so a face's clip box can lag the volume's.
5. **Specular counted twice.** With far light in the field, the volume's glossy lobe holds far light too. #112 must not add the map's specular light on top of it.
6. **Cost.** The second light pass of each face. The border lookups are cheap: about 1,000 border cells × 32 directions.

## Order

1. #189: measure the leak, the step at the box's edge and #91, with a prototype of the border input.
2. #190: the two-store capture.
3. #191: the border input, and diffuse light from the volume alone inside the box.
4. #112: rough reflections from the full store.
