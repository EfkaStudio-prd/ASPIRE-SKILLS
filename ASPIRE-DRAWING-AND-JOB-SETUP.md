---
name: Aspire Drawing and Job Setup
description: Aspire 10.5 interface, Job Setup (single, double, rotary), import, drawing, text and bitmap tracing tools, with the full tool reference and the tutorial list for this area.
---

Use this to start a job and get clean geometry into Aspire 10.514. The options for each form are in the attachment named under "Where the details are". Per-tutorial clicks are in the step files.

## Decide first

**Job type**

<p><br/></p>

<table><tbody><tr><th width="220" cell-bg-color="grey"><p><strong>Type</strong></p></th><th width="220" cell-bg-color="grey"><p><strong>Use it for</strong></p></th></tr><tr><td width="220"><p><strong>Single Sided</strong></p></td><td width="220"><p><span>flat signs, panels, letters</span></p></td></tr><tr><td width="220"><p><strong>Double Sided</strong></p></td><td width="220"><p><span>only when both faces are machined; needs registration</span></p></td></tr><tr><td width="220"><p><strong>Rotary</strong></p></td><td width="220"><p><span>only with a rotary axis and a post that supports wrapping</span></p></td></tr></tbody></table>

<p><br/></p>

**Job size, Z zero and datum**

- Job size = the real stock in mm.
- Z zero must match the operator's habit:
    - Material surface is usual for signs.
    - Machine bed works when stock thickness varies and parts must cut through every time.
- XY datum = the corner the TPM 1325 uses as X0/Y0. Confirm it on the controller.
- If the job will be resized later, check **Design Scaling** first: it controls whether existing drawings resize with the job.

## Bring geometry in

**DXF from ZCCAD/LitCAD, Fusion, FreeCAD or SketchUp**

- Bring it in with **Import Vectors**. The formats listed are DXF, EPS, AI, PDF, SKP and SVG.
- Measure one known dimension to confirm units and scale.
- Then join, validate and smooth (see **Aspire Editing, Layers and Nesting**).

<p><br/></p>

**Logos**

1. **Import Bitmap**.
2. **Trace Bitmap**: set the colours, noise and corner fill. 10.5 adds a colour pick.
3. Hide or delete the bitmap.
4. Clean the traced vectors.

<p><br/></p>

**Text**

- **Create Text** for fonts.
- **Auto Layout Text** to fit text in a box.
- **Text On A Curve** for arcs.
- **Convert text to Curves** before editing nodes.
- Weld overlapping script letters before V-carving.

<p><br/></p>

**Drawing tools**

- Rectangle (corner radius in 10.5), circle, ellipse, polygon, star, arc, polyline (Bezier spans in 10.5), curve.
- Use snapping and guides for exact positions.
- Use **Set Size**, **Move Selection** and the alignment tools for exact layout.

## Common mistakes

- **Imported DXF made of many tiny segments.** Clean the file with **DXF Clean** before import (main Aspire skill, core workflow step 3) and check one hole and one curve in **Node Editing** after import, or run **Fit Curves To Vectors** inside the job. Otherwise V-carve and profile toolpaths will be slow and rough.
- **Open vectors where a closed shape is needed.** **Vector Validator** finds them; the join tools close them.
- **Job size or datum differs from the machine setup.** The file then cuts in the wrong place. Check both before saving toolpaths.

## Where the details are

- Full tool reference (every form option, with its manual URL), full playbook and the complete tutorial list: attachment `REF_01_Drawing_Job_Setup.txt`.
- Step files: `Aspire_Tutorial_Steps.zip` (unzip, then `find . -name "<file>"`).

## Playbook

Scope is vector drawing and object transforms. V10.5 drawing introduction and selected V10 manual pages were read; other procedures are marked as follow-up where evidence is missing. Never transfer tutorial feeds, speeds, cutter sizes or depths directly to the TPM 1325.

### 1. Set up a metric single-sided sign blank

