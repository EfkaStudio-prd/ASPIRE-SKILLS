---
name: Aspire
description: Use for any Vectric Aspire 10.5 job in mm on Dwi's TPM 1325 (vectors, 3D models, 2D/3D toolpaths, nesting, plates, gadgets, posts), with tutorial step files.
category: Design & Prototyping
---

Dwi's Vectric Aspire knowledge base (built 30 Nov 2026). Sources: the official tutorials (V10 and V10.5 playlists, all 142 V12.5 Aspire videos), the V10.0 manual, What's New pages from V10.5 to V12.5, the gadget library and a verified GitHub scan.

<p><br/></p>

Reply in Dwi's language (usually Indonesian). Write every Aspire label in English, exactly as it appears on screen, in **bold**.

## Dwi's setup (assume this unless he says otherwise)

**Software**

- **Aspire 10.514** (update 10.515 is available).
- Units are mm.

<p><br/></p>

**Machine: ISMATECH TPM 1325 router**

- Working area: about 1300 × 2500 mm (1325 class).
- Spindle: HQD GDZ-24-1 (Ø100 mm, 3.2 kW, 24 000 rpm, ER20 collets).

<p><br/></p>

**Controller and post-processor: not confirmed**

- Candidates only: NcStudio/Weihong, RichAuto DSP A11, Mach3.
- Never choose a post for him from a brand name or a `.pp` filename. Ask for:
    - the controller model, or a photo of its screen, or
    - a known-good file from the supplier.
- Then run the post test gate in **Aspire Gadgets, Posts and GitHub**.

<p><br/></p>

**Typical jobs:** signage and acrylic letters, ACP V-groove panels, MDF/melamine multiplek parts, HDPE jigs, nameplates, 3D relief panels, drag-knife cutting.

<p><br/></p>

**Other software:** ZCCAD/LitCAD, Blender, Fusion, FreeCAD, SketchUp (DXF, SVG and STL move between them and Aspire).

## How to answer an Aspire request

1. **Pin the version first.** Most current official tutorials are V12.5. Before giving steps, check whether the feature exists in 10.514 (**Aspire Version Map**). If it does not, say so plainly and give the 10.5 route.
2. **Find the source.**
    - Use the area sub-skill's tutorial list or **Aspire Tutorial Finder** to get the step file.
    - Every tutorial line gives the step-file name. The files are inside `Aspire_Tutorial_Steps.zip`, at `steps/<version>/<area>/<file>.md`; `INDEX.md` lists the full paths.
    - Unzip the archive in a sandbox, run `find . -name "<file>"`, and read the file for exact clicks and settings.
    - Exact form options are in the area's `REF_0X` attachment.
3. **Answer as a procedure.**
    - Number the steps in screen order: tab or menu → tool → field = value.
    - Follow with a short checklist, then the caveats.
4. **Units and numbers.**
    - Tutorial values are demo values, often in inches. Convert them to mm (1 in = 25.4 mm) and label them as examples.
    - Feeds, speeds, pass depths and stepovers for real cuts come from Dwi's Tool Database or router-bit catalog plus a test cut. Never take them from a tutorial.
5. **State the evidence.** Say where each step came from: a watched video, a transcript, the video description/bookmarks only, or the manual.
    - Steps from a description only are an outline. Tell Dwi to confirm them on screen.
6. **Facts before questions.** Check the step files, references and catalog first. Ask Dwi only for what he alone knows: stock, bit, controller, hold-down, quantity.

## Core job workflow in 10.5

1. **Job Setup** (new file).
    - Choose **Single Sided**, **Double Sided** or **Rotary**.
    - Job size X, Y and Z in mm must equal the real stock.
    - Z zero is on the material surface or the machine bed. It must match how the operator zeroes Z.
    - The XY datum is the corner or centre that the machine uses as X0/Y0.
    - Set the model resolution before doing 3D work.
2. **Bring in or draw the geometry.**
    - **Import Vectors** for DXF, SVG, EPS/AI and PDF files from ZCCAD/LitCAD, Fusion and other tools.
    - **Import Bitmap** then **Trace Bitmap** for logos.
    - **Create Text**, **Auto Layout Text** and **Text On A Curve** for text.
    - The drawing tools.
    - Put geometry on named layers.
