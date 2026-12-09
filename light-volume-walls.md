# Walls in the light volume

This page is the design record for [#47](https://github.com/alexispurslane/tertius/issues/47): the layer rule that shipped, and the two designs that were built before it and parked. It builds on the fix of [#49](https://github.com/alexispurslane/tertius/issues/49) and leaves [#48](https://github.com/alexispurslane/tertius/issues/48) to its own change. The research behind it is `docs/research/volume-cell-limits/README.md` in the repository. The general description of the volume is [[Dynamic diffuse lighting and rough reflections|directional-light-volume]]. The design that replaces the light volume's sub-voxel marks with planes is the last section, "Planes per cell (#146)".

## What ships: the layer rule

The user chose the layer rule on 2026-11-29, after the two designs below were built and parked. It is on `main` since 2026-11-29: pull request [#69](https://github.com/alexispurslane/tertius/pull/69) merged as c0b1d63bf, and #47 is closed. Its known limit is [#68](https://github.com/alexispurslane/tertius/issues/68). The rest of this page describes the two parked designs: the walls (plates and links) and the opaque walls.

### The model

For each cell and each of the 32 directions, the sweep blends the light of up to four upwind cells. This page calls each of them a tap. A layer is the sheet of cells that share one coordinate on an axis.

- **Who decides that a cell is a wall cell:** the source pass. A cell is a wall cell on an axis when one of its cell faces on that axis covers at least 0.9 of the cell's cross-section.
- **Where that is stored:** in three sign bits of the value that the source pass hands to the sweep. That value is a sum of light and is never negative, so its sign bits were free. There is no new buffer and no extra read.
- **What it causes in the sweep:** a wall cell drops the taps whose offset along the wall's axis is not 0, which are the taps that arrive across the layer. It keeps the taps that arrive along the layer. No weights are made whole again, so the dropped share is the light that met the wall. Where the wall's axis is the direction's major axis, every tap is dropped.
- **The clear share:** for the kept taps, the wall's own two cell faces do not count in the clear share (the part of a direction's light that a cell lets pass). The cell's other cell faces count as before.
- **The sign argument:** all 32 directions have a component on every axis. Inside a wall's layer, light that moves away from a face and did not come across the layer is on that face's side. So the direction's sign stands in for the record of sides that a cell does not have.

One function, `tapCrossesAxis(offset, axis)`, states which taps cross an axis. The read of #49 uses it to keep taps: a cell face with surface reads only the taps across its axis. The sweep uses it to drop taps: a wall cell passes on only the taps along its layer.

### What it measures

`main` is 4163e5a3b; the layer rule is 97997790c. Test values are shares of the value by arithmetic unless the row says otherwise.

| Measure | `main` | Layer rule |
|---|---|---|
| Light through a wall, tilted along it (share that passes) | 0.433 | 2.9e-4 |
| Light through a wall, across it, 0.25 / 0.5 m cells | 1.03e-3 / 4.1e-4 | 1.6e-5 / 1.8e-5 |
| Wash along a wall | 0.454 to 0.458 | 0.511 to 0.518 |
| Slanted wash | 0.422 to 0.427 | 0.428 to 0.430 |
| Corner | 0.387 to 0.390 | 0.375 to 0.379 |
| Wall's end | 0.483 to 0.522 | 0.521 to 0.558 |
| Light behind a wall's end | 0.052 to 0.057 | 0.059 to 0.063 |
| Large emitter near a receiver | 0.9127 | 0.9932 |
| The volume pass's time on Linux, RTX 2000 Ada, gray box at 1920 × 1080 (`main` cfb6320d2, the rule at 5b1fb40c2, 5 runs each in one job) | 1.333 ms | 1.318 ms |
| The sum of the GPU passes per frame in that job, median | 8.443 ms | 8.429 ms |
| The volume's time on the Mac's deck, as information only | 3.88 to 3.89 ms | 3.91 to 3.93 ms |
| Timing deck, floor in front of the camera, fixed shuttle (8-bit red) | 71.9 | 10.7 darker |
| Cockpit at 1:41, overhead panel / right wall / dark canopy, fixed shuttle | | 6.8 / 5.3 / 0.7 darker |

The table of the opaque walls' trial below gives the same rows for the two parked designs.

### The two parts pull against each other

A second run kept the clear share of `main` on the kept taps. It shows what each part does alone:

| Region or test | Layer rule | With the clear share of `main` | Opaque walls |
|---|---|---|---|
| Wash along a wall | 0.511 to 0.518 | 0.454 to 0.458, as `main` | 0.374 to 0.375 |
| Corner | 0.375 to 0.379 | 0.335 to 0.338 | 0.328 to 0.329 |
| Large emitter | 0.9932 | 0.9127, as `main` | 0.8430 |
| Timing deck, floor in front (levels from `main`) | -10.7 | -21.9 | -23.5 |
| Old shuttle's cockpit, overhead panel (levels from `main`) | +15.5 | -24.1 | -23.2 |

Dropping the taps across a layer darkens the deck's floor by about 22 levels, as the opaque walls did. The clear share gives about 11 back, by passing light along every wall's layer undimmed. The stronger wash, the large emitter at 0.993 and the old shuttle's brighter panel are one mechanism. No trace shows how much of the deck's lost light was false: a replay of the bands of floor at the walls' feet explains only a few percent of their loss.

### The known limit

The sign argument holds for the light that the wall itself sends. It fails for another source inside the wall's own layer on the wall's other side, such as a lit floor that meets the wall inside the wall's cell. That light passes the wall, and the clear share lets it pass undimmed. This is [#68](https://github.com/alexispurslane/tertius/issues/68).

- On the fixed shuttle the cockpit keeps about 10 of the overhead panel's 17 false levels and 5 of the dark canopy's 6.
- On the old shuttle (sha256 `796463e0bfdf`) the cockpit's overhead panel is 15.5 levels brighter than on `main`.
- Which layer a surface lies in depends on the cell borders, and they move with the camera. On a walk through the shuttle's corridor the rule has one pop of its own, about 6 levels at a move of the 0.5 m grid, with the old shuttle and with the fixed one alike. On the fixed shuttle's deck it has none, and at a move of the 1 m grid its steps are the same as those of `main` or smaller. The steps of `main` itself are [#67](https://github.com/alexispurslane/tertius/issues/67).
- A slanted wall reaches 0.9 on no axis and stays as on `main`.

The user saw the deck's video, the old shuttle's corridor video, the pop's frames and the table of the two parts, and accepted the limit with the rule. The take that shows the same pop with the fixed shuttle came after that choice.

## Status: parked on 2026-11-29

This design is built on the branch `t3/light-volume-wall-sides` and is not merged. The project orchestrator parked it on 2026-11-29. The branch stays on the remote, and pull request #55 is closed unmerged. The fallback, opaque walls, was tried on 2026-11-29 and does not ship either (see "The fallback that was tried" below). The layer rule above followed them and ships.

**The three inputs of the decision**, all on the content that the user runs: `main` at 4163e5a3b against the branch at 3b4b2e8e3, with the fixed shuttle (sha256 `5fa69fb0be66`) from the shared content root.

1. **The gain.** No region of any shot gets brighter. The walls remove false light in the cockpit at 1:41 (the overhead panel 17 levels, the right wall 7, the dark canopy 6) and on the right wall of the timing deck's cabin. Seven station rooms of the film do not change. The brighter washes that the tests measure (a wall's wash at 0.95 of the arithmetic against 0.45, a corner at 0.88 against 0.39) need a wall that a glowing surface lights from beside it, and the film has no such interior. The shuttle's asset fix had already removed most of what showed as the fault of #47 in the cockpit: about 30 levels.
2. **The loss.** The largest visible change is on the timing deck: the cabin's floor in front of the camera loses 30 of 72 levels. A split of the lost volume light by the plate that sends it gives about 40% real light, about 43% false light that `main` carries through surfaces, and 17% not resolved. The real part comes down from two lit faces of the cabin's ceiling frame, which send on no stored link (the limit "A lit plate that sees no end" below). The split rests on one straight line per plate, so its sureness is medium.
3. **The cost.** On the Mac's deck the link pass takes 3.25 ms as built and 2.62 ms in its best measured form, where all link work must fit in about 0.57 ms to keep the volume within 1.0 ms of `main`. The stored links of decision 12 would bring the volume to an estimated 7 to 9 ms against 3.93 ms on `main`, with 13.8 MB of new buffers.

The numbers are in the comments of #47 from 2026-11-29 and in the sections "The cost against main before hardening" and "What this design does not do".

**Two open design questions.** Each needs a design of its own before the walls can give a picture that is no worse than `main`:

- A lit plate that sees no end sends nothing. It needs a way to send its light where its own side is open. On the timing deck 385 of 5,390 lit plates send on no stored link.
- The link pass's cost. Each of about 1 million plate tests per frame derives its plate again. Stored derived plates, links built less often than every frame, and fewer links are not priced.

**What would reopen it:** content with interiors that glowing surfaces light, where the washes and the leaks through walls are seen, and a design for both questions.

**What stays:** the design works by its tests (154 green on the branch). The record of its decisions is this page. The issues #59 (the lit plate that sees no end) and #60 (the slanted wash at 0.72) describe faults of this design and not of `main`; they are closed, and their numbers stay in the limits below. The screen pixel's read as the third reader (#52) is parked with the links that it reads.

### The fallback that was tried: opaque walls

Opaque walls are candidate C of the research document. The trial is on the branch `issue-47-opaque-walls` (head 2619205e1, from `main` at 4163e5a3b). It is not merged and has no pull request.

**The rule.** The trial changes 15 lines of the source pass (`volume_source.comp`). A cell face is a wall across its cell when its surface covers at least 0.9 of the cell's cross-section on the face's own axis. In such a cell, every direction that crosses the wall's plane (cosine to the plane's normal above 0.05) gets a clear share of 0, which means that no light passes. `main` stops such a direction only by the wall's area as that direction sees it, so a direction tilted along the wall keeps most of its light.

**The tests.** Each value is a share of the value by arithmetic, unless the row says otherwise. `main` is its own build at 4163e5a3b. The parked walls are the branch `t3/light-volume-wall-sides` at its final head.

| Test | `main` | Opaque walls | Parked walls |
|---|---|---|---|
| Light through a wall, tilted along it (share that passes) | 0.433 | 2.9e-4 | not run |
| Light through a wall, across it (share that passes) | 1.03e-3 | 1.6e-5 | not run |
| Wash along a wall | 0.454 to 0.458 | 0.374 to 0.375 | 0.945 to 0.952 |
| Slanted wash | 0.422 to 0.427 | 0.395 to 0.399 | 0.721 to 0.726 |
| Corner | 0.387 to 0.390 | 0.328 to 0.329 | 0.878 to 0.884 |
| Wall's end | 0.483 to 0.522 | 0.429 to 0.469 | 0.880 to 0.974 |
| Light behind a wall's end | 0.052 to 0.057 | 0.043 to 0.049 | 0.114 to 0.128 |
| Closed box, walls inside cells / on cell borders (share of the inside light) | 1.47e-5 / 3.96e-8 | 9.7e-6 / 3.73e-8 | 8.7e-8 / 0 |
| Box on a floor 1.6 cells under it, largest value at the three cell sizes | 0.141 / 0.141 / 0.035 | 0.135 / 0.135 / 0.027 | 0.122 / 0.122 / 0.021 |
| Large emitter near a receiver | 0.9127 | 0.8430, outside its bound of 0.90 to 1.05 | not affected |

**The cost.** None that the Mac trace of the deck can see: the frame span is 23.65 ms against 23.65 ms and 23.55 ms against 23.62 ms, and the volume takes 3.92 ms against 3.93 ms.

**The pictures**, the trial minus `main`, red channel, 8-bit levels, mean of 120 frames, fixed shuttle:

| Region | Opaque walls | Parked walls |
|---|---|---|
| Cockpit at 1:41, overhead panel | -6.1 | -17.5 |
| Cockpit, right wall | -0.4 | -7.1 |
| Cockpit, dark canopy | -1.5 | -6.1 |
| Timing deck, floor in front of the camera (71.9 on `main`) | -23.5 | -30.2 |
| Timing deck, left hull wall (46.3) | -8.5 | -7.6 |
| Timing deck, lit right wall (75.0) | -12.9 | -13.8 |
| Station terminal, every region | within 0.1 | 0 |

**Why it does not ship.**

- It dims every wash along a wall: 0.456 to 0.375 along a wall (18% less), 0.388 to 0.329 in a corner (15% less), 0.913 to 0.843 for a large emitter near a receiver. The cause is in the rule itself: a surface that spans its cells is a wall across them, so the row of cells that it lies in no longer adds up the light that the surface sends along itself at a grazing angle. A variant that exempts emitting cell faces brings the large emitter back to 0.91275. It is no repair, because every lit wall is such a source in the bounce passes.
- The timing deck's floor gets 23.5 levels darker, and at most about 13 levels of its light on `main` are shown to be false. A replay of the rule on the deck's dump, with the plates' bounce light held, explains a fall of 15% of the floor's read, and the take loses about half of the floor's linear light. So most of the loss comes through the dimmer bounce light of the deck's own walls and ceiling, which is the same loss as in the washes.
- On the fixed shuttle it removes about a third of the false light on the cockpit's overhead panel and almost none elsewhere. On the old shuttle (sha256 `796463e0bfdf`) it removes much more: 23.2 levels on the overhead panel and 12.3 on the whole frame.

