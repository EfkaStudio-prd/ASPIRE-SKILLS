---
name: Aspire Dwi Job Recipes
description: Step-by-step Aspire 10.5 recipes for Dwi's recurring jobs (acrylic letters, ACP V-groove panels, MDF/melamine sheet parts, V-carve, prism and batch nameplates, 3D relief, drag knife, two-sided parts).
---

These recipes cover Dwi's recurring jobs and combine several areas of Aspire. Values in [brackets] come from Dwi's Tool Database, his router-bit catalog and a test cut. Any number from a tutorial is an example only. Each recipe ends with the tutorials to open; their paths point inside `Aspire_Tutorial_Steps.zip`.

## R1 Acrylic letters (faces and backs)

1. **Job Setup**: **Single Sided**, the real sheet size in mm, Z zero on the material surface, XY datum at the machine's X0/Y0 corner.
2. **Import Vectors** to bring in the letter DXF from ZCCAD/LitCAD.
    - Measure one letter to confirm the scale.
    - Run **Vector Validator**.
    - Join any gaps. Run **Fit Curves To Vectors** if the outlines are faceted.
3. For backs or returns, use **Offset Vectors** by [offset] and put the result on its own layer.
4. **Nest Parts** with the tool diameter equal to the cut-out bit, plus [clearance]. Leave a border gap for the clamps.
5. **Tool Database**: a single-flute (O-flute) acrylic bit with [rpm, feed, plunge, pass depth].
6. **2D Profile**, Outside.
    - **Cut Depth** = thickness + [into the spoilboard].
    - **Do Separate Last Pass** with a small allowance, for a clean edge.
    - **Tabs** (small, or 3D tabs) unless vacuum holds the letters.
    - **Ramps** on.
7. Cut inside counters (A, O, R) before the outsides. Check **Order** in the preview.
8. **Preview Toolpaths** → **Save Toolpaths** (one file per tool) → air cut → inspect the first letter.

<p><br/></p>

**Watch-outs**

- Inside corners take the bit radius.
- Heat melts acrylic: keep chips clearing and avoid dwelling.
- Leave the protective film on.

<p><br/></p>

**Tutorials:**

- V12.5 · description · 14:08 · **How to import vectors and create profile toolpaths in Vectric software** → `V12.5__import-vectors-and-create-profile-toolpaths.md` · 10.5: differs
- V10 · transcript · **Profile Toolpath Guide** → `V10__profile-toolpath-guide.md` · 10.5: likely same

## R2 ACP panel with V-groove folds

1. **Job Setup** with the panel size. Set Z zero on the ACP top surface, because the V-groove depth depends on it.
2. Make three layers:
    - VGROOVE: open lines on the fold positions
    - RELIEF: corner notches
    - CUT_OUT: the outline
3. V-grooves: **2D Profile**, machined **On** the vector, with a V-bit whose angle matches the fold. A 90° bit gives a 90° box fold.
    - **Cut Depth** = [ACP thickness − remaining skin], taken from a test strip.
    - The outer aluminium skin must stay unbroken.
4. Cut the corner notches (profile or pocket) so the folded flanges do not collide.
5. Cut the outline last: **2D Profile**, Outside, with a flat end mill.
6. Cut order and hold-down:
    - Grooves first while the sheet is fully held. Outline last.
    - Use hold-down near the grooves.
    - If the sheet is not flat, re-check Z zero at several points.
7. **Preview** → **Save Toolpaths** → air cut → cut a 300 mm test strip and fold it by hand → then cut the real panel.

<p><br/></p>

**Tutorials:**

- V12.5 · description · 21:44 · **How to use the chamfer toolpath** → `V12.5__how-to-use-the-chamfer-toolpath.md` · 10.5: same
- V10.5 · description · **Vectric V10.5 Tutorials | Chamfer Toolpath Guide 2.5D Toolpaths** → `V10.5__chamfer-toolpath-guide.md` · 10.5: same
- V12.5 · description · 14:08 · **How to import vectors and create profile toolpaths in Vectric software** → `V12.5__import-vectors-and-create-profile-toolpaths.md` · 10.5: differs
- V10 · transcript · **Profile Toolpath Guide** → `V10__profile-toolpath-guide.md` · 10.5: likely same

## R3 MDF or melamine multiplek sheet parts

1. **Job Setup** with the measured sheet size.
    - Z zero on the machine bed suits through-cuts on sheets of varying thickness.
    - Otherwise, use the material surface.
2. Draw the parts or import them as DXF. Run **Vector Validator**. Use one layer per operation.
3. Lay out the sheet:
    - **Nest Parts**: tool diameter, clearance, border gap. Allow rotation only if the grain or melamine pattern permits.
    - For many labelled parts, use **Plate Production**.