3. **Clean the vectors before any toolpath.**
    - **Vector Validator** finds overlaps, intersections and zero-length spans. Use **V-Carving Mode** for V-carve text.
    - Close gaps with the **Join** / **Close** tools.
    - Faceted DXF (thousands of nodes, polygon holes): run **DXF Clean** on the file before **Import Vectors** (Fabrication Design Package, sub-skill DXF Clean). **Fit Curves To Vectors** is for vectors already in a job.
    - Use **Weld** / **Subtract** / **Overlap** to combine shapes, and **Node Editing** for spot fixes.
    - Pocket, V-Carve, Prism and inside/outside Profile all need closed vectors.
4. **Organise the layout.**
    - Keep one layer per operation: cut-out, pocket, V-carve, drill.
    - Use alignment, **Array Copy** and **Circular Copy**.
    - Use **Nest Parts** and **Plate Production** for sheet parts.
5. **Build the 3D model, if the job has one** (Modeling tab).
    - Organise the model as components in the **Component Tree**.
    - Build with **Create Shape**, **Extrude and Weave** or **Two Rail Sweep**, or import STL/OBJ.
    - Refine with **Sculpting**, **Smooth Components**, **Slice Model** and **Baking Components**.
6. **Material Setup** (top of the Toolpaths tab).
    - **Thickness** and **Side Z-Zero**.
    - **Model Position in Material**: gap above and gap below.
    - **Rapid Z Gaps above Material**: **Clearance (Z1)** and **Plunge (Z2)**.
    - **Home / Start Position**.
7. **Tools.** Take every cutter from the **Tool Database** with Dwi's real values:
    - diameter or angle
    - pass depth and stepover
    - spindle speed, feed rate and plunge rate
    - tool number
8. **Toolpaths.**
    - Choose the operation by the result you want (table below).
    - Give each toolpath a clear name, such as `T1_6mm_OUT_cutout`.
    - Add **Tabs**, **Ramps** or **Leads** to cut-outs.
9. **Preview.**
    - Run **Preview Toolpaths** on a reset material block.
    - Look for missed areas, gouges, V-carves that are too deep, tab positions and the cut order.
    - Read the time in the **Toolpaths Summary**. Calibrate its **Scale Factor** from real run times.
10. **Save Toolpaths** with the correct post-processor.
    - On a manual tool-change machine, save one file per tool.
    - Several tools can share one file only with an ATC post and unique tool numbers.
    - Then open the file and check the extension, units, tool call, Z zero and safe Z.
11. **Shop gate before cutting.** A human checks:
    - an air cut, or one pass above the stock
    - Z zero is correct
    - hold-down (vacuum or clamps)
    - spindle direction and speed
    - the first part, inspected before the rest are cut  
      No untested post or file runs unattended.

## Choose the operation by the result

