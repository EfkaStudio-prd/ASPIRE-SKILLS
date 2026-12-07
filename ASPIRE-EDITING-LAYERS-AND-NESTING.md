---
name: Aspire Editing, Layers and Nesting
description: Aspire 10.5 vector editing (node edit, trim, join, weld, offset, fillets), selection, arrays, layers, Vector Validator, Nest Parts and Plate Production, with tool reference and tutorial list.
---

Use this to turn imported or drawn vectors into clean, closed, organised geometry, and to lay parts out on the sheet.

## Choose the edit tool

<table><tbody><tr><th width="220" cell-bg-color="grey"><p><strong>Problem</strong></p></th><th width="220" cell-bg-color="grey"><p><strong>Tool</strong></p></th></tr><tr><td width="220"><p><span>Gaps between end points</span></p></td><td width="220"><p><strong>Join Open Vectors</strong><span>; </span><strong>Join / Close Vector with a Straight Line</strong><span> or </span><strong>with a Smooth Curve</strong><span>; </span><strong>Join/Close by Moving End Points</strong></p></td></tr><tr><td width="220"><p><span>Overlapping shapes that should become one</span></p></td><td width="220"><p><strong>Weld Vectors</strong><span> (union); </span><strong>Subtract Vectors</strong><span>; </span><strong>Overlap Vectors</strong></p></td></tr><tr><td width="220"><p><span>A parallel outline (backplate, LED return, inlay clearance)</span></p></td><td width="220"><p><strong>Offset Vectors</strong><span> (sharp or rounded corners; 10.5 improved sharp-corner offsets)</span></p></td></tr><tr><td width="220"><p><span>Pieces to remove between intersections</span></p></td><td width="220"><p><strong>Interactive Vector Trim</strong><span> / </span><strong>Trim Objects</strong><span> (10.5 adds Drag Snipping)</span></p></td></tr><tr><td width="220"><p><span>Corners to round, or relief for a round cutter</span></p></td><td width="220"><p><strong>Create Fillets</strong><span>: </span><strong>Normal</strong><span>, </span><strong>Dog-Bone</strong><span> or </span><strong>T-Bone</strong></p></td></tr><tr><td width="220"><p><span>A few nodes to fix</span></p></td><td width="220"><p><strong>Node Editing Mode</strong><span> (move, insert, delete, smooth, convert spans)</span></p></td></tr><tr><td width="220"><p><span>Parts to repeat</span></p></td><td width="220"><p><strong>Array Copy</strong><span>, </span><strong>Circular Copy</strong><span>, </span><strong>Copy Along Vectors</strong></p></td></tr><tr><td width="220"><p><span>Bad geometry to find</span></p></td><td width="220"><p><strong>Vector Validator</strong><span>: zero-length spans, overlaps, intersections; </span><strong>V-Carving Mode</strong><span> for text</span></p></td></tr><tr><td width="220"><p><span>An outline around a group</span></p></td><td width="220"><p><strong>Vector Boundary</strong></p></td></tr><tr><td width="220"><p><span>Parts to lay out on sheets</span></p></td><td width="220"><p><strong>Nest Parts</strong><span> (see Nesting checks)</span></p></td></tr><tr><td width="220"><p><span>Batch badges or nameplates from a table</span></p></td><td width="220"><p><strong>Plate Production</strong><span>: template text variables like </span><code>!!name!!</code><span>, CSV/tab data, spacing, margins, auto plate count</span></p></td></tr></tbody></table>

## Layers

- Name layers by operation: CUT_OUT, POCKET, VCARVE, DRILL, LABEL. Toolpaths can then select by layer, and **Toolpath Templates** can be reused.
- Each layer has visibility, lock, colour and order controls.
- Lock a finished layer so it cannot be moved by accident.

## Nesting checks

Set these in **Nest Parts**:

<p><br/></p>