**What is left on `main`.** `main` carries light through a full-cover wall along the row of cells that the wall lies in: 0.433 of it in the test above. On the fixed shuttle this shows as about 17 levels on the cockpit's overhead panel, 7 at the right wall's foot and 6 on the dark canopy. The test goes to `main` with [#63](https://github.com/alexispurslane/tertius/issues/63) as a skipped test that names #47. A design that repairs it must neither lose the light of a plate that sees no end nor dim a wall's own wash, at a cost near that of `main`.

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
- **Link**: a tap together with the plates that lie between its two ends. A link has a **pass share** (the part of the upwind cell's light that arrives) and a **sent light** (the light that plates send to the link's end).
- **Reader**: a cell face with surface, when the filter computes the light that arrives at it.

```mermaid
flowchart LR
  subgraph Capture
    A[area, oriented area,<br/>paint, glow] --> B[bucket]
    P[area × position<br/>NEW] --> B
  end
  B --> PL[plate of a bucket<br/>derived, not stored]
  PL --> LK[link of a cell and a tap:<br/>pass share, sent light]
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
| The link of a cell, a direction and a tap | The transfer word of `field`, between the source pass and the sweep: three floats of sent light, four pass shares of 8 bits. The buffer does not grow. | The source pass (`volume_source.comp`), once per bounce. | Which part of each of the four upwind cells' light arrives, and the light that the stopping plates show. |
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
- the tap's sent light = the sum, over the plates that send to the tap's end, of the plate's area share of the cell face times its outgoing light. A plate sends to the end when the tap's path crosses the plate's plane from behind the plate to its front inside the plate's column (inside the plate's cell in the two axes other than the plate's largest area axis, at any depth along that axis), the plate faces along the direction, and the plate's own place sees the end: the straight path from that place to the end hits no other plate's rectangle. The sent shares of one link add up to at most 1, and a larger sum scales them all down to 1. The sent share is taken from the light that passes, so the pass share is the smaller of the rectangle's pass share and 1 minus the sent share.

**The sending amount.** The link pass does not know the travel direction, so a link's sent share is the plate's area share on its own axis. The sweep knows the direction. When it reads a link, it multiplies each plate's sent light by the plate's scale for that direction:

```
scale(A, direction) = max(0, A · step / max|step|) / Σ_i w_i · max(0, A · p_i)
```

where

- `A` = the plate's area normal: its unit normal times its area, in cell faces.
- `step` = the direction's step vector, in cells.
- `max|step|` = the largest absolute component of `step`, which is the step along the direction's major axis.
- `i` = one of the direction's four upwind taps.
- `w_i` = the weight of tap `i` in the sweep's sum. The four weights add up to 1.
- `p_i` = the path vector of tap `i`: from the upwind cell's reference point to the cell's own, in cells (1 along the major axis, 0 or 1 along each other axis).
- The numerator = the amount that a flat diffuse emitter with the area normal `A` sends along the direction, in the sweep's unit. It is the source rule of `main`.
- The denominator = the mean of the unscaled amount over the places that the plate can have in its cell. The lattice lines of tap `i` cross the plate's plane inside its column `|n · p_i| / |n[axis]|` times per place, and each crossing sends `|A[axis]|`, so tap `i` gives `w_i · |A · p_i|` where it crosses from behind.
- Where the denominator is 0, no tap crosses the plate from behind, the numerator is 0 too, and the scale is 0.

So the link decides which cells a plate's light goes to, and the scale decides how much goes along each direction. For a plate that is aligned with an axis, the scale is exactly 1, because the four tap weights already carry the projection. For a tilted plate, the sum of the taps that cross from behind is larger than the projected area, and the scale is below 1. The scale adds no bytes to the link or the cell.

Stopping and sending are two questions with two tests. A plate stops a path where the path hits its rectangle, which is a test of one point and keeps a closed box closed. A plate sends by its area, because a direction stands for a cone of about 20 degrees and a plate fills that cone by the share of the cell face that it covers. The prototype used the rectangle for both. A strip that covered half a cell then gave 0.92 of its light to the paths that hit it and nothing to the others, and the coarser grid lost its light for every direction whose paths passed beside it. The test of what the plate's place sees keeps the box closed: an inner face in a corner cell does not send to a path's end beside the box, because the perpendicular wall lies between. It also gives the order along a path with no rule of its own, because a plate behind another plate does not see the end. One function, the pass share of a straight path between two points, answers every question of the form "does this point see that point": the links, the readers, the sending, and the plate bit of #52.

These are today's two formulas, applied to one tap in place of the whole cell. For one flat wall along an axis, the stopped shares of the four taps, each times its tap's weight, add up to today's `1 − clear`, so the volume as a whole stops the same amount of light as today. It stops it on the taps that cross the wall, not as an equal part of every tap.

**The sweep** uses the link. Today:

```glsl
            vec4 outgoing = min(incoming * transfer.a + vec4(transfer.rgb, 0), vec4(65504));
```

where

- `incoming` = the weighted sum of the four upwind cells' light.
- `transfer.a` = the clear share. `transfer.rgb` = the cell's own light.
- `outgoing` = the light that the cell hands on.

In the design, each tap's term is multiplied by that tap's pass share before the sum, and the sent light is added once. The result is the cell's light. The sweep's shared memory holds one light per cell of the last two slices, as today.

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
10. A plate has one place, its mean point a step in front of it. It reads there and it sends from there. It sends by its area share to each link's end that its place sees, where the link's path crosses its plane inside its column (section "What causes each change"). This is form (e) of the section "Forms of the sending rule that were tried". Two earlier forms failed. Showing a plate's light where a path hits its rectangle lost the light of a strip beside the paths, and four tests of #22 failed. Showing it by area on every path that crosses its plane, without the test of what its place sees, opens a closed box at its corners. The amount that goes along each direction is the amount of a flat diffuse emitter: the sweep scales each sent share so that a plate sends its area projected on the direction, on average over the plate's places in its cell (section "The sending amount that was chosen"). Form (e) without the scale sent up to 6.4 times too much from a tilted plate at a grazing direction, and the shuttle's nose lamps showed it as block-shaped bright patches above them.
11. A plate's extent is decided once, from the six plates of its cell. The capture samples each cell face at 4 × 4 points, so it knows a plate's plane exactly and its edges only to one sample. Where another plate's plane crosses the plate's plane within one capture sample of an edge that lies inside the cell, that plane is the edge. A plate that meets the plate by sides (each in front of the other, or each behind the other) wins, and otherwise the nearest plane wins. An edge on the cell border stays, because the estimate put it there as an assumption and not as a measured end. Without this rule a rectangle reached up to a quarter cell too far or stopped short at a corner of a closed box, and the box leaked 0.045 and 0.032 of its inside light.
12. The link pass owns every link. A link has two ends, and the model has three kinds of end: a cell's reference point, a plate's place, and a fine cell's entry point at its grid's edge. The link pass computes every link of every kind once per frame, and the sweep and the filter only read stored links. The function that tests plates on a path is compiled only into the link pass, so that no other shader can compute a link. The prototype stored only the links between two reference points and computed the other two kinds live in the sweep and the filter, which cost about 100 times the sweeps' time of `main` on the Mac (section "The cost against main before hardening"). The store grows by 13.8 MB:
    - **Reader links:** for each cell face, 9 links of 16 bytes from the reader's place to the upwind cells across the face, 144 bytes per cell face and 12.1 MB with a slot for each of the 84,144 cell faces. A reader's link does not depend on the direction. A reader reads its slot only where the cell's facts say that the cell face holds surface. In the shuttle's cockpit 5,732 cell faces hold a plate, so about 93% of the slots are empty. An index of the cell faces that hold surface is a known later option, if the Linux measurement shows a cost.
    - **Edge links:** for each cell at its grid's edge, each direction and each tap whose upwind cell lies outside the grid, one transfer of 16 bytes, 1.7 MB for the 106,048 entries. Each bounce's source pass folds the four links on the coarser grid into it, as it folds the field's links.

## Forms of the sending rule that were tried

A plate stops a path where the path hits its rectangle. That part did not change. Five forms of how a plate sends its light were measured on 2026-11-28, on the GPU or in a Python replay of the link code that reproduces the GPU's numbers on buffer dumps.

| Form | Closed boxes, worst case (< 1e-3) | Red strip alone, share of `main` | Slanted wall wash (arithmetic = 1) | A wall's end |
|---|---|---|---|---|
| The code before the walls | open at the cell level (see the note below) | 1 | 0.42 | 0.48 to 0.52 |
| (a) A plate shows its light where a path hits its rectangle, with the order along the path | 0 with the corner rule | 0 | 0.80 | 0.766 |
| (c) A plate sends its whole area share of the cell face, where a path crosses its plane inside its cell and its own place sees the path's end | 1.8e-4 | 0.91 | 0.64 | 0.88 to 0.97 |
| (d) A plate sends the share of a cell-sized footprint around the crossing point that its rectangle covers | 4.9e-5 | 0.77 | 0.69 to 0.77 | not measured |
| **(e) The rule: form (c), but the crossing can lie anywhere in the plate's column, at any depth along the plate's largest area axis** | 1.8e-4 | 0.91 | 0.78 | 0.88 to 0.97 |
| (s) No sending by links: the source rule of `main` per cell, with the stop test | 1.78 | 1 | far below | not measured |

- Form (a) loses every plate that lies beside the paths, such as a strip 0.23 m wide in a 0.5 m cell. The coarser grid then has none of its light.
- Form (c) loses a part of a slanted wall's light. The cells cut a slanted wall into two pieces along its largest area axis, and only the piece of the crossing's cell sends. Form (e) removes that restriction and changes no other value of form (c). The replay predicted 0.775 for the slanted wall, and the GPU gives 0.776 to 0.781.
- Form (d) moves the light of a half strip half a cell to the side, because the footprint is centered on the crossing point and not on the cell.
- The row "The code before the walls" is the branch with the walls switched off. The own build of `main` at 4163e5a3b gives the same values for the wall wash (0.454 to 0.458), the slanted wash (0.422 to 0.427), the corner (0.387 to 0.390) and the wall's end (0.483 to 0.522), measured on 2026-11-29 with the tests copied into an export of `main`.
- "Open" for the closed boxes is the cell-level test, which reads the stored light of the cell faces outside the box. `main` cannot run it, because it needs this design's buffer reads. By the picture, the boxes of `main` pass: the box with its walls inside cells shows 1.5e-5 of its inside light outside, and the box with its walls on cell borders 4e-8, against the bound of 1e-3. The fault of `main` shows in the box on a floor 1.6 cells under it, where the largest floor pixel reads 0.14 against this design's bound of 0.13, and in the shuttle, where the nose lamps' light reaches the cockpit through the hull.
- Form (s) shows that the built code has no half-way form. A cell's own source puts the light of a box's inside at a reference point outside the box. Stopping by links needs sending by links.
- A plate that covers half of a cell face and is hit by a path passes nothing and sends half. The same plate beside the path passes half and sends half. The first case loses the passing light on purpose, so that a box is closed. Measured at a wall's end, form (c) still keeps more light than form (a), 0.88 against 0.766, because the paths beside the wall now get its light.

### The sending amount that was chosen

Form (e) says which links a plate sends on. As first built, it sent the plate's area share on its own axis on each of them, whatever the travel direction. That is right for a plate that is aligned with an axis and wrong for a tilted plate. The lamp stills of the shuttle's nose found the fault on 2026-11-29: in the 0.5 m grid, the stored light stepped hard between columns of cells, with the brightest column straight above each lamp. No test had a small tilted emitter, so the tests did not see it.

The reference is the source rule of `main`, `max(0, A · step) / max|step|`. It equals the amount of a flat diffuse emitter in all 32 directions, by derivation and by a check in code at three tilts.

Four forms were tried in the replay, for one small plate at three tilts: aligned with an axis, tilted 30 degrees, and the starboard lamp's normal (0.41, 0.26, −0.87). Each value is a share of the right amount.

| Form | Whole sent power over the 32 directions | Largest ratio of one direction | Stored light above the lamp against its inboard neighbor (middle still; `main` 2.09 times) |
|---|---|---|---|
| (e) as first built | 1.000, 1.034, 1.057 | 1.000, 1.898, 6.412 | 3.66 times |
| Q0: the share on a link is the area projected on the link's path, where positive | 1.000, 1.187, 1.185 | 1.000, 1.713, 2.730 | 2.96 times |
| Q: Q0, scaled per direction and per end cell to the amount of `main` | 1.688, 2.079, 2.079 | 2.500, 3.047, 3.201 | 1.95 times |
| **qe, the rule: the shares of (e), scaled at the sweep's read by the plate's scale for the direction** | 1.000, 0.988, 0.997 | 1.000, 0.996, 1.011 | 2.34 times |

- Q0 sends 18% too much power from a tilted plate, which is outside the accepted 15%, and up to 2.7 times too much along one direction.
- Q overcounts. One plate's crossings for one direction land in up to four end cells, and each of those cells got the full amount of `main`. Even an aligned plate then sends 1.69 times the right amount.
- No form sends where the right amount is 0.
- Every form that works by crossings keeps a spread by the plate's place in its cell. One plate in one cell sends 0.81 to 1.42 of the mean along a direction under qe. A surface that spans many cells averages the spread out.
- The wash along a slanted wall reached 0.78 under (e) as first built, and a part of that was the excess at grazing directions. With the right power it is 0.72 to 0.73 on the GPU. The rest of the loss against arithmetic is [#60](https://github.com/alexispurslane/tertius/issues/60).

**The fallback.** Opaque walls (candidate C of `docs/research/volume-cell-limits/README.md`) stay the fallback. That candidate is a separate, small change of the source pass of `main`. It uses none of the link code, and none of the columns above is measured for it.

## Acceptance conditions

The tests come first and they are the definition. They are GPU tests in `tests/Tertius.Rendering.Tests`, written red on the head of #49, each at the three cell sizes unless a line says otherwise. Each bound is a share of the light on the lit side, by arithmetic where an exact value exists.

1. A closed box with an emitter on its inside wall gives no light outside. The box's walls lie inside cells, so that every edge and corner of the box is a cell with two or three walls. A second case puts the walls on cell borders, and a third shifts the box by an odd part of a cell on one axis. The test takes the largest value of every cell face that reads outside the box. The same scene as a picture, summed over the floor and the outer faces around the box, is a test of the screen pixel's read, which #52 changes: until then it has a measured bound.
2. A single-sided sheet: a surface behind its back takes no light from its front.
3. A surface that stands on a thin floor, inside the floor's cell, reads the light of its own side. One case has the floor below the cell's reference point and one above it. The bound holds for the cell face that holds the surface. The screen pixel on that surface is measured and belongs to #52.
4. A wash along a wall keeps its light against arithmetic. Today the next cells of the wall stop about 40% of it.
5. A slanted wall, two walls in one cell, and a wall that ends inside a cell do not create or lose light beyond a bound. The prototype measures each and the test states the measured bound. The slanted wall's lower bound lies just under the built value, and its comment names the arithmetic's 1.0 and #60. A small tilted emitter sends the amount that quadrature gives. A card of 2 × 2 cells, tilted 30 degrees and at the tilt of the shuttle's nose lamp, lights a receiver along its normal within 0.80 to 1.20 of the known answer, and a receiver behind its plane gets less than 1e-3 of that receiver's known light. A card tilted 60 degrees lights a receiver at 78 degrees from the card's normal within 0.85 to 1.20. Two directions reach that receiver whose taps cross the card from both sides, and the plate's scale for them is 0.634, so the sending rule without the scale gives 1.55 to 1.59 there. A receiver at 75 degrees or more from the normal of the other two cards cannot judge the amount: the beams of the 32 directions from a small card do not land evenly on a read window of 4 × 4 cells, and the code before the walls reads 0.38 and 0.83 of the known answer there.
6. Nothing steps when the camera moves the grid by one cell: a crossing film of one wall scene, with the largest change of one frame.
7. The tests of #49 and the known-answer tests of the volume stay green.
8. The picture of the result: the 1:41 cockpit shot with glow sent in full and the shuttle as it is on `main`, beside the same shot today. The cabin floor must not rise (the Expected section of #47: at most 3.5 levels).
9. The cost on the Mac: on the deck, the volume's GPU time is at most a few percent above that of `main`, and the six sweeps stay near those of `main` (section "The cost against main before hardening").

## The screen pixel as the third reader (#52)

The model has one rule: the light at a place belongs to one side of a surface, and no reader takes light across a surface. The model has three readers. The sweep reads at a cell's reference point. The filter reads at a plate's own place. The screen pixel reads at its own place on a surface. The first two follow the rule since #47. This section gives the pixel the same rule, from the same stored facts and the same functions. It is [#52](https://github.com/alexispurslane/tertius/issues/52), a change of its own that is stacked on #47. The two changes make one delivery.

### What the pixel reads, and the place of each value

For each grid, a pixel blends 8 cells with 3 cell faces each: 24 entries of `filtered`. One entry is a **lobe**. The final filter pass writes each lobe, and each lobe has one place:

- The lobe of a cell face without surface holds the sweep's incoming light. Its place is the cell's reference point.
- The lobe of a cell face with surface holds the light that arrives at that plate. Its place is the plate's own place, a small step in front of the plate.

The **pixel's place** is its point on its surface, moved a step along its geometric normal. The pixel's **home cell** is the cell that holds that place. The blend's weights stay as they are (8 cells around the point 0.45 cells in front of the surface, lobes weighted by the squares of the normal's components).

The rule: a pixel takes a lobe only if no surface lies between the pixel's place and the lobe's place. The taken lobes keep their weights, and the sum is divided by the sum of the taken weights. Before this design a pixel took all 24.

### How the pixel decides, without a link per pixel

The exact test is a link from the pixel's place to each lobe's place (`linkTo`). It reads 48 plates and makes up to 384 plate tests per pixel and grid, so it is not built. The model already says that a cell's light is the light at its reference point, so the pixel joins the model there. Three relations decide, and two of them exist once per frame:

1. **The pixel sees its home cell's reference point.** The pixel's place and that reference point lie on the same side of every plate of the home cell. The pixel computes this from the six planes of its home cell.
2. **The home cell's reference point sees the reference point of cell c.** This is the link between the two cells, which the link pass of #47 computes once per frame for the 26 neighbors. The pixel uses one bit per neighbor: the link lets at least half through. The home cell reaches itself.
3. **The reference point of cell c sees the lobe's place.** This is always true for a cell face without surface, because its place is the reference point. For a cell face with surface it is one bit per plate, which the link pass writes: the reference point lies in front of the plate, and no other plate of the cell lies between the two.

| Lobe | The pixel takes it when |
|---|---|
| Cell face without surface | relation 1 holds, and relation 2 holds for the lobe's cell |
| Cell face with surface | the pixel's place lies in front of the plate, the plate's normal and the pixel's normal point to the same side, relation 2 holds for the lobe's cell, and relations 1 and 3 are equal: both hold or neither holds |

"Neither holds" is the thin side of a wall inside cells: the pixel and the plate both lie on the side that holds no reference point. In a cell with one wall, that side is one space. In an edge cell with two walls it can be two spaces. The test of the plate's front removes the plates that face away, and the tests measure what remains.

A pixel that takes no lobe at all takes all of them, as before this design. This is a pixel of an object that the capture does not hold, on a thin side. A debug counter counts these pixels.

**The pixel's step.** A plate is flat, so the filter's step of 1/64 cell puts a plate's place in front of its own plane. A pixel's surface can curve away from the plate that stands for it: on a sphere of 4 cells radius, the surface at the edge of a cell lies 0.03 cells behind the plate's plane. So the pixel has a step of its own, larger than 1/64. The ticket lead sets it by the sphere test below.

**One owner of the side test.** `inFront` decides whether a point lies in front of a plate's plane, and it holds the rule for a point on the plane. `stopped`, `linkTo`, the link pass and the pixel call it. In the prototype of #47, `stopped` and `linkTo` each hold a copy of the comparison.

### Two forms of the store

Both forms use the rule above. They differ in where the pixel finds the facts.

| | Form A: one record per cell | Form B: the facts ride in the lobe |
|---|---|---|
| Where the facts are | A new store: 32 bytes per cell with the six planes, the 26 neighbor bits and the six plate bits | In each entry of `filtered`: the light as four half floats (8 bytes), the plate's plane (4 bytes), the cell's 26 neighbor bits and the plate's bit (4 bytes). The entry stays 16 bytes |
| Reads of 16 bytes per pixel and grid, diffuse | 24 lobes + 8 records of 2 reads = 40 | 24 lobes + the 3 other faces of the home cell = 27 |
| The same with the glossy lobes | 64 | 51 |
| New memory | 448,768 bytes | none |
| Copies of a fact | None. The pixel reads the link pass's own store | The planes and the bits are copied into the lobes each frame. The final filter pass is the only writer of `filtered` and runs after the link pass |
| Precision of the stored light | 32-bit float | Half float, the precision of the field that it comes from |
| Reach to a neighbor | Can hold a share per neighbor | Yes or no, at half |

**The choice is form B.** The read runs for each screen pixel at the render size, so its reads count more than the volume's bytes. Form B adds 3 reads to 24, and form A adds 16. In form B a lobe and the facts of its place arrive in one read, so no reader can take a lobe without them. The cost is a copy with one writer that lives for one frame.

The two forms can differ in the picture at one place: a link that a wall covers in part, such as a wall's end inside a cell. Form B takes the neighbor or leaves it. Form A can weight it. The sweep already scales the light that crosses such a link by its share, so the difference is expected to be small. The wall-wash picture checks it.

### Signatures

```glsl
// volume.glsl
struct Plane { vec3 normal; float offset; };   // a plate's plane: dot(point, normal) = offset, in cell widths from the cell's lowest corner
Plane planeOf(Plate plate);
bool inFront(Plane plane, vec3 point);          // true also for a point on the plane
uint packPlane(Plane plane);                    // 0 means that the cell face holds no surface
Plane unpackPlane(uint packed);

struct Lobe
{
    vec4 light;  // radiance and remaining environment transmission
    uint plane;  // the packed plane of the cell face's plate, or 0
    uint place;  // bits 0 to 25: the neighbors that the cell's reference point reaches. Bit 26: the plate sees that reference point
};
uvec4 packLobe(Lobe lobe);
Lobe lobeAt(int index);                         // one entry of `filtered`

// volume_receive.glsl
struct PixelPlace
{
    ivec3 home;          // the home cell
    vec3 at;             // the pixel's place, in cell widths from the home cell's lowest corner
    vec3 normal;         // the pixel's geometric normal
    bool seesReference;  // relation 1
    uint reach;          // the home cell's 26 neighbor bits
};
PixelPlace pixelPlace(int level, vec3 p, vec3 geometricNormal);   // reads the six lobes of the home cell
bool takes(PixelPlace pixel, ivec3 cell, Lobe lobe);
```

`volumeAt` and `volumeTransmissionAt` call `takes` for each lobe that they blend. No other code decides which lobe a pixel takes.

### Who owns what

| State | Owner | Readers |
|---|---|---|
| The plates (`surfaces`) | The capture | The link pass, the filter |
| The links, the neighbor bits and the plate bits | The link pass of #47, once per frame | The sweep, the filter |
| `filtered`: each lobe with the copy of its place's facts | The final filter pass | The screen pixel |

The pixel's pass owns no state.

### Acceptance conditions of #52

The first three tests exist on the branch of #47 with their measured values. #52 brings each to its bound.

1. **The closed box on a floor.** The largest pixel of the floor and of the outer faces around the box is below the same view without the volume plus 1e-3. With #47 alone: 0.121 with the floor 1.6 cells under the box (0.25 m and 0.5 m cells), 0.021 at 1 m cells, and 0.476 with the floor 0.5 cells under the box.
2. **The dark side of a thin wall inside a cell.** Every pixel of the band beside the wall shows less than 0.02 of the lit side's light. With #47 alone the band is 0.75 cells wide and shows 0.90 at its far edge.
3. **A pixel on a thin floor.** With the floor at 0.3 and at 0.7 of its cell, the pixel shows less than 1e-3 of the light under the floor. With #47 alone: 0.0458 and 6.5e-6.
4. **A wall that passes through a floor inside a cell.** The wall's plate in that cell holds the wall above and under the floor, and its place lies on one side. A pixel of the wall on the other side takes no light of the plate's side. Measured without #52 in the shuttle's cabin: the left wall's 1 m plate has its place 1 cm under the floor, it reads the real light of the cavity under the floor, and the wall's pixels above the floor show it (+8.6 levels with the nose's back sides lit). In the rule's table this is the case where relations 1 and 3 differ: the pixel sees the cell's reference point above the floor, and the plate's place does not.
5. **The band of the issue's first report.** `NearAThinWallsEdgeItsUnlitFaceTakesOnlyTheLightOfTheOpenCellsBesideIt` holds its expected value.
6. **An open scene does not change.** Where no plate lies between any pixel and its 8 cells, the picture equals the picture before, to the rounding of half floats.
7. **A sphere shows no new steps.** The largest step between neighbor pixels on the sphere of the #48 trial stays at its value before (6 levels).
8. **No step at a cell border beside a wall.** The set of taken lobes changes where a pixel's home cell changes. A film of a camera that passes a wall gives the largest change of one frame.
9. **The pictures.** The closed box, the 1:41 cockpit shot and one shot with a wall wash, each beside `main` with the shuttle as it is on `main`, with a settled exposure and the stops in the caption. No region is worse than on `main`.
10. **The cost.** One Linux timing comparison against `main` in one cloud job comes before the hardening starts, by the rule of the section "The cost against main before hardening": the read runs per pixel, so its cost grows with the render size. The Linux GPU's time judges the cost.

### What the pixel's read does not do

- A plate that a wall cuts inside a cell, such as a floor under a box's wall, is one plate with one light. The part of it on the other side of the wall takes no lobe of its own cell by the table above, and its neighbors give its light.
- A wall that moves flips a neighbor bit in one frame. The moving-wall film of #47 measures this step too.

## What this design does not do

- **The screen pixel's read.** A pixel blends 8 cells. It takes a cell's light also where a wall lies between the pixel and that cell's reference point, and it takes the lobe of a cell face with surface also where the pixel lies on the other side of that surface. A reader of the volume does not have this fault, because it reads from its own place. Measured in the prototype: on the dark side of a thin wall, a band 0.75 cells wide shows 0.90 of the lit side's light at its far edge, falling to 0 at half a cell from the wall, where the read before this design showed 0.79 falling to 0.08. Under a closed box, a floor pixel shows up to 12% of the emitter's light. This is #52, and the section "The screen pixel as the third reader" above is its design.
- **A wall that moves through a still grid.** When a wall passes a cell's reference point, that cell changes its side. The largest step of one frame is 0.046 of the wash at the 0.25 m and 1 m grids and 0.065 at the 0.5 m grid. When the camera moves the grid, no reference point moves in the world, and nothing steps. The same holds for a small emitter that moves: one plate in one cell sends 0.81 to 1.42 of its mean amount along a direction, by its place in the cell.
- **The wash along a slanted wall.** It keeps about 0.73 of the arithmetic's light, against 0.42 before this design. The sending amount does not cause the rest of the loss. This is [#60](https://github.com/alexispurslane/tertius/issues/60), closed as not planned when this design was parked. Measured on the GPU with the sending amount of decision 10: 0.721, 0.7245 and 0.7258 at the 0.25 m, 0.5 m and 1 m cells. Three candidate causes were named and not split: a path stopped whole by a plate that covers part of a cell face, a loss at the edges of the pieces that the cells cut the wall into, and the capture of faces thinner than a sample (#56).
- **A lit plate that sees no end.** A plate sends only to a link's end that its own place sees. A lit plate that lies in a pocket of its cell, behind another full plate of the same cell, sends nothing in that grid. In the shuttle's cockpit frame, 207 of 2885 lit plates send on no link. They hold 6.5% of the lit area and 31% of the lit power, and two plates hold all of that power: the front faces of the two nose lamps in the 1 m grid, where the curved skin's side plate lies between the lamp's place and the cell's reference point. This is lost light and never false light. It is [#59](https://github.com/alexispurslane/tertius/issues/59), closed as not planned when this design was parked. On the fixed shuttle the shares of the lit power that the nose lamps' unsent plates hold are 21%, 31% and 63% at camera distances of 1.5 m, 3.5 m and 7.5 m (the lamps in the 0.25 m, 0.5 m and 1 m grids). On the timing deck 385 of 5,390 lit plates send on no stored link. Two of them, lit undersides of the cabin's ceiling frame with outgoing light 1.475 and 1.107, hold 83% of what the cabin's floor loses against `main` (30 of 72 levels). About 40% of that loss is real light along the open part of their lines to the floor, about 43% is false light that `main` carries through surfaces, and 17% is not resolved.
- **A wall thicker than the reference points' spacing allows.** A cell whose reference point lies inside a solid wall keeps a light of its own, fed only along the wall. No surface reads it, but a pixel beside the wall can, as above.
- **Cover is an estimate.** A plate knows its area, its mean place and its tilt, not its outline. The rectangle rule is exact for a wall that ends on a straight line along an axis, and an estimate elsewhere.
- **#48.** A reader still weights the directions by the cell face's axis in the final pass. The change for #48 (the surface's own normal) is separate and fits the same reader.
- **Receivers that the capture does not hold**, such as glass.
- **#50**, the 0.708 share of the lights after the first.
- **The cost of a frame.** A paid Linux job against `main` judges it, by the rule below. A Mac number is information only.

## The cost against main before hardening

**The rule since 2026-11-29, by the user's word "I actually only care about performance on Linux, not Mac":** every change of the light volume's capture, sources, sweep or filters, and every change of the screen pixel's read, takes one Linux timing comparison against `main` before its hardening starts. One paid cloud job holds `main` and the candidate, so that both run on the same worker. The report gives, for each of the two, the volume pass's time, the shading step's time and the sum of the GPU passes per frame, with the commit of each tree. The job's cost comes out of a budget that the project orchestrator approved for that issue. A prototype's switch is timed in both states. A timing run on the workbench falls into one of two modes for its whole process, about 1.1 ms apart in the sum of the GPU passes, of unknown cause ([#82](https://github.com/alexispurslane/tertius/issues/82)). So every comparison reports each tree's share of slow runs, compares the trees in pairs of runs in the same mode, and holds 6 rounds per tree so that both modes appear. The plain medians go into the record beside the pairs. A headless run draws at a fixed render scale of 2/3, so the dynamic render scale plays no part in a timing job. Before the first paid send, the job's command line runs once on the Mac, shortened to a few frames, so that an argument error shows there and not on the paid worker. On 2026-11-29 a timing job for #47 failed after 114 s because its demo arguments left out `--gray-box`, and the worker has no cooked shuttle. The short run uses the worker's environment and sets no variable that the job does not set: a second job failed at $0.04 because its check on the Mac exported the content root for the whole run, and the job gave it to one step only.

The Linux GPU's time decides. The Mac's frame time is no gate. A Mac number is still worth a line in a report when a prototype is slower there by a large factor, because the leads and the user view pictures on the Mac. It is a warning and never a bar. The Mac's bar for #47 at the end of this section is history: it belonged to the design that was parked.

The purpose did not change: no prototype is hardened before its cost against `main` is known. Until the user's word, the rule asked for a Mac trace of the deck, and the rest of this section tells why that rule was made.

**The older form of the rule.** Every such change took one Mac trace of the deck against `main` before its hardening started. `main` is built in a checkout of its own. If that checkout is an export of the repository with a git of its own, every commit in it is made with the hooks off (`git -c core.hooksPath=/dev/null commit`): the export carries `.githooks`, and its pre-commit hook starts the whole Rendering test run, which then runs beside any GPU job that holds the lock. That happened once on 2026-11-29 and was stopped after about 2 minutes. The report gives the two GPU frame spans and the two volume times, each with the path and the commit of the tree that was timed, from the run's own output.

The reason is the night of 2026-11-29. The build of this design had 154 green tests and its hardening was half done when the first trace against `main` was read right:

| Code | GPU frame span | Light volume | Six sweeps |
|---|---|---|---|
| `main` 4163e5a3b | 23.62 ms | 3.93 ms | 1.05 ms |
| The branch of #47 at fda7e781b | 132.05 ms | 112.25 ms | 105.84 ms |

The deck ran from frame 399, 120 frames at 1920 × 1080, headless, with the GPU at its top clock. The volume's work does not depend on the render size, so the branch gave about 7 frames per second at any render size. Until then this page said that the Mac cannot judge the frame time. A first trace of `main` that night was also wrong: `tools/demo-timing.sh` timed the branch's demo from an export of `main` that lay inside the branch's worktree ([#62](https://github.com/alexispurslane/tertius/issues/62)).

A prototype's switch is timed in both states at its first stop report. The cost above came with the prototype's first wall links, behind a switch that was off by default: one commit of the branch gave 24.04 ms with the switch off and 113.65 ms with it on, and nobody timed it with the switch on.

**The cause.** Three places computed a link live, with plate tests, in a pass's inner loop: the sweep for a tap whose upwind cell lies outside its grid (4 links on the coarser grid, up to about 200 plate tests per tap, on about 16% of all taps), the filter from each reader's own place, and the filter at a grid's edge. Builds for timing only, each with one or more of the three replaced by a stored read, gave:

| Build | Light volume | Six sweeps |
|---|---|---|
| The branch at fda7e781b | 112.25 ms | 105.84 ms |
| Without the sweep's live edge links | 57.12 ms | 48.98 ms |
| Without the filter's live reader links | 81.47 ms | 74.23 ms |
| Without both | 25.92 ms | 19.74 ms |
| Without all three | 7.61 ms | 1.44 ms |
| `main` | 3.93 ms | 1.05 ms |

The repair is decision 12. Of the 3.7 ms that remain over `main` without the three, the link pass takes about 3.25 ms: the frame span is 132.05 ms with it and 128.80 ms when it returns at once, and its atomic writes do not cause the cost. The step stamps first put 3.10 ms under the plate pass and 0.21 ms under the link pass, because on MoltenVK a step's stamp can hold the next step's work. The plate pass costs 0.03 ms.

So all link work together, the 26 cell links and the reader links and edge links of decision 12, must fit in about 0.57 ms to reach the bar below.

**The bar for the delivery of #47**, on the Mac's deck: the volume costs at most 1.0 ms more than that of `main` (4.93 ms against 3.93 ms), and the six sweeps stay at or under 1.5 ms. A form that computes per tap what the link pass can compute once per frame does not meet it. If the built form does not reach the bar, the cost of the walls against the opaque-walls fallback is a question for the user.

## Order of the work

1. The tests, red for the right reason.
2. A prototype behind one switch, with three pictures: the closed box, the cockpit floor, the wall wash.
3. A stop: the ticket lead reports the tests, the pictures and the answers to the open questions before the final build.
4. The final build with coverage, mutants, the whole Rendering suite, `ARCHITECTURE.md` and one review.
5. #52 on a branch that is stacked on #47: its tests at their bounds, the read, the pictures of both changes, and one review.

Open questions that the prototype answers:

1. Does the rectangle rule close the box's edges and corners at every cell size, and what does it lose at a wall's end?
2. How far do the known-answer tests of #49 move, now that a surface's light enters through links?
3. How wide and how strong is the band on a wall's thin side?
4. How many plate tests does a frame of the deck and of the cockpit need?

## Planes per cell (#146)

This section is the design of [#146](https://github.com/alexispurslane/tertius/issues/146). It replaces the solid 4 × 4 × 4 sub-voxel marks of Design P2 (PR [#129](https://github.com/alexispurslane/tertius/pull/129)) with a few planes per cell. The issue settles planes per cell and rejects planes per sub-voxel. The design comes before any GPU work. The CPU prototype and its pictures are in [`docs/research/light-volume-planes/`](https://github.com/alexispurslane/tertius/blob/7a76aca23d132ef9132a01740105a10db4bb2468/docs/research/light-volume-planes/README.md) on PR #129's branch.

**Decision (user, 2026-12-07):** the planes are the light volume's surface model. The GPU build on PR #129 removed the cabin's saw-tooth and the deck's dark band, and it costs less than the marks in the cabin and on the deck. Every approach built on occupancy marks is dropped: package P, the reader's gate ([#142](https://github.com/alexispurslane/tertius/issues/142)) and finer sub-voxels ([#143](https://github.com/alexispurslane/tertius/issues/143), closed). A light-volume fault from now on gets its fix inside the planes model.

### Why the marks fail

A mark is a solid sub-voxel: a quarter of a cell, so 0.25 m in the 1 m grid. The cabin's panels are thinner than that. So every mark rule trades a leak for a block: thick marks darken the floor and draw a black saw-tooth at the wall feet, starts inside marks read 0, and thin marks form a staircase that a segment slips through (#142, #143, #144, and the research comments on PR #129). A plane has no thickness and an exact position, so it has neither fault.

### The model

Terms:

- A **bin** is the sums that one group of a cell's surface samples adds: area, area × unit normal and area × place, plus a mask.
- A **plane** is a unit normal n, an offset d (the plane is n · x = d), the axis of its bin and a **mask**: 4 × 4 bits over the cell's face across that axis. A set bit says that the surface exists in that column of the cell.
- A segment is **blocked** when it crosses a plane of a cell that it passes through, inside that cell's box grown by 1/8 cell on each side (the **seam margin**), at a column whose mask bit is set.

What causes what:

```mermaid
flowchart LR
  T[captured triangles] -->|column samples, atomic adds and ORs| B[18 bins per cell]
  B -->|restriction: sums add| BC[bins of the coarser grids]
  B --> R[reduce: the 6 largest bins]
  BC --> R
  R --> P[6 planes per cell]
  P --> TAP[tap check: the line between two cell centers]
  P --> FV[face visibility: the line from a face to a neighbor center]
  P --> RD[reader: the line from the start to each front corner]
  TAP --> SW[sweep and filter: the lobes]
  FV --> SW
  SW --> RD
  RD --> DA[open share and light at the pixel]
```

1. **The capture writes the bins.** Each triangle samples the columns of each level that it reaches, 4 per cell side along its largest normal axis, as the paint capture does. A column center inside the triangle adds its sums to one bin of the cell that holds the sample. The bin is the triangle's signed facing (6) and the third of the cell, along that axis, in which the triangle's plane crosses the cell's middle line (3). So a cell has 18 fixed bins, and every sum is an integer atomic add into a known address: there is no sort and no claim of a slot. Every column that the triangle overlaps, even in part, ORs its mask bit into every cell along the axis that the surface's piece in that column reaches. A cell that gets only mask bits from a triangle also gets its plane at 1/256 of a sample's weight, so that the bits have a plane.
2. **The restriction gives the coarser grids their bins.** As today's marks, a coarser level captures only outside the finer grid. Inside it, each child bin adds its sums to the parent's bin of the same facing and of the third where the child's plane crosses the parent's middle line, and ORs each 2 × 2 block of its mask into one parent bit.
3. **The reduce pass writes the planes.** One invocation per cell keeps its 6 bins of largest area, ties to the lower bin index, and drops the rest. A kept bin's plane has the normalized summed normal and passes through the area-weighted mean place. Integer sums and a fixed tie rule make the planes the same on every run on one machine.
4. **Three passes read the planes through one test.** The tap check, the face visibility and the reader each ask whether one segment is blocked. The outer grid's edge by rays asks the same of a ray to the box face.

Who owns what: the capture owns the bins, the reduce pass owns the planes, and nothing else writes either. The face buckets (`areaNormal`, `surfacePlaces`) stay the light's records. The bins do not replace them, because the face sums are weighted by the hand-over's ownership on the coarser levels until the restriction, follow the paint's levels and skip movers' samples that the occupancy needs. Whether the faces' geometric sums can later derive from the bins is a question for after the build.

### The forks, settled

All numbers are from the cabin frame (`demo-exit`, cabin camera, tick 399) at 480 × 270 on the CPU copy. A **real leak pixel** has an open share more than 0.1 above both the exact reader (the reader's model with rays against the true triangles) and a ray count of 1,024 rays per pixel. P with the gate, the branch head, has 42. The planes have 12, and at each of them the exact reader is itself 0.11 to 0.20 above the ray count.

| Fork | Choice | Reason |
|---|---|---|
| K | 6 | K = 2, 3, 4, 6: 245, 105, 16 and 12 real leak pixels. 6 planes keep 99% of the surface area in every grid. |
| Mask resolution | 4 × 4 | 8 × 8 gives a little more light at the feet (0.038 and 0.040 against 0.032 and 0.033) and 15 real leak pixels, but needs 4 times the capture's columns. 4 × 4 matches today's paint columns. |
| Mask coverage | Conservative | Point samples at the column centers leave holes where a slanted surface's sample falls in the next cell: 253 real leak pixels against 12. |
| Grouping | 6 facings × 3 height bins, fixed | One bin per facing averages two parallel surfaces of one cell into a plane between them: 49. Two height bins: 49. Three: 12. A slot claimed with an atomic compare-and-swap would depend on the order of the atomics. |
| Thin panels | Nothing special | A panel's two faces fall into opposite facings, so each gets its own plane. |
| Past the K-th plane | Drop | Merging into the nearest kept plane tilts it: 329 against 85 at K = 4. An opacity for the dropped area would bring back the marks' blur. |
| Seams | Margin of 1/8 cell | Neighbor cells fit their planes alone, so a folded panel's pieces do not meet at the shared face: 61 without the margin, 12 with 1/8 or 1/4 cell. |
| Sides | Both ways | One-sided planes: 22,849. Surfaces captured from one side and unreliable winding. |
| Tap check | The line between the two cell centers, binary | The 16-ray bundle rounded at 0.5 passes a tap when a panel's edge crosses half of it: 272. Rounded at 0.75 it closes the leaks but loses a third of the light at the feet. The line costs one segment per tap. |
| Face visibility | One line from the face's place, 0.02 cell off it, without its own plane | It wrongly closes 11 to 12% of the neighbor centers that rays see, against 24 to 31% for today's marks, and wrongly opens 0.7 to 3.3% against 1.9 to 4.5%. |
| Reader | The level's own planes, binary per corner, start 0.25 cell off | No start test and no corner-center occupancy remain, because a plane has no inside. The finest level's planes change nothing. A start of 2 cm still crosses fitted planes that lie a few centimeters off a curved surface: 2.2% of the frame with every corner closed and 435 dark specks, against 0.33% and 237. |

The result on the cabin: the wall feet show the exact reader's thin crease line and no saw-tooth, the overhead panels and the roof pass no light, and no start is blocked. The dark specks (188) are at the exact reader's level (185), so they belong to the reader's model.

### Cost

From the CPU count on the cabin frame. The GPU time is not measured.

| Item | Planes | Today |
|---|---|---|
| Stored per cell | 6 planes × 64 bits = 48 bytes (673 KB in all) | 2 sets of marks × 64 bits = 16 bytes (224 KB) |
| Transient per cell | 18 bins × 32 bytes = 576 bytes (8.08 MB), from the capture to the reduce pass | none |
| Capture writes on this frame | about 855,000 atomic writes at most: 106,781 sampled columns × 7 adds and 106,781 mask ORs | the marks' ORs, one per touched word and set |
| Tap check | 1 segment per tap, 0.74 plane tests per segment | 16 rays per tap |
| Reader | 5.1 plane tests per corner segment, 8 bytes each | 5.6 bilinear plane samples and 4.2 gate reads per corner |
| Face visibility | 1 segment per neighbor center | up to 3 walks and a walk back |

A plane packs into 64 bits: the normal as 2 × 12 octahedral bits, the offset as 16 bits, the facing as 3 bits and the 16-bit mask. An empty mask marks an empty slot. The frame writes `sweepPrep` and `field` only after the reduce pass, so the bins can share their memory if no pass reads them across frames. The build checks that. The per-pixel read cost (#137) should not grow, but only an A/B on aleph can say.

### Prior art, and how its situation differs

- **Contours in sparse voxel octrees** (Laine and Karras, "Efficient Sparse Voxel Octrees", 2010). Each voxel stores a contour: a pair of parallel planes that bounds the surface in the voxel more tightly than the cube. The octree serves primary rays cast on the GPU, with voxels near pixel size, built offline for static scenes, and a voxel with two surfaces is subdivided further. Ours differs on each point: the grid is fixed and coarse (0.25 to 1 m), the scene moves, so the planes are fitted every frame with atomics, and the tests are few segments between cell centers. A cell cannot subdivide, so it keeps several planes, and a plane has no thickness because the panels are thin.
- **Hermite data in dual contouring** (Ju, Losasso, Schaefer and Warren, "Dual Contouring of Hermite Data", 2002). Each cell edge that the surface crosses stores the crossing point and the normal, and a quadratic error function places one vertex per cell to build a mesh with sharp features. It needs a signed volume, an inside and an outside at the grid's corners, and it runs offline or at interactive rates on one model. Ours keeps the idea of storing surface positions with normals per cell, but it has open, one-sided and thin surfaces with no inside, so it stores area-weighted sums per bin and tests segments against the planes directly. Like dual contouring's pieces, the planes of neighbor cells do not meet exactly, and the seam margin closes those cracks.
- **BSP trees:** only the idea of planes carries over, not the tree.

### What planes do not fix

- **The sweep's blur.** With lobes from rays, the planes' reader is within 0.004 of the exact reader in every region of the cabin. With the sweep's lobes the dark right wall gets 0.040 against 0.091, and the feet 0.032 and 0.033 against 0.061 and 0.055. The sweep moves light along 32 fixed directions through bilinear taps, so its light spreads sideways and is lost where taps stop at a surface.
- **The reader's corner cells.** Their centers lie up to half a cell from the point. At a crease the reader closes the corners behind the other wall and draws a thin dark line, and the exact reader draws the same line.
- **The reader's start offset.** A fitted plane can lie a few centimeters off a curved surface, so the start stays 0.25 cell off the surface.

### The hand-down and the lines' occluders (decided 2026-12-08)

The reader of #129 drew a black patch on the timing cabin's seat back, a few centimeters behind the seated person's helmet. There every line from the start to a corner of the 0.25 m grid crosses the person's planes, so the 0.25 m grid sees no corner, and the regularized read is 0.

**The hand-down.** The levels read a place from the finest out, as before. A level reads the share `readShare` of the weight that the finer levels left. It keeps the part of that weight that its corners see, `seen = min(1, wVis / (0.25 × wFront))`, and hands the rest to the next coarser level. The coarser level's corners lie farther out, so some of their lines pass around a small occluder. A share that no level sees stays dark past the last level. It never takes the environment's light, because that would open a closed room (#100). The read and the miss's transmission follow the same rule.

Rejected: a read that no corner sees takes the light of the blocking plane's cell. That light lies on the occluder's far side, so behind a wall it leaks.

**The lines' occluders.** The first hand-down leaked a closed box's red onto the floor under it, at up to 11 times the pinned residual. A coarser level's lines started a quarter of its own cell off the surface, so under a box 12.5 cm above the floor the 1 m grid's start lay inside the box. A coarser cell could also drop the box's planes past its sixth. Both faults break one rule: a coarser level must never see through a wall that a finer grid's planes hold. The decision was one model for the lines of every level:

1. Each point of a line meets the planes of the finest grid whose box holds it. The grids nest, so a line is one walk that switches to the next coarser grid where it leaves a finer grid's box.
2. A line starts at the stand-off of the finest grid that holds the place: `p + (0.25 × that grid's cell + inset) · n`.
3. A level supplies only its cell centers' light, its share and its seen weight.

**Narrowed to the handed-down weight.** The pure model misbehaved in time. On the timing cabin it raised the leaving light pass ("ray plan") from 0.973 ms (the hand-down on each level's own lines) to 1.511 ms. So the rule now applies only to the weight that a finer level handed down:

- A level reads its own part of the weight, what the finer levels left by their shares, by its own lines from its own stand-off, as before the hand-down.
- It reads the handed-down part by the model above, and only while some weight is handed down.
- The bounce-1 gather reads by each level's own lines.
- The #137 corner bits of a level that reads handed-down weight come from the handed-down lines, and the miss blends both parts from them.

| Leaving light pass, ms (aleph, RX 9060 XT, 1920 × 1080 at 2/3 scale) | main | before the hand-down | pure model | narrowed |
|---|---:|---:|---:|---:|
| Timing cabin | 0.268 | 0.918 | 1.511 | 1.198 |
| Timing deck | 0.221 | 0.450 | 0.657 | 0.515 |

The stills of the narrowed form match the pure model's: the seat back's patch is half lit, and no leak shows in the cabin, the cockpit or the deck. In a hand-over band, a coarser level's own part still reads by its own planes and stand-off, as it did before the hand-down.

**What the rule does not fix: field mixing.** A coarse cell that holds a closed box's wall mixes the light of the wall's two sides. A line can reach that cell's center legally, and the cell's light then holds some of the box's inner light. After the rule, all the remaining excess of the closed-box-on-a-floor test was field mixing: with the coarser corners whose cell holds planes left out, the red under the box was gone. The tests pinned it. #158 found that the cause was another one: dropped planes ("Dropped planes (#158)" below).

### The cell's field point (decided 2026-12-08, #157)

The cockpit's walls read blind under #129: the reader's lines to their corners ended at cell centers that lay on a floor's or a wall's plane, so each line met that plane at its end. A wall beside a floor whose plane held a row of 0.25 m corner centers saw none of those corners. The first fix, a rule that a line's end ignores the surface that it lies on, made the wall seen but dark: the light at those centers was the light inside the floor. So the decision moved the light itself.

**The model.** Each cell's light lives at a field point in the cell's open space.

1. A cell's field point is its center, unless the center lies within 1/8 cell of one of the cell's planes, at a place where that plane's mask cover is at least 1/4. Then the field point moves along the plane's normal to 1/8 cell in front of the plane, on the side that the plane faces.
2. The capture evaluates the cell's light at its field point.
3. Every line that reads or carries a cell's light ends at its field point: the reader's own lines, the handed-down lines, the taps, the face visibility and the edge by rays.

The reduce pass computes the field point after it writes the planes, and stores it as one 32-bit word per cell: the offset from the center in 10 signed bits per axis, in steps of 1/1024 cell. It replaces the line-ends rule.

**A thin wall through a center.** Such a wall has one plane for each face, and they face apart. The planes move the point in their order, largest first, each while the point still lies within 1/8 cell of it. So the larger face moves the point past itself, and that can be either face. The other face then lies 1/8 cell plus the wall's thickness from the point, and moves nothing. Each face's plane stops every line through the wall, so the choice opens no leak. A 2 cm slab through a row of centers stays dark on its far side on all three levels, with the emitter on either side.

**One exception: the border taps' coarse end.** A border tap takes its light from a coarser cell. That end stays on the coarser cell's center. The finer grid's snap moves its border across the coarser cells. With the coarser field point, the border cells beside a thin baffle's edge took light from behind the baffle on one side of the snap only: the 0.25 m grid's snap changed an end wall's light in a corridor by 2.3%, against the snap rule's 0.2%.

**What changed in the tests.**

- A cube's wall through the outer cell's center now passes the sky as a wall elsewhere in its cell does: 0.348 of the open sky, up from 0.052.
- The light that leaks into a closed box on a floor fell, and its pin moved to a lower band.
- The wash of a slanted wall fell from 0.644 to 0.608. The right value is 1, so this is lost light, and no still shows it. The fall is accepted.
- One #148 test passes now. The other still fails by a small step at the 1 m grid's snap, which the field point did not move, so its cause lies elsewhere.

**Cost and pictures.** Timed on aleph's RX 9060 XT at 1920 × 1080, five interleaved runs against main 6e53915e9 (after #134):

| Leaving light pass, ms | main | field point |
|---|---:|---:|
| Timing cabin | 1.204 | 1.300 |
| Timing deck | 0.518 | 0.535 |
| Timing crowd | 0.360 | 0.379 |

The volume's own passes take 0.007 to 0.026 ms more. The reader builds each corner's field point once per place and level, and that took about 0.04 ms off the cabin's first measurement. The rest of the rise comes from the lines whose ends moved. The stills brighten the walls' bases beside the floors, most in the cockpit, where 9.6% of the pixels gain. A few floor patches beside wall bases and railing feet darken slightly.

A per-pixel map that copies the read's hand-down gives the share of pixels that no level sees (more than half of the weight blind). It falls in the cockpit from 6.13% to 1.68%. It rises in the cabin from 0.72% to 0.96% and in the seat still from 1.64% to 1.87%. Most new blind pixels lie around the cabin's roof wedge and in a strip at the cockpit's middle left. There, planes parallel to the surface block the lines at points hidden from the camera (#156). On main those lines ended on centers and passed, but the pixels read dark through them, so the stills there do not change. One sample is blocked in open air that the camera sees (#155). The cockpit's left wall's base line is newly blind because the floor's top blocks its lines, and that is real occlusion. The volume's debug overlay overstates the blind share: the screen-space bounce and the bloom carry its magenta onto pixels that are not blind.


### Build plan

1. The layout: the bins, the packed planes and their C# copy in `LightVolumePass`, with a C# reference fit of the planes from triangles for the tests.
2. The tests, red first: a thin panel lit from either side, a folded panel across a cell face (the seam), a wall and a parallel panel in one 1 m cell, a slanted wall, a panel's edge across a tap, and the skipped tests of #144.
3. The capture: write the bins on the occupancy path, in place of the marks. Check every bin's sums and mask against the C# reference on all three levels, as the marks' reference test does today.
4. The restriction of the bins to the coarser grids, and the reduce pass.
5. One GLSL test, `planeSegmentClear(level, a, b)`, with the seam margin.
6. The tap check on it: the line between the centers, in `volume_source.comp` and `volume_source_border.comp`. The tap table `volume_tap_lut.glsl` goes.
7. The face visibility on it, in `volume_vis.comp`.
8. The reader on it, in `volumeSampleLobes`: `segVisDirect`, the gate and the start and corner occupancies go.
9. The edge by rays on it. Then remove both sets of marks and update `ARCHITECTURE.md`.
10. Stills of the cabin, the cockpit and one open scene against `main`, and an A/B on aleph against the 8.6 ms budget. Then the hardening.

## Dropped planes (#158, decided 2026-12-08)

**The diagnosis.** The excess of the closed-box-on-a-floor test was not field mixing. A cell keeps the planes of its 6 bins of largest area and drops the rest, and a corner cell of a thin-walled box on a floor holds 8 bins: both faces of the floor and both faces of each of three walls. Such a cell drops the two faces of one wall. Two lines then crossed the wall that the cell dropped:

- A tap of the 0.5 m grid joined cell (5, 5, 5) inside the box to cell (5, 5, 6) outside it. Its line met no plane of its own level, so it passed whole and carried red of 0.64 to 2.3 in each direction.
- In the 1 m grid, the +z face of a cell held both the box's emitter and the near wall's outer face. The face's place is the mean of its surfaces, so it lay inside the box, and the face's visibility line from there to the outside crossed the wall's inner face, which its cell had dropped.

The finer grids hold that wall. The 0.25 m cells near the corner hold fewer bins, and they keep it.

**The decision.** A line of the volume's own passes (a tap, or a face's visibility line) of the 0.5 m or 1 m grid also meets the finer grids' planes inside their boxes, by the occlusion rule of #146 ("THE LINES' OCCLUDERS" in `volume.glsl`). It meets them only over the part of the line in the cells that dropped bins. The reduce pass flags such a cell in a free bit of its first plane word, and the walk of the line's own level gives the span of the line over the flagged cells. Elsewhere a cell keeps a plane of every bin that it holds. A tap that only the finer planes close carries no cover light: that light is lost, not leaked.

**The issue's two directions did not reach the cause.** Light per plane needs a light record per bin: about 3 times the face records, about +35 MB (+96 %) of the volume's memory, and it leaves the tap's leak open. A corner's weight by the side of its planes changed nothing, because the corner that read the red held only the floor's planes.

**The measures** (aleph, RX 9060 XT, 1920 × 1080 at 2/3 render scale, a warm-up and 5 interleaved rounds; main at `a73ddfb3a`, the fix at `e8faa680c`):

| Closed box on a floor, largest red under it | main | fix |
|---|---:|---:|
| Floor 0.5 cells under the box, cells 0.25 / 0.5 / 1 m | 0.01183 / 0.01183 / 0.0006895 | 0.0006895 at each |
| Floor 1.6 cells under the box, every cell size | 0.0007526 | 0.0007526 |

| GPU frame span against main, ms | whole line | span over the flagged cells |
|---|---:|---:|
| Cabin | +0.252 | +0.052 (in the noise) |
| Deck | +0.105 | +0.038 (in the noise) |
| Crowd | +0.026 | +0.015 (in the noise) |

On the cabin, face visibility costs 0.174 → 0.243 ms and tap visibility 0.132 → 0.151 ms. The flag alone, which walked the finer planes over the whole line when any of its cells dropped bins, left the cabin at +0.177 ms. An earlier form also let the reader's lines walk past 24 cells, which changed main's reader light and cost the leaving light pass 0.02 ms; the reader's lines keep main's limit.

Stills at the scenes' own settled exposures (deck −3.138 stops, cabin −0.049, cockpit 3.766) against main: the deck is the same to the bit, the cabin differs by at most 17 of 255 at 1 pixel (31 pixels over 8), and the cockpit's largest change (90 of 255) is a darker face of a small bracket under the ceiling's light strip: lost light, not a leak.

**Not changed.** The bounce gather (`volume_bounce.comp`) still reads by its own level's lines.

## Two masks per plane (#155, #156, decided 2026-12-08)

**Decision (orchestrator for the user, 2026-12-08):** a plane keeps two 4 × 4 masks. The walks that build the light field read the touch mask. The per-pixel read reads the center mask. PR [#166](https://github.com/alexispurslane/tertius/pull/166) builds it.

**The fault.** A plane's mask had a bit for every column that the surface touched. The read blocked a line where that mask's bilinear cover was at least 1/4, so its contour ran a quarter column past every touched column. Beside a curved or slanted surface, the plane then blocked open air: a hard black patch on the seat back beside the seated person (#155) and a dark wedge under the cabin's roof frame (#156).

**The model.**

- The **touch mask** has a bit for every column that the surface touches. The capture ORs it as before, and the restriction ORs each 2 × 2 block into one parent bit.
- The **center mask** has a bit for every column whose center the surface covers. The restriction sets a parent's bit when at least 2 of the 4 child bits are set.
- The **read mask** is the center bits plus the touch bits that no center bit lies beside. So a thin part, which covers no center, still blocks.
- The read blocks a line where the read mask's cover is at least 15/32. A center bit's surface ends about half a column past its center, so this contour runs a thirty-second of a column past the surface's edge.
- Face visibility, the taps, the edge by rays, the finer planes' walk and the field point keep the touch mask. Their lines carry light into the field, and a gap in their mask would leak light into a closed room.

**Why not the center mask everywhere.** A curved surface that folds between two bins inside a cell covers no column center along the fold. With the center mask in every walk, 45 of 2,048 segments passed through a closed sphere. Two attempts to close the folds brought back the false blocks beside a capsule. In the read alone, the folds let 26 of 2,048 segments through the sphere, and the test pins that as a known limit.

**The read's cover edge.** A sweep from 1/4 to 1/2 measured the closed box's red, the wall's end and the blind pixels of the cabin, the seat and the cockpit. At 1/2 the box let 0.0039 of its inside light out at its corners. At every lower edge it kept 0.0006895. 15/32 is the lowest edge whose blind pixels stay within 0.05 percentage points of those at 1/2.

**Storage.** The center masks take a new array, `volume.planeCenters`, 16 bits per plane, 168,288 bytes. The rest cache copies the bins' words, which hold both masks, so it does not grow.

**Cost.** On aleph at 2/3 render scale against main 14adb389c: +0.017 ms on the deck, +0.034 ms in the cabin and +0.018 ms in the crowd, each within the runs' noise.

## The gap start and curved planes (#155, #156, decided 2026-12-09)

**Decision (orchestrator for the user, 2026-12-09):** a level's own line starts halfway into a narrow gap, and the read lets curved planes pass. The cost is over the shared bar of 0.1 ms, and the orchestrator accepted it, because the gap start removes the seat's shards and closes the closed box's leak at every level. PR [#167](https://github.com/alexispurslane/tertius/pull/167) builds it.

**The faults.** After the two masks, two faults stayed:

- Black shards on the seat back beside the seated person. In a fixed box of 240 × 187 pixels of the seat's blind map around the person (the shard box), main had 711 blind pixels with 618 hard edges.
- A leak into a closed box on a floor. The box's bottom wall sits 6 cm above the floor. A level's own stand-off is a quarter of the level's cell, 12.5 cm in the 0.5 m grid, so a floor place's line started inside the box. On main, 43 lines of the 0.5 m grid from the floor took a share from field points inside the box.

**The start.** A level's own line starts at `p + min(standOff, gap / 2) * n`. In this formula:

- `standOff` is a quarter of the start grid's cell plus the capture inset.
- `n` is the geometric normal of the place `p`.
- `gap` is the distance along `n` to the nearest plane that faces back toward `p`, up to two stand-offs.

The gap search walks the cells along `n` with a DDA, at most 8 cells. It skips the place's own sheet: planes nearer than 1/32 cell (since #180, planes within one slab, 1/16 cell: see "The read's slab"). It counts a plane only where the plane's center mask covers the crossing at the read's cover edge of 15/32. The search reads the 0.25 m grid when `p` lies inside that grid's box, and the start grid otherwise.

**The own line through the gap.** A start halfway into the gap stays out of the box, but the line from there still crosses the box's bottom. The 0.5 m and 1 m grids can miss that wall: their cells can drop it, or their plane can lie on the wrong side of the start. So when the search found a gap and the line's level is coarser than the searched grid, the line meets two sets of planes:

1. Its own level's planes over the whole line.
2. The searched grid's planes over the part of the line that rises through the gap, up to the height `gap`.

Without the second piece, 7 lines still passed. With it, 0 pass at every level (`AFaceUnderOrOverAClosedBoxTakesNoShareFromTheFieldPointsInsideIt`). The test also hangs the box under a ceiling, with a border of the 0.25 m grid inside the gap, so the search must cross a cell against +z.

**Curved planes.** A plane is the flat fit of a bin's surfaces in one cell. Where those surfaces curve inside the cell, the flat plane blocks open air beside them. The reduce pass now stores each plane's bend: 1 minus the bin's flatness, in steps of 1/30, in bits 28 to 31 of the plane's first word. The flatness is the length of the bin's summed area times normal over its area. The read blocks by `block = clamp(1 - bend / (1 - 0.8), 0, 1)`: a flat plane blocks fully, and a plane of flatness 0.8 or less does not block in the read. The walks that build the field keep every plane. A sweep of the flatness edge took the shard box from 706 to 41 blind pixels at 0.8. A wider soft band of 0.15 at the cover edge was rejected: it let 0.0047 of the closed box's red out.

**Results.** Blind pixels on main and with #167. A hard edge is a pair of neighbor pixels whose blindness differs by more than 1/2.

| Scene | Blind pixels on main | Blind pixels with #167 |
|---|---|---|
| Seat (whole frame) | 0.54%, 3,588 hard edges | 0.39%, 2,675 hard edges |
| Shard box | 711, 618 hard edges | 41, 80 hard edges |
| Cabin | 0.40% | 0.38% |
| Cockpit | 0.86% | 0.65% |

The guards hold: all 522 light-volume tests pass, the closed sphere still lets 26 of 2,048 segments through in the read, and the closed box keeps its red at 0.0006895 in every cell.

**Cost.** Leaving light pass, on aleph's RX 9060 XT at 2/3 render scale, against main:

| Scene | Main | #167 | Difference |
|---|---|---|---|
| Cabin | 1.332 ms | 1.504 ms | +0.172 ms |
| Deck | 0.535 ms | 0.573 ms | +0.038 ms |
| Crowd | 0.394 ms | 0.426 ms | +0.032 ms |

The cabin's frame stays near 8.0 ms, inside the budget of 8.6 ms.

**Occupancy.** The leaving light shader holds 192 vector registers, 8 waves per SIMD, on main and with #167. Each of these three changes took it to 252 registers and 6 waves, at +0.46 to 0.56 ms on the cabin:

1. A search grid named by the finest grid that holds the place, in place of the one-box test of the 0.25 m grid.
2. A second call site of the line's piece walk, in place of one call site in a loop over the pieces.
3. Any search state carried through the receive loop, even one float.

A later change to the start must check the register count with `RADV_DEBUG=shaderstats` before it is timed.

## The read's slab (#177, #179, decided 2026-12-09)

**Decision (orchestrator for the user, 2026-12-09):** the per-pixel read gives each plane a slab behind it, one depth for every plane, found by a binary search from 1/32 to 1/8 cell. The slab applies to the read only. The light field's walks keep the hard plane. PR [#180](https://github.com/alexispurslane/tertius/pull/180) builds it.

**The faults.** A fitted plane stands off its surfaces by its fit error. A place's lines start near the place, and as the place moves from pixel to pixel, the start moves through such a plane. A hard plane then switches the corners beyond it on and off between neighbor pixels:

- #177: hard blind slivers on the cabin's roof beams. A coarse cell's plane of a two-sided sheet's back side stood 1.9 to 5.2 cm in front of the beams, tilted 11°. The gap search found it in one pixel and not in the next, and the start jumped from the stand-off to the gap's middle.
- #179: the bounce fill in a walking person's shadow ended at a sharp line. The 1 m cell's plane of the legs ran down to the floor beside the feet, and the floor's starts on its two sides read different corners.

**The slab.** Each plane has a slab behind it, `PlaneSlab` = 1/16 cell of the grid that the start's search reads deep: 1.6 cm on the 0.25 m grid.

- A line that crosses the plane blocks there as at a plane.
- A line that starts in the slab blocks by the part of the slab between its start and the slab's far side, whichever way it runs. So its block falls from whole to none as its start moves from the plane to the slab's far side.
- A line that starts in front of a plane blocks whole, as before.
- A line's end, at a corner's field point, meets the plane alone, and so does a piece of a line that starts at a grid's box.

**The start.** The gap search leaves out the planes within one slab of the place (this replaces the own sheet's depth of 1/32 cell). Where the gap lies between one and two slabs, the start lies 3 slabs minus the gap off the place. So at a gap of one slab, the start lies at the far side of the found plane's slab, at one and a half slabs it lies on the plane, and from two slabs on it lies at the gap's middle, as before. The read changes smoothly where the search finds or loses a surface.

**Why the read only.** The read is where a start moves continuously across a plane. The light field's walks run between cell centers, field points and starts 0.02 cell off a plane, which no place's move carries through a plane. A part of a slab that let light pass would leak it into the field.

**Why the search grid's depth.** The level's own line takes the slab of the search grid, not of its own level. A slab of 1/16 of the 0.5 m cell, 3.1 cm, held the start under the closed box, 2.5 cm in front of the box's bottom, and let 0.078 of an inside corner through. The handed-down line takes 1/16 cell of the grid that holds its start, which is the search grid.

**The depth.** Hard edges of the blind weight (neighbor pixels whose blind weights differ by more than 1/2), at each step of the search, with the guards:

| Depth (cells) | Roof crop | Seat crop | Walk shadow crop | Closed box | Tilted plate step | Sphere soft leaks |
|---|---|---|---|---|---|---|
| Main | 441 | 50 | 258 | 0 of 202 | 1.0 | 26 |
| 1/32 | 331 | 15 | 175 | 0 of 202 | 1.0 | 23 |
| 3/64 | 222 | 0 | 162 | 0 of 202 | 0.96 | 23 |
| 1/16 | 181 | 0 | 153 | 0 of 202 | 0.053 | 23 |
| 3/32 | 192 | 3 | 141 | leaks | 0.18 | 21 |
| 1/8 | 197 | 22 | 123 | leaks | 0.11 | 19 |

The tilted plate step is the largest step, between places 4 mm apart, of the part of a level's weight that the read sees on a floor under a plate whose gap grows from 0.2 to 4.2 cm (`LightVolumePlaneSlabTests`). From 3/32 cell (2.3 cm), a start beside the closed box's 2 cm wall reached past the slab of the wall's inner face. So the closed walls' thickness bounds the depth from above, and the search's jump bounds it from below. 1/16 is the only step that keeps every guard, and it gives the roof crop its fewest hard edges. The capsule test blocks 0 open-air lines at every step.

**A depth per plane** would follow the spread of a bin's surfaces along its normal. The bins hold no such spread: they sum area, area times normal and area times place, and the bend measures the spread of the normals. The roof's fault is a two-sided sheet whose faces share a normal and lie at two offsets, which the bend cannot see. A spread would need the 6 words of the second moments in every bin and a new word per plane, because the plane's two words are full. One depth cleared every crop, so the planes keep one.

**Pinned count.** The open-air roof frame's blocked lines at seed 12 grew from 43 to 52 (pin 50 to 60): a line that starts in the slab behind a plane that its fit moved off the frame blocks in part.

**Occupancy.** The leaving light shader keeps 192 vector registers and 8 waves per SIMD. A slab per place on every line, the handed-down line's included, took it to 252 registers and 6 waves. So only the level's own line takes a per-place depth.

**Cost.** `tools/ab-timing` against main, a warm-up and 5 interleaved rounds at 2/3 render scale on aleph (RX 9060 XT), by the median of the light volume passes (the leaving light and the directional light volume): the cabin +0.058, +0.093 and +0.081 ms in three runs (main about 3.10 ms), the crowd +0.016 ms, the deck within the noise. A tree with the slab at 0 times as main, so the cost is the slab in the read's walk. The orchestrator accepted up to +0.10 ms on the cabin for this result.

**A form that was tried and dropped.** A form that computes the start's distance to each plane once, and meets the plane only where the start lies in its slab or the line crosses it, keeps 192 registers. But it drops the slab's meets in the cells after the start's cell, so it changed 7,307 to 39,164 pixels per frame, and it timed +0.134 ms on the cabin against +0.081 ms for the built form in the same run, probably because fewer lines block and end their walk early. The built form stays.

**What the slab leaves.** Two hard shapes remain, and neither is a start that crosses a plane:

- A small speckled streak at the top of a roof beam (89 pixels with part of the blind weight, 15 hard edges, where main had a 19-pixel sliver with 12). Neighbor pixels find different facing planes, at 2.0 cm and at 4.5 cm, because the search's cover test at the center mask's edge (15/32) is a hard switch. A start then lies in the found plane's slab or not. The search's cover test is the next hard switch to smooth.
- A straight-sided dark wedge behind a walking person's right foot. Only the 1 m grid reads there, from a start 25 cm up. Its lines to the upper corners cross the 1 m cells' planes of the legs, 23 to 35 cm up, and those masks' cover changes between neighbors (the own seen part 0.25 against 0.57). It is not a contact shadow of the foot.

#181 took both: see the next section.

## The taps' exceptions and their reasons (#184, decided 2026-12-09)

**Decision (the renderer line's orchestrator, 2026-12-09):** the transport keeps one model with seven exceptions, and each exception stays for a behavior that a person sees go wrong without it. Four other exceptions are gone.

**Terms.**

- *Tap* = one of the 26 links from a cell to a neighbor cell. Its *line* runs between the two cells' field points, and it is open or closed.
- *Hit* = the plane that closed a tap's line, when the tap takes that plane's light as its cover.
- *Rate* = the share of a plane's light that one cell takes along one direction: the plane's projected area over the weights of the taps that it sees.
- *Pin* = a test that fails without an exception. A pin shows that the exception does something. It does not show that anyone needs it.

**The model.** Sweeps are the transport. Each pair of neighbor cells gets one line test between field points per frame. The plane that closes a line adds its own light in each direction that it faces, by its cover. Each of 32 directions pulls from 4 of the 26 neighbors with bilinear shares.

**Removed.**

| Exception | Its old fault | Without it |
|---|---|---|
| The second hit of a tap | Design P2's taps of 16 rays kept two hits. No writer set the second after the planes (#146). | Every still equal to main's. |
| The score that chose a tap's hit plane (`pickInGridHitPlane`, `pickHitPlane`) | Design P2 (#100): the met plane only if it held a quarter of the cell's largest area, else the plane that leaned most along the tap. | The hit is now the plane that closed the line, if it faces the tap's cell. Of 547 taps closed by a third cell's plane, the score gave 190 another plane. At most 7 levels in the stills. |
| The second and third plane rates (`rateCross`, `rateExcess`) | Design P2's area-exact emission (#100, #68). | One rate. A card through a row of cell centers sent 3.5% more light than the same card beside them; with one rate the two agree within 0.5%. At most 24 levels at single pixels. |
| The finer planes in the planes' visibility | A cell face's mean place could stand inside a closed box (#158). A plane is one bin since #171. | The closed box stays closed. The cabin's panel loses a hazy streak, and its plane visibility costs 0.12 ms less. |

**Kept, with the behavior each protects.**

| Exception | Behavior | What goes wrong without it | Pin |
|---|---|---|---|
| The finer planes in the taps' lines (`finerPlanesBlock`, #158) | A red lamp in a closed box lights nothing outside it. | The box's red leaks onto the floor through a wall that a coarse cell dropped, 7.6 times the residual leak. | `NoTapJoinsTheInsideOfAClosedBoxToItsOutside`, `AClosedBoxOnAFloorShowsTodaysPinnedRed...` |
| A border tap's line ends at the coarser cell's center | An end wall's light along a corridor does not jump when the grid moves. | The line passes a thin baffle on one side of a snap only; the wall's light jumps by 1.6 times its change between other steps. | `AnEndWallLitAlongACorridorChangesNoMoreAtASnap...` (0.25 m, baffle) |
| The rounded pass (`roundedPass`) | No sky through a roof in the outer grid's last layer. | The cabin's floor under the deck's roof gets up to 33 levels of sky. Both smooth forms that pass every test still let 28 or more through. | The cabin still. A small roof in the top layer did not reproduce the leak. |
| The cell's own cover takes its part of the passing light (`keep`) | No sky through a roof into a closed room. | The outer grid's bottom layer under a roof gets 5.5% of the sky. | `TheOuterGridsBottomLayerUnderARoofGetsNoSkyThroughTheRoof`. The slanted-wash tests also fail, but they come closer to the right value, so they are no reason. |
| The outer grid's share on a closed tap (`auth`, `sAuth`, #75) | The volume hands over to the sky smoothly at its edge. | Walls in the last cell block all sky, the sky behind them pops on at a grid move (0 to 4.45 in one step), and a sunlit reflector sends 0.82 of its light where its share is 0.5. | The three tests of the outer grid's last cell |
| The edge by rays (`rayLeavesOuterGrid`) | No sky through a roof into a closed room. | The bottom layer under a roof gets 72% to 75% of the sky. | `TheOuterGridsBottomLayerUnderARoofGetsNoSkyThroughTheRoof` |
| A plane sees no field point more than 0.05 cell behind it | A lit face does not light the dark side of its own panel. | 5,338 pixels of the cabin's shadowed panel underside double in brightness. | The cabin still; `ACardSeenNearlyEdgeOn...` fails only by 0.0016 past its bound. |

**Measures on the final head.** The stills at each scene's settled exposure, against main `cb1b647c6`:

| Scene | Changed pixels | Above 2 levels | Above 8 levels | Largest step | Crop |
|---|---|---|---|---|---|
| Cabin | 205,148 | 250 | 27 | 23 | [main, head, change x8](https://github.com/alexispurslane/tertius/blob/research/issue-184-exceptions/docs/research/issue-184/final-cabin.png) |
| Corridor (cockpit still) | 312,295 | 326 | 20 | 18 | [main, head, change x8](https://github.com/alexispurslane/tertius/blob/research/issue-184-exceptions/docs/research/issue-184/final-cockpit.png) |
| Deck | 19,442 | 1 | 0 | 3 | [main, head, change x8](https://github.com/alexispurslane/tertius/blob/research/issue-184-exceptions/docs/research/issue-184/final-deck.png) |
| Crowd | 22,727 | 13 | 0 | 5 | [main, head, change x8](https://github.com/alexispurslane/tertius/blob/research/issue-184-exceptions/docs/research/issue-184/final-crowd.png) |

The corridor walk, 180 frames at 60 Hz game speed, main left: [walk-sbs.mp4](https://github.com/alexispurslane/tertius/blob/research/issue-184-exceptions/docs/research/issue-184/walk-sbs.mp4). The head's change from one frame to the next is the same as main's on average (5.649 levels) and at most 2.6% above it in any frame, so no step pops.

The #73 and #78 replay (`research/issue-171-replay`) gives the same wrong first-bounce light as main: 0.100 of the right light in the corridor's 1 m grid on both.

The light volume's GPU passes on aleph's RX 9060 XT, 2/3 render scale, `tools/ab-timing` against main `cb1b647c6` in its own checkout, a warm-up and 5 interleaved rounds, medians:

| Script | Main | Head | Difference |
|---|---|---|---|
| Deck (`temporal-upscale-timing`) | 1.017 ms | 0.992 ms | −0.025 ms |
| Cabin (`ter-kh4g-cabin-timing`) | 1.603 ms | 1.455 ms | −0.148 ms, of which plane visibility −0.123 ms |
| Crowd (`ter-kh4g-crowd-timing`) | 1.180 ms | 1.142 ms | −0.038 ms |

Pictures: `research/issue-184-exceptions`, `docs/research/issue-184/`.

## The start at a grazing plane and the read's penumbra (#181, decided 2026-12-09)

**Decision (the renderer line's lead, 2026-12-09):** two changes take the last hard shapes that the slab left. The gap search keeps the start in front of a plane that leans over the place at a grazing angle. The read lets a line past a plane's edge by a penumbra, because a corner stands for the light of a whole cell. PR [#182](https://github.com/alexispurslane/tertius/pull/182) builds both.

**Terms.**

- *den* = the dot product of a plane's normal and the place's normal. It is below 0 for a plane that faces the place, and near 0 for a grazing plane.
- *Cover* = the bilinear field of a plane's 4 × 4 mask bits at the point where a line crosses the plane ("THE MASK'S COVER" in `volume.glsl`). The *read contour* is cover 15/32, and the *touch contour* is cover 1/4, a quarter column past each set column.
- *Hard edge* = a pair of neighbor pixels whose blind weights differ by more than 1/2.

**The roof streak was a grazing plane, not the search's cover test.** At the top of a roof beam, the beam's side stands on the roof panel and leans over it by about 6°. So the side lies 8 times farther along the panel's normal than across to it (|den| = 0.11). The search left out every plane within one slab along the normal as the place's own sheet, and the start at the stand-off, 6.4 cm up, lay behind the beam's side. Every line to the corners beyond it crossed the side, and the corner between the panel and the beam read as a dark band.

- The search now leaves a plane out as the own sheet only where its slab's far side along the normal, slab × (1 + 1 / |den|), lies within the finest stand-off, a quarter cell (`ownSheetPlane`). That holds where |den| is at least 1/3. There a start at the stand-off reads the plane as a start at the slab's far side does. #180's ramp becomes `startCap`: the start falls linearly from that far side to the gap's middle.
- The test takes the finest stand-off for every level. A first form tested each level's own stand-off, 2 and 4 times farther out, and mutation testing found its fault: at a lean of 17°, the search left the face out for the 0.5 m level, whose start then lay inside the block, and its share fell by 0.62 near the foot.
- The search keeps the other grazing plane that lies nearest the place along its own normal. Where the start lies behind it, the start moves out along that normal onto the plane.
- `AFloorAtTheFootOfALeaningBlockSeesTheCornersInFrontOfTheBlockUpToTheFoot` walks a floor to the foot of a block that leans over it by 7° and by 17°. Without the move, the 0.5 m level's share fell by 0.61 over the last 3 cm. With it, it falls by 0.07. `AFloorAtTheFootOfALeaningBlockReadsItsCornersSmoothlyWhereTheGapSearchFindsAndLosesTheBlocksFace` bounds the share's step between places 0.15 mm apart: main 0.37, the branch 0.085.

**The wedge was the read's narrow band, times the hand-down.** Behind the walking person's feet, the edge of a 1 m corner's shadow fell on the floor as a straight line: the shadow of the leg's plane, cast from the corner's single field point. The read's band was 0.05 of cover on each side of the read contour, about a tenth of a column, so the share jumped by 0.17 between places 4 mm apart. The hand-down's regularization, seen = min(1, wVis / (0.25 wFront)), multiplies such a step by 4.

- A corner stands for the light of a cell around it. As a place moves, a plane's edge hides that cell by degrees, over a width at the plane of the cell times the crossing's distance from the start over the line's length. Past a few centimeters from the start that width is more than the cover can show, because the cover falls from 1/2 to 0 within half a column outside a surface's edge.
- So the read's share now falls by a smoothstep from 1 at the touch contour to 0 at 0.05 past the read contour (`planeCoverPass`, "THE PENUMBRA"). `AFloorAFewSpansFromALegReadsTheEdgeOfTheLegsShadowAsAPenumbra`: the largest step falls from 0.17 to 0.074.
- The penumbra lies outside the binary contour. Where the binary test blocks, the read lets through at most a tenth (`TheSoftReadsPenumbraLiesOutsideTheBinaryTestsContour`). So it adds lost light and no leak: the closed box keeps 0 of 202 inside corners, and the soft walk's leaks through a closed sphere fell from 23 to 12 segments. #156's band of 0.15 on each side leaked, because half of it lay inside the contour.

**Hard edges**, main before #180 (4efb3b2e1), main after it (c11f90f1b) and the branch:

| Crop | 4efb3b2e1 | c11f90f1b | Branch |
|---|---|---|---|
| Roof streak (#181's limit: 12) | 12 | 15 | 15 |
| Behind the right foot, walk frame 163 | 219 | 127 | 102 |
| Roof crop | 441 | 181 | 138 |
| Seat crop | 50 | 0 | 0 |
| Walk shadow crop | 258 | 153 | 128 |
| Whole cabin still | 1,623 | 832 | 654 |
| Whole seat still | 2,675 | 1,309 | 1,004 |
| Whole walk frame 163 | 1,652 | 1,159 | 874 |

The streak's blind weight is now a band about 4 pixels wide of half-blind pixels along the crease between the panel and the beam, the corner's contact shadow, and its 15 hard edges lie on that band's border. Without the start's move the band was darker, with 31 hard edges. The final image shows no streak in any of the three. The 102 behind the foot lie on the outlines of the foot and the leg.

**Forms that were tried and dropped.**

| Form | What it did | Why it was dropped |
|---|---|---|
| A cap on the start that grows with the stand-off | Kept the grazing plane in the gap | The streak rose to 30 hard edges |
| Grazing planes kept down to −slab / \|den\| | Counted every grazing plane | The cabin got worse: roof 348, seat 1,833 |
| A cap weighted by the search's cover | Smoothed the search's cover switch | The streak rose to 42 and 49 hard edges |
| `ownSheetPlane` alone, without the move | Best in every crop but one | The streak rose to 31 hard edges: the dark band |
| A penumbra that grows with the crossing's distance from the start | The same pictures as the constant band | The leaving light shader went from 192 to 252 vector registers |

**What is left (#183).** A face that leans over the place by more than about 19° (|den| ≥ 1/3) is still left out as the own sheet within one slab, and the start can lie inside the solid behind it: at a lean of 30°, the share falls by 0.45 and 0.57 near the foot. Under a plate tilted 50°, the 1 m level's share steps by 0.45 where the gap passes one slab. Main fails the 7° lean already. #183 holds both cases.

**Occupancy.** The leaving light shader keeps 192 vector registers and 8 waves per SIMD.

**Cost.** `tools/ab-timing` against main `c11f90f1b`, a warm-up and 5 interleaved rounds at 2/3 render scale on aleph (RX 9060 XT), as the change of the light volume passes' medians (the leaving light and the directional light volume):

| Script | Run | Leaving light | Directional light volume | Light volume |
|---|---|---|---|---|
| Cabin | First form, run A | +0.016 | −0.008 | +0.008 |
| Cabin | First form, run B | +0.028 | +0.003 | +0.031 |
| Cabin | Final head | +0.024 | 0.000 | +0.024 |
| Deck | Final head | +0.004 | 0.000 | +0.004 |
| Crowd | First form | +0.005 | +0.001 | +0.006 |

All times are in ms, against a bar of +0.05 ms. The final head differs from the first form only in the own-sheet test's limit, a comparison. A first deck run gave +0.064, but it was noisy: one main run took 8.12 ms against about 6.97 ms for the others, and the directional light volume passes, which this branch does not change, all rose. The run on the final head gave +0.004.

## One plane model (#168)

This section is the design of [#168](https://github.com/alexispurslane/tertius/issues/168). It replaces the light field's transport (the faces' visibility, the 27 taps, the sweep preparations and the sweeps) with one ray per cell, grid and field direction that reads the planes. The research prototype is on the branch `t3/one-plane-model-research` behind switches that the build does not keep. Its pictures and clip are in [`docs/research/one-plane-model/`](https://github.com/alexispurslane/tertius/blob/697da5f0574c29819a215f4c308c975c5979eb3f/docs/research/one-plane-model/README.md) on that branch.

**Decision (2026-12-09):** the sweeps are the light volume's permanent transport, and the trace is dropped. #170 and #171 built the one plane model under the sweeps: the planes block the lines, carry their bins' paint and glow, and are lit, emit and gather at their own places, and the faces are gone. The trace's build (#169) found that one ray per direction makes hard bands through doorways, and the soft variant with 4 rays per direction cost 1.517 ms on the deck against the sweeps' 0.939 ms. The sweeps' known flaw stays: their tap blending spreads a small far source's light, which flickers near small panels. #169 and #172 are closed as not planned, and the trace's code is on the branches `issue-169-plane-trace` and `research-169-cone`. The rest of this section is the research record.

**Status (2026-12-08):** research done, nothing built. The trace makes the GPU frame 0.37 to 0.51 ms shorter on the three timing scripts, it holds the glowing-panel walk without a pop, and with the hit's light place it keeps the closed box dark. The build plan is at the end.

### Terms

- A **ray** starts at a cell's field point (THE FIELD POINT) and runs against the light's travel of one field direction d: along `-normalize(directionStep(d))`. Each cell of each grid casts one ray per direction, 32 per cell, 448,768 in all.
- A **crossing** is a point where the ray crosses a plane inside its cell's box grown by the seam margin (1/8 cell), at a column whose touch-mask bit is set. At each of its points the ray meets the planes of the finest grid whose box holds that point (THE LINES' OCCLUDERS).
- A **front crossing** meets a plane that faces the ray (`dot(n, r) < 0`). A **back crossing** meets a plane that faces away.
- The **hit** is the plane that the ray takes: the nearest crossing, or the nearest front crossing when it lies at most 1 cm (the **front window**) behind a nearer back crossing.
- A plane's **cover** is its bin's projected area over the area of its touch mask, at most 1. It keeps the light area-exact (#68): a 10 cm panel in a 1 m cell has a cover of 0.01 under a mask of one column.
- The **light place** of a hit is the place where the shading pass lit the hit's light: today the place of the hit cell's face of the plane's facing, the mean place of all the face's surfaces.

### The model

What causes what:

```mermaid
flowchart LR
  T[captured triangles] --> B[bins: geometry and look]
  B --> P[planes, covers, field points]
  B --> F[faces: paint, glow, places]
  F --> S[shading: lamps at each light place]
  P --> R[trace: 32 rays per cell, first plane]
  R --> H[hit words]
  H --> X[fetch: cover × hit's radiance, or the sky]
  S --> X
  X --> FL[filter: 6 diffuse + 6 broad lobes]
  FL --> G[bounce gather: bounce-1 light per face]
  G --> X
  FL --> RD[pixel read, unchanged]
```

1. **The capture** writes the bins (geometry) as today, and the look: paint, glow and area per group (lasting and movers).
2. **The reduce pass** writes the planes, each plane's cover and each cell's field point.
3. **The shading pass** lights each light place with the lamps and their shadow maps per group.
4. **The trace** writes one hit word per field entry: the hit's cell and slot, "blocked", or "sky". A ray that leaves the outer grid hits the sky.
5. **The fetch** turns the hit words into the field. A hit gives cover × the hit's radiance of bounce 0 (glow plus paint × lamp light) with transmission 0. A blocked ray gives no light and transmission 0. The sky gives no light and transmission 1, which the read turns into the environment map's light in that direction.
6. **The filter and the read** do not change. Bounce 1: the bounce gather lights the faces from the bounce-0 lobes, and a second fetch of the same hit words writes the field of bounce 1. The trace runs once per frame.

Who owns what: the reduce pass owns the planes and covers, the trace owns the hit words, the fetch owns the field. The hit words do not depend on light, so one trace serves both bounces.

### What stays and what goes

| Stays | Goes |
|---|---|
| Field (`volume.field`), its directions and its meaning | The faces' visibility (`volume_vis.comp`) |
| Filter into 6 diffuse and 6 broad specular lobes | The 27 taps and the border taps (`volume_source*.comp`) |
| The whole pixel read, with #166's masks and paused #167 | The sweep preparations and the 3 sweeps per bounce |
| Planes, bins, touch masks, field points, seam margin | The share hand-over in the look's capture (build step 2) |
| The environment map for light from beyond the volume, by direction | The faces as the look's record (build step 2) |

### Decisions

1. **A back crossing blocks.** A plane that faces away from the ray has a solid on the ray's side, so the ray takes no light. A closed box's wall stops rays from both sides. Lost light is accepted, a leak is not.
2. **The front window of 1 cm.** The two faces of a thin sheet fit two planes that can cross the ray in either order within a few millimeters, through the fit's error and the seam margin. With the first crossing alone, a ray could meet the sheet's back plane first and be blocked in front of a lit face. A front crossing at most 1 cm behind wins. 1 cm is half of the thinnest wall in the test scenes (2 cm), so a ray from inside a closed box still meets the inner face first.
3. **One ray per direction.** The walk past three glowing panels (below) showed no pop from the trace. The field points and the directions are fixed in the world, and a snap moves a grid by whole cells, so a still emitter's rays do not change when the camera walks. A moving emitter was not tested: its hits change cell by cell, and that is the first thing a build test must cover.
4. **Every ray every frame.** Nothing is cached across frames. A hit cache for rays that meet only surfaces at rest is a later cost step, after the rest cache (#151) owns which surfaces are at rest. It is not part of this design.
5. **The hit's light place (new).** A hit takes its light only when the segment from the hit point to its light place crosses no other plane of the hit cell. Otherwise the ray counts as blocked. The reason is the closed box: the floor outside a closed box and the box's floor slab, 2 cm above it inside, fall into one bin and one face, because they face the same way and lie in the same third of a 0.5 m cell. That face's place lay inside the box and took the red lamp, and the rays from outside that hit the floor's plane carried it out. Main hides the same fault with the faces' visibility, whose lines start at the face's place. The check costs one loop over the hit cell's planes per ray.
6. **The one-axis step.** The walk steps one axis at a time, the lower axis on a tie. The rays start near cell centers along integer directions, so most cell crossings are ties, and testing every cell beside a tie took half of the trace's time. The cell that a tie skips comes next with an empty span, whose planes the seam margin still tests.
7. **The look needs weight 1 only where rays meet it.** A ray meets the planes of the finest grid that holds each point, so it reads a level's look only outside the next finer grid. There the capture's hand-over weight is already 1, and the faces' look equals a look captured at weight 1. So the build can drop the hand-over from the look's capture, the band jobs and the look's restriction without a change in light. A look per bin instead of per face changed only the cockpit, where 3.7% of the pixels darken by more than 8 levels: the glow and paint of a light strip and a console side now stay with their own planes.

### Measures

All on aleph, RX 9060 XT, Linux. Stills at each scene's own settled exposure against main `bd6eabef3` (deck −3.07 stops, cabin 0.18, cockpit 3.69, seat −0.05). Timing at 1920 × 1080 at 2/3 render scale, a warm-up and 5 interleaved rounds, `tools/ab-timing`.

**The closed box.** A 1 m box of 2 cm gray walls on a floor, a red lamp inside, seen from outside at the auto exposure's limit (+10 stops). Main is black outside. The trace before decision 5 lit the box's outer walls and floor rectangles beside it red. With decision 5 the outside is black, as in main. With only the 0.5 m grid's rays the leak stayed whole, with only the other grids' rays it was almost gone, and without the bounce-1 light it stayed. That located it at the 0.5 m cells' bounce-0 hits.

**Stills against main** (share of pixels that change by more than 8 of 255):

| Scene | Change > 8 | Brighter | Mean luma, main → trace | Where |
|---|---:|---:|---|---|
| Deck | 0.00% | 0.00% | 100.57 → 100.16 | no visible change |
| Cabin | 21.16% | 19.10% | 91.97 → 95.53 | floor and walls a little brighter in soft blotches, the seat front a little darker |
| Seat | 22.15% | 20.02% | 88.64 → 92.33 | as the cabin, and the seat back behind the helmet darker |
| Cockpit | 21.86% | 8.81% | 112.41 → 111.50 | right wall brighter, ceiling and console darker |

No change has the shape of a leak: no light on the far side of a wall, no hard edge along a cell. The black shard behind the seated person's helmet is the same in main and in the trace, so it belongs to the pixel read. The roof frame's crop shows no new fault.

**The glowing-panel walk.** Three panels of 10 × 10 × 1 cm, emissive 400, 2.5 m up, 1 m (red), 3 m (green) and 6 m (blue) from a white wall. The camera walks 12 m along the wall at 3 m/s, across grid snaps, at a fixed exposure. With and without decision 5 the trace's frames are the same to the bit. The largest relative jump of a tile's mean from one frame to the next (second difference over the tile's level, 8 × 4 tiles, per channel):

| | Red | Green | Blue |
|---|---:|---:|---:|
| Main | 93.4 | 113.9 | 73.4 |
| Trace | 12.3 | 11.2 | 7.4 |

Main flickers frame by frame where the camera passes the green panel. Its wash of the 3 m panel on the wall is far brighter than the 1 m panel's, which is physically backward. The trace shows the 3 m panel as a faint, steady patch: it loses most of a small, far emitter's light, as one ray per direction must. Both lose the 1 m panel's light on the wall. The blue wall's flicker early in the walk is the same in both to within 2%, so it comes from a shared part, most likely the environment map's capture of the 6 m panel near the volume's border. It needs its own issue.

**Timing.** Trace before decision 5 (`6d52d4e31`) against main:

| ms | Deck | Cabin | Crowd |
|---|---:|---:|---:|
| GPU frame span, main | 6.950 | 7.833 | 7.104 |
| GPU frame span, trace | 6.576 | 7.325 | 6.604 |
| Difference | −0.374 | −0.508 | −0.500 |
| Replaced passes in main (face and tap visibility, preparations, sweeps) | 0.763 | 1.054 | 0.752 |
| Trace | 0.324 | 0.462 | 0.223 |
| Fetch, both bounces | 0.039 | 0.043 | 0.023 |

With decision 5 (`c5a7f5030`), a new A/B against the same main: the trace takes 0.339, 0.484 and 0.228 ms, and the GPU frame span is shorter by 0.369, 0.514 and 0.493 ms (deck, cabin, crowd). The check adds 0.005 to 0.022 ms to the trace. Every run of each script differs from main. The epic's bar, the volume's time at most main's + 0.1 ms, holds with 0.4 to 0.5 ms to spare. The plane look of decision 7 was not timed.

### Memory

The build frees the faces' visibility masks (0.34 MB), the taps (3.03 MB, of which the hit words take 1.80 MB and the covers 0.34 MB) and the sweep preparations (7.18 MB). The bins (8.08 MB, from the capture to the reduce pass) share the preparations' memory today and spill into the field's. The build must find another dead region for them, such as the field, the hit words and the filtered lobes, which the frame writes only after the reduce pass. Step 3 swaps the face records (surfaces 4.04 MB, places 8.08 MB, lights 5.39 MB) for plane records of the same count, 6 per cell.

### Prior art, and how its situation differs

- **DDGI** (Majercik et al., "Dynamic Diffuse Global Illumination with Ray-Traced Irradiance Fields", 2019). Probes on a grid cast a few hundred rays each per frame with hardware ray tracing against triangles, shade each hit with direct light and the last frame's probes, and blend into the probes over many frames with a hysteresis near 0.97. Visibility uses a per-probe depth moment test. It needs ray-tracing hardware, and the temporal blend hides the noise of its random ray rotation. Ours has no ray-tracing hardware and no temporal blend, so it uses 32 fixed directions against a coarse plane model, which needs no blend because the same ray hits the same plane every frame. The light place (decision 5) is the price of shading at a cached place instead of at the hit, as DDGI does.
- **Lumen's surface cache** (Wright et al., SIGGRAPH 2022). Cards capture a mesh's material from a few orthographic views and hold its lighting at texel resolution. Rays against signed distance fields read the cards, and screen probes with heavy temporal filtering gather the light. Our planes play the cards' part at cell scale with one light record each. The closed-box fault is a card resolution fault: one record spans a wall. Lumen answers with more texels. A light record per mask column (16 per plane) is our form of that, if decision 5's lost light ever shows.
- **Light propagation volumes** (Kaplanyan and Dachsbacher, 2010). The sweeps are of this family: they move light cell to cell along fixed directions, which blurs it sideways and leaks it through thin walls that fall between taps. The trace drops propagation: every field entry reads its light from the plane that its ray hits.

### Risks

- **A moving small emitter** changes its hits cell by cell. The walk tested only a moving camera.
- **Lost light** from back crossings, decision 5 and small far emitters. The stills show it only in the cockpit's ceiling and console.
- **The trace's cost grows with the planes' count**, because a ray tests every plane of each occupied cell on its path. The cabin, the busiest scene, measures 0.484 ms.
- **Determinism.** The trace reads only integer-built planes and writes one word per entry, so two runs on one machine match.

### Build plan

1. **The trace on today's face light.** The trace, the hit's light place and the fetch replace the faces' visibility, the taps, the preparations and the sweeps. Tests first: a closed box stays dark from outside on every grid, a thin sheet lit from one side, a panel's light is area-exact by its cover, the sky's transmission at the outer grid's edge, and a small glowing panel that moves across cell borders, measured for pops against main, which the research did not test. Removes `volume_vis.comp`, `volume_source*.comp`, `volume_prep.comp`, `volume_sweep.comp` and their memory.
2. **The look per bin.** The look's capture at weight 1 where no finer grid holds a sample, the plane's look in the reduce pass, and the rest cache's slot holds the look per bin in place of the face words. The share hand-over, the band jobs and the look's restriction go.
3. **Plane lighting per group.** The shading pass lights each plane at its own place, per group, and the bounce gather lights each plane. The faces go, with their records, and `ARCHITECTURE.md` changes to the one plane model.
4. **Later, as a cost step:** a hit cache for rays that meet only surfaces at rest.

### The look per bin, as built (#170)

[#170](https://github.com/alexispurslane/tertius/issues/170) gives each bin a look and each kept plane the look of its bin. The faces still give all the light, and the deck, cabin, cockpit and crowd stills equal main's in every pixel. The model: **the bins are the capture's scratch, and the reduce pass makes the product.**

- **The look of a bin** is 7 words per group: the paint (color times area, 4 words) and the glow (emission times area over `EmissionScale`, 3 words). Group 0 holds the surfaces at rest and group 1 the movers.
- **The capture adds a look only with its area.** A column's look is the paint and glow words that its sample adds to its face at the weight 1. `binColumn` adds it to the bin of the column's main sample, where the column adds its area. A column's bit samples, which add an area of 1 to the other cells that it crosses, add no look. So a bin without area holds no look. `LightVolumePass.AssertLookInvariant` checks this on demand.
- **The faces keep their own sums.** The shading and the outgoing pass read a face's paint and glow before the restriction and the reduce pass, so they cannot read the reduce's product. Summing into both the faces and the bins cost the same in the capture step as summing into the bins alone. Where the capture weight is 1 (the finest grid, and a coarser grid away from the hand-over's band), a face's paint and glow equal the sums of its facing's three bins' looks. In the band a face takes a share of a sample, and a bin all of it or nothing.
- **The workgroup's slots** hold the look of the job's group beside the bin's 8 words, 15 words per slot. A workgroup takes one job, so its samples add to one group.
- **The restriction carries a child's look only with its shape**: to the parent bin that takes the child's shape, at the shape's weight, a quarter. Each parent word rounds once. The sums of each parent third live in an array of their own, so that they stay in registers. One array indexed by the parent's third cost 0.306 ms, against 0.021 to 0.036 ms on main.
- **The reduce pass makes the product.** It copies each kept plane's bin's look into `volume.planeLooks`, 14 words per plane slot, the form that #171 reads. Then it zeroes the look of every bin with area. The next frame's capture starts from zero looks, without the 14 MB fill, which cost 0.031 to 0.037 ms. A frame that stops at a test hook before the reduce pass has the next frame fill the looks.
- **Storage.** `volume.looks` holds 252 words per cell, the rest group's words of all cells first, then the movers'. It does not share the bins' memory, because the rest cache copies it with its slots. `volume.planeLooks` holds 84 words per cell. The volume's buffer grows from 36,767,072 to 55,615,328 bytes.
- **The merge rule: the look follows the shape.** The reduce keeps the 6 bins of largest area. A dropped bin's look goes with it, and no plane carries it. On a test scene of 400 random boxes and spheres, the dropped bins held 0.03%, 0.52% and 4.5% of the look's gray paint on the 0.25 m, 0.5 m and 1 m grids (measured with the first build's look). #171 decides where a dropped bin's look goes.
- **The rest cache** keeps the rest group's look per bin, 126 words per slot, and its start copies only the looks of bins with area. The cache grows from 20,252,412 to 27,320,508 bytes.
- **Cost.** In a matched A/B on aleph's RX 9060 XT at 1920 × 1080 and 2/3 render scale, 5 runs per tree, the light volume's GPU passes together cost 0.026, 0.021 and 0.026 ms more than main's in the deck, cabin and crowd scripts. Two cuts that did not pay, measured and dropped: a subgroup sum of the look in the capture, and a reduce pass whose workgroup copies the looks with contiguous writes.


### Plane lighting per group, as built (#171)

[#171](https://github.com/alexispurslane/tertius/issues/171) lights, emits and gathers each plane at its own place, and removes the faces. It is build step 3 above. The trace of step 1 is not built, so the plane visibility, the taps, the sweep preparations and the sweeps stay, and they read the planes. The model: **a plane is the one record of the surfaces of its bin, and every pass that read a face reads a plane.**

- **The plane's surface.** The reduce pass writes each kept slot's record (`volume.planeSurfaces`, 64 bytes): the bin's area, area times normal and mean place, and the movers' area, normals and mean place. Each bin sums its movers' shape as a third look block: every sample of a mover adds its area, normal and place words to it too. So the lasting group's shape, the bin's less the movers', is exactly the samples at rest.
- **The shading pass** runs after the reduce pass, one pixel per plane slot. It lights each group that holds paint at that group's place, 5 cm off along that group's summed normal, as the faces' groups were lit (#93).
- **The outgoing pass** writes each plane's sent light (`volume.planeSent`): each group's glow, and its paint times its own light.
- **The plane visibility** (`volume_vis.comp`) runs one line set per plane slot. A line leaves out only the plane that it starts on, so the other planes of its cell can block it.
- **The taps, the sweep prep and the bounce-1 gather** read the plane that a line meets, its sent light and its paint. A tap's hit code names a plane slot, not a face side.
- **No capture weight follows the camera.** A coarser level captures only the samples outside the finer grid's box, at the weight 1, and the restriction fills the box from the finer grid's bins whole. The share weighs the light only where the light field and the readers hand over. A plane in the hand-over band sends the same light as one beyond the finer grid (`APlaneInTheHandOversBandSendsTheSameLightAsOneBeyondTheFinerGrid`).

**Decisions.**

1. **A dropped bin's look goes with its shape.** Its light is lost, which can open no leak. On #170's test scene of 400 random boxes and spheres, the dropped bins hold 0.03%, 0.52% and 4.5% of the gray paint on the three grids.
2. **The prototype's light place check is not ported.** It tested the segment from a plane's place to the lit place against the cell's other planes. The thin end planes of a panel, which its touch mask keeps, then blocked the light of a group beside the panel: a mover beside a lit wall got 8e-5 of its wash. The visibility lines start at the plane's place, and the closed box keeps its pinned 0.0006895 without the check.
3. **A parent plane at the finer grid's edge takes its light at the mean place of all its surfaces**: its children's, which the restriction gives it, and its own capture's outside the box. That place can lie on neither part. It is a pinned limit (`AParentPlaneAtTheFineGridsEdgeTakesItsLightAtTheMeanPlaceOfAllItsSurfaces`).
4. **The coarser grids' planes inside the finer box are lit too.** Before, a face there held only the band's own paint. So the shading evaluates more places than the faces did.

**The replay.** The branch `research/issue-171-replay` (`tools/research171`) measures the wrong first-bounce light of the planes and of the face model on the same samples, on aleph. The capture keeps each bin's first 16 main samples. The right light is the area-weighted mean of the lights at the samples, each 5 cm off along its own normal. The face model is one place per facing and group at the mean place of the facing's three bins' samples. Cells that touch the next finer grid's box are left out.

| Scene | Grid | Planes | Faces |
|---|---|---:|---:|
| Corridor walk, frame 127 | 0.25 m | 0.018 | 0.022 |
| Corridor walk, frame 127 | 0.5 m | 0.013 | 0.033 |
| Corridor walk, frame 127 | 1 m | 0.094 | 0.149 |
| Corridor walk, all 179 frames, 1 m | mean (range) | 0.100 (0.083 to 0.121) | 0.139 (0.121 to 0.153) |
| Deck, tick 399 | 0.25 m | 0.073 | 0.131 |
| Deck, tick 399 | 0.5 m | 0.015 | 0.041 |
| Deck, tick 399 | 1 m | 0.069 | 0.099 |

The face model's 0.149 matches #73's 0.142 and 0.158 on the Mac, so the instrument agrees with the old replay. The bars of #80 (the deck's 0.25 m grid under 0.10) and of #171 (the corridor's 1 m grid under 0.15) hold.

**Cost.** On aleph's RX 9060 XT, 1920 × 1080 at 2/3 render scale, a warm-up and 5 interleaved rounds against main `dfbefe695`: the volume's GPU passes take −0.031, +0.060 and −0.033 ms on the deck, cabin and crowd. The capture saves 0.03 to 0.04 ms (the faces' atomics), and the plane visibility and sweep prep cost up to 0.07 and 0.05 ms more in the cabin. ARCHITECTURE.md holds the per-step table.

**Storage.** The volume's buffer grows from 55,615,328 to 57,298,208 bytes. The rest cache falls from 27,320,508 to 15,203,772 bytes, because a slot keeps only its bins and the rest group's looks, 1,080 bytes.

**Pictures.** The stills, crops, blind maps and clips are on `research/issue-171-replay` in [`docs/research/issue-171`](https://github.com/alexispurslane/tertius/tree/research/issue-171-replay/docs/research/issue-171). Main `dfbefe695` is on the left, at each scene's settled exposure on main.

| Scene | Pixels changed by more than 8 of 255 | Largest change | Mean luma, main to #171 | Hard edges of the blind map |
|---|---:|---:|---|---:|
| Cabin | 0.00% | 23 | 92.08 to 92.22 | 1623 on both |
| Cockpit | 0.64% | 67 | 113.07 to 113.01 | 1706 on both |
| Deck | 0.00% | 2 | 100.57 to 100.57 | 0 on both |
| Seat | 0.01% | 24 | 88.81 to 88.86 | 2675 on both |

- The blind weight maps equal main's in every pixel, so #177's slivers do not change.
- In the cockpit, the right wall's foot and a pillar's edge are a little brighter, and a faint yellow wash lies on the floor near the yellow stripe. The changes are soft.
- The closed box with a red lamp inside, seen from outside: the largest light outside, as a share of the lit level, is 0.001693, 0.001874 and 0.009397 on the 0.25, 0.5 and 1 m grids, against main's 0.001697, 0.001881 and 0.00943. The pictures stay black outside at 10x gain.
- The walk down the cockpit corridor (180 frames): the frame-to-frame jumps equal main's. The largest excess over main is 0.11% of pixels, so the branch adds no pop. Near the walk's end, the floor around the walking figure is brighter and yellower. At frame 163, 10.3% of pixels change, by (13.3, 13.6, 4.4) on average. The yellow fill inside the figure's shadow ends at a sharp diagonal line from the right foot, which is the leg's shadow from the bounce source. Main has the same fill and the same line, dimmer (`walk-163-shadow-gain4.png`). With the movers' light set to 0, the branch's frame does not change, so the fill comes from planes at rest.
- The mover passing a lit wall (240 frames): 0.002% of pixels change on average, and the frame-to-frame jumps equal main's.

**Hardening.** The changed lines are covered 44 of 44, and their branches 9 of 10. The one partial branch is the failure path of the rest cache's invariant check, which only a broken invariant reaches. All 11 mutants of the changed lines are killed.

## Rest cache of the capture (#151)

This section is the design of [#151](https://github.com/alexispurslane/tertius/issues/151). The build starts after #129, #137 and #134 merge. The research tree was a local worktree of `t3/cell-center-light-field` at 41ea054bd with switches that the build does not keep.

**Decision (user, 2026-12-07):** design A. The cache keeps only the capture's integer sums of the surfaces at rest: the bins and the words that the capture adds to the cell faces. The reduce, the tap check, the face visibility and every later pass still run on every cell in each frame. Design B, which also kept planes, taps and face visibility per cell, is rejected. Movers are captured in every frame, and the result must equal a full capture bit for bit on one machine.

### Terms

- A **full capture** is today's capture: the frame clears the sums, and one dispatch takes every job of the frame.
- **Equal** means that every word that the capture writes is the same as a full capture's word on the same machine: the faces' records (`areaNormal`, `color`, `source`), their place words (`surfacePlaces`) and the bins. The restriction and every later pass then read the same words, so they write the same words.
- The **physics home** is the numeric frame near the camera that the snapshot builder places everything in: the camera's nearest numeric frame, or its semantic frame when it has none. It has the axes of the camera's frame.
- The **anchor** is a point that the light volume holds in the coordinates of the camera's physics home. Every level's lattice runs through it, and the capture computes every coordinate from it (below).
- A **lattice cell** is a cell of a level's lattice, named by its integer place from the anchor.
- A **weight-1 capture** of a cell is what the capture adds to the cell when no finer grid exists: every sample counts at its full area, and no bin is left to the restriction.

### The capture of a still surface depends on the camera today

A test in the research tree captured a still sphere and slab with the camera at two places 1 to 3 mm apart, in one placement of the grids. Every bin is the same in both captures in exact arithmetic. On the GPU, a word differed in 257 of 660 used bins of the 0.25 m grid, 220 of 813 of the 0.5 m grid and 194 of 691 of the 1 m grid.

The cause is the coordinates. The snapshot gives each instance's place relative to the render origin, which is the eye at the tick, in floats. The grid's corner is also relative to the camera. The capture computes the corners of a triangle as (v − grid) / h from these floats, so each eye position rounds them differently. In the 0.25 m grid, a sample of one column's area adds 256 × 256 place words per cell. A corner that moves by one float step at 15 m (0.95 µm) then moves its place word by about a quarter of a unit, so its rounding flips often.

So a cache of today's capture cannot equal a full capture. The first step of the build makes the capture a function of the surfaces and the lattice alone (the lattice-exact capture, below).

### The model

Each level's cells are of three kinds, by the place of the next finer grid. The finest level has only owned cells.

| Kind | Which cells | What the capture writes there |
|---|---|---|
| Owned | No part of the finer grid lies in the cell. | The weight-1 capture. It depends on the surfaces and the anchor only. |
| Band | The cell holds part of the finer grid's outermost layer of cells, or the finer grid's face crosses it. | Paint weighed by the share, which follows the camera's place continuously. Bins outside the finer grid. |
| Inner | The cell lies wholly inside the finer grid's inner cells, whose share is 1. | Nothing, after the lattice-exact capture. The restriction fills the cell. |

What causes what:

```mermaid
flowchart LR
  GS[grid step, first frame, new anchor] -->|cells that the cache does not hold| D[dirty cells]
  IC[change of an instance at rest] -->|ledger diff: old and new boxes| D
  D --> CU[cache update: clear, then capture the at-rest triangles into those cells]
  CU --> C[(rest cache: weight-1 at-rest sums per lattice cell)]
  C --> ST[start pass: owned cells copy the cache, band and inner cells start at 0]
  ST --> FC[frame capture: movers in every cell, at-rest surfaces in band cells]
  FC --> R[shading, outgoing light, restriction, reduce and every later pass, unchanged]
```

Who causes a change and where its result is stored:

- The grids' placement causes the entry of cells. The light volume compares the grid's box with the box that the cache holds (the **held box**) and marks the cells outside it.
- The snapshot causes the changes of instances at rest. The light volume compares the snapshot with its **ledger**, the record of what the cache holds, and marks the boxes that changed. The simulation marks nothing.
- The cache update stores the result in the **rest cache**. The start pass and the frame capture store the frame's sums in the volume's buffer, as today.

### Storage

- **The rest cache**, one buffer. Per level, it holds side³ slots, and a lattice cell's slot is its place modulo the side along each axis. The grid covers exactly side lattice cells per axis, so each of its cells has its own slot, and a grid step reuses the slots of the slab that leaves. No data moves.
- Per slot, the at-rest words: 18 bins of 32 bytes (576 bytes), and per face the record's three capture words (48 bytes) and the place words `owned`, `plain` and `plainNormal` (48 bytes). The movers' place words stay out, because they are 0 for surfaces at rest. That is 1,152 bytes per cell and 16,155,648 bytes (15.4 MiB) for the 14,024 cells.
- One occupancy bit per slot: the slot holds a word that is not 0. One dirty bit per slot for the cache update.
- **The ledger**, on the CPU, has one entry for each instance at rest whose box meets a held cell. The entry holds the instance's key (entity, generation and part) and the inputs of its capture:
  - the mesh and its level of detail per grid level,
  - the material,
  - the capture's flags (mirrored, cutout) and if the instance holds a light,
  - its rows relative to the anchor,
  - its box of cells per level.
- **The held box** of each level and **the anchor**, with the physics home that the anchor belongs to and the home's count of origin shifts.

Meshes, materials and textures never change after their upload, and a material's textures arrive in the same batch or an earlier one. The level of detail of #134 depends on the grid level and the instance's scale only. So the key and the inputs name everything that a sample's words read.

### Decision 1: the lattice-exact capture

- The snapshot gives each instance's position in the camera's physics home in doubles, before the builder subtracts the render origin (`RenderInstance.PositionInHome`, 24 bytes). A position in doubles of a still instance is the same in every build. The camera's semantic frame would not do: in the deep yard its origin lies a light year away, where a double steps by 2 m. The home lies near the camera, so the position is exact near the camera.
- The snapshot names the home (`RenderSnapshot.Home`): its id, the render origin in it, the count of moves of its origin and the offset of the latest move. A snapshot that a test builds by hand has the default home: the id 0, its origin at the render origin, and no shifts. The batcher checks on every snapshot that each instance's two places name one place. A recenter, a nest jump and a following frame's jump each move the origin, and the move takes its offset from every coordinate in the home.
- The light volume owns the anchor. It takes the home's 1 m lattice point nearest the eye on the first frame, when the camera's home changes, and when the home's origin moved more than once between two frames. When the origin moved once, the anchor loses the move's offset too (decision of the orchestrator, 2026-12-08), so the lattice stays fixed to the home's contents across a recenter. When the eye leaves the box of 16 m around the anchor along an axis, the anchor steps by whole meters toward it, so the lattice stays where it was. A start-over, a carry and a step all change the rows relative to the anchor, so each one empties the cache. Only a change of home must empty it. A later ledger may keep the slots across a carry whose rows round the same.
- A job's rows hold the position relative to the anchor, rounded once to floats. The capture scales a corner to sub-voxels by 4 / w, a power of two, so the scaling is exact. The grid enters only as an integer number of cells. Every column, cell, edge and plane test runs on these coordinates.
- Precision: 16 m plus 9.5 m from the anchor is 408 sub-voxels of the finest level, where a float step is 1.9 µm. Today a place up to 15 m from the eye has a float step of 0.95 µm. The step is at most two times today's.
- A sample whose finer cell lies outside the finer grid takes the weight 1 by an integer test. Today the share gives 0 there only up to the rounding of the camera's place at a snap.
- A coarser level writes nothing into an inner cell. Today it writes there the plain sums of the instances at rest that its paint jobs reach. No pass reads them, because the face has no paint, and whether the job exists depends on the camera's distance (`FullCellShareReach`).

This step changes the rounding of the capture once, so its stills differ from the head before it by a little. Its stills and a walk film are judged against `main` like any change of the light. Acceptance criterion 1's largest pixel difference of 0 applies to the cache against this step's head.

### Step 1's results (PR "Part of #151")

- **The tests.** `LightVolumeLatticeCaptureTests` holds tests 1 to 3 and two of the anchor's moves. Before the step, a still surface's words changed in 171 of 781 used bins of the 0.25 m grid, 22 of 618 of the 0.5 m grid and 95 of 479 of the 1 m grid for a camera move of 1 to 3 mm. After it, no word changes, also across a recenter of the home. Without the carry, the recenter changed every used bin.
- **The lamp test.** The sub-cell lamp of `LightVolumeDesignPTests` should have its edges exactly on column centers at half of its shifts. The capture's tie rule (`insideEdge`, a top-left rule) gives a center on an edge to one side only, so a lamp with exact corners takes 2 × 2 columns. But the test turned a plane by the quaternion of −90° about x, and the batcher normalizes each rotation: the rows then scale the lamp by 1.0000001 along y, its edges lie a float step outside the centers, and it took 3 × 2 columns at 4 of its 8 shifts. Its spread then rose to 1.33 and 1.59 against the bound of 1.25. `main`'s subtraction of the grid's corner rounded that step away, and that rounding changes with each grid step, so the cache cannot use it. The lamp now faces −z in its mesh, with exact corners on the centers. It takes 2 × 2 columns at every shift, and its spread is 1.009 under the bound of 1.25.
- **Stills** at 1920 × 1080, render scale 2/3, a frozen world at `main`'s settled exposure, against `main` at e83ad3f84: the deck differs by at most 2 levels of 255, the cabin by 8 at 3 pixels, the cockpit by 11 at one pixel of a faint patch on a wall, and the crowd and the deep yard not at all.
- **Time** on aleph (RX 9060 XT, RADV), `tools/ab-timing`, a warm-up and 5 interleaved rounds at 1920 × 1080 and render scale 2/3, `main` at e83ad3f84 against the step at d6d8c85b0. Medians in ms:

| Scene | Capture, main | Capture, step 1 | Frame span, main | Frame span, step 1 |
|---|---:|---:|---:|---:|
| Deck | 0.414 | 0.428 | 7.235 | 7.273 |
| Cabin | 0.540 | 0.547 | 8.066 | 8.112 |
| Crowd | 0.242 | 0.243 | 7.050 | 7.061 |

  The runs of the frame span overlap in each scene, so the spans differ within the noise.

### Decision 2: the hand-over band is captured in each frame

A band cell's paint is weighed by the share of the finer cell that holds each sample, and the share follows the camera's place, not the snap. Two ways to keep the cache free of the camera were weighed:

| Way | Exact against a full capture | Cost |
|---|---|---|
| Capture the at-rest triangles of the band cells in each frame, with the full capture's code and a cell mask (chosen) | Yes. The same code computes the same words. | Measured: 0.049 ms on the deck, 0.045 ms in the cabin, about 0 in the crowd. |
| Cache the band's sums per finer cell at weight 1, and weigh them in the start pass | No. The capture rounds each sample's weighed area, round(k × a), and a sum of rounded products differs from the rounded product of the sum. The rounding of every coarser face in the band would have to change, and #93's proof that a group's place stays in its cell rests on the rounding per sample. | 8 finer cells per band cell in the cache. |

The band of a coarser level holds 296 cells when the finer grid lies on the coarser lattice (8³ − 6³) and 386 cells when it lies half a coarser cell off (9³ − 7³), of 4,096 or 5,832. By cluster boxes, 80 to 84% of the coarser levels' at-rest triangles reach the band, because one cluster of 64 triangles often spans a whole wall. So the time follows the band's columns, not its triangles, and a band job must walk only those columns:

- It cuts the triangle's columns to the band's outer box across its axis.
- When the triangle's range along its axis lies inside the inner box, it skips the hole of columns whose cells all lie in the inner box.

With a mask per cell alone, the deck's band took 0.334 ms of its 0.382 ms capture. A few large triangles of the floor and the walls cross whole grids, and one workgroup walks all of their columns in turn. With the cut and the hole, it took 0.049 ms. The hole's walk must not slow the other jobs: when every column of the crowd went through it, the movers' capture grew by 0.06 ms. So only band jobs take it.

The band jobs take the full capture's flags for each instance and level, so a band cell gets the same words as in a full capture.

### Decision 3: the frame starts from the cache by a copy

The start pass replaces today's clear. It clears the frame's sums as today, then copies each owned cell whose occupancy bit is set from its slot. Band and inner cells stay at 0.

The other way is to leave the frame's sums empty of surfaces at rest and let each reader read the cache as well. It is rejected:

- The restriction adds into the coarser cells in place, and the outgoing pass overwrites `source`. Both would have to write a third place.
- The bins share their memory with `sweepPrep` and the field, which the frame overwrites.
- Seven passes and their C# references would change. The copy changes none.

Bytes per frame: the clear writes 20.2 MB as today. A copy of every slot would read 16.2 MB and write it again. Measured on aleph in all three scenes:

- The clear of 20.2 MB takes 0.036 ms.
- A second clear takes 0.025 ms more.
- A copy of 13.48 MB inside the buffer takes 0.064 ms more, about 4.7 µs per MB.

So a copy of all slots would add about 0.077 ms. The occupancy bit limits the copy to the slots with surfaces at rest. The faces with paint of the timing scripts give an estimate of about 25% of the cells in the cabin and the deck and about 2% in the crowd. That is about 0.02 ms and 0.002 ms. The build measures the occupied share.

### Decision 4: the causes of change, in one place

At the start of each frame, `LightVolumePass` updates the cache in one method. It marks dirty slots from these causes:

1. **Cells that the cache does not hold.** Each level's grid box less its held box: the entered slab after a grid step, two or three slabs after a diagonal step, and every cell after a camera jump of more than a grid.
2. **A new or moved anchor, a change of the camera's home or the first frame.** The held boxes and the ledger empty, so every cell is dirty.
3. **An instance at rest that is new to the ledger** (spawn, shown again, stopped moving, entered the volume's reach): its new box.
4. **A ledger entry that the snapshot no longer has at rest** (removal, hidden, made glass, started moving): its old box.
5. **A ledger entry whose key matches but whose inputs differ** (mesh, material, flags, scale, pose, light): its old box and its new box.

The ledger compares floats bit for bit, and an instance at rest has the same rows in every frame because its pose equals its previous pose exactly (#107).

A build without motion data (a camera cut, a change of frame, the first frame of an object) counts every rigid mover as at rest for one build (#93). The ledger takes such an instance in for one frame and drops it in the next. Both updates are exact, so the only cost is two small cache updates.

Then the cache update clears the dirty slots and captures into them every instance at rest whose clusters reach their cells, masked to the dirty slots, as a weight-1 capture. A cleared slot loses the sums of every instance in it, so the update captures them all again. Subtraction would not do: a mask bit is an OR and cannot be taken back. A cache update runs as its own dispatch before the start pass, and a frame without dirty slots records no dispatch.

### Determinism

- **The order of the writes changes no word.** Each word is a sum of integer adds modulo 2³² or an OR of bits, and both are commutative and associative. The workgroup's slots in shared memory add integers too, so the path of a sample through a slot or straight to the volume changes no sum.
- **A sample's words depend on fixed inputs.** After decision 1 they depend on the triangle's corners relative to the anchor, the material, the job's flags and the level, and in a band cell also on the share. In an owned cell, the frame's words are the cache's words plus the movers' words. The cache's words are the weight-1 capture of the instances at rest, and a full capture writes the same words there. In an owned cell, every sample has weight 1 and keeps its bins. It also belongs to a job that exists, because the cuts of `InsideGrid` and `FullCellShareReach` leave out only instances whose samples all lie in band or inner cells.
- **A frame with a dirty box gives a full capture's words.** A dirty slot's words are the sum over the instances at rest in the snapshot, captured fresh. A slot that is not dirty holds instances whose inputs did not change, so its sum did not change. The ledger catches every change of input, because the key and the inputs hold everything that a sample reads.
- **Band and inner cells** get the same code and inputs as in a full capture: the band jobs, the movers' jobs, and nothing in inner cells.

### The tests, red first

The build starts from these behavior tests. Each compares words bit for bit, on one machine.

1. `AStillSurfaceGivesTheSameCaptureWordsWhereverTheCameraStandsInOneGridPlacement`. Red today, as the research test found.
2. `AStillSurfaceGivesTheSameWordsInALatticeCellAfterTheGridStepsAwayAndBack`.
3. `ACoarserLevelWritesNothingIntoACellInsideTheFinerGridsInnerCells`.
4. `TheCachedCaptureEqualsAFullCaptureOnEveryFrameOfARandomCameraPath`: a seeded path with steps of every level, diagonal steps, crossings of a snap back and forth and a jump. Each frame renders twice, with the cache and with a full capture, and compares the faces' words, the place words, the bins and the planes.
5. `TheCachedCaptureEqualsAFullCaptureUnderRandomChangesOfInstancesAtRest`: on the same kind of path, seeded spawns, removals, hides, changes of mesh, material, scale and pose, and starts and stops of motion.
6. `AGridStepCapturesOnlyTheEnteredSlab`: the dirty slots of a step are exactly the slab, and a still camera over a still scene records no cache update.
7. `AnInstanceThatStartsMovingLeavesNoSumsInTheCache`: the cache equals the cache of the same scene without that instance, and the frame equals a full capture.
8. `AnInstanceThatStopsMovingEntersTheCacheOnce`: its boxes are dirty in that frame and in no later one.
9. `TheBandFollowsTheShareWhileTheCameraWalksBetweenSteps`: walks of a few centimeters with no step change no slot, and each frame equals a full capture.
10. `ANewAnchorOrFrameEmptiesTheCache`, and `TheFirstFrameFillsTheWholeCache`.
11. `TheCacheHoldsNoWordOfAMover`.

The invariant check is `LightVolumePass.AssertRestCacheInvariants`, run on demand from a test or from a debug switch (`VulkanRenderer.AssertRestCacheInvariants`, as for contact occlusion). It captures the snapshot's instances at rest afresh into a scratch cache and compares the slots word for word. The invariants:

1. Each held slot holds the weight-1 capture of the instances at rest of the last update.
2. The ledger holds exactly those instances with their inputs.
3. Each level's held box is the grid's box of the last frame.
4. A slot's occupancy bit is set exactly when one of its words is not 0.
5. The anchor lies within 16 m of the last update's eye along each axis, in that update's physics home.

### Cost

Measured on aleph (RX 9060 XT, RADV) on 2026-12-08, at 1920 × 1080 with the headless render scale of 2/3, with the step timings on. Each scene ran a warm-up and 3 interleaved rounds of every variant, and a second batch repeated the full capture and the movers. Each run's median over 120 frames is given in ms, and the rounds of one variant lie within 0.01 ms of each other, except the slab rows. The scripts are `temporal-upscale-timing.json` (the deck), `ter-kh4g-cabin-timing.json` (the cabin) and `ter-kh4g-crowd-timing.json` (the crowd). The research tree's switches skipped jobs by group or masked them to the band or to a slab of cells. They did not change the clear, which the table gives apart.

| Variant | Deck | Cabin | Crowd |
|---|---:|---:|---:|
| Clear of the sums (20.2 MB), today | 0.036 | 0.036 | 0.036 |
| Full capture, today | 0.382 | 0.515 | 0.505 |
| Movers only | 0.002 | 0.021 | 0.505 |
| At rest only | 0.382 | 0.509 | 0.150 |
| Movers and the band's at-rest columns | 0.051 | 0.066 | 0.502 (first tree) |
| The same and a slab on all three levels at once | 0.057 to 0.071 | 0.070 to 0.079 | 0.502 to 0.505 |

**The at-rest share.** The capture without the surfaces at rest keeps 0.5% of its time on the deck and 4% in the cabin. In the crowd, the movers alone take the whole time, so the share is 0. The crowd's one still instance is a floor of 12 large triangles, whose columns one workgroup walks in turn in 0.150 ms beside the movers' workgroups.

| Scene | Triangles at rest per level (0.25, 0.5, 1 m) | Movers' triangles per level | Jobs at rest, of movers |
|---|---|---|---|
| Deck | 3,314, 4,182, 5,214 | 0, 0, 0 (1 mover, no job) | 127, 0 |
| Cabin | 6,743, 8,660, 10,798 | 11,836 on each level (4 movers) | 266, 12 |
| Crowd | 0, 0, 12 | 0, 237,600, 1,821,600 (rigged people) | 1, 52 |

**Estimated capture with the cache**, in a frame without a grid step: the clear, the copy of the occupied slots (about 0.02 ms), and the movers with the band.

| Scene | Today: clear and capture | With the cache | Change |
|---|---:|---:|---:|
| Deck | 0.418 | about 0.11 | −0.31 |
| Cabin | 0.551 | about 0.12 | −0.43 |
| Crowd | 0.541 | about 0.54 | about +0.002 |

A frame with a grid step adds its slab: at most 0.02 ms on the deck and 0.013 ms in the cabin, measured with a slab on all three levels at once. A step moves only one level per axis, because the levels' snaps lie at different places (odd multiples of 0.125, 0.25 and 0.5 m). A change of an instance at rest costs a slab's order of time for its boxes. A new anchor or a change of frame costs one full capture into the cache, about today's time, in that frame.

Acceptance criterion 1 asks that the capture's time fall by the at-rest share. With the band and the copy, the expected fall is about 0.31 ms on the deck and 0.43 ms in the cabin, 74% and 78% of the clear and the capture together.

**Memory:** 16,155,648 bytes for the cache and 3.5 KB for the occupancy and dirty bits. The volume's buffer stays as it is.

### Prior art, and how its situation differs

- **Clipmaps with toroidal addressing** (Tanner, Migdal and Jones, "The Clipmap", 1998, and the geometry clipmaps of Losasso and Hoppe, 2004). A window of a large texture or terrain moves with the viewer, its texels wrap in memory, and a move loads only the strip that enters. The data is a function of the texel, so the wrap is exact. The rest cache uses the same addressing: its slot is a function of the lattice cell, and decision 1 makes the slot's words a function of the cell too.
- **Godot's SDFGI cascades.** Nested grids around the camera scroll by whole cells and voxelize only the entered slab. They hold static geometry only, dynamic objects get no bounce from them, and approximation is accepted. Ours captures movers in every frame and must be exact, so it needs the lattice-exact capture and the ledger. Godot needs neither.
- **Unreal's Lumen surface cache.** It keeps captures of surface cards across frames and updates a budget of them per frame, so a change can lag. Ours updates every dirty cell in the frame of the change, with no lag, because the scenes hold tens of thousands of triangles at rest, not millions.

The constant cost against the gain at our sizes: the cache adds the band capture, the copy of occupied slots and a CPU pass over a few hundred instances. These are measured or estimated above at 0.06 to 0.09 ms, against the at-rest work that they replace.

### Build plan

1. **The lattice-exact capture.** The position in doubles in the snapshot, the anchor, coordinates from the anchor, the exact weight 1 outside the finer grid, and no writes into inner cells. Tests 1 to 3. Stills against `main`, a walk film and the capture's A/B. This step stands alone and merges first.
2. **The rest cache for grid steps.** The buffer, the slots, the held boxes, the cache update for entered cells, the first frame and the anchor, the start pass with the occupancy bits, and the band jobs. All instances at rest are treated as fixed. Tests 4, 6, 9 and 10, on scenes without changes.
3. **The ledger.** The diff, the dirty boxes and the causes 3 to 5. Tests 5, 7, 8 and 11.
4. **The invariant check** and its debug switch.
5. **`ARCHITECTURE.md`**, the A/B on aleph against step 1's head, the stills (largest pixel difference 0 against step 1's head), a walk film, then coverage and mutation testing.

### Step 2's results (PR "Closes #151")

The rest cache, the ledger, the band jobs, the start pass and the invariant check merged as one step. `ARCHITECTURE.md` describes the result. This section gives the measurements and the choices that the build settled inside the design.

- **Equality.** `LightVolumeRestCacheTests` renders seeded camera paths and seeded changes of surfaces at rest with the cache and without it, and every word of the capture is equal on every frame. With the debug switch `CheckRestCache`, each frame also fills a scratch buffer with a fresh rest capture of every slot, and `AssertRestCacheInvariants` finds it equal to the cache word for word. A still camera over a still scene updates no slot after the first frame.
- **Stills.** The deck, cabin, cockpit, crowd and deep yard, 4 frames each at `main`'s settled exposure, equal step 1's head (`main` at 03749dc16) in every pixel.
- **Time** on aleph (RX 9060 XT, RADV), `tools/ab-timing`, a warm-up and 5 interleaved rounds at 1920 × 1080 and render scale 2/3, `main` at 03749dc16 against the cache. Medians of the capture step in ms:

| Scene | Main | With the cache | Change | Estimate above, of its baseline | Frame span |
|---|---:|---:|---:|---:|---|
| Deck | 0.427 | 0.224 | −48% | about 0.11 of 0.418 | −0.187 ms, every run |
| Cabin | 0.547 | 0.144 | −74% | about 0.12 of 0.551 | −0.406 ms, every run |
| Crowd | 0.243 | 0.218 | −10% | about 0.54 of 0.541 | within the noise |

- **The shortfall against the at-rest share.** Acceptance criterion 2 asks for a fall by the at-rest share: 99.5% on the deck and 96% in the cabin. The band jobs follow the camera by decision 2, so they stay in every frame. On the deck they take 0.16 ms of the 0.224 ms: a few hull and terrain triangles cross a whole coarser grid, and one workgroup walks their columns in turn. The research tree's band took 0.049 ms with the cut to the band's box and the hole. The build has the cut and skips the triangles and clusters wholly inside the inner cells. A skip of the hole per column cost more than it saved, so the build does not have it. The clears take 0.038 ms and the start pass 0.019 ms.

Choices settled inside the design:

| Choice | Design above | Build | Reason |
|---|---|---|---|
| The cells that the cache gives | Owned cells: no part of the finer grid lies in the cell | Every cell of the finest grid, and a coarser cell whose closed box does not touch the finer grid's closed box | On the high side a cell that touches the finer grid at a face is needed: a slanted triangle's bin range that ends exactly on the face leaves its sample to the restriction (`ACornerOnTheFinerGridsHighFaceLeavesItsBinToTheRestriction`). On the low side the layer is one more than needed, and one rule covers both sides. |
| The ledger's key | Entity, generation and part, with the inputs | The inputs alone, counted: mesh, material, flags, light, rows from the anchor, scale and radius, with the floats as their bits | Two equal surfaces in one place write the same words, so the count tells when one of them leaves (`OneOfTwoEqualSurfacesAtRestInOnePlaceLeavesTheCache`). The key needs no entity. |
| The radius of a surface's box | The instance's bounding radius | The larger of the bounding radius and the mesh's extent (`SceneBatcher.MeshExtent`) | A game can set a bounding radius smaller than the mesh, and the ledger then missed cells (`ABoundingRadiusSmallerThanTheMeshStillMarksEveryCellOfTheMesh`). |
| A slot's layout | 1,152 bytes: the at-rest place words only | 1,440 bytes, the volume's full layout of a cell | The start pass copies words one to one, and the capture's code writes a slot as it writes a cell. The buffer is 20,251,756 bytes (19.3 MiB) with the occupancy and dirty bits. |
| The start and clear passes | Not settled | One workgroup per cell, whose invocations copy consecutive words | With one invocation per cell, neighbouring invocations read 1,440 bytes apart. |
| The cache update | A dispatch masked to the dirty slots | A clear of the dirty slots, then the rest capture with its jobs culled to the box of the dirty cells | The design's update. A barrier separates every dispatch that writes the cache, because the validation layers do not see hazards through device addresses. |

No walk film was made: the cache's frames equal the full capture's in every word, so a walk shows the same pixels as step 1's head.

### The band jobs' large clusters (#162)

Step 2 left the deck's band jobs at 0.16 ms of the 0.224 ms capture step. Issue [#162](https://github.com/alexispurslane/tertius/issues/162) asked for the research tree's 0.049 ms. That tree's switches were never committed, so the issue measured the band first. A research build (branch `research-162-stats`) recorded, for each workgroup of the frame's capture in frame 60, the columns that it walked and its start and end on the GPU's 100 MHz clock. It drew the scenes with `--gray-box`, without the Blue Danube art of the deck and the cabin. Its terms:

- Columns walked: the (triangle, column) pairs that a workgroup steps through, 64 at a time.
- Hole columns: columns of a triangle whose range along its axis lies inside the inner box, in a cell of the inner box. The frame's capture writes nothing there.
- Useful columns: columns that add at least one word.

| Scene | Band workgroups | Columns walked | Hole | Useful | Longest band workgroup | Capture dispatch's span |
|---|---:|---:|---:|---:|---:|---:|
| Deck | 5, of which 3 with columns | 28,798 | 7,008 (24%) | 4,921 (17%) | 259 µs, 13,600 columns of 10 triangles | 259 µs |
| Cabin | 12 | 3,021 | 368 | 1,338 | 39 µs, 863 columns | 39 µs |
| Crowd | 1, the floor | 1,784 | 0 | 519 | 75 µs | 164 µs, set by the movers' 8,684 workgroups |

The counters slow the walk, so these spans run above the uninstrumented time. On the deck, the frame's whole capture dispatch held 5 workgroups. Three clusters of large hull and terrain triangles each walked 6,880 to 13,600 columns, about 1.2 µs per step of 64 columns, while the rest of the GPU had no work.

**Why the build's skip of the hole lost.** In the deck's longest workgroup the hole held 17% of the columns, 2,304 of 13,600, and those columns already end at the test of the inner cells. A test per column keeps the walk at the same number of steps, saves little and adds a test to every column. The hole cannot explain the research tree's 0.049 ms, and the tree is gone, so its cause stays unknown.

**Decision: spread a cluster's columns over workgroups.** A walk of only the band's columns removes at most the hole, 17% of the longest workgroup. A spread over S workgroups divides that workgroup's walk by S, and it changes no word: each column of each triangle still runs once, the sums are integers and the masks are ORs. So a job gives each cluster one workgroup per 64 columns of the largest face of the cluster's placed box inside the job's box, at least 1 and at most 32. Each of a cluster's workgroups prepares the cluster's 64 triangles, and the part-th takes the blocks of 64 columns part, part + S, and so on. The count rides in the job record's spare word, so the rest cache's model, its buffers and every capture word stay as they were. The rule covers every job, not only band jobs, because the movers' small clusters take 1 and the rest capture's refill gains too. A deformed copy has no cluster boxes and takes 1.

Four settings, timed in the research build with its counters and with `--gray-box`, picked the rule's numbers. Capture step in ms:

| Columns per workgroup, cap | Deck | Cabin | Crowd |
|---|---:|---:|---:|
| No spread | 0.287 | 0.103 | 0.220 |
| 256, 8 | 0.105 | 0.093 | 0.218 to 0.220 |
| 128, 16 | 0.090 | 0.083 | 0.219 |
| 64, 32 (chosen) | 0.083 | 0.077 | 0.219 |
| 32, 64 | 0.082 | 0.077 | 0.218 to 0.219 |

**The crowd.** The first build cost the crowd 0.9 µs: every workgroup divided its number by the job's count before its prepare, and the crowd's 8,685 mover workgroups each paid that latency. A branch on the count, uniform over the workgroup, skips the divisions where the count is 1.

**Results** on aleph (RX 9060 XT, RADV), `tools/ab-timing`, 2/3 render scale, against `main` at a73ddfb3a in its own checkout, the branch at 53b60e17a, with the deck and the cabin drawn with their Blue Danube art as in #161's runs:

| Scene | Rounds | Main (ms) | With the spread (ms) | Change | Frame span without the capture pass |
|---|---:|---:|---:|---:|---|
| Deck | 5 | 0.225 | 0.099 | -56% | -0.137 ms, every run |
| Cabin | 5 | 0.145 | 0.137 | -5% | +0.013 ms, the runs overlap |
| Crowd | 7 | 0.218 | 0.218 | 0% | -0.011 ms, the runs overlap |

Main's times equal #161's 0.224 and 0.144 ms because both runs drew the same scenes. An earlier run of this issue passed `--gray-box`: there main took 0.2815 ms on the deck and 0.1017 ms in the cabin, against 0.0825 and 0.0762 ms with the spread, and the frame span fell by 0.188 and 0.033 ms in every run. On the deck the clears take 0.038 ms and the start pass 0.019 ms of the 0.099 ms. The stills of the deck, cabin and crowd, 120 film frames each, equal main's in every pixel, both with the art and with `--gray-box` (360 pairs each, largest pixel difference 0).
