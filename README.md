# CSTP CAD Viewer

A single-file, no-build, browser-based viewer for CAD/survey drawings. Open
`index.html` directly (or serve it statically) — there's no server, no
dependencies, and nothing to install.

## What it does

- **↥ Import DXF** — reads `LINE`, `ARC`, `CIRCLE`, `ELLIPSE`, `SPLINE`,
  `LWPOLYLINE`, `POLYLINE`/`VERTEX` (incl. polyface meshes), `POINT`, `3DFACE`,
  `TEXT`, `MTEXT`, `ATTRIB`, `HATCH`, `SOLID` and block `INSERT`s / `DIMENSION`s
  out of a plain ASCII DXF file. Each entity's own DXF layer becomes a layer in
  the viewer.
  - **Curves stay curves**: arcs, ellipses, splines (NURBS) and polyline
    bulges (group code 42 — how AutoCAD stores arc segments in a polyline) are
    tessellated at 1° per chord. Only the real vertices count as OSNAP
    endpoints / pivot snaps, and 📍 Label Points puts one MID per real segment
    (an arc segment gets its arc midpoint).
  - **Text**: `TEXT` / `MTEXT` / `ATTRIB` drawn at true world height and
    rotation, with justification, multi-line MTEXT (`\P`) and inline
    formatting codes stripped; `%%d` `%%c` `%%p` → ° Ø ±. Text too small to read
    at the current zoom is skipped.
  - **Hatch**: polyline and edge boundaries (line / arc / ellipse / spline,
    islands even-odd), solid fills, and pattern lines (incl. dashes) clipped to
    the boundary; very dense patterns fall back to a light tint.
  - **Blocks**: `INSERT` expands the BLOCKS definition (base point, X/Y/Z
    scale, rotation, column/row arrays, nesting); block content on layer `0`
    takes the INSERT's layer. Entity OCS / extrusion (e.g. mirrored arcs,
    extrusion 0,0,-1) is honored.
- **↥ Import LandXML (TIN)** — reads a LandXML `<Surface>` (TIN: `Pnts` +
  `Faces`) as a triangulated surface layer, and any `<CgPoint>` records as
  plotted survey/COGO points. Multiple imports layer onto whatever's already
  loaded — you can bring in a DXF and a TIN together.