4. Holes: **Drilling** (use **Use Peck Drilling** for deep holes) for shelf pins and dowels.
5. Pockets and grooves next.
6. Outside cut-outs last:
    - compression or down-cut bit [Dwi's bit] for chip-free melamine
    - **Tabs**, or a thin last pass
    - **Ramps**
7. Check the time in the **Toolpaths Summary**. Group by tool. **Save Toolpaths**.

<p><br/></p>

**Tutorials:**

- V12.5 · watched · 22:10 · **How to use the nesting tool** → `V12.5__how-to-use-the-nesting-tool.md` · 10.5: differs
- V10 · description · **Nesting Guide** → `V10__nesting-guide.md` · 10.5: likely same
- V10 · description · **Plate Production Guide** → `V10__plate-production-guide.md` · 10.5: same
- V12.5 · watched · 21:27 · **How to use the plate production tool** → `V12.5__how-to-use-the-plate-production-tool.md` · 10.5: differs

## R4 V-carve sign or nameplate

1. Text or logo → **Weld** overlapping letters → **Vector Validator** in **V-Carving Mode**.
2. **V-Carve** with [V-bit angle]. Optionally set a **Flat Depth** and a clearance end mill for wide areas.
3. Background: **Pocket** or **Texture** toolpath. Outline: **2D Profile**, Outside, last.
4. Preview at a higher simulation quality to check sharp corners and overlaps.

<p><br/></p>

**Batch nameplates:** make one template with text variables such as `!!name!!`, calculate its toolpaths, then run **Plate Production** with a CSV list of names.

<p><br/></p>

**Tutorials:**

- V12.5 · description · 23:42 · **How to create a v-carved sign in Vectric software** → `V12.5__how-to-create-a-v-carved-sign.md` · 10.5: same
- V10 · transcript · **Bulls Head** → `V10__bulls-head.md` · 10.5: likely same
- V10 · description · **Plate Production Guide** → `V10__plate-production-guide.md` · 10.5: same
- V12.5 · watched · 21:27 · **How to use the plate production tool** → `V12.5__how-to-use-the-plate-production-tool.md` · 10.5: differs

## R5 Raised prism letters

1. Prepare closed letter vectors plus a boundary.
2. **Prism**: select the vectors and the V-bit, then **Set Depth for Full Prism**.
3. **Pocket** the background around the letters.
4. Preview the peaks. If the depth is too shallow, the tops come out flat.

<p><br/></p>

**Tutorials:**

- V12.5 · watched · 2:11 · **How to use the prism toolpath** → `V12.5__how-to-use-the-prism-toolpath.md` · 10.5: same

## R6 3D relief panel

1. **Job Setup** with a sensible model resolution.
2. Build or import the model: **Component Tree**, **Create Shape**, or an STL import.
3. **Material Setup**: set **Model Position in Material** and the gaps. The model height must fit the thickness.
4. Toolpaths:
    - **3D Rough Toolpath**: end mill, **Z Level**, **Machining Allowance**.
    - **3D Finish Toolpath**: ball-nose, fine stepover, **Offset** or **Raster**.
    - Optional detail pass: a smaller ball-nose limited to a vector boundary. This replaces V11 3D Rest Machining.
5. For panels longer than the bed, use the **Toolpath Tiling Manager**.
6. Long runs: calibrate the **Toolpaths Summary** time against real runs, and plan for tool wear.

<p><br/></p>

**Tutorials:**

- V12.5 · watched · 11:22 · **How to use the 3D Finishing Toolpath** → `V12.5__how-to-use-the-3d-finishing-toolpath.md` · 10.5: differs
- V12.5 · description · 13:08 · **How to create 2D Toolpaths on a Spindle for Rotary Machining** → `V12.5__how-to-create-2d-toolpaths-on-a-spindle-for-rotary-machining.md` · 10.5: same
- V12.5 · watched · 7:23 · **How to use the 3D Roughing Toolpath** → `V12.5__how-to-use-the-3d-roughing-toolpath.md` · 10.5: differs
- V10 · transcript · **Modeling a Spindle** → `V10__modeling-a-spindle-3d.md` · 10.5: likely same

## R7 Drag knife (vinyl, thin plastic, gaskets)

1. **Gadgets** → **Drag Knife Toolpath**. Set:
    - **Blade Offset** (from the blade maker)
    - **Tolerance angle**
    - **Cut Depth**
    - **Swivel Depth** (less than the cut depth)
    - **Passes**
    - **Use Vector Start Points** (the blade is assumed to start pointing +X)
2. **Spindle OFF.** Set Z zero on the material surface and test on scrap first.
3. For Dwi's DK-TRI drag-knife holder, measure the blade offset on the real holder and blade.

<p><br/></p>

**Tutorials:**

- (no matching tutorial)

## R8 Two-sided part

1. **Job Setup** → **Double Sided**. Choose the flip direction that matches how the stock will be turned.
2. Set up registration: dowel holes through the stock into the spoilboard, or fixed reference edges.
3. Side 1 toolpaths → **Save Toolpaths** → flip → Side 2 toolpaths → **Save Toolpaths**. Label the files SIDE1 and SIDE2.
4. For symmetric models, use **Copy Models to Other Side** (new in 10.5).

<p><br/></p>

**Tutorials:**

- V12.5 · description · 9:17 · **Introduction to two-sided machining** → `V12.5__introduction-to-two-sided-machining.md` · 10.5: same
- V12.5 · description · 25:53 · **How to create your own two sided model** → `V12.5__how-to-create-a-two-sided-model.md` · 10.5: same

## R9 New controller or post (one-time)

Before any recipe above goes to the TPM 1325, run the post test gate in **Aspire Gadgets, Posts and GitHub**.
