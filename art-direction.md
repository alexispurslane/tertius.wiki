# Art direction

The user gave this direction on 2026-11-28. This page says how the game must look. The renderer's design documents say how the renderer gets there. A sentence marked (User) is the user's own statement. Everything else is this page's reading of it, and "Open points" lists the readings that the user did not confirm yet.

## Goal

The game has three looks. Each one belongs to a situation that the game is often in.

- Each look is different from what a default renderer gives. (User)
- Each look contrasts with the other two. (User)
- The move from one look to the next is a part of the effect. The player goes from a white clinical room to a dark room with colored light. Then the player flies out, and the exterior shots look like NASA photographs. (User)

## The three looks

| Look | Situation | Light | Feel |
|---|---|---|---|
| Space exterior | Outside a ship, in sunlight | The full sun on a white hull, against black space | Stark, like NASA photography |
| Bright interior | A room with much neutral light | White fill lamps | Clinical |
| Dark interior | The same kind of room with the fill lamps dimmed or off | Colored lamps, colored spill and colored bounce light | Neo-noir |

### Space exterior: NASA photography

The sun shines with its full power on a ship that is white, with ceramic plating. Behind it is the complete blackness of space. (User)

- **Contrast is extreme.** The sunlit hull and black space are in the same frame.
- **Colors are a little muted.** The exposure must go far down for the bright hull, and that takes the color with it. (User)
- **Bloom is strong and easy to see.** (User)
- **Shapes stay correct.** A bright part under bloom keeps the shape that it has. The bloom work already did this. (User) See issues [#2](https://github.com/alexispurslane/tertius/issues/2) and [#3](https://github.com/alexispurslane/tertius/issues/3).
- **Space is black.** No light fills the shadows unless a surface in the scene sends it there.

### Bright interior: clinical

A room with much light feels clinical. (User) White, neutral lamps light it evenly, and the surfaces show their real, pale colors.

### Dark interior: neo-noir

When someone dims or removes the white fill lamps, the same interior becomes neo-noir. (User)

- **Shadows are deep and dark.** (User)
- **Colored lamps, colored spill and bounce light color the shadows.** (User) A shadow takes the hue of a colored source. It does not turn gray.
- **A saturated source tints the surfaces near it.** The tint can be stronger than physics gives. The reference is the neon wash of Blade Runner 2049. (User) See the [comment on issue #20](https://github.com/alexispurslane/tertius/issues/20#issuecomment-7242566876).

## One renderer, three looks

The looks come from the light in the scene, not from a mode of the renderer. The user's lever between the clinical look and the neo-noir look is the white fill lamps: bright for clinical, dim or off for neo-noir. The lever for the space look is the sun and the exposure that it forces.

A first test supports this. In the cockpit at the 1:41 shot of the second Blue Danube film, all nine shuttle lamps went to 1/16 of their power and the exposure settled again. The cyan display then washed the canopy and the beams in teal, with no change to the renderer. See [the pilot picture](https://github.com/alexispurslane/tertius/blob/7fe1c57fa02ece28030692e707ef90f72fd6bd17/docs/research/cockpit-helmet-light/lamp16-pilot.jpg).

That test also showed a limit. A colored object that only reflects a white lamp, such as the pilot's orange helmet, loses light together with that lamp. Only a source that emits its own light gains when the fill lamps dim.

## What the looks need from the renderer

| Need | Why | Where |
|---|---|---|
| The exposure follows the scene and is correct on the first frame after a camera cut | The three looks differ by many stops, and the film cuts between them | [[auto-exposure]], issue [#4](https://github.com/alexispurslane/tertius/issues/4) |
| Bloom has the right amount for the brightness of its source, and it stays out of the exposure reading | The sunlit hull must bloom strongly and keep its shape | Issues [#2](https://github.com/alexispurslane/tertius/issues/2) and [#3](https://github.com/alexispurslane/tertius/issues/3) |
| Gray bounce light is held back | Shadows stay dark, so a colored tint can show in them | [[directional-light-volume]], issue [#42](https://github.com/alexispurslane/tertius/issues/42) |
| Colored bounce light passes in full, and a color gain can raise it | The neo-noir look needs colored spill in the shadows | Issues [#42](https://github.com/alexispurslane/tertius/issues/42) and [#20](https://github.com/alexispurslane/tertius/issues/20) |
| A surface that emits light sends all of that light on, gray or colored | (User, 2026-11-28) The rule about gray light is for scattered light only | Issue [#42](https://github.com/alexispurslane/tertius/issues/42) |
| The amount of colored light, and how far it reaches, does not change when only the camera moves | (User, 2026-11-28) A wash that jumps with the camera breaks the look | Issues [#42](https://github.com/alexispurslane/tertius/issues/42), [#22](https://github.com/alexispurslane/tertius/issues/22) and [#26](https://github.com/alexispurslane/tertius/issues/26) |
| One general rule for every scene | A rule made for one scene is a cheat, and it does not carry the look to the next scene | All lighting work |

## How to judge a change

Ask these questions about a change to light, exposure, bloom or the tone curve. Show the answer as pictures, and as a video where the fault shows over time.

**Space exterior**

1. Is space black?
2. Does the sunlit hull keep its shape under the bloom?
3. Is the bloom easy to see?
4. Does the frame look stark, with no gray haze between the hull and space?

**Bright interior**

1. Is the room evenly lit and neutral in color?
2. Do the pale surfaces keep their real colors, with no tint from the renderer?

**Dark interior**

1. Are the shadows dark?
2. Does colored light keep its hue on the surface that it reaches?
3. Does bright colored light stay colored, and not turn white in the tone curve or in the bloom?
4. Does gray light stay out of the shadows?
5. Does the wash stay the same when the camera moves?

**All three**

1. Does the look differ from a default renderer's picture of the same scene?
2. Does a cut from one look to the next show a correct exposure on its first frame?

## References

**NASA photographs** (public domain), as a start for the space look:

- [Docked in Space](https://www.nasa.gov/image-article/docked-space/): a shuttle at the station.
- [Space, Horizon, Endeavour](https://www.nasa.gov/image-article/space-horizon-endeavour/): Endeavour docked, against black space and Earth's horizon.
- [Shuttle docked at ISS, STS-114](https://commons.wikimedia.org/wiki/File:Shuttle_docked_at_ISS_STS114.jpeg): the nose of Discovery against black space, taken during a spacewalk.

**Film stills** for the neo-noir look. The [comment on issue #20](https://github.com/alexispurslane/tertius/issues/20#issuecomment-7242566876) names the frames to study in each gallery.

| Film | Gallery |
|---|---|
| Blade Runner 2049 (2017) | https://film-grab.com/2019/05/24/blade-runner-2049/ |
| 2001: A Space Odyssey (1968) | https://film-grab.com/2010/07/06/2001-a-space-odyssey/ |
| Fallen Angels (1995) | https://film-grab.com/2014/09/25/fallen-angels/ |
| Only God Forgives (2013) | https://film-grab.com/2014/01/14/only-god-forgives/ |
| Suspiria (1977) | https://film-grab.com/2013/03/12/suspiria/ |
| Skyfall (2012) | https://film-grab.com/2014/02/11/skyfall/ |
| Enter the Void (2009) | https://film-grab.com/2016/05/09/enter-the-void/ |

The gallery of 2001: A Space Odyssey also has white interiors (the station lounge, the white room at the end). They are a possible reference for the clinical look.

## Open points

The user did not confirm these readings:

1. **The muted color of the space look is a result of the low exposure.** This page takes it that no filter removes color. If the exposure and the tone curve alone do not give the muted look, the user decides what does.
2. **"Space is black" means no fill light at all** except what a surface in the scene sends, such as sunlight from the hull or from a planet.
3. **The clinical look uses white lamps and no tint from the renderer.** The user said "clinical" and "a lot of light". The rest is this page's reading.
4. **The film references for the clinical look** are this page's suggestion.
5. **The amounts are open:** the share of gray bounce light that passes (2% today) and the color gain (1 today). The user chooses them from pictures in issue [#42](https://github.com/alexispurslane/tertius/issues/42).

Not on this page yet: one reference frame from the game for each look. Add them after the user makes the choice in issue #42.