- **⛰ Elevation** — click a visible, unlocked TIN surface to save its
  interpolated elevation at that exact point (barycentric interpolation
  across whichever triangle you clicked) — the actual payoff of importing a
  surface model: getting a spot elevation off it without CAD. The tool
  stays armed after each click, so a whole series of spots can be picked
  in one go instead of re-toggling the button every time; **📐 Elevation
  Spots** lists every spot saved this session (with CSV export), the most
  recently-picked one drawn full-strength on the canvas and earlier ones
  dimmed so the running history stays visible without crowding out the
  current pick. Picking now also **snaps first** — to the nearest TIN
  wireframe vertex or edge, DXF line/point, or pipe network structure, via
  the same engine 🧲 Snap already uses — so a spot lands exactly on a real
  break-line vertex instead of an approximate nearby guess, falling back to
  the raw click position when nothing snappable is in range. (🧲 Snap
  itself also gained TIN vertices/wireframe edges as snap targets from this
  same change, so it isn't only an elevation-picking benefit.)
- **🌊 Water Flow** animates droplets across every visible TIN surface,
  following real plane geometry rather than a stylistic guess: each droplet
  repeatedly looks up which triangle it's currently inside and moves along
  *that triangle's own* steepest-descent direction — computed from the
  triangle's own upward-facing plane normal `(nx,ny,nz)`, where the descent
  direction is exactly proportional to `(nx,ny)` (derivable directly from
  the plane equation, not approximated). When more than one surface
  overlaps the same plan footprint (a real Civil3D export routinely has an
  existing-ground surface AND a proposed/graded surface sitting on top of
  it in the same area — a pad, a driveway, a building pad), the lookup
  collides with whichever surface is actually **highest** at that exact
  point, the same way real water would run off a raised pad instead of
  silently draining straight through it into the ground surface
  underneath. A droplet respawns at a fresh
  random point on the surface once it flows off the modeled edge or lands
  on a flat/vertical facet with no defined downhill direction, and faster
  on steeper triangles than gentle ones. This is a **stylized visual
  approximation of surface runoff direction, not a hydrology/watershed
  simulation** — there's no infiltration, ponding capacity, channel
  concentration, or flow accumulation, just "which way does this exact spot
  drain." Renders in **both 2D plan and 3D orbit** — each droplet's true
  terrain-interpolated elevation is looked up from its own cached triangle,
  so in 3D the flow visibly sits on and follows the tilted surface, not a
  flat plane. Only *starting a dump by clicking a point* (below) stays 2D
  only, same reasoning as ⛰ Elevation/🧲 Snap — once water is flowing, both
  it and any dumped bursts keep animating and rendering correctly if you
  switch to 3D orbit mid-flow, and the 🌊 Water Flow toggle itself now works
  from either view.
- **💧 Dump Water** — click a point on a visible TIN surface to pour a
  one-shot burst of 40 droplets there, spread in a small ~1.2-unit disk
  around the click (not stacked on one pixel, and not scattered across
  whichever triangle happens to contain the click — a coarse TIN's own
  triangles can span tens of units, so a naive "random point in this
  triangle" jitter can badly overshoot "at a point"). Clicking Dump Water
  on an idle surface starts the ambient 🌊 Water Flow too, with the burst
  added on top of it, not instead of it.
  - **The burst is a real (if small/local) fluid, not 40 independent
    droplets.** Unlike the ambient droplets — which each just teleport at a
    slope-dependent constant speed along their own current triangle,
    completely unaware of each other — a dumped burst is simulated with the
    same core technique as Matthias Müller's "Ten Minute Physics" FLIP
    tutorials (a staggered MAC-grid PIC/FLIP fluid solver), re-derived
    independently for this heightfield rather than copied line-for-line:
    each frame, every dumped particle (1) picks up the LOCAL terrain's own
    downhill pull (the same `triFlowDir` plane-normal math the base flow
    already uses, standing in for the tutorial's one constant box-gravity
    vector) and advects; (2) gets pushed apart from anything it's now
    overlapping; (3) splats its velocity onto a small grid, freshly rebuilt
    every frame to snugly bound wherever the live burst currently is; (4)
    that grid is solved to zero divergence (Gauss-Seidel with
    overrelaxation — the actual incompressibility projection, not a
    cosmetic effect) so the water can't compress into itself; (5) the
    corrected grid velocity is blended back onto each particle via a
    90% FLIP / 10% PIC mix, the tutorial's own default ratio. The net
    effect: a dump visibly spreads into a puddle and slides downhill as one
    connected body, with real momentum (it has inertia — releasing on a
    slope keeps it accelerating, unlike the ambient droplets' instant
    constant speed), instead of 40 particles passing through each other.
    **The per-slope gravity scaling has the same floor + amplification as
    the ambient droplets' own speed formula** (`Math.max(0.3, Math.min(1.5,
    slope*3))`) — a real civil site's typical grade is only a percent or
    two, and the FIRST version of this shipped with no such floor, so on
    any realistically gentle real-world slope the resulting acceleration
    was nearly zero: the burst would spread from the pressure solve but
    barely translate, reading as "floating in place" rather than flowing.
    The floor guarantees a clearly visible minimum acceleration on any
    real slope (a truly flat facet still correctly gets zero gravity and
    rests as a puddle, unaffected — the floor only applies once there IS a
    defined downhill direction at all).
  - What still makes a dumped particle behave like a one-time pour rather
    than a permanent fixture: each one carries its own **decay closure** —
    `makeDumpParticle(E,N,tri,layer)` captures the exact timestamp the
    particle was born and returns a `decayed(now)` function closed over
    that birth time — so **15 seconds after being dumped, it's removed
    outright, wherever it's since flowed to**, rather than respawning
    elsewhere. A dumped particle sitting on flat ground is left alone as a
    valid resting puddle (unlike an ambient droplet, which respawns the
    instant it hits a flat facet with no defined downhill direction) — it's
    only removed early if it genuinely flows off the modeled TIN surface
    entirely, or once its own 15s is up.
  - The tool stays armed for repeat dumps at different points (each new
    burst joins the same shared local grid, so overlapping dumps interact
    with each other too); Esc cancels it. *Starting* a dump by clicking a
    point on the canvas is still 2D plan view only (there's no valid
    world-space inverse for the oblique 3D orbit projection to resolve a
    click against — the same limitation ⛰ Elevation/🧲 Snap/COGO picking
    already have) — but once a burst exists, it renders and keeps flowing
    correctly in 3D orbit too, same as 🌊 Water Flow itself.
- **🗻 Surface Display** offers alternate/additional ways to read a TIN,
  each independently toggleable and drawn in both 2D plan and 3D orbit:
  - **Wireframe** (on by default) — the same triangle-edge mesh always
    drawn before; turn it off to see contours/shading/arrows on their own,
    e.g. for a cleaner printout.
  - **Contour lines** — exact per-triangle "marching triangles" extraction
    (not a resampled grid): each triangle's true planar crossing of a given
    elevation is found directly from its own 3 vertices. The interval
    auto-computes a sensible round step from the surface's own elevation
    range, or type one in to override it. Every Nth level (5 by default,
    also adjustable) draws **major** — solid and a touch bolder — and the
    rest draw **minor** — dashed and thinner, the standard cartographic
    index-contour convention. Rather than drawing each triangle's raw
    straight-line crossing in isolation, the true crossing points are
    **chained into continuous polylines** first (two triangles sharing an
    edge share that edge's exact crossing point, so the real, connected
    contour line — or closed loop, for a hill/depression — was always
    implicit in the triangulation) and then rendered as a **smooth spline**
    (Catmull-Rom, converted to cubic Béziers) through those same true
    points, instead of a jagged polyline.
  - **Slope shading** — every triangle filled by its own steepest-descent
    steepness (the same exact plane-normal math 🌊 Water Flow uses),
    classified into **5 shades** from gentle (green) to steep (red).
    Classification is relative to *that surface's own* slope range
    (equal-interval, the same auto-scaling idea the contour interval
    already uses), so it stays informative whether the surface loaded is a
    nearly-flat lot or a steep hillside, rather than assuming a fixed,
    possibly-meaningless absolute % scale.
  - **Slope arrows** — one steepest-descent arrow per triangle, with a
    **density slider** capping how many draw per surface (20–1000, default
    300) so a dense TIN stays legible and fast — the fixed on-screen arrow
    length keeps them visible at any zoom regardless of that setting.
  - A **droplet-count slider** (5–5,000, default 50) for 🌊 Water Flow
    lives in this same panel — dragging it while the animation is already
    running re-seeds it immediately at the new count, not just on the next
    toggle. Thousands of droplets stay smooth because each one caches which
    triangle it's currently in and only re-scans the whole surface on the
    rare frame it actually crosses into a new one (or that triangle's
    layer gets hidden) — an O(1) fast path instead of an O(triangle count)
    scan on every droplet, every frame.
- **↥ Import LandXML (TIN / Pipes)** also reads Civil3D **pipe networks**
  (`<PipeNetworks><PipeNetwork><Structs>`/`<Pipes>`) — manholes, catch
  basins, and cleanouts as structures; storm/sanitary pipes as lines between
  them. Each network becomes its own layer. Labels (🏷 Pipe Labels, each
  independently toggleable) show:
  - a structure's **rim elevation** and **depth** (Rim − Sump, or Rim minus
    its lowest invert if no sump elevation is given — the closest
    computable proxy this data has for a manhole's build/barrel height),
  - a pipe's **diameter** and **% slope** (straight from the file's own
    `slope` attribute),
  - a pipe's **invert elevations** at both ends — these live on the
    *structure* side of the connection in real LandXML (`<Invert elev
    flowDir refPipe>`, matched back to the pipe by name), not on the pipe
    itself, so the viewer resolves that lookup for you.
  - Labels are zoom-gated (manholes/pipes always draw; text only past a
    zoom threshold) and use a small collision-avoidance pass so two
    structures sitting close together (a sanitary and storm manhole at the
    same intersection is a completely normal real case) don't merge into
    unreadable overlapping text.
  - A real Civil3D export can reference a structure name that's never
    actually defined anywhere in the file (confirmed against a real
    project file — structures outside the export's own scope). A pipe
    like that has nowhere to draw to, so it's skipped and counted rather
    than silently vanishing or inventing a location — check the ⚠ badge
    next to a pipe-network layer's entity count in the Layers panel for
    the count and the exact missing structure names.
- **📑 Layers** — every imported DXF layer, TIN surface, and pipe network
  gets its own row: a **👁 visibility** checkbox (show/hide), a **🔒 lock**
  checkbox (dims the layer and excludes it from the elevation query,
  without hiding it — the same distinction a real CAD lock makes), and a
  **🔍 zoom-to-layer** button. The last one matters for a real street/
  alignment corridor project — the whole site can be extremely elongated
  (e.g. 178ft wide by 5000+ft long isn't unusual), so fitting the WHOLE
  drawing at a uniform scale (the only geometrically honest way to fit
  anything) can leave every individual manhole far too small to read;
  zooming to one network's own extent is the practical way to actually
  work it.
- **↥ Import LandXML (TIN / Pipes / Alignments)** also reads horizontal
  **Alignments** (`<Alignments><Alignment><CoordGeom>` — `Line`, `Curve`,
  `Spiral`), a sibling **`<Profile><ProfAlign>`** (vertical curves), and
  **`<StaEquation>`** (station equations) — the one import format that
  actually carries real curve/chainage/profile data (a plain DXF
  `LINE`/`LWPOLYLINE` has no curvature or station of its own). Each
  alignment becomes its own layer (tangents as lines, curves sampled as a
  smooth arc).
- **📍 Label Points** labels an alignment's key geometry points across four
  categories, each with its station and elevation (a vertical/profile
  point's own design elevation, or the point's plain geometry Z otherwise —
  every category shows one on-canvas whenever the source data actually
  carries it, matching the 📋 Points Table's Elevation column):
  - **Horizontal curve** — PC, PT, PI (only when the file's own `<PI>` is
    given — never derived by trig), MID (arc midpoint), CC (the circle's own
    center — off the physical curve, at radius distance), PCC/PRC (compound/
    reverse curve, where two curves meet with no tangent between).
  - **Spiral transition** — TS/SC/CS/ST (the exact junction coordinates
    between a line/curve and a spiral — these are file-given boundary
    points even though a spiral's own interior shape is drawn as a straight
    chord, see below), SPI (a spiral's own `<PI>`, when given), SS (spiral-
    to-spiral).
  - **Vertical / profile** — PVC/PVT/PVI (from each `<Profile>` grade break
    and its optional vertical curve length), PVCC/PVRC (two vertical curves
    meeting with no tangent between), and Hi/Lo (the curve's own turning
    point, only reported when it actually falls inside the curve). These are
    plotted **on this same plan-view canvas** — not a separate elevation/
    station graph — by looking up each one's station on the alignment's own
    horizontal geometry, so you see exactly where on the ground each
    vertical event sits, alongside its station and design elevation.
  - **Alignment reference** — POB/POE (the chain's own start/end) and EQN
    (a station equation's back/ahead numbers, plotted at its physical
    location).
  - **Custom** — type station(s) (e.g. `12+50, 18+00`) to drop a POT/POC/POS
    at an arbitrary point along the target alignment.

  The workflow matches how this is actually done in Civil3D: first pick the
  **reference alignment**, which defines station 0 and direction; then check
  one or more **targets** to label from a checklist — each can independently
  be an alignment (its own geometry gives every real point type above) or a
  plain DXF line/layer (which has no curve/profile data at all, so only its
  segment midpoints can honestly be labeled as MID — nothing else is ever
  invented without real geometry behind it). Checking several targets at
  once labels them all together against the same reference in a single
  pass — e.g. a mainline plus every side street off it. Most point types'
  displayed station is the closest station/offset projection onto the
  reference alignment as a whole (not just its nearest single segment), so
  checking the reference as its own target recovers native stationing; EQN,
  POT/POC/POS, and every vertical/profile point instead always keep the
  station they're actually defined at, since re-stationing a profile point
  or an authored station equation against an unrelated alignment wouldn't
  mean anything. CC never shows a station at all. Display is toggleable by
  category (plus an "all categories" convenience toggle) — 25 individual
  colors would be unreadable, so color/marker-shape denote the category at
  a glance while the printed 2-4 letter code always gives the exact point
  type.
- **📋 Points Table** lists every currently labeled point — type, category,
  which target it came from, station, northing, easting, and elevation
  (a vertical/profile point's own design elevation, or the point's plain
  geometry Z otherwise) — sorted by station, as a field stakeout reference
  sheet. It shows everything computed regardless of the on-canvas category
  toggles, and **⬇ Export CSV** saves the same table to a file for printing
  or loading into a data collector.
- **Label elevations** (📍 Label Points / 📋 Points Table): LandXML horizontal
  geometry is usually 2D (Z = 0), so each horizontal point's **EL** (MID,
  PC, PT, PI, POB, POE, PCC/PRC, spiral points, POT/POC/POS) is taken from
  that alignment's own **design profile** at the point's own station
  (tangents and parabolic vertical curves; the PI uses PC + T). With no
  profile, a non-zero file Z is kept. Otherwise the elevation is read off
  the top visible surface and marked **(EG)**. The Points Table's note
  column says which source was used.
- **📋 Cut Sheet** (Labels group) is a cut-sheet report generator, organized
  by **street**. Each street card has a **main alignment** (stationing), a
  street name (goes in the sheet header), and a list of the other (minor)
  alignments with **LT curb** / **RT curb** checkboxes. Tick as many as that
  side has (curb segments, returns…); at each station the nearest ticked
  curb on that side is used. On opening, streets are set up automatically:
  every alignment that doesn't look like a curb line is a street, and each
  curb-like alignment (LT/RT/curb/BC/FL… in its name) is ticked on the
  street it runs beside, on the side it's on. **+ Add street** adds more.
  - Stations run along each main alignment at one interval on
    **tangents** and another on **curves** (+ optional PC/PT/POB/POE…,
    from/to range). At each station the perpendicular is crossed with that
    side's curbs. **O/S = the hub's distance from the curb** (the "Hub O/S
    from curb" value; the hub sits that far behind the curb, away from the
    centerline). **Grade** = the curb alignment's own design profile there
    (fallback when a curb has no profile: blank / CL profile / EG).
  - **Catch basins**: with a pipe-network LandXML loaded, each catch basin
    (CB / inlet by name or description, or all structures) beside a street
    gets its own row at its station on that main alignment, on its side,
    labeled with its number (e.g. CB-12), with O/S = hub from CB and
    grade = rim elevation.
  - **Key stations**: "+ PC / PT / MID / AP / POB / POE" adds the main
    alignment's curve points, curve **MID**points and **AP** (angle points,
    where two straight segments meet at a bend with no curve). "+ curbs' own
    PC / MID / PT / AP" also stakes each ticked curb's own key points, e.g.
    a curb return's PC / MID / PT or a curb angle point, at the exact curb
    point, stationed on the main alignment. Points that coincide with a
    centerline row (within 0.25 ft) aren't repeated.
  - The preview table groups rows by street (✕ removes a row); the drawing
    shows each stake line with the curb point (■) and hub (×).
- **✂ Declutter** (Labels group): click any cut-sheet stake or 📍 point
  label on the map to remove it. A station dot removes the whole row; a curb
  point or hub removes just that side. On an exact overlap the 📍 label
  wins. A red ⊗ previews what the click removes; Esc stops. Removals survive
  re-previews and re-labels. **↺ Restore removed** (Cut Sheet panel) and
  **↺ Restore removed labels** (Label Points panel) bring them back.
  - **⬇ Excel cut sheet** writes **one workbook per street** from the
    office cut-sheet template (`templates/cut_sheet_template.xlsx`). The
    header (job #, work order, date, crew, control #, CHK #, and the street
    name) and one row per station go into **Office Copy**, with Hub Elev.
    left blank for the field and Cut/Fill = Hub − Grade (shown C / F). The
    **Contractor** and **Inspector** copies follow by formula; the template's
    `#REF!` / off-by-one row links and old headers on those copies are
    corrected. Excel recalculates on open. When opened straight from disk,
    the page asks for the template once (📄 Template) and remembers it.
    **⬇ CSV** exports all streets with a Street column.