<table><tbody><tr><th width="220" cell-bg-color="grey"><p><strong>Setting</strong></p></th><th width="220" cell-bg-color="grey"><p><strong>Rule</strong></p></th></tr><tr><td width="220"><p><span>Tool diameter</span></p></td><td width="220"><p><span>equal to the cut-out bit</span></p></td></tr><tr><td width="220"><p><span>Clearance</span></p></td><td width="220"><p><span>extra space beyond the tool diameter</span></p></td></tr><tr><td width="220"><p><span>Border gap</span></p></td><td width="220"><p><span>keeps parts off the sheet edge and the clamps</span></p></td></tr><tr><td width="220"><p><span>Rotation and mirroring</span></p></td><td width="220"><p><span>allow only if grain, melamine pattern and cut direction permit</span></p></td></tr><tr><td width="220"><p><span>Parts inside parts</span></p></td><td width="220"><p><span>allowed</span></p></td></tr></tbody></table>

<p><br/></p>

Two-sided nesting is only for double-sided jobs.

<p><br/></p>

Nest after all part edits are finished. Re-nest whenever a part changes.

## Where the details are

- Full tool reference (every form option, with its manual URL), full playbook and the complete tutorial list: attachment `REF_02_Editing_Layers_Nesting.txt`.
- Step files: `Aspire_Tutorial_Steps.zip` (unzip, then `find . -name "<file>"`).

## Playbook

For Dwi Rafa's Aspire 10.514 workflow in millimetres on signage/fabrication jobs. Work on a copy of imported files until cleanup is verified. Tool/feed/depth values must come from Dwi's validated tool database and machine/material setup; no demo or assumed cutting parameters are given here.

### 1. Preflight a LitCAD/Fusion/SketchUp DXF or SVG before toolpaths

1. Import vectors, then isolate the imported artwork on a named layer. Hide/lock original/reference geometry before editing. See Layer Management.
2. Use Vector Selection Mode carefully: left-to-right selects fully enclosed objects; right-to-left also includes objects touched by the selection marquee. Avoid accidentally selecting nearby contours. Vector Selection Mode
3. Run Vector Validator on the selection first; inspect reported overlaps/intersections and zero-length spans. If no selection is active, it checks all visible vectors on the current side/sheet and visible layers. Vector Validator
4. For a crossing/overlap to remove, use Interactive Vector Trim; if the contours need systematic inside/outside clipping, use Trim Objects against a selected boundary. Group a multi-vector trim boundary first. Interactive Vector Trim · Trim Objects
5. For small open endpoints, select the appropriate closure strategy: Join Open Vectors for endpoints within tolerance; straight-line join for direct closure; smooth join when a curved closure is intended; moving-endpoint join when moving each endpoint to their midpoint is acceptable. Join Open Vectors
6. Re-run Validator and use Measure - Inspect for critical sizes, endpoint coordinates, and contour span counts. Save a cleaned copy before making toolpaths. Measure - Inspect

<p><br/></p>

**Decision points / failure modes:** open contours stop closed-profile operations; duplicate or overlapping vectors can create repeated cuts; an auto-trim/auto-join may alter the intended outline. Do not delete reported items blindly—confirm the intended contour and revalidate after each cleanup pass.

### 2. Weld and offset acrylic letters or 3D signage outlines

1. Keep the original text/vectors on a locked reference layer; work on a duplicate on a clearly named fabrication layer. Layer Management
2. Where overlapping closed shapes should become one outside outline, select and **Weld Vectors**. Welding retains internal character regions for text. Inspect counters/holes and confirm no unintended bridges. Weld Vectors
3. Where only shared area is required, use **Overlap Vectors**; where an area should be removed, use **Subtract Vectors**. In both, selection order matters and the last-selected vector is the overlap/subtract operand. Overlap Vectors · Subtract Vectors
4. Create an outward/inward outline using **Offset Vectors** and enter the design clearance/edge distance required for the job. For open vectors, confirm direction via the green start node before choosing left/right. Keep sharp corners only where desired. Offset Vectors
5. For inside slot corners that need cutter relief, use Create Fillets. Choose normal for a design radius, dog-bone for corner relief, or T-bone when a slot and tool are similar in width; the manual specifically cautions against dog-bones in that latter situation. Create Fillets
6. Run Vector Validator, then Measure - Inspect and preview the outline before calculating toolpaths.

<p><br/></p>

**Failure modes:** offsets around tight corners can create self-intersections/collapses; welding can change the number/shape of contours; fillet removal may replace original curves with straight lines. Inspect geometry at full zoom and retain the untouched layer.

### 3. Nest many letters or panels on a 1220 × 2440 mm sheet

