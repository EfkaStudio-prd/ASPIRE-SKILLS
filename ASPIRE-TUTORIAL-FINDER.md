---
name: Aspire Tutorial Finder
description: Find the best Aspire tutorial and step file for any tool, toolpath or task, with version, evidence level and coverage statistics of the 30 Nov 2026 build.
---

Each line reads: version · evidence · duration (when known) · **title** → step-file name inside `Aspire_Tutorial_Steps.zip` · 10.5 status. To open a file, unzip the archive and run `find . -name "<file>"`; full paths are in `INDEX.md`. "likely same" means a V10.0 tutorial whose tools are still in 10.5; check the V10.5 additions in the Version Map.

<p><br/></p>

**Evidence, strongest first**

<p><br/></p>

<table><tbody><tr><th width="220" cell-bg-color="grey"><p><strong>Level</strong></p></th><th width="220" cell-bg-color="grey"><p><strong>What it means</strong></p></th></tr><tr><td width="220"><p><span>watched</span></p></td><td width="220"><p><span>the full video was analysed (audio and screen)</span></p></td></tr><tr><td width="220"><p><span>transcript</span></p></td><td width="220"><p><span>built from the spoken transcript</span></p></td></tr><tr><td width="220"><p><span>description</span></p></td><td width="220"><p><span>built from the official description and chapter bookmarks only</span></p></td></tr></tbody></table>

<p><br/></p>

**Which tutorial to prefer**

- Prefer the strongest evidence.
- For 10.5 questions, prefer V10/V10.5 tutorials, or a V12.5 tutorial whose 10.5 status is `same`.
- When nothing below fits:
    - search `INDEX.md` in the ZIP, or
    - filter the Tutorials sheet of `Aspire_Tutorial_Catalog.xlsx`.

## Coverage

<table><tbody><tr><th width="220" cell-bg-color="grey"><p><strong>Version</strong></p></th><th width="220" cell-bg-color="grey"><p><strong>Watched</strong></p></th><th width="220" cell-bg-color="grey"><p><strong>Transcript</strong></p></th><th width="220" cell-bg-color="grey"><p><strong>Description</strong></p></th><th width="220" cell-bg-color="grey"><p><strong>Unavailable</strong></p></th><th width="220" cell-bg-color="grey"><p><strong>Total</strong></p></th></tr><tr><td width="220"><p><span>V12.5</span></p></td><td width="220"><p><span>18</span></p></td><td width="220"><p><span>3</span></p></td><td width="220"><p><span>123</span></p></td><td width="220"><p><span>0</span></p></td><td width="220"><p><span>144</span></p></td></tr><tr><td width="220"><p><span>V10.5</span></p></td><td width="220"><p><span>0</span></p></td><td width="220"><p><span>6</span></p></td><td width="220"><p><span>3</span></p></td><td width="220"><p><span>0</span></p></td><td width="220"><p><span>9</span></p></td></tr><tr><td width="220"><p><span>V10</span></p></td><td width="220"><p><span>0</span></p></td><td width="220"><p><span>58</span></p></td><td width="220"><p><span>25</span></p></td><td width="220"><p><span>0</span></p></td><td width="220"><p><span>83</span></p></td></tr><tr><td width="220"><p><span>All</span></p></td><td width="220"><p><span>18</span></p></td><td width="220"><p><span>67</span></p></td><td width="220"><p><span>151</span></p></td><td width="220"><p><span>0</span></p></td><td width="220"><p><span>236</span></p></td></tr></tbody></table>

- Official V12.5 Aspire videos covered: **142/142**.
- Watched in full or in part (audio + screen): **18** official V12.5 videos; two of them only partly (the two-sided project copy breaks after about 2:23, the import/export 3D copy after about 5:33).
- V10/V10.5 tutorials come from Vectric's V10 and V10.5 YouTube playlists. The local V10.0 Tutorial Browser list (101 categories / 86 tailored-learning items) is not published online; send its Index.html to reconcile item by item.
- Some V10 transcripts were rate-limited or unavailable. Those step files are built from the description, bookmarks and V10.0 manual and are marked "description".
- Dwi's controller and post-processor are not confirmed; every output step ends at the post test gate.

## Best tutorial per feature (top 5 per feature and the full index: `REF_08_Tutorial_Finder_and_Index.txt`)

