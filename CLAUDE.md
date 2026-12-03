# CSTP CAD Viewer: notes for Claude

A single-file web app (`index.html`: HTML, CSS and JS inline) with feature notes in `README.md`.

## Version badge: change it on EVERY push (owner's standing rule)

The badge next to the title (`VERSION` at the bottom of `index.html`) is how the
owner confirms the browser is running the newest push, not a cached copy.
**Every commit pushed to `main` must change it:**

1. Pick a **new animal emoji + NAME** that has not been used before (see the log
   below). Never reuse the current one.
2. Bump `build` by 1.
3. Add a line to the log below in the same commit.
4. Tell the owner the new badge (e.g. "badge is now 🦉 OWL · b21") in the reply.

The badge renders as `<emoji> <NAME> · b<build>`.

### Badge log (newest last)

| Build | Badge | Change |
|---|---|---|
| 1 | 🦊 FOX | first badge, 3D orbit / map / OSNAP ported |
| 2–20 | 🐨 KOALA | (badge animal was not changed on these pushes; only `build` moved) |
| 21 | 🦉 OWL | badge now changes every push and shows the build number |
| 22 | 🐢 TURTLE | 📍 Label Points: check-all boxes for all alignments / lines / polylines |
| 23 | 🐙 OCTOPUS | 📍 Label Points: reference alignment "None" keeps each alignment's own XML stationing |
| 24 | 🦩 FLAMINGO | 📍 Label Points: thin dashed tangent lines PI→PC/PT and radius lines CC→PC/PT |
| 25 | 🦦 OTTER | 🌊 water: color drops by speed (red/yellow/blue/purple) + 🕳 catch basins that capture drops |
| 26 | 🦫 BEAVER | 🚰 pipe flow: water caught by structures travels down the pipes to the outfall |
| 27 | 🦔 HEDGEHOG | UI cleanup: grouped toolbar + Import menu; every panel draggable / collapsible with remembered layout |
| 28 | 🦜 PARROT | ☀/☾ light & dark theme toggle (UI vars + auto-adapted canvas colors) |
| 29 | 🐧 PENGUIN | 🧊 3D view cube (faces / corners / home) + 🎥 perspective view with field of view |
| 30 | 🦒 GIRAFFE | 📈 profile: existing-ground lines from surfaces, % grades + L/K, vertical exaggeration, measure & adjust-PVI tools |
| 31 | 🦓 ZEBRA | 👁 deutan-safe color mode (Okabe-Ito palette, blue→orange/yellow ramps), on by default |
| 32 | 🐌 SNAIL | 🌀 click a labeled PI / CC / MID to open a Curve Properties panel (all curve formulas, stations, coords, bearings) |
| 33 | 🦘 KANGAROO | 📍 labels: MID/PC/PT/… elevation from the alignment's design profile (else file Z, else EG surface) instead of 0 |
| 34 | 🦬 BISON | 📋 cut sheet report generator: CL stations at tangent/curve intervals, L/R curb O/S + grade, fills the Excel cut-sheet template |
| 35 | 🦡 BADGER | 📋 cut sheet: streets (main + LT/RT curb checkboxes, one sheet per street), CB rows from pipe XML, O/S = hub from curb |
| 36 | 🦥 SLOTH | 📋 cut sheet MID + AP stations (CL and curbs' own key points); ✂ Declutter: click a stake / label on the map to remove it, ↺ restore |
| 37 | 🐿️ SQUIRREL | 🏷 GIS street names (OpenStreetMap / Overpass) auto-loaded for anything imported, big labels along streets in 2D + 3D |
| 38 | 🦎 GECKO | ↥ DXF: arcs / polyline bulges / splines / ellipses come in as true curves; TEXT / MTEXT, HATCH, SOLID and block INSERTs now imported |
| 39 | 🦌 DEER | 🧭 Measure tool: snapped multi-point total / slope / vertical distance, grade, survey bearings, vertex angles (interior + deflection), CSV |
| 40 | 🦭 SEAL | 🧭 Measure works in 3D orbit view too (snaps to points / vertices / edge midpoints / nearest on edges, else the surface under the cursor) |
| 41 | 🦁 LION | ↥ Import DWG works: LibreDWG (WASM, lazy-loaded from jsDelivr) converts DWG → DXF in the browser, then the DXF importer loads it |
| 42 | 🐬 DOLPHIN | 🧭 decluttered UI: slim top bar (Import / view / 🔍 Find tool / ⚙ Display ▾), grouped left tool rail (collapsible to icons), Ctrl+K tool search, visible keyboard focus + aria-pressed |
| 43 | 🦙 LLAMA | 📈 profile: horizontal key-point labels (PC/PT/PI/MID/PCC/PRC, spirals, POB/POE) on the grade line with STA / EL, toggle in the Profile panel |
| 44 | 🐫 CAMEL | 📍 Auto CL referencing: "CL" alignments = centerlines, "BC" = curbs; curb / pipe points stationed on the nearest CL (curb returns hand off at the curve MID), CL station first + own station second (smaller) |
| 45 | 🦅 EAGLE | 🎯 Sta / Offset tool: pick an alignment (click it or the panel), then click any object (snapped) for its station + offset LT/RT, labeled on the map, table + CSV |
| 46 | 🐝 BEE | 🗑 Delete tool (Edit group): hover = red highlight, click deletes DXF entities / whole alignments / points / manholes (+ pipes) / pipes / picks / spots; Ctrl+Z / ↶ Undo delete |
| 47 | 🐳 WHALE | 🚰 pipes at true size from the XML diameter: long-short dash CL, thin dashed inner walls, heavier solid outer walls (file thickness or D/12+1"), trimmed at structure walls |
| 48 | 🦈 SHARK | 🆚 Compare Surfaces: base vs compare TIN on a common grid, fit diagnostics (bias / σ / RMSE / NMAD / % in tolerance / cut-fill / best shift + tilt / vertex check) + ΔZ color map in 2D and 3D, CSV |
| 49 | 🦀 CRAB | ✂ Split LAS/LAZ: stream a point cloud (laz-perf chunk decoding) into grid tiles / N × M cells / every N points, optional thinning, written as .las to a folder or downloads |
| 50 | 🦞 LOBSTER | 🪧 Sign Rotation: TSGN points rotated to face drivers from CL linework (two-way right side, divided CL pairs, OSM / manual one-way), symbol or uploaded icon preview, outlier flags + ✋ fix mode, writes TSGN <rot>, PNEZD CSV / LandXML; ↥ PNEZD point import |
| 51 | 🦚 PEACOCK | 🪧 Sign Rotation in ⟲ 3D: ground symbol / icon through the camera + standing post & panel (red front toward drivers, grey back), 3D pick + drag-to-aim on the ground plane, table row re-centers the orbit |
| 52 | 🦢 SWAN | 🌐 GIS Export: GeoJSON (one file / per layer), Esri JSON FeatureSets and real Esri shapefiles (.shp/.shx/.dbf/.prj/.cpg) of every object, WGS84 lon-lat or project E/N |

## Workflow

- The owner wants finished work **pushed straight to `main`**. Keep the working
  branch in sync with `main` too.
- Before pushing: `node --check` the main inline script (extract the LARGEST `<script>` block — a one-line theme script sits in `<head>`), and exercise the
  change in headless Chromium (Playwright) with a small LandXML fixture.