1. Start **File > New**, choose a **Single Sided** job and enter measured stock width (X), height (Y), thickness (Z) in mm; select mm. The single-sided manual defines Z-zero as material surface or machine bed and XY datum as corner/center corresponding to machine X0/Y0.
2. Choose the machine-verified datum and Z-zero convention. Do not copy the Open Sign video’s center-to-lower-left datum switch without checking the ISMATECH/controller work origin.
3. The Open Sign V10 example is 15 × 10 × 0.5 in (381 × 254 × 12.7 mm converted); it is a historical example, not a job recommendation.
4. Confirm stock/job sizes and orientation before drawing/import. **Sources:** Open Sign step, [Single Sided Job Setup](https://docs.vectric.com/docs/V10.0/Aspire/ENU/Help/form/Job%20Setup%20Single).

### 2. Prepare imported DXF/EPS/AI/PDF outlines

1. Use **File > Import Vectors**. V10 manual confirms 2D DXF, EPS, AI and PDF and says source size/scale is retained. SVG support is not verified in the pages read; do not assume it.
2. If the vectors are offscreen, use **Zoom Active View to Drawing Limits** (shown in Open Sign transcript). Inspect scale and position against known dimensions.
3. Use **Set Size** with an explicit anchor and **Link XY** to preserve proportions. Check loops/open vectors and unsupported geometry before toolpathing; the import troubleshooting tutorial is cataloged but not transcript-processed.
4. Confirm fit to measured stock; do not scale to material by eye when a critical fit is required. **Sources:** [Import Vectors manual](https://docs.vectric.com/docs/V10.0/Aspire/ENU/Help/form/import-vectors), [Set Size manual](https://docs.vectric.com/docs/V10.0/Aspire/ENU/Help/form/Set%20Size).

### 3. Lay out nameplate/sign text

1. Set job units to mm first; **Create Text** uses the units of the job. Click in the 2D view to set anchor, enter text, then tune font/style.
2. If a defined boundary is selected, **Auto Layout Text** sizes text into the vector bounds; choose left/center/right alignment and a margin preset. For curved text select a single line plus a curve and use **Text On A Curve**; check direction/start node and offset.
3. Use **Set Size** and **Alignment Tools** for measured dimensions/positioning, verify against the stock, and retain an editable text copy before **Convert Text to Curves** (conversion loses text editability).
4. Convert only when vector editing is needed; the manual says text can often be machined without conversion. **Sources:** [Create Text](https://docs.vectric.com/docs/V10.0/Aspire/ENU/Help/form/Create%20Text), [Auto Layout Text](https://docs.vectric.com/docs/V10.0/Aspire/ENU/Help/form/Auto%20Layout%20Text), [Text On A Curve](https://docs.vectric.com/docs/V10.0/Aspire/ENU/Help/form/Text%20On%20A%20Curve), [Convert text to Curves](https://docs.vectric.com/docs/V10.0/Aspire/ENU/Help/form/Convert%20Text%20To%20Curves).

### 4. Trace a client logo bitmap

1. **Import Bitmap** supports BMP/JPG/TIF/GIF/PNG per V10 manual. Select the image and open **Fit Vectors to Bitmap**.
2. Trace only the needed rectangle where possible. For black/white art adjust threshold; for color art reduce/merge colors. Tune Corner Fit and Noise Filter, use **Preview**, then **Apply** only after the outline looks suitable.
3. Inspect traced vectors for specks, duplicate boundaries and poor nodes before relying on them for fabrication. V10 RSS describes rotate/crop/trace/node editing for the Image to Vector Logo tutorial, but its transcript was not processed in this run.
4. Follow-on exact node-cleanup steps are not included until the manual pages/tutorial are processed. **Sources:** [Import Bitmap manual](https://docs.vectric.com/docs/V10.0/Aspire/ENU/Help/form/import-bitmap), [Trace Bitmap manual](https://docs.vectric.com/docs/V10.0/Aspire/ENU/Help/form/Trace%20Bitmap).

### 5. Size and align multiple components precisely

1. Select the object(s); in **Set Size**, choose the anchor point, enter the target dimension in mm and keep **Link XY** on unless distortion is intentional.
2. For alignment to material, use **Center in Material** (F9), X-only or Y-only as appropriate. For selection alignment, select the movable objects first and Shift-select the reference last.
3. Use **F4 Snap Options** for job center/corners, grid, guide, geometry and smart snapping; adjust radius if dense vectors cause unwanted snap targets.
4. Recheck the resulting bounding dimensions and spacing in mm. **Sources:** [Set Size](https://docs.vectric.com/docs/V10.0/Aspire/ENU/Help/form/Set%20Size), [Alignment Tools](https://docs.vectric.com/docs/V10.0/Aspire/ENU/Help/form/Alignment%20Tools), [Snapping Options](https://docs.vectric.com/docs/V10.0/Aspire/ENU/Help/form/snapping-options-dialog), V10.5 drawing introduction.

### Wave 2 V12.5 tutorial crosswalk

V12.5 Sanity descriptions/bookmarks and matching manuals have now been used for 31 steps in `steps/V125__*.md`. Practical links: simple sign, 3D sign, bitmap-traced sign with clearance, DXF import/profile, V-carved sign, and relief model.

<p><br/></p>

**Version checks for 10.514:** direct 3D-view vector transforms and V12 Create Smooth Shape/Sketch Carving are not available in the 10.5 baseline; use 2D transform forms and the supported 10.5 modeling/toolpath strategies. Sheet creation in the DXF lesson relies on post-V10.5 multiple-sheet support, so isolate parts in separate 10.514 jobs instead. The freehand lesson’s manual URL returned 404; use Draw Curve/Polyline as a non-identical workaround. Laser lessons require optional hardware/module settings specific to the user’s laser; no power/speed is inferred for the TPM router.

## Tutorials in this area, best evidence first (47)

- V12.5 · watched · 28:29 · **How to import and export 3D data** → `V12.5__how-to-import-and-export-3d-data.md` · 10.5: differs
- V12.5 · watched · 24:26 · **How to use layers** → `V12.5__how-to-use-layers.md` · 10.5: differs
- V10.5 · transcript · **Introduction to Drawing** → `V10.5__introduction-to-drawing.md` · 10.5: same
- V10 · transcript · **Avalon Nameplate** → `V10__avalon-nameplate.md` · 10.5: differs
- V10 · transcript · **Bulls Head** → `V10__bulls-head.md` · 10.5: likely same
- V10 · transcript · **Child's Name Plaque** → `V10__childs-name-plaque.md` · 10.5: likely same
- V10 · transcript · **Image to Vector Logo** → `V10__image-to-vector-logo.md` · 10.5: likely same
- V10 · transcript · **Import Flower Model** → `V10__import-flower-model.md` · 10.5: likely same
- V10 · transcript · **Importing 3D Toolpaths** → `V10__importing-3d-toolpaths.md` · 10.5: likely same
- V10 · transcript · **Introduction To Drawing Vectors** → `V10__introduction-to-drawing-vectors.md` · 10.5: likely same
- V10 · transcript · **Lily Leaf Molding** → `V10__lily-leaf-molding.md` · 10.5: likely same
- V10 · transcript · **Open Sign** → `V10__open-sign.md` · 10.5: likely same
- V10 · transcript · **Rocket Nameplate** → `V10__rocket-nameplate.md` · 10.5: likely same
- V10 · transcript · **US Buckle** → `V10__us-buckle.md` · 10.5: likely same
- V10 · transcript · **Wing Rib** → `V10__wing-rib.md` · 10.5: likely same
- V10 · transcript · **Working With Imported Vectors Guide** → `V10__working-with-imported-vectors-guide.md` · 10.5: likely same
- V12.5 · description · 21:02 · **How to add a clearance tool to your v-carving in Vectric VCarve & Aspire** → `V12.5__how-to-add-a-clearance-tool-to-your-v-carving.md` · 10.5: same
- V12.5 · description · 8:22 · **How to add dimensions to your drawings** → `V12.5__add-dimensions-to-your-drawings.md` · 10.5: same
- V12.5 · description · 2:03 · **How to convert text to curves** → `V12.5__how-to-convert-text-to-curves.md` · 10.5: same
- V12.5 · description · 36:26 · **How to create a relief model in Vectric Aspire** → `V12.5__how-to-create-a-relief-model.md` · 10.5: unknown
- V12.5 · description · 21:32 · **How to create a simple sign in Vectric software** → `V12.5__how-to-create-a-simple-sign.md` · 10.5: same
- V12.5 · description · 23:42 · **How to create a v-carved sign in Vectric software** → `V12.5__how-to-create-a-v-carved-sign.md` · 10.5: same
- V12.5 · description · 7:52 · **How to create text** → `V12.5__how-to-create-text.md` · 10.5: same

<p><br/></p>

<em>More in </em>*`REF_01_Drawing_Job_Setup.txt`****.*