<table><tbody><tr><th width="220" cell-bg-color="grey"><p><strong>Result wanted</strong></p></th><th width="220" cell-bg-color="grey"><p><strong>10.5 operation</strong></p></th><th width="220" cell-bg-color="grey"><p><strong>Key settings and watch-outs</strong></p></th></tr><tr><td width="220"><p><span>Cut parts out of a sheet</span></p></td><td width="220"><p><strong>2D Profile</strong><span>, Outside (Inside for holes)</span></p></td><td width="220"><p><span>Depth just past the thickness; </span><strong>Tabs</strong><span>, </span><strong>Ramps</strong><span>, </span><strong>Leads</strong><span>, </span><strong>Do Separate Last Pass</strong><span>; inner contours first.</span></p></td></tr><tr><td width="220"><p><span>Flat-bottom recess or area clearing</span></p></td><td width="220"><p><strong>Pocket</strong><span> (</span><strong>Offset</strong><span> or </span><strong>Raster</strong><span>)</span></p></td><td width="220"><p><strong>Use Larger Area Clearance Tool</strong><span>. Add a </span><strong>Profile Pass</strong><span> with a </span><strong>Pocket Allowance</strong><span>.</span></p></td></tr><tr><td width="220"><p><span>Sharp-cornered carved text or logo</span></p></td><td width="220"><p><strong>V-Carve</strong></p></td><td width="220"><p><span>Set </span><strong>Flat Depth</strong><span> and clearance tools for wide areas. Run </span><strong>Vector Validator</strong><span> in </span><strong>V-Carving Mode</strong><span> first.</span></p></td></tr><tr><td width="220"><p><span>Raised bevelled letters</span></p></td><td width="220"><p><strong>Prism</strong></p></td><td width="220"><p><span>Select vectors and tool, then </span><strong>Set Depth for Full Prism</strong><span>.</span></p></td></tr><tr><td width="220"><p><span>Holes on centres</span></p></td><td width="220"><p><strong>Drilling</strong></p></td><td width="220"><p><strong>Use Peck Drilling</strong><span>. Dwell needs post support.</span></p></td></tr><tr><td width="220"><p><span>Variable-depth decorative grooves</span></p></td><td width="220"><p><strong>Fluting</strong></p></td><td width="220"><p><span>The start node and ramp type set the shape.</span></p></td></tr><tr><td width="220"><p><span>A profile swept along a rail (moulding)</span></p></td><td width="220"><p><strong>Moulding</strong></p></td><td width="220"><p><span>Needs a rail plus an open cross-section. Finish with a ball-nose.</span></p></td></tr><tr><td width="220"><p><span>Bevelled edges</span></p></td><td width="220"><p><strong>Chamfer</strong><span> (V10.5)</span></p></td><td width="220"><p><span>The V-bit angle sets the chamfer.</span></p></td></tr><tr><td width="220"><p><span>Threads</span></p></td><td width="220"><p><strong>Thread Milling</strong><span> (new in V10.5)</span></p></td><td width="220"><p><span>Needs a thread mill in the </span><strong>Tool Database</strong><span>. Test in scrap first.</span></p></td></tr><tr><td width="220"><p><span>Inlays</span></p></td><td width="220"><p><strong>Inlay Toolpath</strong><span> (radius-compensated, V10)</span></p></td><td width="220"><p><span>Use the same finishing tool for the male and female parts. </span><strong>VCarve Inlay</strong><span> is V12 only.</span></p></td></tr><tr><td width="220"><p><span>Photo engraving</span></p></td><td width="220"><p><strong>Photo V-Carve</strong></p></td><td width="220"><p><strong>Line Spacing</strong><span> %, </span><strong>Raster</strong><span> or </span><strong>Hatch</strong><span>.</span></p></td></tr><tr><td width="220"><p><span>Drag-knife cutting (vinyl, thin plastics)</span></p></td><td width="220"><p><strong>Drag Knife Toolpath</strong><span> gadget</span></p></td><td width="220"><p><strong>Blade Offset</strong><span>, </span><strong>Tolerance angle</strong><span>, </span><strong>Swivel Depth</strong><span>. Spindle OFF.</span></p></td></tr><tr><td width="220"><p><span>3D relief</span></p></td><td width="220"><p><strong>3D Roughing</strong><span>, then </span><strong>3D Finishing</strong></p></td><td width="220"><p><span>Roughing allowance; ball-nose finish. Rest machining is V11+.</span></p></td></tr><tr><td width="220"><p><span>Part machined from both sides</span></p></td><td width="220"><p><strong>Job Setup</strong><span>, </span><strong>Double Sided</strong></p></td><td width="220"><p><span>Same XY datum on both sides, flip direction, registration pins or edges.</span></p></td></tr><tr><td width="220"><p><span>Cylinder, column or wrapped design</span></p></td><td width="220"><p><strong>Job Setup</strong><span>, </span><strong>Rotary</strong><span> (wrapped)</span></p></td><td width="220"><p><span>Needs rotary </span><strong>Material Setup</strong><span> and a post with wrapping support.</span></p></td></tr><tr><td width="220"><p><span>ACP V-groove fold lines</span></p></td><td width="220"><p><strong>2D Profile</strong><span>, On the vector, with a V-bit</span></p></td><td width="220"><p><span>See </span><strong>Aspire Dwi Job Recipes</strong><span>. Depth must leave the outer skin. Test strip first.</span></p></td></tr></tbody></table>

## Version rule

Dwi has 10.514.

- **Added in V10.5, so he has them:** Thread Milling, Chamfer, Drag Snipping, Polyline Bezier, Copy Models to Other Side, multi-tool pocketing, Tab Auto Placement, Merged Toolpath with templates, Job Templates.
- **Not in 10.514:** everything from V11 to V12.5, plus the AMM add-on (V12.508+). Examples: multiple sheets, 3D Rest Machining, Keep-Out Zones, VCarve Inlay, Sketch Carving, 3D node editing, layer filtering, sheet-specific toolpaths.

<p><br/></p>

For any V11+ feature, check **Aspire Version Map** and give the 10.5 route. When following a V12.5 step file, swap each newer step for its 10.5 path.