1. Set the job/material to the actual usable sheet dimensions and datum/origin for the machine setup. The requested stock size is 1220 × 2440 mm; confirm purchased stock and hold-down allowances rather than assuming nominal stock is exact.
2. Select complete parts. Nest Parts treats overlapping/contained selected objects as a part; it supports open/closed vectors, text, or components, but does not nest components and other object types simultaneously. Nest Parts
3. Set **Tool Dia.** to the actual profile cutter diameter, then set **Clearance** and **Border Gap** to the job's required part spacing and edge margin. The manual combines tool diameter and clearance for minimum part-to-part spacing and combines clearance with border gap at the boundary.
4. Choose **Nest From** corner and **Nest Direction** based on grain, panel orientation, access, and the preferred cutting order. Enable rotation only when allowed; enable mirroring only if part handedness/cut direction does not matter. Use **Allow parts inside other parts** only where an internal waste area is valid.
5. If nesting into an offcut or irregular shape, select that outline last and enable **Last vector is nest boundary**; check that the boundary stays within the job area. Adjust per-part **Number of Copies** as needed and choose the active sheet.
6. Inspect every resulting sheet, edge distance, tabs/hold-down plan, and cutter clearance. Recheck the layout after any tool diameter, margin, spacing, or part-count change.

<p><br/></p>

**Failure modes:** mirroring a handed sign element; setting spacing smaller than real cutter/part needs; trusting nominal 1220 × 2440 dimensions without measuring stock; using an out-of-job boundary; mixing model components with vector parts.

### 4. Organise a multi-operation signage job with layers and sheets

1. Create purposeful layers for source/import, cleaned design, machining geometry, engraving, profiling, and references. Use descriptive names and distinct colors; lock layers that should not move. Layer Management
2. Move or copy objects to layers using the 2D-view context menu. Use layer visibility to declutter, double-click/select-all-on-layer to isolate a design group, and layer ordering when bitmap/component previews obscure vector work.
3. For multiple nested sheets, use the active sheet selector and review each sheet before applying toolpaths. In Plate Production, the software creates layers named by sheet when multiple sheets are required. Nest Parts · Plate Production
4. Before saving, verify which layers are visible/active and which source layers are locked; avoid calculating from duplicate reference vectors.

<p><br/></p>

**Failure modes:** empty layers imported from third-party CAD; duplicate vectors on visible layers; forgetting which sheet/layer is active; unintentionally editing source geometry.

### 5. Use Document Variables and calculation boxes for controlled parametric edits

1. Define named Document Variables via Edit > Document Variables, or create one from a calculation box's right-click menu. Use names beginning with a letter and containing letters, digits, and underscores. Document Variables
2. Insert a variable as `{VariableName}` in a supported calculation edit box. Use the box's right-click menu to insert an existing variable and reduce typing errors.
3. For job-derived dimensions, use documented expressions such as `W/2` for half the material width or `T` for material thickness; press `=` to evaluate. Conversion constants `I` and `M` are available when needed. Calculation Edit Boxes
4. Change one variable at a time; confirm the displayed dimension and inspect dependent geometry/toolpaths. Variables used by toolpath calculations cannot be deleted; avoid deleting while toolpath forms are open.

<p><br/></p>

**Failure modes:** inconsistent variable spelling; mixing imperial/metric notation; assuming a changed variable automatically validates the intended geometry or safe machining values. Treat variables as design parameters, not feeds/speeds prescriptions.

<p><br/></p>

<em>More in </em>*`REF_02_Editing_Layers_Nesting.txt`****.*

## Tutorials in this area, best evidence first (45)

- V12.5 · watched · 7:52 · **How to create fillets** → `V12.5__how-to-create-fillets.md` · 10.5: differs
- V12.5 · watched · 2:38 · **How to create vector boundaries around vectors** → `V12.5__create-vector-boundaries-around-vectors.md` · 10.5: same
- V12.5 · watched · 5:04 · **How to join vectors** → `V12.5__how-to-join-vectors.md` · 10.5: same
- V12.5 · watched · 11:14 · **How to node edit vectors** → `V12.5__how-to-node-edit-vectors.md` · 10.5: differs
- V12.5 · watched · 4:35 · **How to offset vectors** → `V12.5__how-to-offset-vectors.md` · 10.5: differs

<p><br/></p>

<em>More in </em>*`REF_02_Editing_Layers_Nesting.txt`****.*