- **🌀 Curve Properties**: with 📍 labels showing, click a curve's **PI**, **CC**
  or **MID** marker (2D plan; the cursor turns to a pointer) to open a panel
  listing every property of that circular curve, each with its formula:
  direction, R, Δ (DMS and decimal), L = R·Δ, T = R·tan(Δ/2),
  LC = 2R·sin(Δ/2), E = R·(sec(Δ/2) − 1), M = R·(1 − cos(Δ/2)), degree of
  curve by arc (5729.578 / R) and chord (2·asin(50 / R)), sector and segment
  area, and the back tangent, ahead tangent and long chord bearings. A
  second table gives station / northing / easting for PC, PI, MID, PT and
  CC. The file's own `<PI>` is checked against PC + T. The selected curve
  is highlighted, with its tangents and chord dashed. ⬇ exports the data as
  CSV.
- **📈 Profile** (P) is a third view mode, alongside 2D plan and 3D orbit,
  for one alignment at a time: station on the X axis, elevation on Y, each
  with its **own independent scale** rather than the plan view's single
  shared one — a real profile is a strip a few tens of feet tall and
  thousands of feet long, so forcing equal axes would draw every grade as a
  nearly flat line. That deliberate mismatch is exactly what "vertical
  exaggeration" means on a real plan-and-profile sheet, and the current
  ratio is always shown on-screen so it's never silently misread as true
  slope. An alignment with an imported `<Profile>` shows its real design
  grade line plus PVC/PVT/PVI/PVCC/PVRC/Hi/Lo; one without falls back to a
  dashed line tracing its horizontal geometry's own elevation, clearly
  marked as not a real design profile. A light vertical tick at each
  horizontal PC/PT station cross-references the plan-view curves, matching
  how a real plan-and-profile sheet lines the two up. Drag to pan, wheel to
  zoom (both axes scale together, so zooming never changes the chosen
  exaggeration) — 2D plan-view-only tools (⛰ Elevation, 🧲 Snap, 🗺 Map) are
  unavailable while in profile view, same as in 3D orbit.
- Pan by dragging, zoom with the mouse wheel (zooms toward the cursor).
- **Touch gestures** (phone/tablet) — the common navigation set works the
  same way in 2D plan, 3D orbit, and profile view: pinch with two fingers to
  zoom (about the pinch midpoint, matching the mouse wheel's zoom-toward-cursor
  behavior), drag with two fingers to pan without zooming, and double-tap to
  ⊡ Fit (zoom to extents). In 3D orbit specifically, a single finger rotates
  (same as a mouse drag) while two fingers pan, mirroring the desktop's
  drag-to-rotate / shift-drag-to-pan split without needing a modifier key.
  Lifting one finger mid-pinch smoothly hands off to single-finger
  panning/rotating with the finger that's still down, rather than stopping
  the gesture dead. `touch-action:none` on the canvas hands all of this to
  the app instead of the browser's own native pinch-zoom/scroll.
  - **Existing ground**: tick one or more loaded surfaces in the Profile
    panel to draw the ground line along the alignment (dashed, earth-toned,
    sampled every ~0.5 units, with gaps where the alignment leaves the surface).
  - **Show % grades**: each design tangent is labeled with its grade, and
    each vertical curve with its length, K value and crest/sag.
  - **Vertical exaggeration**: Auto fills the view, or set a fixed value
    (1×–50×) that ⊡ Fit and zooming keep.
  - **📏 Measure**: click A then B (snaps to the design or ground line, or
    a PVI) for ΔSta, ΔElev, grade % and slope length, drawn with run/rise
    legs. Measurements stay until Clear. Esc cancels.
  - **✥ Adjust PVIs**: drag a PVI to change its elevation (Shift-drag
    slides its station between its neighbors). Grades, curves and
    PVC/PVT/Hi/Lo update live. **↺ Reset profile** restores the imported
    PVIs, and **⬇ PVIs** exports station / elevation / curve length /
    grades / K as CSV.

## 🌧 Rain (Water Flow) and 🖌 painted rain areas

- **🌊 Water Flow** now rains. Each drop lands at a random spot spread
  evenly by area over the visible surface(s), so large triangles get
  proportionally more drops. Drops land after random delays and live for
  random lengths of time, so the rain is continuous rather than arriving
  in synchronized waves. A landing drop shows a falling streak in 3D or a
  splash ring in 2D, then flows downhill by steepest descent as before.
- **🖌 Rain Area** paints where the rain falls: drag on the drawing in 2D
  plan (Esc stops). Painting switches the rain to *Painted areas only*.
  The 🌧 Rain box (bottom-left, shown while Water Flow or painting is on)
  has Whole site / Painted areas only, 🖌 Paint, ⌫ Erase, Clear, brush
  size, rain intensity (drop count), and the painted area. Painted cells
  sit on a ~250-across grid over the site and show as a blue tint in 2D
  and draped on the surface in 3D.

### 🎨 Speed colors and 🕳 catch basins (🌧 Rain box)

- **🎨 Color drops by speed** (checkbox) colors each drop by the flow speed
  its terrain drives, which is the local steepest-descent grade: red = slow
  (<2%), yellow = mid (2–5%), blue = fast (5–10%), purple = super fast
  (≥10%). On-screen motion has a minimum speed so gentle sites still move,
  so the grade is what's colored, not the raw animation speed. Works for
  rain and 💧 Dump Water, in 2D and 3D.
- **🕳 Catch basins** (checkbox) turns inlets on. **📍 Place basins**: click
  in 2D plan to drop a basin (snaps to points/vertices), click an existing
  one to remove it, Esc stops. Any drop within the **capture radius** of an
  inlet disappears. A rain drop re-falls elsewhere, a dumped drop is gone.
  Each basin shows a grate icon, dashed capture circle and a running count;
  the box shows the total caught. **Use imported manholes / CBs as inlets**
  makes every Civil3D structure in a visible pipe network an inlet too.

- **🚰 Route captured water through pipes** (checkbox; also turns on catch
  basins and structure inlets): a drop caught by an imported manhole/CB runs
  along that structure's outgoing pipe to the next structure, and on down the
  network to the structure with no outgoing pipe, the outfall, where it
  leaves and is counted. Each pipe's direction comes from its two inverts
  (higher → lower), read regardless of flowDir labels or which end the file
  lists first. A pipe with no inverts falls back to rim elevations. Speed
  rises with pipe grade. Pipes carrying water glow with a running ▶ count,
  and in 3D the water visibly travels underground along the invert line.
  Placed 🕳 basins (not tied to a structure) still just remove water.

## Toolbar and panels

- The **top bar** is kept short: **↥ Import ▾** (DXF / LandXML / DWG in one
  menu), the view controls (**⊡ Fit**, **⟲ 3D**, **📈 Profile**, **🗺 Map**,
  **📑 Layers**), **🔍 Find tool** and **⚙ Display ▾**. The Display menu
  holds 🏷 Streets, 👁 Deutan, ☀ Light / ☾ Dark and ▣ Reset panels.
- **Every analysis tool is in the tool rail** on the left, grouped as
  Measure, Surface, Water, Labels and Reports. **« Tools** folds the rail
  down to icons only, which leaves more room for the drawing. The choice is
  remembered, and narrow screens start folded. Until a drawing is loaded,
  a hint at the top of the rail explains why its tools are greyed out.
