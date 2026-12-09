# Near and far light

Epic #111. The user chose the model of near and far diffuse light on 2026-11-30, and on 2026-12-09 proposed the two-store capture and the far light at the volume's border. This page extends [environment-map](environment-map), [directional-light-volume](directional-light-volume) and [light-volume-walls](light-volume-walls). `ARCHITECTURE.md` describes the code as it is.

## Goal

The light volume gives a pixel inside its box all of the pixel's diffuse light: the near light that its planes send, and the far light that enters at its outer border. The environment map gives that far light at the border, the diffuse light of a pixel outside the box, and the reflections of rough surfaces. No surface's light counts twice, and the change from the volume to the map shows no band.

## Terms

- **Light volume.** Three nested grids of 0.25, 0.5 and 1 m cells around the camera, with 16, 16 and 18 cells on each axis. Each cell holds planes, and the sweeps carry light along 32 directions through the field.
- **The volume's box.** The outer grid's box, 18 m on each axis, about 9 m from the camera to each side.
- **Border input.** The light that enters the outer grid at its upstream border along one of the 32 directions, with the transmission that enters with it.
- **Transmission.** The field's fourth channel: the share of a direction's line that reaches the border without meeting a plane, from 0 to 1.
- **Far store.** The full store's eye-independent light (diffuse reflection and glow), black in each texel where the eye's first surface lies inside the volume's box. It holds only light from outside the box that the eye sees with nothing in the box in front of it.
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

1. The capture draws each face once. Its light pass writes the full store, and as a second output the far store: the eye-independent light where the texel's first surface lies outside the box, black where it lies inside (decision, 2026-12-09, after the flood below).
2. The outer grid's border input in direction d is the far store's light over the cone that d covers, with a transmission of 1.
3. The sweeps carry the far light inward one direction at a time, and the planes block it. The gather of the second round lights the planes with it, so they bounce far light and sky light once.
4. A pixel inside the read's reach takes its diffuse light from the field alone. In the hand-over band, the map lights only the weight that no level reads. The term `d.a × map` goes for broad reads, and gray paint bounces at full share.
5. A pixel outside the read's reach takes the full store's irradiance, as on main (#189). The outer grid has no fade toward the sky: the border input enters only where a cell's upstream neighbor lies outside the grid.
6. A rough surface reads its reflection from the full store, corrected for its place (#112). A smooth surface keeps its reflection rays.

**Why a mask, not a second pass that clips the near meshes.** #190 first drew the fragments outside the box in a pass of their own, so that a border cell behind a near wall got the light from behind that wall. The border gives one value per direction to every border cell on the box's face, and that value comes from the eye's point. A border cell in front of the near wall then gets the light from behind it too. In the orbit cabin, the eye's downward rays met the near floor, the clip removed it, and the border fed Earth's light up into the hall. The floor turned blue and the auto exposure fell by 6 stops (4.209 to −1.905). A test hall with a ground of radiance 10,000 30 m below took red 0.33, 15.2 and 34.4 on its floor, where it must take 0. The mask gives 0 there and brings the orbit cabin back to main's exposure (4.157). The cost of the mask is lost light: a border cell behind a near wall gets black instead of the light behind the wall. Added light is a fault and lost light is not, so the mask stays. The mask also removes the second draw of the near range (0.051 ms on the deck).

**What it fixes.**

- No double count: the near light comes from the planes only.
- The far light is directional: each of the 32 directions carries its own far light, so the cabin's length carries the far walls' light and the window carries the sky's (#91).
- The planes bounce far light. Today the field holds none, so the volume misses the sky's bounce. That can be one cause of #111's gap: at full gray share, the volume gave about a third of the map's near light outdoors.
- The far part of the hand-over is continuous: a border cell takes the far light that a pixel just outside the box reads from the map.

## Results of the measurement (#189)

The report is in `docs/research/issue-189/` (PR #192). Its prototype took the current map, clipped to outside the box, as the border input.

1. **The closed-room leak came from the outer grid's fade, not from the planes.** With the fade, halls whose walls reach the outer two layers (7 to 9 m) let in 12 to 70 levels of 255 of sky: `volume_source.comp` stores a pass of 1 − `auth` for a wall in the outer grid's last cell, `roundedPass` makes it 1 where the share is 1/2 or less, and the edge by rays adds sky on top. Without the fade, every closed room reads a transmission of 0, and #188's roof tests pass at every share. So the outer grid has no fade toward the sky (decision, 2026-12-09). The sweep already takes the border input exactly at the border: `upstream()` in `volume_sweep.comp` returns `parentOutgoing` for an upstream cell outside the grid. The fade existed because the old border was open sky with no walls, so a wall that entered the box at a snap popped. With the far store, a wall outside the box is in the store, and at a snap its light moves from the store to its planes. The four exceptions that served the fade (`roundedPass`, `auth`/`sAuth`, the edge by rays, `keep`) go with it.
2. **A pixel outside the read's reach reads the full store**, as on main. The far store lacks that pixel's surroundings: in the prototype, pixels between 7.5 and 9 m saw past their walls to the sunlit outside. The far store's cut stays at the box, because it is the border's input. The step at the box's edge was about 0.
3. **The seam is in the read's hand-over band, 6.5 to 7.5 m**, where the volume gives 2.2× the map (33.4 against 15 levels on the shadowed ground at tick 540). +7.5 levels of it is the far light's bounce, which the capture lacks because it lights its surfaces without ambient light. The border's direct far light reads 1.33× the map's. A read span of 0.5 cells moves the seam 1 m out and does not close it.
4. **Stale faces** showed no sky at walls that had just left the box in the walk, so the far store needs no margin.

## Open points

1. The seam. The 1.33× was a ratio of tone-mapped lumas, not a fault of the border's normalization: with a uniform sky, each border direction is within 1% and the field within about 0.1% of the map's irradiance. Two real effects remain. The 32 directions are cones of about 0.4 sr, so a grazing rim loses about 8% of the sky's radiance (accepted). The capture lit surfaces with no sky light, so a sunlit gray wall lost 45% when it moved from its planes into the store. #191 adds the surroundings term.
2. Parallax at the border. The mask still gives every border cell of a face the value from the eye's point. A border cell in a closed room that straddles the box's face, on the side where the eye sees sky through an opening, can get sky light that it cannot see. #191 measures this case with a scene test.
3. Steps at grid snaps: the prototype's walls stepped by up to 10.2 levels at a snap, against 6.0 on main (#191).
4. #91 still fails in the prototype: the hallway's walls −39 and the orbit cabin's floor −11 between an outer grid of 18 and 22 cells (#191).
5. Specular counted twice: with far light in the field, the volume's glossy lobe holds far light too, so #112 must not add the map's specular light on top of it.
6. Cost: the untuned prototype's light volume pass cost 0.30 to 0.37 ms more. The border's 32 values can be computed once per frame, and the four removed exceptions save some time.

## Order

1. #189: measure the leak, the step at the box's edge and #91, with a prototype of the border input.
2. #190: the two-store capture. #191 replaces its clip of the near meshes with the mask.
3. #191: the border input, and diffuse light from the volume alone inside the box.
4. #112: rough reflections from the full store.
