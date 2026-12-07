---
name: Aspire 3D Modeling
description: Aspire 10.5 3D modeling with Component Tree, Create Shape, Extrude and Weave, Two Rail Sweep, sculpting, imports, slicing, baking and STL export, plus tool reference and tutorial list.
---

Use this to build or edit 3D models in Aspire 10.514: reliefs, domed letters, mouldings, carved panels.

## Pick the modeling tool

<table><tbody><tr><th width="220" cell-bg-color="grey"><p><strong>Shape wanted</strong></p></th><th width="220" cell-bg-color="grey"><p><strong>Tool</strong></p></th></tr><tr><td width="220"><p><span>Domed, flat, angled or rounded profile from closed vectors</span></p></td><td width="220"><p><strong>Create Shape</strong><span> (10.5 adds new profiles and Blend mode)</span></p></td></tr><tr><td width="220"><p><span>A moulding along a path, or a frame</span></p></td><td width="220"><p><strong>Extrude and Weave</strong><span> (one rail); </span><strong>Two Rail Sweep</strong><span> (two rails, width can vary)</span></p></td></tr><tr><td width="220"><p><span>Celtic weaves</span></p></td><td width="220"><p><strong>Celtic Weave Creator</strong></p></td></tr><tr><td width="220"><p><span>Hand shaping</span></p></td><td width="220"><p><strong>Sculpting</strong></p></td></tr><tr><td width="220"><p><span>A texture area</span></p></td><td width="220"><p><strong>Create Texture Area</strong></p></td></tr><tr><td width="220"><p><span>Combining and ordering shapes</span></p></td><td width="220"><p><strong>Component Tree</strong><span>: combine modes Add, Subtract, Merge (keeps the higher surface), Low, Multiply; levels; </span><strong>Component Properties</strong></p></td></tr><tr><td width="220"><p><span>Changing height or adding draft</span></p></td><td width="220"><p><strong>Scale Model Height</strong><span>, </span><strong>Add Draft to Model</strong><span>, </span><strong>Offset Model</strong></p></td></tr><tr><td width="220"><p><span>Freezing a combined result</span></p></td><td width="220"><p><strong>Baking Components</strong><span> (cannot be undone later; keep a copy)</span></p></td></tr><tr><td width="220"><p><span>Cutting a deep model into thinner layers</span></p></td><td width="220"><p><strong>Slice Model</strong></p></td></tr><tr><td width="220"><p><span>Bringing in a 3D file</span></p></td><td width="220"><p><strong>Import a Component or 3D Model</strong><span>: set orientation, size and depth below the surface</span></p></td></tr><tr><td width="220"><p><span>Using a photo or depth map</span></p></td><td width="220"><p><strong>Create Component from Bitmap</strong></p></td></tr><tr><td width="220"><p><span>Outputting a mesh</span></p></td><td width="220"><p><strong>Export Model as an STL File</strong></p></td></tr></tbody></table>

## Rules of thumb

- Plan components and combine modes in the **Component Tree** before sculpting or baking.
- The model must fit the material: check **Model Position in Material** in Material Setup before any 3D toolpath.
- Keep the model resolution sensible. A very high resolution slows every operation.
- 10.5 has no 3D import segmenting and no variable-thickness slicing (both arrived in V11).
- 10.5 has no 3D node edit, trim or fillet (all arrived in V12.5).

## Where the details are

- Full tool reference (every form option, with its manual URL), full playbook and the complete tutorial list: attachment `REF_04_Modeling_3D.txt`.
- Step files: `Aspire_Tutorial_Steps.zip` (unzip, then `find . -name "<file>"`).

## Playbook

These are workflow patterns grounded in the fetched V10 manual. They are not machine-ready cut recipes. Confirm the actual stock, workholding, tool geometry and postprocessor before calculating or running toolpaths on the ISMATECH TPM 1325. Video step files are currently synopsis/bookmark-based and need transcript verification.

### 1. Rounded / domed 3D letters for signage

1. Prepare closed letter vectors and check that the intended lettering is closed and correctly sized in the mm job.
2. Use **Create Shape** with a **Curved** profile for rounded caps, or **Angle** for a bevel-like face. Choose **No Limit**, **Limit to Height**, or **Scale to Exact Height** deliberately; remember Base Height is additional.
3. Set the component’s combine mode and position in **Component Properties**. For raised lettering within a plaque, start with Add when contained; use Merge High only where a partial overlap should retain the higher surface.
4. Inspect 3D preview and the component tree order. Verify every letter height against material thickness, then derive a silhouette boundary if needed for 3D toolpaths.