- **Job Setup (single, double, rotary)** (39): Interface Guide · V10 · transcript → `V10__interface-guide.md`
- **Interface, views and navigation** (50): Interface Guide · V10 · transcript → `V10__interface-guide.md`
- **Import vectors (DXF, SVG, PDF)** (24): How to import vectors and create profile toolpaths in Vectric software · V12.5 · description → `V12.5__import-vectors-and-create-profile-toolpaths.md`
- **Bitmap tracing** (24): How to trace a bitmap · V12.5 · description → `V12.5__how-to-trace-a-bitmap.md`
- **Text tools** (39): Introduction to Rotary Wrapped Text · V10 · transcript → `V10__introduction-to-rotary-wrapped-text.md`
- **Drawing shapes and polylines** (63): Introduction to Drawing · V10.5 · transcript → `V10.5__introduction-to-drawing.md`
- **Node editing** (16): How to node edit vectors · V12.5 · watched → `V12.5__how-to-node-edit-vectors.md`
- **Trim and snipping** (6): How to trim vectors · V12.5 · watched → `V12.5__how-to-trim-vectors.md`
- **Join vectors** (6): How to join vectors · V12.5 · watched → `V12.5__how-to-join-vectors.md`
- **Fillets** (3): How to create fillets · V12.5 · watched → `V12.5__how-to-create-fillets.md`
- **Offset vectors** (20): How to Offset Components · V12.5 · description → `V12.5__how-to-offset-components.md`
- **Weld, subtract, overlap** (14): How to weld, subtract and overlap vectors · V12.5 · watched → `V12.5__weld-subtract-and-overlap-vectors.md`
- **Vector boundary** (24): How to Create a Vector Boundary Around Your Components · V12.5 · description → `V12.5__how-to-create-a-vector-boundary-around-your-components.md`
- **Align, array, copy and transform** (50): How to distort objects · V12.5 · description → `V12.5__how-to-distort-objects.md`
- **Layers** (22): Layer Guide · V10 · transcript → `V10__layer-guide.md`
- **Vector Validator and cleanup** (10): How to use the vector validator · V12.5 · description → `V12.5__how-to-use-the-vector-validator.md`
- **Nesting** (8): How to nest cabinets for production · V12.5 · description → `V12.5__how-to-nest-cabinets-for-production.md`
- **Plate Production (batch plates/badges)** (12): Vectric V10.5 Tutorials | Working with Job Templates · V10.5 · transcript → `V10.5__working-with-job-templates.md`
- **Dimensions, measure, guides and snapping** (45): Interface Guide · V10 · transcript → `V10__interface-guide.md`
- **Material Setup** (52): How to set-up your material · V12.5 · description → `V12.5__how-to-set-up-your-material.md`
- **Tool Database** (36): Tool Database Guide · V10 · transcript → `V10__tool-database-guide.md`
- **2D Profile (cut-outs)** (57): How to import vectors and create profile toolpaths in Vectric software · V12.5 · description → `V12.5__import-vectors-and-create-profile-toolpaths.md`
- **Pocket** (25): Vectric V10.5 Tutorials | Pocket Toolpath Guide 2D Toolpaths · V10.5 · transcript → `V10.5__pocket-toolpath-guide-2d-toolpaths.md`
- **Drilling** (9): How to use the drilling toolpath · V12.5 · description → `V12.5__how-to-use-the-drilling-toolpath.md`
- **V-Carve** (23): PhotoVCarve Strategy · V10 · transcript → `V10__photovcarve-strategies.md`
- **Prism** (1): How to use the prism toolpath · V12.5 · watched → `V12.5__how-to-use-the-prism-toolpath.md`
- **Fluting** (5): Fluting Toolpath Guide · V10 · transcript → `V10__fluting-toolpath-guide.md`
- **Moulding toolpath** (4): How to use the moulding toolpath · V12.5 · description → `V12.5__how-to-use-the-moulding-toolpath.md`
- **Inlay** (3): Auto Inlay Toolpath Guide · V10 · transcript → `V10__auto-inlay-toolpath-guide.md`
- **Chamfer** (4): How to use the chamfer toolpath · V12.5 · description → `V12.5__how-to-use-the-chamfer-toolpath.md`
- **Thread milling** (2): Vectric V10.5 Tutorials | Thread Milling Toolpath Guide 2D Toolpaths · V10.5 · transcript → `V10.5__thread-milling-toolpath-guide.md`
- **Texture toolpath and vector textures** (14): Vector Textures · V10 · transcript → `V10__vector-textures-2d-toolpaths.md`
- **Photo V-Carve** (3): PhotoVCarve Strategy · V10 · transcript → `V10__photovcarve-strategies.md`
- **Quick engraving** (6): How to use the laser sketch engraving toolpath · V12.5 · description → `V12.5__how-to-use-the-laser-sketch-engraving-toolpath.md`
- **Laser** (6): How to create a Hybrid CNC and Laser Project with Vectric's Laser Modu · V12.5 · description → `V12.5__how-to-create-a-hybrid-cnc-and-laser-project-with-vectric-s-laser-module.md`
- **Tabs, ramps and leads** (37): 3 Legged Table · V10 · description → `V10__3-legged-table___0yS5-HDiUo.md`
- **Toolpath templates and merging** (13): Vectric V10.5 Tutorials | Working with Job Templates · V10.5 · transcript → `V10.5__working-with-job-templates.md`
- **Edit, duplicate, recalculate toolpaths** (12): How to Edit, Duplicate, Delete and Recalculate Toolpaths · V12.5 · watched → `V12.5__how-to-edit-duplicate-delete-and-recalculate-toolpaths.md`
- **Preview and simulation** (35): How to Preview Toolpaths · V12.5 · description → `V12.5__how-to-preview-toolpaths.md`
- **Time estimates** (4): How to Estimate Toolpath Times · V12.5 · watched → `V12.5__how-to-estimate-toolpath-times.md`
- **Save toolpaths and post-processors** (40): Vectric V10.5 Tutorials | Toolpath Saving Guide 2D Toolpaths · V10.5 · transcript → `V10.5__toolpath-saving-guide-2d-toolpaths.md`
- **Component Tree and components** (64): How to Bake a Component · V12.5 · transcript → `V12.5__how-to-bake-a-component.md`
- **Create Shape** (27): Create Shape Guide · V10 · transcript → `V10__create-shape-guide.md`
- **Extrude and Weave** (6): Extrude and Weave Guide · V10 · transcript → `V10__extrude-and-weave-guide.md`
- **Two Rail Sweep** (11): How to use the two rail sweep in Aspire · V12.5 · description → `V12.5__how-to-use-the-two-rail-sweep.md`
- **Sculpting** (9): How to model and sculpt a lioness in Aspire · V12.5 · description → `V12.5__model-and-sculpt-a-lioness.md`
- **Import 3D models (STL/OBJ)** (34): How to Segment 3D Models in Aspire · V12.5 · transcript → `V12.5__how-to-segment-3d-models-in-aspire.md`
- **Slice, bake, split, zero plane** (17): How to slice a model · V12.5 · transcript → `V12.5__how-to-slice-a-model.md`
- **Level clipping, draft, height** (14): How to Add a Draft to a Component in Aspire · V12.5 · description → `V12.5__how-to-add-a-draft-to-a-component-in-aspire.md`
- **Dished and carved recesses** (7): Creating a Carved Recess · V10 · transcript → `V10__creating-a-carved-recess.md`
- **3D roughing** (29): How to use the 3D Roughing Toolpath · V12.5 · watched → `V12.5__how-to-use-the-3d-roughing-toolpath.md`
- **3D finishing** (30): How to use the 3D Finishing Toolpath · V12.5 · watched → `V12.5__how-to-use-the-3d-finishing-toolpath.md`
- **Tiling large jobs** (6): Toolpath Tiling · V10 · transcript → `V10__toolpath-tiling.md`
- **Two-sided machining** (9): Introduction to Two Sided Machining · V10 · transcript → `V10__introduction-to-two-sided-machining.md`
- **Rotary and wrapped machining** (25): Introduction to Rotary Wrapped Text · V10 · transcript → `V10__introduction-to-rotary-wrapped-text.md`
- **Unwrapping models for rotary** (5): How to Use the Vector Unwrapper Tool · V12.5 · description → `V12.5__how-to-use-the-vector-unwrapper-tool.md`
- **Advanced Machining Module (V12.5)** (5): How to use the cabinet cut list import and cabinet labelling feature I · V12.5 · description → `V12.5__amm-cabinet-cut-list-import.md`
- **Gadgets** (5): Creating a Fluted Column · V10 · transcript → `V10__creating-a-fluted-column.md`
- **Clipart and projects** (23): Aspire Clipart Guide · V10 · transcript → `V10__aspire-clipart-guide.md`
- **Job sheet and job notes** (2): How to make a toolpath setup sheet · V12.5 · description → `V12.5__how-to-make-a-toolpath-setup-sheet.md`
