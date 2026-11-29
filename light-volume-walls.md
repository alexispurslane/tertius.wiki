# Walls in the light volume

This page is the design for [#47](https://github.com/alexispurslane/tertius/issues/47). It builds on the fix of [#49](https://github.com/alexispurslane/tertius/issues/49) and leaves [#48](https://github.com/alexispurslane/tertius/issues/48) to its own change. The research behind it is `docs/research/volume-cell-limits/README.md` in the repository. The general description of the volume is [[Dynamic diffuse lighting and rough reflections|directional-light-volume]].

## The choice

The user chose on 2026-11-28: "okay, two sides, let's implement it". A wall has two sides, and the light on one side stays apart from the light on the other side. Opaque walls (candidate C of the research document) stay the fallback if the prototype fails.

## The model

Three sentences hold the whole design:

1. The volume keeps one light per cell and direction. It is the light at one fixed point of the cell, the cell's **reference point**.
2. A surface that lies between the reference points of two cells stops the light that moves between those two cells, and shows its own lit face in its place.
3. A surface of the volume reads the light from its own place by the same rule.

So every cell is on one side of each wall, and no cell holds light of two sides. A wall inside a cell acts as a wall between that cell and the neighbor cells on its other side.

Terms, each with one meaning on this page:

- **Cell**, **cell face**, **bucket**, **direction**: as in the research document. A bucket is the record of one of the six signed axis sides of a cell.
- **Reference point** of a cell: the point at 33/64 of the cell's width along each axis, measured from the cell's lowest corner. It is not the center, so that a wall at a round coordinate (the middle or the edge of a cell) never passes through it. The prototype started at 17/32. That made two mirrored faces on cell borders differ by 15%, and 33/64 removes the difference.
- **Plate**: one bucket seen as a flat piece of surface: its mean normal, its mean position and its oriented area.
- **Tap**: one of the four upwind cells that the sweep reads for a cell and a direction, with its weight (`sweepTap` in `volume.glsl`, from #49).
- **Link**: a tap together with the plates that lie between its two ends. A link has a **pass share** (the part of the upwind cell's light that arrives) and a **shown light** (the light of the plates that stop the rest).
- **Reader**: a cell face with surface, when the filter computes the light that arrives at it.

```mermaid
flowchart LR
  subgraph Capture
    A[area, oriented area,<br/>paint, glow] --> B[bucket]
    P[area × position<br/>NEW] --> B
  end
  B --> PL[plate of a bucket<br/>derived, not stored]
  PL --> LK[link of a cell and a tap:<br/>pass share, shown light]
  LK --> SW[sweep:<br/>the cell's light]
  LK --> FI[filter:<br/>light at a reader]
  SW --> FI
  FI --> BO[bounce, filtered]
```

## Why the store differs from candidate D of the research document

Candidate D kept two lights in a cell that holds a wall: the pair "enters, leaves" of the field. The design work found a case that two lights per cell cannot hold. The numbers are arithmetic, not measurements.

- **Two walls that meet inside one cell.** Take a closed box whose top wall and side wall meet inside a cell, and light inside the box that travels in direction (3, 1, 0) toward the side wall. With two lights, the cell has one wall, the top wall, and the light under it is one of its two lights. The side wall covers all of the space under the top wall, but only half of the cell's cross-section. So the cell stops half of that light and hands the rest to the cell outside the box. Every edge of a closed box is such a cell, unless the walls lie exactly on cell borders.
- **A floor that meets a hull.** That cell holds three spaces: the room above the floor, the room under it and the outside. Two lights cannot keep three spaces apart. This is the cockpit's own case in #47.
- **A slanted wall.** Two lights need a wall axis. A slanted wall crosses the taps of its own layer too, and those leak.

With walls between reference points, each of these cells is in one space, and each wall piece stops the links that cross it. The price is stated under "What this design does not do".

The user's choice does not change: a wall has two sides. What changes is where the second side is stored: in the next cell, not in the same cell.

## Who owns each piece of state

| State | Where it is stored | Who writes it | What it means |
|---|---|---|---|
| Area times position of a cell face's surfaces (new) | `SurfaceBucket.moment`, 16 bytes per cell face, 1,346,304 bytes in all | The capture (`volume_surface.frag`). The transfer to coarser grids (`volume_restrict.comp`) sums the children. | The sum, over the fragments of the cell face, of area × position in the cell. Divided by the area, it is the mean position. |
| The plate of a cell face | Not stored. `plateOf` derives it from `areaNormal` and `moment`. | — | Mean normal, mean position, oriented area. |
| The link of a cell, a direction and a tap | The transfer word of `field`, between the source pass and the sweep: three floats of shown light, four pass shares of 8 bits. The buffer does not grow. | The source pass (`volume_source.comp`), once per bounce. | Which part of each of the four upwind cells' light arrives, and the light that the stopping plates show. |
| The cell's light per direction | `field`, as today | The sweep (`volume_sweep.comp`) | The light at the cell's reference point. |
| The light at a reader | `bounce` and `filtered`, as today | The filter (`volume_filter.comp`) | The light that arrives at the cell face's surfaces. |

One function owns the one hard decision: `stopped` says how much of a straight path a plate stops. The source pass and the filter both call it through `linkTo`. No other code knows how a plate's cover is estimated.

## What causes each change

**The capture** adds, for each fragment that it adds to a bucket today, the fragment's area times its position in the cell.

**The source pass** writes the links. Today it writes one clear share per cell and direction:

```glsl
    float clear = 1.0 - min(1.0, max(front, back));

    vec4 transfer = vec4(source / max(1.0, front), clear);
```

where

- `front` = the area of the cell's surfaces that face along the direction, as seen along it, in cell faces.
- `back` = the area of the surfaces that face against the direction, as seen along it.
- `clear` = the share of the entering light that passes the cell, the same for all four taps.
- `source` = the light that the cell's own surfaces send in this direction.

In the design, the source pass computes for each of the four taps, from the plates of every cell that the tap's straight path can pass (the box of cells between its two ends: 2, 4 or 8 cells):

- `toward` = the summed stopped share of the plates that stop the path and face the cell's reference point.
- `away` = the summed stopped share of the plates that stop the path and face away from it.
- the tap's pass share = `1 − min(1, max(toward, away))`.
- the tap's shown light = the outgoing light of the plates that face the reference point and send light along the direction. Each plate counts with its stopped share times the share that the plates after it on the path let through, and the sum is divided by the larger of 1 and the sum of those shares.

The order along the path is part of the rule. The prototype first showed a plate's light to the path's end whenever the path crossed the plate, and a closed box then lit the cells beside it: the path crossed the far wall's lit inner face first and a side wall after it. A plate's light reaches the path's end only through the plates that the path crosses after it.

These are today's two formulas, applied to one tap in place of the whole cell. For one flat wall along an axis, the stopped shares of the four taps, each times its tap's weight, add up to today's `1 − clear`, so the volume as a whole stops the same amount of light as today. It stops it on the taps that cross the wall, not as an equal part of every tap.

**The sweep** uses the link. Today:

```glsl
            vec4 outgoing = min(incoming * transfer.a + vec4(transfer.rgb, 0), vec4(65504));
```

where

- `incoming` = the weighted sum of the four upwind cells' light.
- `transfer.a` = the clear share. `transfer.rgb` = the cell's own light.
- `outgoing` = the light that the cell hands on.

In the design, each tap's term is multiplied by that tap's pass share before the sum, and the shown light is added once. The result is the cell's light. The sweep's shared memory holds one light per cell of the last two slices, as today.

**The filter** computes the light at a reader. It keeps the across-face read of #49: only the taps that lie across the reader's own axis, with their weights scaled to add up to 1. Each kept tap now goes through a link from the reader's own point (its mean position, moved a small step along its normal) to the upwind cell's reference point. A share that a plate stops shows that plate's light if the plate faces the reader and sends light along the direction. A stopped share that shows nothing leaves the weights, as the taps of the reader's own layer do in #49. A reader never shows itself.

## Signatures

New and changed GLSL. The ticket lead can change a detail when the code shows a better one, and reports the change.

```glsl
struct SurfaceBucket
{
    ivec4 areaNormal; // unchanged
    uvec4 color;      // unchanged
    uvec4 emission;   // unchanged
    ivec4 moment;     // new: xyz = sum of area × position in the cell, w unused
};

// The reference point of every cell, in cell widths from the cell's lowest corner.
const vec3 CellReference = vec3(33.0 / 64.0);

struct Plate
{
    vec3 normal; // unit mean normal of the cell face's surfaces
    vec3 point;  // their mean position, in cell widths from the lowest corner of the plate's cell
    vec3 area;   // their oriented area in cell faces
};

// The plate of the cell face `side` of `cell`. False if the cell face holds no surface or `cell` lies outside the grid.
bool plateOf(int level, ivec3 cell, int side, out Plate plate);

// The share, 0 to 1, of a straight path from `a` to `b` that `plate` stops. Both points are in cell widths from the
// lowest corner of the plate's cell. 0 if `a` and `b` lie on the same side of the plate's plane.
float stopped(Plate plate, vec3 a, vec3 b);

// The outgoing light of the cell face `k` in the bounce `bounceNumber`. Today's expression of volume_source.comp.
vec3 outgoingLight(int k, uint bounceNumber);

// What arrives along `direction` at the point `at` of cell `c` through the tap at `offset`.
// a = the share of the upwind cell's light that arrives. rgb = the light that the stopping plates show.
// `dark` = the share that plates stop without showing light. `reader` = the reader's own bucket, or -1.
vec4 linkTo(int level, ivec3 c, vec3 at, ivec3 offset, int direction, uint bounceNumber, int reader, out float dark);
```

Units of `moment`: area in 1/4096 of a cell face, as `areaNormal`, times position in 1/256 of the cell's width. The transfer to coarser grids takes a quarter of the children's sums, as it does for area, and moves each child's position into the parent's cell.

The starting rule of `stopped`, for a plate whose largest area component is on axis `a`:

1. If `a` and `b` lie on the same side of the plane through `point` with `normal`, the result is 0.
2. The plate is taken as a rectangle in its plane, around `point`, that reaches the nearer border of the cell on each of the two other axes. If the path crosses the plane outside that rectangle, the result is 0.
3. Otherwise the result is the plate's cover inside the rectangle: `|area[a]|` divided by the rectangle's area, at most 1.

A wall that fills its cell gives 1 on every link that crosses it. A wall that ends inside the cell stops the links on its own part and none beside it. A small patch in the middle of a cell gives its share of the cell face, which is today's behavior.

## The sweep's working memory

The research document named a hard limit for candidate D: two lights per cell double the sweep's shared memory from 10,368 to 20,736 bytes, above the 16,384 bytes that Vulkan guarantees.

Settled: this design keeps one light per cell, so the shared memory stays at 10,368 bytes. It works on every device without a check. The cost is zero.

If the two-lights store ever returns, the answer is half floats in the shared memory: two lights of four half floats are 16 bytes per cell, 10,368 bytes again, for one pack and one unpack per tap. That also needs no device check.

## Settled decisions

1. One light per cell and direction. Walls act between reference points.
2. The reference point is the same in every cell and is off the center, at 33/64.
3. A bucket is one plate. A cell face with surfaces of different tilt or place has one mean plate.
4. The shares of several plates on one link add up, with a limit of 1, separately for plates that face the receiving point and plates that face away, as `front` and `back` do today.
5. The reader keeps the across-face read of #49 and its function `sweepTap`.
6. The field keeps its layout in this change. Its "entering" half then equals its "leaving" half, and a later change can remove it (3.6 MB).
7. The links are computed in the source pass in the prototype. The final build computes them once per frame, per cell and neighbor, in a pass of its own, with a sorted list of hits per link, and it skips every cell whose 3 × 3 × 3 neighborhood holds no surface. The numbers behind this: on the Linux card the two source passes hold 0.39 ms of the volume's 1.33 ms, and the prototype's source pass reads about 93 buckets per cell and direction, against 6 before.
8. A fine cell at its grid's edge reads the coarser grid's light at its own reference point, through the coarser cell's links.
9. A point exactly on a plate's plane counts as in front of it.

## Acceptance conditions

The tests come first and they are the definition. They are GPU tests in `tests/Tertius.Rendering.Tests`, written red on the head of #49, each at the three cell sizes unless a line says otherwise. Each bound is a share of the light on the lit side, by arithmetic where an exact value exists.

1. A closed box with an emitter on its inside wall gives no light outside. The box's walls lie inside cells, so that every edge and corner of the box is a cell with two or three walls. A second case puts the walls on cell borders, and a third shifts the box by an odd part of a cell on one axis. The test takes the largest value of every cell face that reads outside the box. The same scene as a picture, summed over the floor and the outer faces around the box, is a test of the screen pixel's read, which #52 changes: until then it has a measured bound.
2. A single-sided sheet: a surface behind its back takes no light from its front.
3. A surface that stands on a thin floor, inside the floor's cell, reads the light of its own side. One case has the floor below the cell's reference point and one above it. The bound holds for the cell face that holds the surface. The screen pixel on that surface is measured and belongs to #52.
4. A wash along a wall keeps its light against arithmetic. Today the next cells of the wall stop about 40% of it.
5. A slanted wall, two walls in one cell, and a wall that ends inside a cell do not create or lose light beyond a bound. The prototype measures each and the test states the measured bound.
6. Nothing steps when the camera moves the grid by one cell: a crossing film of one wall scene, with the largest change of one frame.
7. The tests of #49 and the known-answer tests of the volume stay green.
8. The picture of the result: the 1:41 cockpit shot with glow sent in full and the shuttle as it is on `main`, beside the same shot today. The cabin floor must not rise (the Expected section of #47: at most 3.5 levels).

## What this design does not do

- **The screen pixel's read.** A pixel blends 8 cells. It takes a cell's light also where a wall lies between the pixel and that cell's reference point, and it takes the lobe of a cell face with surface also where the pixel lies on the other side of that surface. A reader of the volume does not have this fault, because it reads from its own place. Measured in the prototype: on the dark side of a thin wall, a band 0.75 cells wide shows 0.90 of the lit side's light at its far edge, falling to 0 at half a cell from the wall, where the read before this design showed 0.79 falling to 0.08. Under a closed box, a floor pixel shows up to 12% of the emitter's light. This is [#52](https://github.com/alexispurslane/tertius/issues/52).
- **A wall that moves through a still grid.** When a wall passes a cell's reference point, that cell changes its side. The largest step of one frame is 0.046 of the wash at the 0.25 m and 1 m grids and 0.065 at the 0.5 m grid. When the camera moves the grid, no reference point moves in the world, and nothing steps.
- **A wall thicker than the reference points' spacing allows.** A cell whose reference point lies inside a solid wall keeps a light of its own, fed only along the wall. No surface reads it, but a pixel beside the wall can, as above.
- **Cover is an estimate.** A plate knows its area, its mean place and its tilt, not its outline. The rectangle rule is exact for a wall that ends on a straight line along an axis, and an estimate elsewhere.
- **#48.** A reader still weights the directions by the cell face's axis in the final pass. The change for #48 (the surface's own normal) is separate and fits the same reader.
- **Receivers that the capture does not hold**, such as glass.
- **#50**, the 0.708 share of the lights after the first.
- **Frame time.** The Mac cannot judge it. A later paid Linux job measures #49, #48 and #47 together.

## Order of the work

1. The tests, red for the right reason.
2. A prototype behind one switch, with three pictures: the closed box, the cockpit floor, the wall wash.
3. A stop: the ticket lead reports the tests, the pictures and the answers to the open questions before the final build.
4. The final build with coverage, mutants, the whole Rendering suite, `ARCHITECTURE.md` and one review.

Open questions that the prototype answers:

1. Does the rectangle rule close the box's edges and corners at every cell size, and what does it lose at a wall's end?
2. How far do the known-answer tests of #49 move, now that a surface's light enters through links?
3. How wide and how strong is the band on a wall's thin side?
4. How many plate tests does a frame of the deck and of the cockpit need?