<p><br/></p>

References: [Create Shape](https://docs.vectric.com/docs/V10.0/Aspire/ENU/Help/form/Create%20Shape), [Component Properties](https://docs.vectric.com/docs/V10.0/Aspire/ENU/Help/form/Component%20Properties), [Create Vector Boundary](https://docs.vectric.com/docs/V10.0/Aspire/ENU/Help/form/create-vector-boundary-from-selected-components). Related step synopsis: `steps/V10__create-shape-guide.md`, `steps/V10.5__create-shape-guide.md`.

### 2. 3D sign with a swept border

1. Draw inner and outer closed border rails; ensure start points and corresponding corners/nodes align.
2. Open **Two Rail Sweep**, use the two vectors as rails, then attach an open-vector cross-section. Add sections at corners/features where proportional rail positions do not correspond.
3. Use **Fill center of inner closed vector rails** when the desired result is a filled plaque center; leave it off for a hollow frame. Toggle width scaling only if height should track rail spacing.
4. Inspect section orientation, rail order and preview; reverse/swap rails if the cross-section hangs incorrectly. Set combine mode for border-to-sign interaction and confirm the border does not create unintended ridges.

<p><br/></p>

References: [Two Rail Sweep](https://docs.vectric.com/docs/V10.0/Aspire/ENU/Help/form/Two%20Rail%20Sweep), [Component Tree](https://docs.vectric.com/docs/V10.0/Aspire/ENU/Help/form/component-tree). Related step synopsis: `steps/V10__magic-beans-coffee-sign.md`, `steps/V10__shell-sign.md`.

### 3. Combine clipart or imported Blender/Fusion STL/OBJ components

1. Import native Aspire/clipart when available; for a mesh, use **Import a Component or 3D Model** and choose a suitable orientation. Select mm for the job and confirm the import scale because mesh files may lack reliable units.
2. In the flat-job import form, lock XYZ ratio unless intentional distortion is required; inspect the zero-plane cutoff and discard-below-zero setting. For two-sided jobs, choose **Create both sides** only when the job is genuinely configured as two-sided.
3. Place each component on an intentional level, set name/combine mode, and order components bottom-to-top in the **Component Tree**. Use Add for contained raised detail, Subtract for recesses, Merge High/Low for partial intersections.
4. Keep the editable source components; use **Create Component from Visible Model** or Ctrl-Bake only when an operation requires consolidation. Inspect the composite and hide non-target components before output.

<p><br/></p>

References: [Import Component/3D Model](https://docs.vectric.com/docs/V10.0/Aspire/ENU/Help/form/import-a-component-or-3d-model), [Import 3D Model into Single or Two Sided Job](https://docs.vectric.com/docs/V10.0/Aspire/ENU/Help/form/Orientate%203D%20Model%20Flat), [Create Component from Visible Model](https://docs.vectric.com/docs/V10.0/Aspire/ENU/Help/form/create-component-from-visible-model), [Component Tree](https://docs.vectric.com/docs/V10.0/Aspire/ENU/Help/form/component-tree). Related step synopsis: `steps/V10__mantel-assembly.md`, `steps/V10__design-make-project.md`.

### 4. Repeating texture panels

1. Convert an image directly with **Create Component from Bitmap** when using grayscale relief, particularly if the source has 16-bit image data. Adjust its default height and combine mode.
2. For a repeating surface, use **Create Texture Area** with a seed component and closed boundary vector. Set X/Y spacing and shift as percentages; positive spacing creates gaps, negative spacing overlaps.
3. Use reflection to vary repetition. Edit tile size through **Edit Textured Area Component**; resizing the texture area changes the tiled region, not tile size.
4. Preview the boundary, seams and grayscale relief; ensure no texture spills into letter faces or cutout borders.

<p><br/></p>

References: [Create Component from Bitmap](https://docs.vectric.com/docs/V10.0/Aspire/ENU/Help/form/create-component-from-bitmap), [Create Texture Area](https://docs.vectric.com/docs/V10.0/Aspire/ENU/Help/form/Create%20Texture%20Area). Related step synopsis: `steps/V10__magic-beans-coffee-sign.md`, `steps/V10__trout.md`.

### 5. Prepare a model for two-sided machining or limited material thickness

1. For a two-sided import, set up the correct double-sided job first; use **Create both sides** in the import form and inspect both resulting components.
2. Use **Scale Model Height** to set an exact Z height or proportionally limit the composite; select **Scale Both Sides** when both sides must match.
3. For models exceeding available stock/tool/gantry limits, use **Slice Model** with a deliberate slice thickness or slice count, optionally creating boundary vectors. Hide components that should not be included.
4. Use **Replace Below** to remove/flatten an unwanted base or imported scan thickness; compare the result to the zero plane. Validate that the opposing side datum, alignment and stock thickness are handled in the job setup—not guessed from the relief model.

<p><br/></p>

References: [Import 3D Model into Single or Two Sided Job](https://docs.vectric.com/docs/V10.0/Aspire/ENU/Help/form/Orientate%203D%20Model%20Flat), [Scale Model Height](https://docs.vectric.com/docs/V10.0/Aspire/ENU/Help/form/Scale%20Model%20Height), [Slice Model](https://docs.vectric.com/docs/V10.0/Aspire/ENU/Help/form/Slice%20Model), [Replace Below](https://docs.vectric.com/docs/V10.0/Aspire/ENU/Help/form/Replace%20Below).

### 6. Export an STL geometry file for the Iguana 3D printer

1. In Aspire’s STL export, select **Approximate tolerance** or **Maximum number of triangles**; balance surface fidelity against file size and inspect the triangulation preview and reported maximum error.
2. Choose a back-face option based on intended geometry: **Close with a flat plane** for a closed relief mesh; use the two-sided option only for a genuine two-sided composite. **Leave Open** intentionally exports a shell.
3. Save as STL and treat the result only as geometry. The export does not determine printer profile, supports, slicing, orientation or print settings; those belong to the separate printer workflow.

<p><br/></p>

Reference: [Export Model as an STL File](https://docs.vectric.com/docs/V10.0/Aspire/ENU/Help/form/Export%20Model%20as%20an%20STL%20file). Related step synopsis: `steps/V10__creating-a-dished-recess.md`, `steps/V10__creating-a-carved-recess.md`.

<p><br/></p>

### Wave-2 V12.5 cross-checks (not available in Aspire 10.514)

- To examine an external Blender/Fusion model with undercuts, see `steps/V12.5__how-to-segment-3d-models-in-aspire.md`. Its V11+ segmenting workflow is absent from Dwi’s 10.514; segment in external CAD and import pieces instead.
- For a V10.5-safe texture panel, pair `steps/V12.5__how-to-use-the-texture-area-tool.md` with the V10.0 **Create Texture Area** reference. Core tiling exists in 10.514, but V12 screenshots/labels may differ.
- For component sculpting, `steps/V12.5__how-to-use-the-custom-brush-function.md` describes a V11+ custom brush. In 10.514, use ordinary sculpting or separately modeled components rather than assuming a custom-brush control exists.

## Tutorials in this area, best evidence first (50)

- V12.5 · transcript · 10:32 · **How to Bake a Component** → `V12.5__how-to-bake-a-component.md` · 10.5: differs
- V12.5 · transcript · 17:51 · **How to Segment 3D Models in Aspire** → `V12.5__how-to-segment-3d-models-in-aspire.md` · 10.5: not in 10.5
- V12.5 · transcript · 24:02 · **How to slice a model** → `V12.5__how-to-slice-a-model.md` · 10.5: differs
- V10.5 · transcript · **Create Shape Guide** → `V10.5__create-shape-guide.md` · 10.5: same
- V10 · transcript · **Coat of Arms** → `V10__coat-of-arms.md` · 10.5: likely same
- V10 · transcript · **Component Tree Guide** → `V10__component-tree-guide.md` · 10.5: likely same
- V10 · transcript · **Create Shape Guide** → `V10__create-shape-guide.md` · 10.5: likely same
- V10 · transcript · **Creating a Carved Recess** → `V10__creating-a-carved-recess.md` · 10.5: likely same
- V10 · transcript · **Design & Make Project** → `V10__design-make-project.md` · 10.5: likely same
- V10 · transcript · **Extrude and Weave Guide** → `V10__extrude-and-weave-guide.md` · 10.5: likely same
- V10 · transcript · **Fleur De Lys** → `V10__fleur-de-lys.md` · 10.5: likely same
- V10 · transcript · **Golf Award** → `V10__golf-award.md` · 10.5: likely same
- V10 · transcript · **Lily Leaf Molding** → `V10__lily-leaf-molding__xFpJQjzQvgU.md` · 10.5: likely same
- V10 · transcript · **Lioness** → `V10__lioness.md` · 10.5: likely same

<p><br/></p>

<em>More in </em>*`REF_04_Modeling_3D.txt`****.*
