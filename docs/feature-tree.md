# Replaying a feature tree in CATIA

`catia_mcp/tree` replays a CAD feature tree (version 1, the CAD-neutral JSON a
build123d model is traced into) as native, editable CATIA features. It is the
engine of a bridge that receives trees as data. It runs no code from the tree
and gives no agent access to CATIA.

## Commands

```bat
python -m catia_mcp.tree check TREE.json
python -m catia_mcp.tree reference TREE.json
python -m catia_mcp.tree build TREE.json --plm-type 3DShape
python -m catia_mcp.tree capabilities [--create] [--risky 3dpart]
```

`build` first probes what this CATIA can do and refuses a tree that needs
something found unavailable; `capabilities` runs that probe on its own
([capabilities.md](capabilities.md)).

- **`check`:** the preflight only, with no CATIA. If any feature is unsupported or malformed, the whole tree is refused. Each reason is listed once, with its count and model lines.
- **`reference`:** the expected per-part volume, area and centre of gravity, built with build123d (`pip install -e ".[differential]"`).
- **`build`:** builds the tree in CATIA. It attaches to a running CATIA and never starts one: on 3DEXPERIENCE a fresh start needs an interactive login. Each part goes into a new part, a 3D Shape by default on 3DEXPERIENCE. Nothing is saved.
  - **Checks:** each part's volume is compared with build123d's when build123d is installed. Editability is proved by lengthening the first pad by 1 mm, checking that the volume moves, and restoring it.
  - **Report:** written to `tree_report.json`, with `success`, `native_history`, `editable`, `parts_detail` and `error`.
  - **Prefixes:** `--part ID --until FEATURE_ID` builds a prefix of one part, for development.
  - **Topology filter:** `--ownership auto|strict|off` (or `CATIA_MCP_TOPOLOGY_OWNERSHIP`) sets the ownership filter fillets, chamfers and shells use (see below). `auto` is the default.
  - **Drawings:** `--drawing auto` then draws each part and the product: see [drafting.md](drafting.md).

Keep the new part's window active during a build. The build stops if the
active window changes, because 3DEXPERIENCE measures and searches only in the
active editor.

Colours, materials and mass, product properties and Knowledgeware (a
parameter set, a design table, checks) are applied after each part when the
tree carries them: see [materials-properties.md](materials-properties.md).

## Supported features (milestones 1 to 5)