- **🔍 Find tool** (**Ctrl+K** / **⌘K**, or **/**) opens a search box over
  every tool, menu item and import. Type part of a name ("contour", "cut",
  "water"), pick with ↑↓ and press Enter to run it. A tool that can't run
  yet says what it needs, for example "needs a TIN surface (LandXML)".
- Keyboard focus is always visible: a gold ring in dark theme, a blue ring
  in light theme. Toggle buttons report on/off to screen readers.
- **Every panel is a floating window**: all the tool panels plus the 3D
  View box, Rain & Drainage box, Snap box and Legend. Drag the title bar
  to move it, **▾/▸** (or double-click the title) to collapse it to just
  its title, **✕** to close. Each panel's position and collapsed state are
  remembered in this browser. **▣ Reset panels** puts everything back.
  Clicking a panel brings it to the front. Newly opened panels cascade
  instead of stacking on top of each other and shrink to fit the window
  (the body scrolls). The Legend starts collapsed.
- Long explanations sit behind an **ℹ How this works** toggle.
- F / O / P shortcuts are ignored while typing in a text field.
- **☀ Light / ☾ Dark** (⚙ Display menu, or the **T** key) switches the theme; the
  choice is remembered in this browser. The page chrome switches via CSS
  variables. On the canvas, light theme runs every drawing color through the
  same hue with flipped lightness, so pale lines, labels and water turn into
  deep versions of themselves and the dark label halos turn light. Surface
  shaders are exempt, so hillshade light and shadow never invert.
- **👁 Deutan** (⚙ Display menu, **on by default**, remembered) switches every
  color scheme to deutan-safe colors, for red-green color-blindness
  (deuteranopia). It uses the Okabe-Ito color-blind-safe palette for layer
  and point-category colors, blue → orange for slope shading and the slope
  shader, blue → yellow for the elevation shader, and vermillion / yellow /
  sky / white for water-speed classes. Legend and panel swatches recolor to
  match. Checked with a Machado 2009 deuteranopia simulation: the most
  similar pair in each set went from ΔE 2.9 → 33.6 (water speed) and
  8.7 → 18.3 (point categories). It combines with ☀ Light; click 👁 to go
  back to the original palette.

## Measure

- **🧭 Measure** (Surface group, 2D plan and ⟲ 3D) measures with object snaps. Click
  points; each one snaps to an endpoint, intersection, midpoint or nearest
  point (the 🧲 Snap box toggles which), else it uses the raw cursor spot.
  Double-click or **Enter** finishes a run, **Backspace** undoes the last
  point, **Esc** ends the run and then stops the tool.
- Each leg shows horizontal distance, slope distance, vertical distance
  (ΔZ), grade % and its survey quadrant bearing (e.g. `N 45°00'00" E`);
  each interior vertex shows the angle between its two legs plus the
  deflection angle (L/R). A dashed rubber band shows the live leg.
- The panel lists totals for the run: total horizontal distance, total
  slope distance, net vertical distance (with total rise and fall), and the
  start→end distance and bearing. Every run is listed in a table and can be
  exported as CSV.
- In ⟲ 3D a click adds a point and a drag still orbits. Points snap to what
  you see: CgPoints, manholes, DXF and TIN vertices, then edge midpoints, then
  the nearest point on a line / pipe / TIN edge, else the front-most surface
  under the cursor (intersections are 2D only). Runs stay on screen when you
  switch between 2D and 3D.
- Z for each point comes from the snapped object's own Z, else the topmost
  visible surface (or the reverse, or none for 2D-only), set in the panel.

## Slope between two points

- **📏 Slope 2-Pt** measures the slope between two picked points on a
  chosen **target surface** (or "Auto", the topmost visible surface at each
  point, so a pad over existing ground reads the pad). Click A, then B, in
  2D plan. Both points snap to TIN vertices/edges, CAD lines and points. A
  dashed rubber band shows the live grade before you click B. Each result
  lists A/B northing, easting and elevation, ΔZ, horizontal and slope
  distance, signed grade % (A → B, negative = downhill), H:V ratio and
  bearing. It's drawn in 2D and 3D with a downhill arrow, and the table
  exports to CSV. A point off the target surface is rejected. It only falls
  back to a snapped CAD point/line's own Z, never another TIN's elevation.

## 🆚 Compare Surfaces

- **🆚 Compare Surfaces** (Surface group, needs two TINs) compares a **base**
  surface A (design / prior survey) with a **compare** surface B (as-built /
  new survey). ⇄ swaps them. Both TINs are sampled at the cell centers of one
  grid over their plan overlap (cell size auto ≈ 40,000 cells, or typed in)
  and **ΔZ = B − A** is taken per cell: + = B above A (fill), − = B below A
  (cut).
- **Diagnostics**: mean (bias), median, std deviation, RMSE, MAE, robust
  NMAD, 95th / 99th percentile of |ΔZ|, min / max ΔZ with their location,
  % within ± tolerance (and above / below it), R² of the two elevations,
  overlap area as a share of each surface, fill / cut / net volume (cu ft and
  CY), the vertical shift that best fits B to A and the RMSE after it, the
  tilt of ΔZ (best-fit plane: % and bearing) and the RMSE after shift + tilt,
  and B's own TIN vertices checked directly against A (no grid).
- A **verdict** (✅ excellent / 🟢 good / 🟡 fair / 🔴 poor, from RMSE and
  % within tolerance) plus notes when the data shows a systematic vertical
  shift (datum / control), a tilt, local outliers, or only a partial overlap.
- **Color map** of ΔZ on the drawing in 2D plan and draped in ⟲ 3D:
  diverging blue (cut) → white → red (fill), or blue → orange in 👁 deutan
  mode; range auto (95th percentile) or typed; optional grey for cells within
  tolerance; opacity slider; ▲ / ▼ markers on the largest fill / cut and an
  on-canvas color bar. Hover the map in 2D for ΔZ, A and B under the cursor.
  A ΔZ histogram (with ± tolerance and mean) sits in the panel.
- **⬇ CSV** exports the diagnostics and every grid cell (E, N, Z A, Z B, ΔZ).

## ✂ Split LAS / LAZ point clouds

- **✂ Split LAS/LAZ** (Point Cloud group in the tool rail, works with no drawing loaded)
  cuts a big `.las` / `.laz` into smaller files:
  - **Tile size (grid)** — square tiles snapped to round coordinates; each file is named
    with its tile's lower-left corner (`name_E500000_N150000.las`). Empty tiles are skipped.
    The default size is a round number giving about 5 M points per tile.
  - **N × M grid** — the cloud's extent cut into equal columns × rows (`name_r01_c02.las`).
  - **Point count** — a new file every N points, in file order (`name_part001.las`).
  - **Keep 1 of every N** thins the cloud at the same time (1 = keep all).
- The file is **streamed**, never loaded whole, so multi-GB clouds work. A LAZ is read chunk
  by chunk through its chunk table (decoded in JS) and each chunk is decompressed by
  [laz-perf](https://github.com/hobuinc/laz-perf) (WebAssembly, ~0.2 MB, lazy-loaded from
  cdn.jsdelivr.net the first time). An old LAZ without a chunk table falls back to decoding
  the whole file at once (up to ~1.6 GB).
- Pieces are written as **uncompressed `.las`** with the same version, point format, extra
  bytes, VLRs / EVLRs and coordinate system (LASzip / COPC records dropped); point count,
  per-return counts and bounds are recomputed. LAS is ~5–10× bigger than LAZ for the same
  points — re-compress with LAStools / PDAL / CloudCompare if disk space matters.
- In Chrome / Edge, **📁 Save straight into a folder** writes each piece directly to disk
  (no RAM limit). Otherwise the pieces stay in the browser with a ⬇ link each and ⬇ All.

## 🪧 Sign Rotation (TSGN<ROTATION>)

- **🪧 Sign Rotation** (Labels group) gives every survey point coded **TSGN** (setting:
  comma list, `*` wildcard) a rotation so its sign symbol faces the drivers who read it.
  **Rotation 0** = the block's default pose, facing traffic traveling **south** (changeable:
  N / E / W), angles **CCW** like AutoCAD (or CW).
- The road comes from **CL linework**: alignments named CL, points coded **`*CL`** (CL, RDCL,
  NBCL…; strung in point-number order, broken at gaps over the *CL point gap*) and DXF lines on
  CL layers.
  - **Two-way**: the sign serves the driver who has it on the **right**.
  - **Divided**: two CLs running parallel within *Divided pair ≤* (one per carriageway) are each
    one-way with the median on the driver's left; a sign serves its nearest carriageway, so
    median signs face that carriageway's drivers.
  - **One-way**: from OpenStreetMap `oneway` tags (Ramsey County jobs, 🏷 Streets on), or set any
    CL to One-way → / ← in *CL lines & road type*.
- **Check it**: every sign is drawn as its symbol (post circle + face line, like the TSGN
  block) or **↥ Upload icon** (your PNG / SVG drawn as it looks at rotation 0), with a blue
  arrow for the traffic it faces and its rotation. **Outliers** get an orange ring and sort to
  the top of the table: far from any CL, right on a CL, at an intersection (another CL about as
  close, crossing → *↔ Cross street*), or an existing rotation in the code that disagrees.
- **Fix**: **✋ Fix mode** → click a sign, drag from it toward where its drivers come **from**;
  or ⟲ Flip 180° / ±90° / ↔ Cross street / ✔ OK / ↺ Auto. Hand fixes stay through re-runs
  (↻ Re-run auto clears them).
- **⟲ 3D view**: each sign's symbol / uploaded icon lies on the ground at the sign's elevation
  (its Z, else the TIN under it) seen through the orbit / perspective camera, plus a standing
  post with the sign panel — **red front** toward the approaching drivers, **grey back** — so
  the facing reads from any angle. ✋ Fix mode works in 3D too: click a sign (or its panel),
  drag toward where its drivers come from (read on the ground plane); dragging empty space
  still orbits. Clicking a table row re-centers the orbit on that sign.
- **✔ Apply to codes** writes the rotation with the template `{code} {rot} {rest}` →
  `TSGN 90.0 STOP`; **⬇ CSV** (PNEZD) / **⬇ LandXML** export all points for Civil 3D
  description keys.
- **↥ Import ▾ → points CSV / TXT (PNEZD)** loads field points (comma / space / tab; PENZD is
  detected when it lands on the loaded drawing).

## 🌐 GIS Export (GeoJSON / Esri JSON / shapefile)

- **🌐 GIS Export** (Export group) writes everything loaded out as real GIS features with
  attributes, so the job opens in ArcGIS Pro / ArcMap, QGIS, Google Earth, Leaflet or any
  web map. Nothing is uploaded — every byte is written in the browser.
- **Formats**
  - **GeoJSON — one `.geojson`**: an RFC 7946 `FeatureCollection` with every feature tagged
    with its own `layer` property.
  - **GeoJSON — one per layer (`.zip`)**: the same features split into a file per layer.
  - **Esri JSON FeatureSets (`.zip`)**: one ArcGIS REST *FeatureSet* per layer —
    `geometryType`, `spatialReference`, `fields` (with Esri field types) and `features` with
    `attributes` — the shape Esri's own REST API returns.
  - **Esri Shapefile (`.zip`)**: a real shapefile set per layer — `.shp` + `.shx` + `.dbf`
    (dBase III) + `.prj` (WKT) + `.cpg` — written byte for byte here: Point / Polyline /
    Polygon, or **PointZ / PolylineZ / PolygonZ** when *Z elevations* is on (measures written
    as no-data).
  - A shapefile holds one geometry type, so points, lines and polygons always come out as
    separate layers; GeoJSON and Esri JSON use the same split and the same field names, so the
    three exports line up. Every `.zip` also carries a `README.txt` listing the layers, the
    coordinate system and the feature counts.
- **Layers and their fields** (tick what you want; counts shown live)
  | Group | Layers | Fields |
  |---|---|---|
  | ↥ DXF | `dxf_lines`, `dxf_points` (points + text), `dxf_hatch` | LAYER, ETYPE, VERTICES, CLOSED, RADIUS, LEN_2D / ELEV, TEXT, HEIGHT, ROT / PATTERN, LOOPS |
  | 📌 Survey points | `survey_points` | PT_ID, CODE, NORTHING, EASTING, ELEV |
  | 📐 Alignments | `alignments` (curves sampled) | NAME, STA_START, STA_END, LENGTH, N_ELEMS, N_CURVES |
  | 🚰 Pipe networks | `pipes`, `structures` | NETWORK, NAME, DESC, FROM_STRC, TO_STRC, DIAMETER, LENGTH, SLOPE, MATERIAL, INV_UP, INV_DN / SHAPE, RIM, SUMP, DEPTH, N_PIPES |
  | 🗻 TIN surfaces | `tin_triangles` (one polygon per triangle) | SURFACE, TRI, Z_MIN, Z_MAX, Z_MEAN, SLOPE_PCT, AREA_2D |
  | 📍 🎯 ⛰ Results | `label_points`, `sta_offset`, `elev_spots` | TYPE/TARGET/STATION… , ALIGNMENT/STATION/OFFSET/SIDE/OBJECT, SURFACE/ELEV/SNAPPED |
- **Coordinates**
  - **WGS84 lon / lat (EPSG:4326)** — through the same Ramsey County Lambert transform
    🗺 Map and 🏷 Streets use, so it is only correct for a job in those survey coordinates;
    use a project option for anything else.
  - **Project feet — Ramsey County MN** — your E / N untouched, with that system's `.prj`
    (Lambert Conformal Conic on the county's calibrated spheroid) written beside each shapefile.
  - **Project E / N — as imported** — E / N untouched, no projection file; type a **WKID /
    EPSG** and it rides along as the Esri JSON spatial reference and the GeoJSON named CRS.
- **Z elevations (3D)** writes the third ordinate (Z shape types, 3-number GeoJSON
  coordinates, `hasZ` in Esri JSON); off gives plain 2D geometry. **Skip hidden layers**
  leaves out anything hidden in 📑 Layers. A TIN comes out as one polygon per triangle, so a
  big surface makes a big file — the panel warns past 50,000 features in a layer.

## 3D orbit view, aerial MAP background, and CAD object snap

Three subsystems ported over from this project's sibling app, FBK-Checker,
adapted to this viewer's DXF/TIN/pipe-network data model:

- **⟲ 3D** toggles an oblique orbit view of everything currently loaded (DXF
  entities, TIN wireframes, CgPoints, pipe networks — a structure's Z comes
  from its rim elevation, the only Z this data carries for it). Drag to
  rotate — the pivot re-centers on whatever's under the cursor at the start
  of each drag, so orbiting a large, elongated corridor project doesn't sweep
  a far corner across the screen for a tiny mouse move. Shift-drag or
  middle-mouse-drag pans, the wheel zooms about the cursor. ⊡ Fit and 🔍
  zoom-to-layer both work in 3D too. ⛰ Elevation and 🧲 Snap are 2D-only —
  there's no world-space inverse for this oblique projection to resolve a
  screen click back through, the same limitation the source app's own
  object-snap-driven tools have in its 3D view.
  - **🧊 View cube** (lower-right corner of 3D) turns with the view. Click
    a face (TOP / N / S / E / W) to look straight at the site from that side,
    a top corner (NE / NW / SE / SW) for that 3/4 view, or ⌂ to reset. The
    view swings there around the current pivot. A ground ring marks north.
  - **🎥 Perspective view** (3D View box, or V): near things larger, far
    things shrink toward a vanishing point, with a **field of view** slider
    (15°–100°). Anything at the pivot's depth keeps the same scale as the
    parallel view. Re-centering the orbit on a new point keeps the camera in
    place, so the picture doesn't jump. The wheel/pinch zoom acts as a lens zoom.
  - **🎯 Pivot snap** — when a drag starts, the orbit pivot snaps to the
    nearest CgPoint / DXF POINT / manhole, else the nearest DXF or TIN
    vertex within 12px, else the front-most TIN surface point under the
    cursor. Hovering previews the snap target (green square = vertex,
    circle = surface) and a pink crosshair marks the live pivot while
    dragging. Toggle it off in the 3D view box.
  - **Vertical exaggeration slider** (0.5×–25×, 1× button for true scale)
    in the 3D view box, top-right. Rescales Z about the pivot, so the pivot
    stays put on screen.
  - **🎨 Surface shaders** (3D view box or 🗻 Surface Display, drawn in both
    2D and 3D): Solid (layer color), Hillshade, Elevation (hypsometric tint),
    Slope ramp, Aspect (hue by facing direction), and Normal map. Lit shaders
    use a ☀ sun with adjustable azimuth/altitude, with optional **cast
    shadows** ray-marched over a height grid of the visible TINs. Lighting
    and shadows use the current vertical exaggeration. Triangles are
    flat-shaded and painter-sorted back to front in 3D.
- **🏷 Streets** (View group, on by default, remembered): whenever anything
  is loaded, the drawing's extent (+ margin) is converted from Ramsey County
  survey feet to lat/lon (the same projection 🗺 Map uses). Every named road
  in that area is then pulled from GIS: OpenStreetMap's public Overpass
  API, with a second mirror as fallback. Street names draw in big bold
  capitals along each street, repeated along long ones, never upside-down,
  with a dark halo so they read over anything. In 2D they follow the plan;
  in 3D they're draped on the loaded surface. Shift-click 🏷 Streets to also
  show the GIS street centerlines (dashed). A drawing that isn't in
  Ramsey County survey feet gets a message instead of a request.
- **🗺 Map** overlays aerial imagery, tiled from Ramsey County MN's own
  ArcGIS ImageServer (falls back to Esri World Imagery, then USGS NAIP) over
  a calibrated Lambert-Conformal-Conic ↔ lat/lon ↔ Web Mercator transform.
  Like its source in FBK-Checker, **this is only geometrically correct for a
  job whose E/N are already Ramsey County's own survey coordinate system** —
  it's ported as-is, not generalized to an arbitrary CRS, since resolving
  "which projection is this file even in" for an arbitrary DXF/LandXML is a
  materially bigger, separate problem. 2D view only.
- **🧲 Snap** is a CAD object-snap readout: hover the canvas and it reports
  (in the hud, and with an on-screen marker) whichever of an endpoint, a
  genuine crossing of two real lines, a midpoint, a circle's center/quadrant,
  or the nearest point on a line is closest to the cursor, in that priority
  order — each toggleable from the floating checkbox panel. It reads
  E/N/Z off DXF LINE/LWPOLYLINE/POLYLINE vertices and CIRCLE
  centers/quadrants, LandXML CgPoints, and pipe network structures/pipes.
  Unlike FBK-Checker (which uses this to place a new point), this viewer has
  no point-insertion tool — Snap is a precision read-only aid for eyeballing
  exact coordinates off the drawing. 2D only, same reasoning as 3D above.

Verified end-to-end in a real headless browser: importing a synthetic DXF
with two crossing lines and a circle, then hovering the crossing correctly
resolves to `type:'intersection'` at the true crossing point and hovering
the circle's own center correctly resolves to `type:'center'` (not a plain
endpoint — DXF circle entities are excluded from the generic endpoint scan
specifically so their center isn't shadowed by itself); entering 3D and
dragging genuinely rotates (`orbit.az`/`orbit.el` change), middle-dragging
genuinely pans (`orbit.ox`/`orbit.oy` change), and wheel-zooming genuinely
zooms (`orbit.s` increases) — all confirmed against the live app state, not
a reimplementation; toggling Map correctly arms `showMap` and fires the
tiled fetch (the fetch itself can't be verified end-to-end from this
sandbox, whose own network policy blocks `maps.co.ramsey.mn.us` — the exact
same standing limitation FBK-Checker's own MAP section documents). The
pre-existing DXF/LandXML/pipe-network/elevation-query/layer-manager
regression suite was re-run afterward and passes unchanged.

## Touch / tablet navigation

The canvas already used Pointer Events (not separate mouse/touch handlers),
so a single finger dragging on a tablet always panned in 2D, orbited in 3D,
and scrubbed the profile view exactly like a mouse — that part needed no
new code. What a mouse genuinely can't do — put down two contact points at
once — is what was missing, since a real tablet workflow leans on
two-finger gestures for the things a mouse uses a wheel or a modifier key
for.

- **Pinch to zoom** — spread two fingers apart to zoom in, pinch them
  together to zoom out, in **2D plan, 3D orbit, and profile view alike**.
  The zoom is centered on the pinch's own midpoint, the same "whatever's
  under your fingers stays under your fingers" feel as a wheel zoom under
  the cursor.
- **Two-finger drag to pan** — sliding two fingers together (without
  changing how far apart they are) pans the view. This is the one gesture
  that's genuinely new capability, not just a touch equivalent of something
  a mouse could already do: **3D orbit previously had no way to pan on a
  touchscreen at all** — panning there needs a Shift key or a middle mouse
  button, neither of which exists on a tablet, so before this a finger could
  only ever rotate the 3D view, never move the pivot sideways. A real pinch
  almost always drifts a little even when the user "only" meant to zoom, so
  both gestures are computed together as one combined transform every
  frame, re-baselined each frame from the immediately preceding one rather
  than the gesture's start — the same increment-per-frame approach the
  mouse wheel handler already used, generalized (`pinchZoomPan`) to a
  moving anchor instead of a stationary cursor, so the wheel handler now
  calls the very same function with old-anchor=new-anchor as its own
  zoom-in-place special case.
- **Double-tap to fit** — a quick double-tap anywhere on the canvas resets
  the view to ⊡ Fit (whichever view mode is active), the same shortcut the
  `F` key already provides — a fast way back if a pinch/pan/orbit gesture
  leaves the view somewhere confusing while getting used to the controls. A
  single tap alone does nothing; only two taps close together in both time
  and position count.
- A third or later finger is tracked (so lifting it later doesn't confuse
  the gesture) but otherwise ignored — only the first two fingers drive
  anything. Lifting one finger out of an active two-finger gesture resumes
  a plain single-finger drag with whichever finger is still down, seeded
  from its own current position so there's no jump.

Verified end-to-end in a real headless browser using synthetic touch
`PointerEvent`s (`pointerType:'touch'`) dispatched directly at the canvas,
the same event shape a real touchscreen delivers: a lone finger still pans
in 2D and orbits in 3D exactly like a mouse; landing a 2nd finger correctly
starts a pinch and cancels any single-finger drag in progress; spreading
two fingers apart zooms in (`view.s`/`orbit.s` both confirmed increasing by
more than 50% for a 2× spread) while pinching together zooms out; a
two-finger drag at a **constant** distance apart pans without changing
scale at all (`view.s`/`orbit.s` unchanged to float precision) while
clearly moving `view.x/y` or `orbit.ox/oy`; lifting one finger out of a
pinch resumes an ordinary single-finger pan with the remaining finger, no
jump; a 3rd finger joining or moving does nothing to the gesture; a genuine
double-tap resets a deliberately-mangled view back to a proper fit, while a
single tap alone (checked after the double-tap window expires) does
nothing; and — since the wheel handler was refactored to share
`pinchZoomPan` with the new touch code — a real mouse wheel zoom still
produces the exact same `view.s` (to 1e-6) as before the refactor. Also
fixed a related edge case surfaced by this same testing: `setPointerCapture`
can throw if the browser doesn't consider a given pointer ID currently
active (confirmed harmless and expected for synthetic test events, but
cheap to guard defensively regardless of cause) — every `setPointerCapture`
call in the pointerdown handler is now wrapped in a try/catch so a capture
failure can never stop a finger from being tracked. Re-ran the complete
existing regression battery (FLIP/water-flow, surface-collision, DXF/
LandXML/pipe-network import, elevation query, snap, aerial map) — all pass
unchanged. `index.html`'s inline script still parses clean (`node --check`).

## DWG import

**↥ Import DWG** reads AutoCAD DWG files (R13 through the 2018 format) right
in the browser:

- The file is converted to DXF by **LibreDWG** compiled to WebAssembly
  (`@mlightcad/libredwg-web@0.7.14`, GPL-3.0), then loaded by the same
  importer as **↥ Import DXF**, so lines, arcs, polylines with bulges,
  circles, ellipses, splines, TEXT / MTEXT, hatches and block INSERTs all
  come in on their own layers. The file never leaves your computer.
- The converter (~9 MB) is downloaded from `cdn.jsdelivr.net` the first time
  you open a DWG and cached by the browser after that, so DWG import needs an
  internet connection the first time. If it can't be loaded, or the file is
  damaged / unsupported, the status bar says so; then use **SAVEAS → DXF** in
  AutoCAD and **↥ Import DXF**.
- Civil 3D **surfaces, COGO points, alignments and pipe networks** are
  Autodesk "object enabler" data, not plain DWG geometry, and LibreDWG can't
  decode them. Export those as **LandXML** and use **↥ Import LandXML**.

## Notes on the LandXML parser

- Surface points (`<P>`) are read in LandXML's own order, **Northing Easting
  Elevation** — not Easting/Northing.
- A face's point-id references (`<F>`) can carry a leading `-` marking a
  suppressed breakline edge; that's stripped before looking up the id, it's
  not a sign on the point number.
- A `<Surface>` with no faces that actually resolve to 3 real points is
  skipped rather than added as an empty layer.
- Same Northing/Easting/Elevation text order applies to an `<Alignment>`
  geometry element's `<Start>`/`<End>`/`<Center>` points.
- A `<Curve>`'s rotation direction comes from its own `rot="cw"|"ccw"`
  attribute when present, otherwise it's inferred from the cross product of
  the start/end vectors off the center — and a missing `length` is
  recomputed from the swept angle and radius rather than left blank, since
  both are always derivable from the point/radius data every `<Curve>`
  already carries.
- A `<Spiral>` is drawn as a straight chord between its `Start`/`End` (its
  true Euler-spiral interior shape isn't modeled) — but those two endpoints
  are exact, file-given coordinates regardless, so its TS/SC/CS/ST are
  still labeled correctly; only a point *inside* the spiral (a typed POS
  station) uses the same chord approximation for its position.
- A `<Curve>`/`<Spiral>`'s PI is only labeled when the file gives an
  explicit `<PI>` point — it's never derived by trigonometry, since that
  would mean guessing a tangent intersection the source data didn't
  actually provide.
- `<Profile><ProfAlign>` is read as a sequence of `<PVI>sta elev</PVI>`
  grade breaks, where any `*Curve length="...">` element (`ParaCurve`,
  `CircCurve`, `UnsymParaCurve`, …) immediately following a `<PVI>` in the
  file applies a vertical curve of that length to the PVI just before it —
  the ordering every real Civil3D export uses. The curve's length is always
  split symmetrically about its PVI (by station), and its shape is treated
  as a parabola regardless of the curve tag's own name (a true circular
  vertical curve is a near-identical-in-practice approximation of a
  parabola over these lengths, so this is a documented simplification, not
  an error).
- `<StaEquation staBack="..." staAhead="...">` is labeled at its physical
  break point (using the *back* station, the side that's still physically
  continuous). Stations elsewhere in the alignment are **not** renumbered
  past the equation — a station equation's whole point is to let numbering
  jump, and correctly re-deriving every downstream station through one (or
  several, compounding) equations is out of this feature's scope; the
  equation itself is always labeled correctly, just not propagated.

## Verified

Alignment import and 📍 Label Points were exercised end-to-end in a real
headless-browser session, in two passes:

- A simple tangent → 90°/200'-radius curve → tangent alignment: the curve's
  PC/PT/MID landed at their exact expected coordinates and stations
  (`11+00.00` / `14+14.16` / `12+57.08`), the curve itself rendered as a
  smooth sampled arc (not a straight chord), and a plain DXF line target
  correctly produced only a MID (no fabricated PC/PT) stationed by
  projecting onto the *nearest* element of the reference alignment as a
  whole — including correctly preferring a nearby curve segment over a
  closer-looking straight one once actual perpendicular/radial offset was
  compared.
- A second, deliberately elaborate alignment — line → curve → curve (same
  rotation) → curve (opposite rotation) → line → spiral → curve → spiral →
  line, plus a `<StaEquation>` and a `<Profile>` with a crest curve directly
  adjacent to a sag curve (zero tangent between them) — checked all 27
  computed values against independently hand- and trig-derived expected
  results: every junction type (PC/PT/PCC/PRC/TS/SC/CS/ST) landed at the
  exact shared coordinate between its two elements; PI/SPI passed through
  the file's own `<PI>` points unchanged; CC reported all 4 curve centers
  with no station; the station equation's back/ahead numbers and physical
  location matched; typed POT/POC/POS stations (including one requiring
  independent arc trigonometry to verify) matched exactly; and the profile
  math correctly produced PVI/PVC/PVT at their exact parabola-derived
  stations/elevations, found the crest's Hi point and the sag's Lo point
  only where the turning point actually fell inside each curve, and
  correctly detected the directly-adjacent crest/sag pair as a PVRC (not a
  PVCC, since a crest-then-sag is a reversal) rather than firing two
  separate, disconnected curves. The category display toggles (each of the
  5 individually, and the "all categories" master, in both directions) were
  also driven programmatically with zero console errors.

Multi-target selection and the 📋 Points Table were verified together in a
third headless-browser pass: importing two separate alignments ("Test2" and
"Main St") and checking both as targets against one reference in a single
📍 Label Points pass correctly labeled all of both alignments' points in
one combined result, each point correctly tagged with which target it came
from; the table opened with every expected column (including Northing/
Easting/Elevation), rendered exactly one row per computed point, and the
rows came back sorted by station ascending; and the CSV export's header and
row count matched the on-screen table exactly.

A fourth pass confirmed on-canvas labels show elevation for every category,
not just vertical/profile points: against a curve with distinct, non-zero
elevations at each end, PC/PT/MID/CC/POB/POE all printed the exact expected
`EL` value (the curve's own Start/End/Center Z, or the correct interpolated
average for MID), matching what the table's Elevation column already shows.

A fifth pass verified the 📈 Profile view end-to-end: toggling it on defaults
to the first imported alignment and shows the alignment picker; entering 3D
orbit correctly exits profile view (and vice versa); an alignment with a
`<Profile>` reproduced the exact same PVI/PVC/PVT/Hi/Lo/PVRC set already
verified for the plan-view labeling feature, now drawn as a real sampled
parabola on independent station/elevation axes; an alignment with no
`<Profile>` fell back to its horizontal geometry's own elevation, sampled
across 200 points and matching that geometry's true start/end elevations
exactly; a real mouse drag panned the view by exactly the pointer's pixel
delta; a real mouse-wheel zoom kept the cursor's underlying station and
elevation exactly fixed while growing both axis scales together (preserving
vertical exaggeration); and the close button, plus the `P` keyboard
shortcut, correctly toggled the view off and back on, restoring the legend
each time.

A sixth pass verified 🌊 Water Flow's math and lifecycle end-to-end against
a synthetic 10×10 unit ramp surface (two triangles, elevation running
exactly 10→0 across the E axis and constant across N — so the true downhill
direction is exactly `+E`, no other component): the steepest-descent
formula returned `(dirE:1, dirN:0)` on both triangles to within floating-
point precision; triangle containment correctly found the surface's center
and correctly rejected a point far outside it; toggling on spawned the
expected particle count all placed on the surface, and running the
simulation for a simulated 2 seconds produced a clear net population drift
in the `+E` direction with every particle remaining finite and carrying a
trail; entering 3D orbit or 📈 Profile view each correctly force-stopped the
animation and cleared its particles, attempting to toggle it on while
already in 3D correctly refused with an explanatory hud message instead of
silently starting an animation nothing would render, and manual toggling
on/off cleanly repeated with the animation frame handle and particle array
always left in the expected state.

A seventh pass verified 🗻 Surface Display against that same known ramp:
the wireframe checkbox correctly toggled `SURFACE_DISPLAY.wireframe` both
ways; the auto contour interval produced a sensible, in-range level set
from the surface's own true 0–10 elevation range; a hand-verified exact
case — a custom interval of 5 on this exact ramp — produced precisely the
2 triangle segments expected, both lying exactly on the true `E=5` vertical
line and together spanning the full `N=0..10` range with no gaps, while a
level entirely outside the surface's range correctly produced zero
segments; clearing the typed interval correctly reverted to auto; and
turning on every overlay together (wireframe, contours, slope arrows) and
rendering in both 2D plan and 3D orbit produced zero console errors.

An eighth pass verified the three new sliders/controls end-to-end. The
droplet-count slider updated its backing variable and its live label even
with the animation off; turning the animation on then spawned exactly the
slider-set count; and dragging the slider again *while already running*
re-seeded the particle array immediately to the new count, not merely on
the next toggle. The slope-arrow density slider updated its backing
variable, its label, and was confirmed to feed directly into the actual
per-surface decimation formula. For major/minor contour styling, canvas
`setLineDash` calls were spied on directly: on a known 6-level contour set
(interval 2 over the ramp's true 0–10 range, majorEvery set to 3), the
recorded dash pattern was solid exactly at levels 0 and 6 — the two
positions `idx % 3 === 0` predicts — and dashed at every other level, with
the line dash correctly reset to solid at the end of the draw so no other
layer inherits it.

A ninth pass verified 5-class slope shading, contour spline smoothing, and
the droplet scale-up together against two new synthetic surfaces: a set of
5 independent triangles built with exact, hand-derived slopes (0.1, 0.325,
0.55, 0.775, 1.0) landed in exactly the 5 distinct classes 0–4 the
equal-interval formula predicts, one triangle per class. Contour chaining
was checked on two shapes: the known ramp's level-5 crossing (2 raw,
disconnected triangle segments) was correctly reassembled into 1 continuous
3-point chain lying exactly on its true `E=5` line, and spying on
`bezierCurveTo` confirmed the resulting "spline" through 3 exactly-colinear
points stayed perfectly straight, as it mathematically must; a synthetic
8-facet cone's level-5 crossing (8 raw segments, one per facet) was
correctly reassembled into a single **closed loop** of 8 unique vertices,
each sitting at exactly half the cone's true rim radius, rendered as a
smooth curve rather than a jagged octagon (screenshot-verified — the raw
octagonal data visibly rounds into a near-circle). For the droplet slider,
raising it to its new 5,000 maximum spawned exactly 5,000 particles, all
finite and on the surface, and 120 simulated steps of all 5,000 completed
in ~126ms while the population still net-drifted in the true downhill
direction — confirming the new per-particle "last known triangle" cache
keeps this responsive. The cache's two invalidation paths were each forced
directly: a deliberately wrong cached triangle self-corrected to the real
one containing the particle on the very next step, and hiding a droplet's
only surface layer mid-animation correctly respawned it to nothing rather
than silently continuing to use the now-hidden surface's stale cache.

A tenth pass verified 💧 Dump Water against the same 5-triangle synthetic
pyramid (a real, non-degenerate slope everywhere, so nothing is "pooled"):
clicking Dump Water on an idle surface (Water Flow not yet running)
correctly auto-started the ambient animation with its own default droplet
count AND added the 40-particle burst on top, both confirmed by counting
`waterParticles` split by its new `dumped` flag; the tool stayed armed and
a second click at a different point correctly stacked a second, independent
40-particle burst (80 dumped total) without touching the ambient count;
Esc correctly disarmed the tool. For the decay itself, `stepWaterParticles`
was called directly with a fabricated timestamp ~15.1 simulated seconds
past a burst's own real birth time (`performance.now()` at dump time,
captured inside each particle's own closure) — confirmed a freshly-dumped
particle's `decayed(now)` correctly reads `false` immediately after being
dumped, and that after the simulated 15.1s every one of the 80 dumped
particles was spliced out of the array entirely (down to exactly the
50 ambient particles, unaffected) rather than respawned the way an ambient
droplet would be. Turning off 🌊 Water Flow afterward correctly cleared
the array back to empty, dumps included.

An eleventh pass verified the FLIP-fluid upgrade to 💧 Dump Water and, along
the way, caught and fixed a real pre-existing bug in the original dump
jitter. **The bug:** the burst's "spread around the click" sampled a
uniformly random point across the ENTIRE clicked triangle via barycentric
coordinates — fine on the tenth pass's small synthetic pyramid, but on a
real/coarser TIN a single triangle can span tens of world units, so the
"burst" could land scattered across a large chunk of the model instead of
near the actual click. Caught directly: a two-triangle 40×40-unit ramp
produced an initial burst with a 33+ unit spread on the very first test
run. Fixed by sampling a small disk (`WATER_DUMP_SPREAD_RADIUS`, 1.2 world
units, `sqrt(rand)` for uniform density) around the clicked point itself
and only falling back to the clicked triangle if a jittered point lands
off every triangle; re-verified the same ramp scenario now spreads within
~2.2 units of the click, as intended. **The FLIP physics itself:** (1) a
direct unit test built a synthetic splat with deliberately divergent
velocities, confirmed real nonzero divergence existed pre-solve, then
confirmed `flipSolveIncompressibility` drove it down by >95%; (2) a direct
separation-only test confirmed 3 overlapping synthetic particles end up
farther apart after `pushParticlesApart`'s formula, not closer/unchanged;
(3) end-to-end on the (correctly re-authored, LandXML N-E-Z order double
-checked) ramp, `triFlowDir` was queried directly at the dump point FIRST
to get the real ground-truth downhill vector (rather than assuming a
direction), then 40 real animation-frame steps of the actual dumped burst
were run and its net displacement projected onto that real downhill vector
came back clearly positive (+4.07 units) — confirming actual accelerating
motion in the physically correct direction, not just "moved somewhere."
The burst's bounding spread also grew over those same 40 steps (confirming
it visibly spreads/sloshes rather than staying in its initial tight
cluster), and every particle's E/N/vE/vN stayed finite throughout (no
NaN/Infinity blow-up). Ambient droplets were re-confirmed completely
unaffected by any of this (still exactly 50, untouched, after the FLIP
burst ran its 40 steps), and the pre-existing 15-second decay-closure
behavior was re-verified unchanged on top of the new physics. Re-ran the
complete existing regression battery (DXF/LandXML/pipe-network import,
elevation query, 3D orbit, snap, aerial map) — all pass unchanged.
`index.html`'s inline script still parses clean (`node --check`).

A twelfth pass fixed a real reported bug in that same FLIP gravity: the
owner tried it and reported the dump "floating," not flowing. Root cause,
confirmed numerically before touching any code: the gravity magnitude was
`WATER_DUMP_GRAVITY * Math.min(1.5, dir.slope)` — no floor — so on a
realistic civil-site grade (a synthetic 2% slope, `dir.slope≈0.02`, built
specifically to reproduce a real site rather than the earlier test's much
steeper 25% ramp), the resulting acceleration was `16*0.02=0.32` units/s²;
after 1 simulated second (about what someone actually watches before
judging "is this flowing"), that's a mean speed of only ~0.32 units/sec and
~0.16 units of displacement — genuinely imperceptible, exactly matching
"floating." Fixed by giving the gravity scaling the SAME floor +
amplification the ambient droplets' own (already-tuned, already-visible)
speed formula uses, `Math.max(0.3, Math.min(1.5, slope*3))`. Re-ran the
exact same 2%-slope scenario after the fix: mean speed after 1 simulated
second came back at ~4.86 units/sec (15× higher) and displacement at ~2.80
units along the real, independently-queried downhill direction — clearly
visible motion. Re-ran the eleventh pass's own steeper-ramp scenario
unchanged (it never depended on the floor, since its slope was already
well above where the floor kicks in) — still passes with the same
qualitative behavior. Re-ran the complete existing regression battery
(FLIP unit tests, dump/decay lifecycle, DXF/LandXML/pipe-network import,
elevation query, 3D orbit, snap, aerial map) — all pass unchanged.
`index.html`'s inline script still parses clean (`node --check`).

A thirteenth pass fixed water flow going 2D-only, read by the owner as
"still floating in the air" after the twelfth pass's gravity fix — a
report that only makes sense in a 3D context, since a flat top-down 2D
view has no vertical axis to perceive floating in. Root cause: the whole
feature was 2D-only in a way that went beyond the documented "starting a
dump needs a click" limitation — entering 3D orbit unconditionally called
`stopWaterAnimation()`, killing any running flow outright, and even if it
had kept running, `draw3D()` never called a water-drawing function at all,
so nothing would have appeared regardless. Fixed by: (1) generalizing
`drawWaterParticles` to take a `proj(E,N,Z)` callback and a `need3DZ` flag,
matching the same shared-projection pattern already used by
`drawPipeNetworks`/`drawSlopeShading`/`drawContours`/`drawGeomLabels` — in
3D it looks up each particle's real terrain Z via its own cached `_tri`
and the existing `pointInTri` barycentric helper, rather than assuming
Z=0; (2) wiring a `drawWaterParticles((E,N,Z)=>P3(E,N,Z),true)` call into
`draw3D()`, alongside the pre-existing `drawWaterParticles((E,N)=>W2S(E,N),
false)` call in `draw2D()`; (3) removing the forced `stopWaterAnimation()`
from entering 3D orbit, so a running flow (ambient or a dumped burst)
keeps simulating and rendering across the view switch instead of being
killed; (4) removing 🌊 Water Flow's own "2D only" refusal, since the
toggle itself has no click-to-place step and works identically in either
view now. 💧 Dump Water's click-to-place trigger deliberately stays 2D-only
and untouched — there's still no valid world-space inverse for the oblique
3D orbit projection to resolve a canvas click against, the same reasoning
⛰ Elevation/🧲 Snap/COGO picking already document. Verified end-to-end in a
real headless-browser session on the same realistic 2%-slope fixture the
twelfth pass used: a burst dumped in 2D (90 total particles: 40 dumped +
50 ambient) survived switching to 3D orbit completely unstopped (still 90,
`waterOn` still true); a live `P3` projection of a real dumped particle
using its true interpolated terrain Z differed from a naive Z=0 projection
by ~14px on screen — proof the 3D draw path is actually using real
elevation, not floating at a flat Z=0 plane; a real `draw3D()` frame ran
with the water drawn and threw no error; clicking 💧 Dump Water while in 3D
still correctly refused to arm (`waterDumpOn` stayed `false`); and 🌊 Water
Flow's own toggle button correctly stopped AND restarted the ambient
animation from within 3D orbit, something it previously refused outright.
Re-ran the complete existing regression battery (FLIP unit tests, dump/
decay lifecycle, gentle-slope gravity, DXF/LandXML/pipe-network import,
elevation query, 3D orbit, snap, aerial map) — all pass unchanged, zero
console errors beyond the pre-existing, already-documented aerial-map
tunnel-connection failures this sandbox always produces. `index.html`'s
inline script still parses clean (`node --check`).

A fourteenth pass fixed water silently ignoring/passing through whichever
surface should have stopped it — the owner reported "the particles are not
colliding with the surfaces." Root cause: `findWaterTriangleAt`, the one
lookup every water function (ambient flow, dumping, the FLIP solver's
per-frame terrain pull) uses to find which triangle a point sits on,
scanned `SURFACES` in plain file order and returned the FIRST surface
whose triangle contained the point — with no regard for elevation at all.
A real Civil3D LandXML export routinely has more than one surface
overlapping the same plan footprint (an existing-ground surface plus a
raised/graded proposed surface — a pad, a driveway) — wherever they
overlap, water always locked onto whichever surface happened to be listed
first in the file, even where a different, physically higher surface was
the one actually there. From the user's point of view this looks exactly
like water failing to collide with (i.e. passing straight through) the
surface that should have been in the way. Reproduced directly with a
synthetic two-surface fixture — a broad, gently-sloped "EG" surface
(elevations 0–2) fully underlying a smaller, steeper "PAD" surface
(elevations 10–12) covering the middle of it: dumping water at a point
inside PAD's footprint resolved to `TIN-EG` at `Z=1`, confirming the old
code fell straight through the higher PAD surface onto the lower one
listed first. Fixed by having `findWaterTriangleAt` scan every visible
surface's matching triangle and keep the one with the **highest**
interpolated Z, not just the first found — physically the correct
"collision" semantics for a set of heightfield surfaces, since real water
would rest on / run off whichever surface is actually uppermost at that
point rather than the ground surface underneath it (a valid TIN never has
two overlapping triangles within itself, so it's still only ever one
triangle test per surface, just no longer short-circuiting after the
first surface). Verified: the same synthetic fixture now resolves the
overlap point to `TIN-PAD` at `Z=11`, and dumping a full 40-particle burst
there confirms zero particles land on the lower EG surface instead of
colliding with PAD; a point outside PAD's footprint but still on EG
(unaffected region) still correctly resolves to `TIN-EG`, confirming the
fix only changes behavior where surfaces genuinely overlap. Re-ran the
complete existing regression battery (FLIP unit tests, dump/decay
lifecycle, gentle-slope gravity, 3D rendering, DXF/LandXML/pipe-network
import, elevation query, 3D orbit, snap, aerial map) — all pass unchanged,
zero new console errors. `index.html`'s inline script still parses clean
(`node --check`).

A fifteenth pass (merged in from a parallel branch) verified saved elevation spots and TIN-aware snapping end-to-end
against the known ramp surface. `collectSegments()` was confirmed to emit
exactly 6 TIN wireframe edge segments (2 triangles × 3 edges each), and
`snapPoint()` correctly resolved a click a few pixels off a true TIN vertex
to its exact coordinates `(E0, N0, Z10)`, and a click near an edge's midpoint
to the exact midpoint `(E5, N0)`. Arming ⛰ Elevation and clicking twice
confirmed the tool now stays armed — the spot count grew from 0 to 1 to 2
rather than overwriting a single slot — with the first, snapped pick landing
exactly on the true vertex `(0, 0, 10)` and recording `"TIN vertex"` as what
it snapped to; the snap-options box was also confirmed visible while
elevation picking is armed even though 🧲 Snap itself is off, since both
tools now share the same underlying snap engine. Toggling the tool off
correctly stopped picking. **📐 Elevation Spots** opened to a 2-row table
matching the 2 saved picks, and its CSV export produced a header plus
exactly 2 data rows, with a "Snapped to" column present; Clear all correctly
emptied the saved list back to 0. The 500-spot cap was exercised directly by
pushing 501 entries and confirming exactly 500 remained, with the oldest
entry dropped and the newest kept. Finally, the general 🧲 Snap tool (with
elevation picking off) was confirmed to independently find the same TIN
vertex, proving the wireframe-snap addition benefits both tools rather than
being elevation-specific. A companion screenshot test drove 4 sequential
real picks at deliberately offset click positions and confirmed each landed
exactly on its intended target — `(E0,N0,Z10)`, `(E10,N0,Z0)`, the edge
midpoint `(E5,N5,Z5)`, and `(E10,N10,Z0)` — with the table listing all 4 in
order, each with the correct snap label, and the canvas showing the most
recent pick at full strength with earlier ones dimmed.

Both parsers, the layer visibility/lock toggles, the elevation-query tool
(including its lock-exclusion behavior), and zoom-to-layer were exercised
end-to-end in a real headless-browser session against synthetic DXF/LandXML
files covering every supported entity type — zero console errors. The pipe
network parser, invert lookup, depth calculation, dummy-structure handling,
and undefined-structure-reference skipping were additionally verified
against a real Civil3D LandXML export (4 networks, 102 structures, 85
pipes) with independently-checked ground truth (exact rim/sump/invert
values, and the 19 structure names — confirmed by grepping the raw file —
that are referenced but never defined anywhere in it).