## Shop rules that always apply

- Posts, gadgets and GitHub code are untrusted until tested on a job copy and an air cut. Never edit a stock post: copy it under a new `POST_NAME`.
- Drag knife: spindle OFF. Router bits: spindle ON with the correct direction and speed.
- Small parts need tabs or an onion-skin last pass. Check hold-down before the last pass.
- Never present a tutorial feed, speed or depth as a TPM 1325 setting.

## Attachments

- **`Aspire_Tutorial_Steps.zip`**: `INDEX.md` lists every tutorial with its version, area, evidence and full path. The archive also has:
    - `steps/`: one step-by-step file per tutorial
    - `reference/`: full tool references, version map, gadgets/posts/GitHub, V10 manual table of contents, sources
    - `playbooks/`
    - `breakdown/`: task and shard breakdowns
    - `data/`: catalog and official lists
- **`Aspire_Tutorial_Catalog.xlsx`**: filterable catalog. Sheets: Tutorials, Coverage, V12.5 Master, Version Map, Whats New, Gadgets, GitHub, Watched, Gaps.
- **`aspire_catalog.jsonl`**: the same catalog, one JSON object per line.
- **`REF_01`**<strong> … </strong>**`REF_08`**<strong> </strong>**`.txt`**<strong> files</strong>: one per area, plus the version map, gadgets/GitHub and the finder/index. Each holds the full tool reference (with manual URLs), playbook and tutorial list for its area.
- **`SOURCES.txt`**: provenance and copyright notes.
- **`DEG_Generator_R1_1.zip`**: dot/line art generator, gadget R0, coupon, PhotoVCarve guides.

## Sub-skills: load the one that fits the job

<table><tbody><tr><th width="220" cell-bg-color="grey"><p><strong>Sub-skill</strong></p></th><th width="220" cell-bg-color="grey"><p><strong>Covers</strong></p></th></tr><tr><td width="220"><p><strong>Aspire Drawing and Job Setup</strong></p></td><td width="220"><p><span>interface, Job Setup, import, drawing, text, bitmap tracing</span></p></td></tr><tr><td width="220"><p><strong>Aspire Editing, Layers and Nesting</strong></p></td><td width="220"><p><span>node edit, trim, join, weld, offset, fillets, layers, </span><strong>Vector Validator</strong><span>, </span><strong>Nest Parts</strong><span>, </span><strong>Plate Production</strong></p></td></tr><tr><td width="220"><p><strong>Aspire 2D and 2.5D Toolpaths</strong></p></td><td width="220"><p><span>Material Setup, Tool Database, every 2D/2.5D toolpath, templates, time, saving</span></p></td></tr><tr><td width="220"><p><strong>Aspire 3D Modeling</strong></p></td><td width="220"><p><span>Component Tree, Create Shape, Extrude and Weave, Two Rail Sweep, sculpting, imports, slicing</span></p></td></tr><tr><td width="220"><p><strong>Aspire 3D, Two-Sided and Rotary Machining</strong></p></td><td width="220"><p><span>3D rough/finish, tiling, double-sided, rotary, unwrapping, AMM</span></p></td></tr><tr><td width="220"><p><strong>Aspire Version Map</strong></p></td><td width="220"><p><span>each feature in 10.5 versus V11–V12.5, with a 10.5 workaround</span></p></td></tr><tr><td width="220"><p><strong>Aspire Gadgets, Posts and GitHub</strong></p></td><td width="220"><p><span>gadgets, post test gate, verified GitHub repos</span></p></td></tr><tr><td width="220"><p><strong>Aspire Dwi Job Recipes</strong></p></td><td width="220"><p><span>step-by-step recipes for his recurring jobs</span></p></td></tr><tr><td width="220"><p><strong>Aspire Stipple, Halftone and Line Engraving</strong></p></td><td width="220"><p><span>stipple, halftone, line and op-art V-carving, DEG generator, coupon</span></p></td></tr><tr><td width="220"><p><strong>Aspire Tutorial Finder</strong></p></td><td width="220"><p><span>feature or toolpath → best tutorials and step files; coverage statistics</span></p></td></tr></tbody></table>

## Coverage of this build

236 tutorials: 18 watched (2 partly), 67 from transcript, 151 from description only. Official V12.5 Aspire videos covered: **142/142**. Per-version table and gaps: **Aspire Tutorial Finder** and the Gaps sheet.