| Tree feature | CATIA |
|--------------|-------|
| `sketch` (`line`, `circle`, 3-point `arc`, `spline`) | A sketch on the origin plane, or on a named offset, angle or equation plane in a `Tree_Construction` geometrical set, one per distinct plane ([surfaces.md](surfaces.md)). Splines: see [Spline sketch entities](#spline-sketch-entities) |
| `extrude` `new_body` | Pad in the part's main body, then in new bodies |
| `extrude` `join` / `cut` / `intersect` | Pad in a tool body, then Add / Remove / Intersect into the target |
| `extrude` with `taper` (degrees, build123d's sign: positive narrows the solid), one-sided or symmetric, along the normal or a `direction` | One Multi-sections Solid per loop, from the loop to its 2D offset, as build123d builds it: inner loops get the opposite offset (holes widen when the outer loop shrinks) and are removed, the pieces are joined |
| `extrude` with `direction` (the full vector, as build123d's `amount` along `dir`; a `distance`, if given, must be its length or its height) | Pad along a 3D line in `Tree_Construction` (`SetDirection`), symmetric or not |
| `revolve` (any axis in the sketch plane, any angle up to 360) | Shaft in its own body, then combined like an extrude. The axis is the CATIA sketch's own H or V axis when the tree's axis is one of them, otherwise a 3D line in `Tree_Construction` |
| `combine` | Add / Remove / Intersect |
| `hole` `simple` / `counterbore` | Cylinders cut as the contract's hole profiles: through holes span ±`effective_depth`/2, and a counterbore clears `effective_depth` above |
| `hole` `countersink` | A revolved profile cut, as build123d's `CounterSinkHole` builds it: the hole, a cone of the given angle, and clearance above |
| `mirror` followed by a `combine` `join` of its copy into its source | One CATIA Mirror of the source body. Any other use of a mirrored body is refused |
| `split` (`keep` `top` / `bottom`) | Split by the plane, keeping the side the tree keeps |
| `loft` between two sections in parallel planes (one profile each, no holes), every operation | Multi-sections Solid in its own body. Each section is redrawn with the vertices build123d pairs the sections by, coupled vertex to vertex from matching closing points (GSD points in `Tree_Construction`) |
| `loft` `ruled` through three or more sections, every section a circle or every section with the same number of edges | One two-section Multi-sections Solid per consecutive pair (OpenCascade's ruled loft is one ruled band per pair), each checked as above, the later ones joined into the first |
| `remove` | The bodies the model drops are deleted (hidden, with a note, if CATIA keeps them) |
| `scale` (`factors` along the axes of an orthonormal `frame`, about its origin) | An Affinity whose origin, XY plane and first direction are the frame's (live on R428, uniform and not: exact). On V5, equal factors try a Scaling about a construction point at the frame's origin first (R428 refused it: the help asks for a vertex or a planar face of the body). Checked by the volume (times the factors' product) and where the centre of gravity goes (scaled along the frame's axes) |
| `copy` (a rigid `matrix` [R\|t]) | The source body pasted as a result into a new body (`PasteSpecial "CATPrtResult"`, linked to the source; without the link if CATIA refuses), then a Rotate about the line through the world origin along the rotation's axis and a Translate by t (Part Design transformations of the body in work), each checked by where the copy's centre of gravity goes (R c + t), with an unchanged volume. The rotation's sign and the translation's members are not documented: the other sign, then a translation by coordinates, are tried, and the report notes each refusal |
| `sweep` of one profile along a planar, tangent-continuous path of lines and arcs, the profile perpendicular to the path where it starts, every operation | Rib in its own body, along the path drawn as a sketch in its own plane |
| `fillet` with a constant radius on line and circle edges | One Edge Fillet (`AddNewSolidEdgeFilletWithConstantRadius`, tangency propagation) on the matched edges, one edge per tangent chain |
| `chamfer` with one or two distances on line and circle edges | One Chamfer (`AddNewChamfer`, two-length mode, tangency propagation). With two distances, `distance` goes on the plane `face`, which must hold every edge |
| `shell` with no removed face (build123d's `offset` without openings): `Kind.INTERSECTION` either way, `Kind.ARC` inward | One Thickness (`AddNewThickness`, then `AddFaceToThicken`) on every face of the body: each face moved, its neighbours re-intersected. The sign CATIA gives the offset is not documented: a Thickness that moves the volume the wrong way is deleted and made again with the other sign (live on R428 the tree's sign was right: 2 mm inward and 1 mm outward, both exact) |
| `shell` with at least one removed face, inside or outside, `Kind.ARC` or `Kind.INTERSECTION` | One Shell (`AddNewShell`, then `AddFaceToRemove`), the thickness inside (`thickness` < 0) or outside |
| `draft`, `extrude` with `until`, `hole` with `thread` or a V `bottom`, `loft` to a point | See [part-design.md](part-design.md): a Draft, a Pad or Pocket up to next / last / a plane / a face, a tapped Hole, a Multi-sections Solid to a point (a Close Surface for a pyramid, a Shaft for a cone). Live on R428: every m10 fixture exact |
| `sweep` along a `helix`, `thread`, `hole` `pattern` user, `move`, `mirror_in_place` | See [part-design.md](part-design.md): a GSD Helix and a Rib or Slot, a cosmetic Thread, a Hole and a User Pattern, Rotate and Translate, Symmetry. Not run live yet (m11 fixtures) |

What the bridge covers of each CATIA workbench: [coverage.md](coverage.md).
How a model travels from build123d to CATIA and back: [data-flow.md](data-flow.md).

Surface features (`surface`, `join_surfaces`, `split_surface`, `thicken`,
`close_surface`, `trim_surfaces`, `extract`) and 3D curves (`curve`) are in
[surfaces.md](surfaces.md).

Live on R428 (French), each on its first try and exact in volume: a body
copied once turned 90° (pasted as a result with its link, then a Rotate)
and once moved 30 mm (a Translate by direction and distance), a ruled loft
through three squares (two lofts joined), a chamfer given by an angle, a
Frenet sweep and a removed body.

A sweep with `frenet` is accepted: along a planar path the Frenet frame's
binormal is constant, so it is the same solid (build123d gives the same
volume and centre of gravity to 1e-6). A chamfer given by an `angle` is
build123d's own two-distance chamfer, `distance2 = distance * tan(angle)`,
and is built as one.

Everything else is refused by `check`, for now: variable-radius fillets,
fillets and chamfers on edges other than lines and circles, asymmetric chamfers without a plane reference face holding their
edges or with three edges meeting at a corner, outward offsets with rounded
edges (`Kind.ARC`: a Thickness does not round the convex edges), smooth (not ruled) lofts through more than two sections, ruled
ones mixing circles and polygons or different edge counts, lofts to a point,
between sections that are not parallel or with correspondence rails, sweeps
along 3D paths or paths with corners, tapers whose offset changes the
profile's topology (a loop collapsing or crossing itself or another) or that
meet an arc at a corner without tangency, `spline` entities in loft sections,
sweep profiles and sweep paths (only extrudes and revolves take spline
sketches), and parts placed by a parent location (`part.placement`). For
those, `catia_mcp/tree/placement.py` is ready to move every 3D coordinate of a
part's features into the world (sketch planes, revolve axes, sweep paths, hole
frames, mirror and split planes, and any anchor point or direction), but it
is not used until the contract says whether a placed part's features are in
its own frame or already in world coordinates.
On CATIA V5, `--step-dir` lets STEP files stand in for a `base_feature` or an
unsupported feature, as bodies without history: see [step.md](step.md).

## Human style: the tree a designer would have made

By default (`--style human`) a join or a cut goes straight into the body it
changes, as a designer would model it:

| Tree feature | CATIA |
|---|---|
| `extrude` `join` (no taper, no direction) | Pad in the target body |
| `extrude` `cut` (no taper, no direction) | Pocket in the target body |
| `revolve` `join` | Shaft in the target body |
| `revolve` `cut` | Groove in the target body |
| `hole` (simple, counterbore, countersink) | one Hole feature per position, placed by a sketch holding one point on the hole frame's plane: through holes up to last, blind holes at their depth (flat bottom), counterbores with their head diameter and depth, countersinks by head depth and angle (`(D_cs − D) / 2 / tan(angle / 2)`) |

A Pocket or a Groove has no closed form: what it removes depends on the body.
So the build123d reference (`catia_mcp/tree/reference.py`, `expected`) records
every live body's volume and centre of gravity after each feature
(`features: {feature id: {body: {volume_mm3, cog_mm}}}` in the expected
properties). After each such feature, the body must have changed as
build123d's did:
- the volume added or removed agrees within max(1e-3 mm³, 1e-3 of the
  change), plus the spline allowance;
- the change's own centre (its first moment over its volume, so earlier
  small differences cancel out) agrees within the per-feature tolerance.

A feature that fails is flipped once (`DirectionOrientation` for a Pad or a
Pocket, the angle moved to the profile's other side for a Shaft or a Groove,
`Reverse()` for the Holes), and anything else stops the build. Holes are the
exception: build123d drills a through hole both ways from its frame, a Hole
only one way. When up to last cannot match (material on both sides of the
frame), the Holes are deleted and the hole is cut as cylinders in tool
bodies, with a note.

Every other feature, and every part without snapshots (build123d not
installed, `--expect none`, or expected volumes from a file without
`features`), is built as below (`--style exact`): each solid in a tool body,
checked against its closed form, then combined.

**Centred primitives.** build123d's centred `Box` or `Cylinder` arrives as
a sketch on a plane offset by half the height (`params.distance.base_shift`
0.5). It is drawn on the middle plane instead, often an origin plane, and
padded both ways (`IsSymmetric`, half the height each side).

**Script parameters** (`catia_mcp/tree/parameters.py`). The tree's `params`
say which number in the build123d script each value came from. Each
`literal` number becomes one CATIA user parameter holding the script's
value, named after the feature and the argument (`Extrude1_height`,
`Hole1_radius`), with the source line as its comment. Every CATIA value it
set is driven by a formula written as a designer would:

| Script | CATIA |
|---|---|
| `Box(60, 40, 8)` | `Extrude1_height` = 8 mm; the Pad's length `= Extrude1_height/2` (symmetric) |
| `Hole(3)` | `Hole1_radius` = 3 mm; each Hole's diameter `= Hole1_radius*2` |
| `fillet(..., radius=4)` | `Fillet1_radius` = 4 mm; the fillet's radius |
| `chamfer(..., length=0.5)` | `Chamfer1_length` = 0.5 mm; both lengths |

A signed script number keeps its sign in the parameter: `extrude(amount=-6)`
gives `Extrude2_amount` = -6 mm and a Pocket depth `= -Extrude2_amount`, the
direction being set apart. A centred primitive joined or cut into a body
(`body + Cylinder(...)`) is drawn on its middle plane too.

Numbers the script does not write (`computed`) get no parameter; they stay
editable in their feature. After the formulas the part must keep its
volume; if it does not, or CATIA refuses a parameter or a formula,
everything made for the parameters is removed, every value they drove is
put back, and the report's `parameters_note` says why. The editability check then edits the first
pad's parameter, as a designer would.

**Patterns** (`catia_mcp/tree/patterns.py`). build123d's `GridLocations`
and `PolarLocations` reach the tree only as a hole's list of frames, so the
layout is recognised from the frames' origins, in the first frame's plane:

- a **grid**: every combination of nx equally spaced X values and ny equally
  spaced Y values (a single row when one count is 1) becomes one Hole at the
  corner with the lowest X and Y and a **Rectangular Pattern** (counts and
  spacings), its two directions given by construction lines along the
  layout's X and Y;
- a **crown**: three or more positions equally far from a centre at equal
  angular steps (a full circle or an arc) becomes one Hole at the start of the
  run and a **Circular Pattern** about the line through the centre, along
  the holes' axis.

The holes are checked together against build123d's body after the feature,
the seed reversed once if needed. Which way an origin plane or an axis
points a pattern is not documented, so a pattern that does not match is
deleted and rebuilt the other way round (both directions, then each one; the
axis reversed for a crown) before giving up.

Live on R428 (French, 3D Shape): a circular pattern of a sketch-placed Hole
matched build123d on its first try (`m7_hole_circle`). A rectangular one
with PlaneYZ / PlaneZX as directions (the V5 recipe) matched none of the
four ways round: one way left a single hole, another a single column of 3,
so the plane did not give the X direction. With construction lines from
the seed's frame along +X and +Y, the grid matched with both directions
reversed (`m7_hole_grid`): on R428 a pattern runs against its direction
lines, so that way is tried first. When no way round matches, the report
lists what each one removed. If CATIA refuses the pattern (V5 refuses a
circular pattern in a part holding a geometrical set) or the result does not
match, the seed and the pattern are deleted and each position gets its own
Hole; the report notes why.

**Sketch constraints** (`catia_mcp/tree/constraints.py`). In the human
style the sketches of pads, pockets, holes, shafts and grooves are drawn as
connected
contours and constrained as a designer would, in the CATIA sketch's own
frame:

| Shape | Constraints (all fully constrained) |
|---|---|
| axis-aligned rectangle | horizontal x2, vertical x2, width and height (lengths), and its position: symmetric about the sketch axis it is centred on, on an axis it touches, else its distance to each axis |
| circle | radius, and its centre on the origin, on an axis, or at a distance from each |
| a Hole's position point | on the origin, on an axis, or at a distance from each |
| slot (two lines, two arcs tangent where they meet, along H or V) | 4 tangencies, each arc's radius, the lines' length, and its position: the arc centres symmetric about the axis across the slot when centred along it, else horizontal (or vertical) and the first centre's distance to the axes |
| stepped profile (a closed outline of alternately horizontal and vertical lines: a stepped shaft's revolve profile, an L or T pad) | each line horizontal or vertical, and its distance to the sketch axis it is parallel to (or on it): for a revolve profile on a sketch whose axis is the revolve axis, the radii and the step heights |
| regular polygon | vertices on a construction circle, its radius and centre, one side horizontal or vertical when one is; the sides are driven by formulas from the radius (side 1 `= 2*R*sin(180deg/n)`, the others `= side 1`), so editing the radius keeps it regular |

Each constraint is made on the geometry as drawn, so it already holds and
moves nothing: dimensions take the drawn value (made driving). Arcs and
circles are given a centre point, which CATIA does not create by itself. After the
sketch is closed every constraint must have status 0 and every dimension the
drawn value, or the feature's `constraints.problems` says which. A
constraint CATIA refuses is noted (`constraints.refused`) and skipped. Other
profiles (turned slots, irregular polygons, open arcs, splines) stay free,
listed in
`constraints.free`. The editability check also edits the first pad's sketch
width (or radius) by 1 mm and back (`sketch_editable`, `sketch_edit_note`).

Live on R428 (French): every rectangle and hole position was fully
constrained with status 0, and the sketch width edit moved and restored the
volume on every part (sample1's plate 60 → 61 → 60 mm). A closed circle has
no centre point until one is given (`CenterPoint` failed), so one is created
and set, as CATIA's own macros do; with it the flange's circle is fully
constrained. A slot (tangencies, symmetry of the arc centres) and a hexagon
(construction circle, 5 side formulas) were constrained with no refusal:
editing the hexagon's radius 12 → 13 mm scaled its volume by exactly
(13/12)², so it stayed regular. Stepped revolve profiles (12 constraints on
sample1's shaft) and groove profiles were constrained with no refusal, line
distances to the sketch axes included. A turned part with no pad has its
sketch edit check on its profile's first dimension.

Next: driving sketch dimensions by the script's numbers (the tree gives
no `params` for them yet: a contract request) (the tree gives no `params` for sketch dimensions yet: a
contract request).

## How the build stays faithful

- **Sketch frames:** sketch points are projected into the frame CATIA actually gives the sketch, read back with `GetAbsoluteAxisData`. A tree plane whose normal is the reverse of a CATIA origin plane's, such as `-XZ` (normal -Y), is drawn on that origin plane and padded the other way.
- **Pad checks:** every pad is checked in a body of its own, against the profile's area and centroid (volume, centre of gravity). It is flipped once if CATIA extruded it the other way, and anything else stops the build.
- **Revolve checks:** every revolve is checked by Pappus. The volume comes from the profile's first moment about the axis, and the centre of gravity, for a partial angle, also tells the turning direction. If CATIA turned the other way, the angle is moved to the profile's other side once.
- **Mirror and split checks:** a mirror must leave the centre of gravity on its plane. A split must leave it on the kept side, and is flipped once otherwise.
- **Loft checks:** a loft's shape depends on which point of one section joins which point of the other, and build123d (OpenCascade's `BRepFill_CompatibleWires`) decides that pairing itself. `catia_mcp/tree/loft.py` reproduces its two rules. On 300 random pairs of typical sections (circles, rectangles, regular polygons and slots, offset or not) it gave the same solid as OpenCascade, to 1e-6, for every pair it accepted (273), and refused the other 27. The rules:
  - **Same number of edges, with a corner somewhere:** the second section starts at the vertex, and runs in the direction, with the smallest sum of 3D distances to the first section's vertices once both are moved onto the same barycentre.
  - **Otherwise** (different counts, or smooth loops like a circle): each section's vertices are carried onto the other along rays from its barycentre, and snap to an unused corner within 10 % of the edge they land on.

  Where the result depends on the order OpenCascade visits the vertices in, which the tree does not give, the loft is refused rather than guessed. That happens for symmetric sections that pair equally well in two ways (a hexagon turned 30° from another), and for a vertex landing near a contested corner (a circle to a 2:1 rectangle). Each loft is then checked against the ruled solid's volume and centre of gravity, and deleted and rebuilt once with the second section reversed if CATIA twisted it.

  Known gap: with far-offset or irregular sections (a triangle well off another section's centre, for example), OpenCascade sometimes pairs the vertices in a reversed, twisted order that this module does not reproduce. Those lofts already look broken in build123d. The per-part volume check against the reference catches any such difference.
- **Taper checks:** build123d tapers by lofting each loop to its offset by `-|vector|·tan(taper)` (sharp corners between lines, concentric arcs), the opposite offset for inner loops. `catia_mcp/tree/extrude.py` builds the same offsets with each vertex paired with its own offset, so every section along the extrude is an exact offset and its area is quadratic: the volume is the prismatoid `h/6·(A0 + 4·Am + A1)` (on the `m5_*` fixtures, build123d matches the closed forms to 1e-9, and the plan's centre of gravity to 1e-5 mm). Each loft is checked as a loft, and the whole extrude against the prismatoid's volume and centre of gravity. A Pad and a Draft would keep the taper angle editable, but need a reference to every side face and a pulling direction whose sign CATIA's API does not document, and build123d itself uses this loft whenever the profile has holes or the taper is negative.
- **Oblique checks:** the Pad must give the profile's area times the height (`|direction·normal|`) and a centre of gravity half the vector away. If the first volume shows CATIA measured the length along the normal rather than the line, the length becomes the height, once; a reversed Pad is flipped once.
- **Sweep checks:** a sweep is checked by Pappus: the profile's area times the length its centroid travels along the path.
- **Spline checks:** see below.
- **Combine checks:** a combine is checked against what its operation can give.
- **Fillets, chamfers and shells** (`catia_mcp/tree/anchors.py`, `catia_mcp/tree/dressup.py`): the tree names edges and faces by geometry, as they are when the feature applies, never by index.
  - **Enumeration:** the body's edges or faces come from the localized topology search (`Topologie.Arête,sel` in French). On a body with booleans that search also returns the cells of the tool bodies nested under them: after a Remove, the tool body's own edges come back with the final ones, and a tool edge lying on the final shape (the floor of a blind pocket) then matches an anchor twice.
  - **Ownership filter:** each cell's `Reference.DisplayName` ends with the result it belongs to (`...;Remove.1_ResultOUT;Z0;G...)`), and only the cells of the body's last feature are kept. `auto` keeps every cell, with a note, when no name carries a context or none names the last feature; `strict` stops the build then; `off` keeps everything. The report records, per search, the cells found and kept and the contexts seen.
  - **Matching** (the contract's rules): an edge's length must agree within max(1e-4 mm, 1e-6 L) and every sample point lie within max(1e-4 mm, 1e-5 L) of it; the closest fit wins. A face's area must agree within max(1e-3 mm², 1e-5 A), then the nearest centroid wins; it must also lie within max(0.01 mm, 1e-3 √A) of the anchor's, so a missing top face is never replaced by the bottom one. Two cells fitting equally well (within 1e-9), or none, stop the build with the anchor. Edges are measured by their length and start, middle and end points (`GetPointsOnCurve`) and rebuilt as a line or the arc through the three points.
  - **References:** each cell is referenced by `Part.CreateReferenceFromBRepName` with its DisplayName turned into a label (`Selection_` and the result context dropped, `;WithPermanentBody;WithoutBuildError;WithSelectingFeatureSupport;MFBRepVersion_CXR15)` appended), in the context of the body's last feature. The resolved reference must measure as the anchor says; otherwise the selection's own reference is used, with a note.
  - **One feature:** a tree fillet or chamfer is one CATIA feature, since corners are solved jointly. With tangency propagation, which OpenCascade also applies, one edge per tangent chain is given.
  - **Checks:** the volume must change, within bounds (a fillet removes or adds at most 3 r² per mm of its chains' edges, a chamfer d1·d2/2; an inside shell leaves at most its area times the thickness). The strict check is the per-part volume against build123d, which applies the same anchors with the same matching.
  - **Asymmetric chamfers:** on straight edges both orientations give the same volume. The chamfer is built both ways round and keeps the one whose centre of gravity, along the reference face's normal, sits where `distance` on that face puts it: lower when `distance2` < `distance`, as the cut (or added) prism then lies nearer that face. The part's centre of gravity is then also compared with build123d's.
- **No other retries:** the first failure stops the build with its part and feature, and the document may then hold a partial model.

## Spline sketch entities

A `spline` is an exact rational NURBS: `degree`, 2D `poles`, `weights`,
`knots` (the full knot vector, multiplicities expanded) and `periodic`.
`catia_mcp/tree/nurbs.py` reads it in pure Python (no build123d or numpy at
build time) into rational Bezier spans by knot insertion. For periodic curves
it accepts the knots in any of three forms: textbook (`len(knots) =
len(poles) + degree + 1`), OpenCascade's flat knot sequence (the first poles
wrap around), or one period of knots, first and last one period apart.

- **Areas, centroids and revolves** use a polygon whose chords stay within
  1e-7 of the curve's size (at least 8 chords per span). The area error is
  under 1e-6 relative, against OpenCascade's in the tests, two orders below
  the part tolerance.
- **Circles and ellipses are drawn exactly.** A degree-2 rational spline
  whose spans are all elliptical arcs (standard-form weight below 1) of the
  same ellipse, turning the same way, is drawn as one `CreateClosedCircle`,
  `CreateCircle`, `CreateClosedEllipse` or `CreateEllipse`. This covers
  build123d's `Ellipse`, `EllipticalArc` and circles traced as splines. The
  feature check is the usual one.
- **Degree-1 splines** are drawn as lines.
- **Other splines are approximated.** CATIA's Automation has no call that
  takes poles, weights and knots. The curve is drawn as sketch splines
  (`CreateControlPoint` + `CreateSpline`) through points on it: one spline
  per smooth piece (split at corners), and a closed curve as two halves.
  Between two points the tangent turns by at most 2°, with at least 4
  intervals per span. Even straight chords between those points enclose the
  area to about turn²/12 (2e-4 relative for a round loop); an interpolating
  spline through them errs as turn⁴ (OpenCascade's interpolation, in the
  tests, is 20 times inside the chord bound and under 1e-5).
  - The feature's `notes` say how many sketch splines and points were used.
  - The pad or revolve volume check, and the part check, allow the bound on
    the area between the curve and the chords, swept: times the pad length,
    or times the angle and the profile's largest radius. The part report
    gives the total as `spline_allowance_mm3`. A spline CATIA misdraws (one
    through a quarter of the points, in the tests) still fails its check.
- **Refused:** splines in loft sections (the vertex pairing reproduces
  OpenCascade's for lines and arcs only), in sweep profiles (the Rib check
  has no allowance yet) and in sweep paths.
- **Reference:** build123d builds the same curve as an OpenCascade B-spline
  (re-knotted clamped, exactly). Its volume is integrated with Gauss-Kronrod,
  because OpenCascade's default integration is 1.7e-3 off on an extruded
  ellipse. Its centre of gravity uses the default integration and can be off
  by about 1e-3 mm on spline faces.

Not yet validated live:
- That `CreateSpline` passes through its control points. The Automation
  help calls them poles. If CATIA used them as poles, the curve would move by
  about twice the chord bound, which the checks may not catch: check one
  spline's shape by eye.
- Passing the control points to `CreateSpline` as a Python tuple of COM
  objects.
- The argument order of `CreateClosedEllipse(cx, cy, majorX, majorY,
  majorRadius, minorRadius)` and `CreateEllipse(..., start, end)`, and that
  the angles are eccentric angles, counter-clockwise from the major axis.

## Live status

**First live run: 3DEXPERIENCE R2026x (R428 SP6, cloud), French, student
Mechanical & Shape Designer role.** 29 of the 40 builds (38 fixtures and two
sample files) matched build123d to the fourth decimal on the first run:
- sketches on origin, offset, equation and reversed planes, arcs, holes of
  the three kinds;
- revolves about every axis kind, mirrors, splits;
- shells open at one and at two faces;
- frustum lofts (circle sections) and a tapered ring;
- the three sweeps (`AddNewRib` with a path sketch);
- oblique extrudes (`SetDirection` on a 3D line);
- ellipse and spline sketches;
- a split housing.

The other 11 failed for three reasons, fixed since:
- **Fillets and chamfers, wrong cells kept.** The body search also returns
  each sketch's own wire edges (`Selection_WireREdge`), which are now dropped.
  Those are the extra cells first taken for the tool body's: a block gives its
  12 edges plus its sketch's 4, a Remove 24 plus 8. Every remaining cell names
  the last feature's result, but by CATIA's internal, English name (`Pad.1`,
  `Remove.1`, `Add.1`) while the feature shows as `Extrusion.1` or
  `Enlever.1`. A single such result is now taken as the last feature's.
- **Fillets and chamfers, no edge points.** 3DEXPERIENCE's curve measurable
  has no `GetPointsOnCurve`. Edges are now matched by their length and their
  distance to construction points at the anchor's sample points
  (`DistanceMinTo`, which works).
- **Lofts with polygon sections.** `AddSectionToLoft` refused a 3D point as the
  closing point where two sketch elements meet: a polygon corner, or a circle
  split into arcs. It took one on a whole circle. The closing point is now the
  section sketch's own vertex there, found by a topology search, then a 3D
  point, then CATIA's own choice; the volume and centre of gravity decide.

**Second live run, after those fixes:**
- all six fillet, chamfer and shell trees build exactly, and so does the
  first sample file (a filleted and chamfered plate, a revolved shaft);
- every CATIA edge of a block and of a notched block matched a build123d
  edge (12 of 12, 24 of 24, none foreign);
- a fillet on a matched edge changed the volume by exactly the expected
  amount;
- the STEP fallback on 3DEXPERIENCE worked end to end: a hand-imported part
  adopted, pasted as a body without history and joined.

Two things did not hold:
- **BRep names:** references rebuilt from a BRep name resolve but do not
  measure (length -1), so the builder uses the selection's references. Those
  work.
- **Lofts with corners still failed.**
  - A vertex search from the section sketch finds nothing. It now runs from
    the body, whose search returns the sketches' wire vertices.
  - The 3D point was accepted with orientation 1 but gave a loft CATIA could
    not update.
  - Orientation -1 was refused; 2 is now tried too.
  - CATIA's own closing points need VBScript's `Nothing`, which Python cannot
    pass: that call now runs in VBScript.

  `scripts/probe_loft.py` then tried every variant on a rectangle-to-rectangle
  loft, each in a fresh part: coupling unset or 1 to 4, no closing point, 3D
  points, sketch points, and orientation 1, -1 or 2. Every one failed to
  update, while the circle control worked. The cause is the sections
  themselves: four lines whose ends only touch. A Pad finds that contour; a
  Multi-sections Solid does not. Loft sections are now drawn connected, with
  one sketch point shared by the curves at each corner.

  The second run of the probe, with connected sections, settled it:
  - vertex coupling with 3D points at the paired vertices gives the exact
    loft (3700.0 mm3, centre of gravity at z = 12.1622);
  - with no closing point, ratio coupling builds a slightly different solid
    (3695.83 mm3), and orientation -1 a twisted one (1370.83 mm3);
    orientation 2 builds the same loft as 1;
  - a sketch vertex found by the body search (8 per section now that the
    contour is connected) is refused by `AddSectionToLoft`, and a point drawn
    in the sketch gives a loft CATIA cannot update.

  The builder now gives 3D points first, then CATIA's own closing points,
  with orientation 1 then -1. A refused try leaves the part refusing every
  later one, so the order matters.

  With that order, the fifth live run built every loft and taper fixture
  (`m4_loft_*`, `m5_*taper*`) and the whole second sample file (Housing,
  Lofted, Pipe, Cup) within the volume and centre-of-gravity checks, each
  loft on its first try with 3D closing points.

`tests/fixtures/trees/` holds synthetic trees for each path.
- **Milestone 1** (`m1_*`): an offset plane, a reversed-normal plane, arcs with a negative distance, join, cut and intersect, the three hole kinds, and a tilted plane (the equation-plane path).
- **Milestone 2** (`m2_*`):
  - revolves about an axis off the sketch origin (3D line), about the sketch's V axis, and about its H axis with a partial cut;
  - mirrors about an origin plane and an offset plane;
  - splits along a normal and on a tilted plane;
  - a countersink.
- **Milestone 3** (`m3_*`): a fillet of a block's vertical edges, a chamfer around a rounded top loop (lines and arcs, one tangent chain), a fillet of a blind pocket's floor (the tool body's edges coincide with the pocket's), an asymmetric chamfer, and shells open at the top and at both ends. `tests/test_dressups.py` runs them against a fake CATIA whose topology search returns the tool bodies' cells after a boolean, as CATIA's does.
- **Milestone 4** (`m4_*`):
  - lofts: a frustum, a rectangle prismatoid whose second section starts at another corner and runs the other way, a circle-to-square loft joined onto a box, and a loft cut;
  - sweeps: a pipe along a line and a tangent arc, an off-centre profile along a line, an arc and a line, and a half-buried groove cut.
- **Milestone 5** (`m5_*`):
  - tapers: a rectangle, a ring joined onto a block (its hole widens), a symmetric slot on a tilted plane with a negative taper, a tapered pocket cut downwards, and an oblique taper on the YZ plane;
  - oblique extrudes: a rectangle with a hole, and a symmetric cut whose distance is the direction's height;
  - a block placed by a rotation and a translation, with a split and a through hole, which the preflight refuses for now. Tests place it and eleven earlier fixtures through `place_part` and check that the reference volume stays and its centre of gravity moves with the placement.
- **Splines** (`m6_*`): a rotated ellipse with a round hole on an offset plane, a free-form periodic cubic padded backwards on `-XZ`, a clamped rational cubic revolved about the sketch's V axis, and a prolate spheroid (half an ellipse, two spans) revolved as a cut.

The build123d reference reproduces the source build123d models exactly on
the parts these milestones cover, such as a revolved shaft, a split housing,
a circle-to-square loft, a swept pipe, a plate with filleted corners and a
chamfered top, and an open-top shell.

Validated live on R428: `AddNewLoft` with vertex coupling and a closing point
on a whole circle, `AddNewRib` with a path sketch as its centre curve,
`Prism.SetDirection` with a 3D line, `AddNewShell` with faces matched by area
and centre of gravity, and (by `scripts/probe_loft.py`) a loft between
rectangles drawn as connected contours, closed on 3D points. Not yet: deleting
a twisted loft through the selection, and lofts drawn on sketches in equation
planes for tilted parts.

Not yet validated live, for fillets, chamfers and shells:
- the ownership filter on V5, where the result names may differ;
- `CreateReferenceFromBRepName` with labels made from DisplayName, and the
  `MFBRepVersion_CXR15` flag on R428;
- edge matching on 3DEXPERIENCE by distance to construction points, and the
  length unit of the curve measurable (told apart from the anchors' lengths);
- the enum values (tangency propagation, two-length mode, reverse orientation)
  when the type library cannot be read, `AddObjectToFillet`,
  `AddElementToChamfer`, `Chamfer.Orientation`, `AddFaceToRemove`;
- whether CATIA accepts two edges of one tangent chain, which the builder
  avoids;
- corners: three equal fillets at a vertex, mitred fillets, chamfer corners;
- outside shells and inside shells of parts with concave edges, where
  OpenCascade's `Kind.ARC` rounds the offset edges and CATIA may not (the
  per-part volume check would stop the build).

`scripts/probe_topology_ownership.py` settles the first two points and the
measures on a live session: it censuses the cells each search returns, with
their DisplayName, after a Remove and an Add (P1), round-trips a BRep name and
fillets the resolved edge (P2), and compares every searched edge with
build123d's edges of the same part (P3). It writes a JSON report.
