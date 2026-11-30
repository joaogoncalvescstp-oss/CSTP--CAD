Add a new **🪧 TSGN Rotation** tool to FBK-Checker (repo `joaogoncalvescstp-oss/FBK-Checker`, single file `index.html`). Read `CLAUDE.md` first and follow its standing rules: new fruit badge + build bump in both places, log line, keep the dev branch and `main` in sync, check the script parses, and test in headless Chromium. When it's done and tested, push to main.

## Goal
Every survey point coded **TSGN** (traffic sign) gets a rotation written into its description, `TSGN <angle>`, so the sign block in Civil 3D faces the drivers who read it. It works like the existing **🧭 UGW→CPN** guy-wire tool (`computeUgwPairs` / `openUgwCpnReview` / `applyUgwReview` / `startUgwPick` / `drawUgwPickRing`): automatic first, then an editable review popup, and nothing is written until **Apply**.

## Angle convention
- **0 = the sign faces traffic traveling SOUTH.** That's the block's default pose: post circle with the sign-face line on its north side.
- The angle turns **counterclockwise**, the same sense as the UGW angle (build 61).
- Internally keep the travel heading `h` of the traffic the sign serves, in math degrees (CCW from east). Then `angle = (h − 270) mod 360`.
- Let the review switch "0 faces traffic going S/N/E/W" and CCW/CW, and remember both in `localStorage`.
- Write 2 decimals, e.g. `TSGN 90.00`.

## Road direction from the *CL linework
1. **CL lines.** Use figures (`figures()`) whose code matches the glob `*CL` (CL, RDCL, NBCL…), in their vertex order. Also take *CL-coded points that never get a B: group them by code, sort by `srcLine`, and start a new line at any gap over 300.
2. **Nearest CL.** For each TSGN point, find the nearest CL line. Record the distance, the unit direction `t` of the nearest segment, and `cross = t × (sign − foot)`; `cross > 0` means the sign is on the left of `t`.
3. **Two-way road (default).** The sign serves the driver who has it on their **right** (US right-hand traffic): `h = cross<0 ? t : −t`.
4. **Medians / divided road.** If another *CL line (a different code/line) runs parallel within 100 ft (`|dot| > 0.9`), the two are the carriageways of a divided road. Each is one-way, with the median on the driver's LEFT: `h = (other line is left of t) ? t : −t`. The sign serves its nearest carriageway, so a median sign faces the lanes it sits next to.
5. **One-way road.** Add a per-CL setting in the review: auto / two-way / one-way → (line direction) / one-way ← (reversed).

## Outlier flags
Show these rows first, with an orange border:
- farther than 150 from every CL;
- within 1.5 of a two-way CL ("side unclear");
- **intersection**: a second, different CL nearly as close (`< max(1.6·d, d+20)`) and crossing (`|dot| < 0.5`). Keep that street's heading as `alt` for a **↔ cross street** button;
- an existing angle in the code that is more than 30° off the auto value.

## Review popup
Use a `.modal.wide` scrim, like `#ugwReviewScrim`.
- **Settings across the top:** sign code (TSGN), CL code (`*CL`), 0-direction, CCW/CW, divided-pair spacing, max distance to CL. Below them, a collapsible "CL lines & road type" list with the per-line selects.
- **One `.vrow` per sign:**
  - an editable angle input (blank = skip);
  - an "auto: … ✓" note with the CL name, distance and why (two-way / divided / one-way);
  - the flags;
  - the resulting description;
  - buttons: **⟲ flip 180°**, **↔ cross street** (only when `alt` exists), **🎯 aim on canvas**, **↺ back to auto**.
- **🎯 aim:** hide the popup, show a pulsing ring at the sign (copy `drawUgwPickRing`), and let the user click where the drivers come FROM. Then `h = atan2(sign − click)`. In 3D, turn the click into a direction on the horizontal plane at the sign's Z: project the sign, sign+1E and sign+1N with `P3`, then solve the 2×2 system. Esc cancels.
- **👁 Preview on map:** hide the popup and draw every sign. Clicking a sign goes back to the popup and scrolls to its row; Esc goes back.
- **↥ Upload icon:** the user's TSGN block as a PNG/SVG, drawn the way it looks at rotation 0. Add a size slider.
- **↻ Re-run auto:** recompute and clear hand edits. Hand edits otherwise survive a recompute.
- **Apply:**
  - `saveState()` once, then for each changed row write `TSGN <angle> <rest>`. Replace any old number right after TSGN, so re-running updates it in place and never stacks.
  - `logEdit('code', …)` for each change; set `p.desc`, `p.code` and `p.edited`.
  - Then `buildLinework()`, `draw()`, re-inspect, `flagDirty()`, and a hud saying "written to N of M".

## Drawing in 2D and 3D
Add `drawTsgn()` next to `drawUgwPickRing()` in both `draw2D` and `draw3D`.
- **When to draw:** during the review or preview, draw the pending angles. At other times, draw every TSGN point that already carries an angle, so an applied job keeps showing its signs.
- **The symbol:** post circle plus the face line toward the approaching drivers, sized in screen px (`world size = px / pixels-per-unit`), with a blue arrow showing the traffic it faces. Draw the uploaded icon instead of the built-in symbol when there is one (canvas `transform` through the projection).
- **In 3D:** draw the same symbol on the ground at the point's Z through `P3`. Add a standing post with a sign panel on top: **red front** when the camera sees the face (moving along `+h` lowers `P3` depth), **grey back** otherwise. Painter-sort by depth.

## Wiring
- A `🪧 TSGN Rotation` toolbar button right after `#ugwCpnBtn`. Add it to both enable lists that hold `'ugwCpnBtn'`.
- A Help-table entry after the UGW→CPN one.
- Pointer-down hooks before the `ugwPick` handling: aim click, and preview click on a sign.
- Esc handling.

## Reference
This was already built and tested in the sister app CSTP-CAD (`joaogoncalvescstp-oss/CSTP--CAD`, `index.html`; search for `SIGN=` / `drawSigns3D`, commits eab6c50 and ad45a9c). Use it as the reference for the math. FBK-Checker has no OpenStreetMap data, so leave out the OSM one-way part.

## Test
Build a small FBK with NEZ points:
- a two-way CL with signs on both sides (expect 90 for a sign south of an eastbound CL, 270 north of it, 0 west of a northbound CL, 180 east of it);
- a crossing street (intersection flag);
- an NBCL/SBCL pair 60 apart with median and outside signs;
- a far sign;
- an existing `TSGN 45` that should be flagged.

Then check: Apply twice is idempotent, flip / aim / cross street work, the preview works in 2D and 3D, and the 🔎 Check codes tool doesn't flag `TSGN 90.00`. Make sure the page logs zero errors.
