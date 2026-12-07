---
name: Aspire 3D, Two-Sided and Rotary Machining
description: Aspire 10.5 3D roughing and finishing, tiling, double-sided jobs, rotary and wrapped machining and unwrapping, plus V12.5 AMM notes, with tool reference and tutorial list.
---

## 3D roughing and finishing in 10.5

**3D Rough Toolpath**

- **Machining Limit Boundary**: Model Boundary, Material Boundary, Selected Vector(s) or Selected Level.
- Strategy: **Z Level** or **3D Raster**.
- Leave a **Machining Allowance** for the finish tool.
- Roughing Raster Angle and Avoid Machined Areas are V11+.

<p><br/></p>

**3D Finish Toolpath**

- **Area Machining Strategy**: **Offset** (climb or conventional, **Stepover Retract**) or **Raster** (0° or 90°).
- Use a ball-nose tool. The manual gives 8–12% of the cutter diameter as a typical stepover; that is guidance, not a setting.
- 3D Rest Machining is V11+. In 10.5, make a second finish path with a smaller ball-nose, limited to a vector boundary around the detail.

<p><br/></p>

**Before calculating**

- Check **Model Position in Material** and the gaps above and below the model.
- For panels longer than the bed, use the **Toolpath Tiling Manager**.

## Two-sided jobs

1. **Job Setup** → **Double Sided**.
2. Choose the flip direction that matches how the stock will be turned.
3. Set up registration (dowel holes or reference edges) and keep the same datum logic on both sides.
4. For symmetric models, use **Copy Models to Other Side** (new in 10.5).
5. Save each side's toolpaths separately and label them SIDE1 and SIDE2.

## Rotary jobs

1. **Job Setup** → **Rotary**: cylinder diameter and length, axis along X or Y.
2. Rotary **Material Setup**.
3. Lay the design out flat (unwrapped). Use the **Vector Unwrapper**, **Wrapped Fluting Layout** and **Wrapped Spiral Layout** gadgets where they help.
4. The post must support wrapping for the rotary axis. This is **not confirmed** for the TPM 1325.

## Advanced Machining Module

AMM tutorials are V12.5 only. AMM is a paid add-on that needs V12.508 or later, so it is not available in 10.514.

## Where the details are

- Full tool reference (every form option, with its manual URL), full playbook and the complete tutorial list: attachment `REF_05_3D_TwoSided_Rotary.txt`.
- Step files: `Aspire_Tutorial_Steps.zip` (unzip, then `find . -name "<file>"`).

## Playbook

Scope: Aspire 10.514, mm, ISMATECH TPM 1325 flat-bed router with nominal 1300 × 2500 mm area, signage/fabrication. Base cutting parameters must come from validated tooling, material tests and machine documentation; tutorial feeds/speeds are examples only.

### 1. Relief sign in MDF: rough, then ball-nose finish

**Use when:** dimensional relief/model elements sit above a sign face. See Fleur De Lys, 3D Rough Toolpath, and 3D Finish Toolpath.

1. Measure stock thickness; establish job size, datum, Z-zero and material surface gap. Check clamps and clearances.
2. Preview the model and define the machining limit (Model Boundary for all composite components; Selected Vector for a deliberate perimeter; Selected Level to isolate selected modeling level).
3. Rough with an appropriately robust cutter and leave machining allowance. Choose Z-Level for deep/high material removal; choose 3D Raster when a shallow relief needs a more even skin and time is acceptable. A profile-last option can tidy edges.
4. Finish with a ball nose; manual gives 8–12% of diameter as a typical stepover range. Smaller stepover/smaller cutter improves detail at time cost. This is guidance, not a machine-safe preset.
5. Preview rough then finish; inspect residual skin, edge coverage and small features. Add a profile cutout only after confirming hold-down/tabs.
6. Save with correct post and tool assignments; verify actual feeds, RPM, pass settings and Z clearances for MDF and spindle.

<p><br/></p>

**Decision points:** if the model is deep and material removal dominates, test Z-Level roughing; if relief is shallow and uniform stock is important, compare Raster. If the ball nose leaves scallops, reduce stepover or tool size only after checking time and tool suitability.

<p><br/></p>

**Failure modes:** too little allowance overloads finish cutter; wrong boundary leaves an uncut rim; too-large boundary can engage fixtures; a profile cut without hold-down releases the part.

### 2. Pick the limit boundary and boundary offset

**Use when:** finishing a selected sign panel or raised relief without unnecessarily sweeping the whole sheet. Reference 3D Finish Toolpath.

1. For all visible model components, use **Model Boundary**. For whole stock use **Material Boundary** (usually slower). For a designed machining zone use **Selected Vector(s)**. For one component layer use **Selected Level**.
2. Ensure the intended vector is closed/selected and visually encloses the area. Use a boundary offset only where cutter coverage at the edge requires overrun; roughing boundary safety is governed by the tool tip, finishing boundary by the tool cutting side.
3. Preview around edges and verify toolpath remains clear of clamps, lettering and non-target geometry.

<p><br/></p>

**Decision points:** selected vector provides control for a relief island; model boundary is simpler for a full composition; selected level helps when unrelated component levels occupy the same job.

<p><br/></p>

**Failure modes:** confusing a selected component boundary with the composite Model Boundary; setting offset too small and leaving a rim; setting it too large and hitting clamps.

### 3. Choose Raster or Offset finishing

**Use when:** selecting finish pattern for relief surface quality vs machining time. Reference 3D Finish Toolpath and Fleur De Lys.

1. **Raster** lays lace-like passes across the 3D surface, bounded by selected vector; set angle (0° mostly X, 90° mostly Y). Choose direction/orientation to suit grain, part shape and fixture.
2. **Offset** follows nested contours. Consider a small **Stepover Retract** if radial perpendicular marks appear; heed retract warning if value is too small to clear cusp height.
3. Compare previews and calculated times. Inspect tight corners, narrow details and edge finish; simulate likely tool marks and plan sanding.

<p><br/></p>

**Decision points:** raster is a good comparison for broad surfaces; offset may suit oval/center-out features. No universal strategy is fastest or best; evaluate the actual geometry/material/tool.

### 4. Two-sided fabrication with pins and registration

**Use when:** a component needs machining on both faces. Reference Introduction to Two Sided Machining, Con Rod, Two Sided Marlin, and Job Setup - Double Sided.

1. Choose and document the physical flip axis before setting job orientation. Use a rigid fixture and dowel pins/registration holes tied to the same XY datum on both operations.
2. In **Job Setup - Double Sided**, enter measured width/height/thickness, datum and physical flip direction. Choose Z-zero arrangement that corresponds to how the stock is actually touched off.
3. Assign geometry/toolpaths to the intended side; import models with **Create both sides** only when top/bottom components are actually needed.
4. Preview each side, including cutout, limit planes/overcut where relevant. Confirm no path intersects pins, clamps or already-machined detail.
5. Test registration with a sacrificial board or low-risk probe operation; flip in the same fixture and verify the second face aligns before full cut.

<p><br/></p>

**Failure modes:** wrong horizontal/vertical flip, inconsistent XY datum, pin clearance errors, wrong side assignment, thickness/Z-zero mismatch. A software preview does not prove the physical fixture repeats accurately.

### 5. Tile an oversized 3D model (only if the usable bed is exceeded)

**Use when:** the part is longer/wider than actual safe travel or limited stock piece size. See 3D Tiling and Toolpath Tiling Manager.

1. Compare finished geometry with usable 1300 × 2500 mm envelope, accounting for spindle, clamps, spoilboard, overhang and indexing fixtures.
2. Calculate toolpaths normally, then open **Toolpath Tiling Manager**. Choose **Individual Tiles** for separate pieces or **Feed-through X/Y** for one strip repositioned between passes.
3. Set tile width/height smaller than real safe travel; choose overlap only for a documented joint/margin need. Preview each active tile.
4. Confirm origin/indexing repeatability, segment ordering, post output and filenames before running. Make marks/stops or a measured indexing fixture so every reposition is repeatable.

<p><br/></p>

**Decision points:** if a single setup fits safely, avoid tiling. If panels are separate materials, individual tiles are logical; if one continuous rail is indexed through, use feed-through. Do not set tile width equal to bed maximum if fixtures consume travel.

<p><br/></p>

**Failure modes:** cumulative indexing error, incorrect segment order, overlap too large, a visualization-only “original position” preview mistaken for machine coordinates.

### 6. Rotary: when it applies, when it does not

**Use when:** machining cylindrical columns, spindles or wrapped text on a real rotary attachment. See Introduction to Rotary Wrapped Text, Fluted Column, Rotary Job Setup and Rotary Machining and Wrapping.

- Dwi's stated ISMATECH TPM 1325 configuration is flat-bed with no specified 4th axis. For ordinary sign panels, reliefs, ACP/ACM V-groove folding, acrylic letters and nested sheet parts, use flat-bed jobs; rotary software options alone do not rotate material.
- Only proceed if a rotary attachment is physically installed and supported by controller and machine-specific post. Confirm the machine axis, stock length/diameter, chuck/tailstock clearance, centerline Z-zero and tool length.
- Aspire's wrapped workflow replaces one linear axis with rotary movement through a compatible wrapped post. It is not simultaneous 4-axis tool motion. Verify the post maps the right axis and simulate safely.
- For vector columns, a wrapping gadget makes vectors; Profile/Fluting toolpaths machine them. For full 3D, import and orient the model with correct Full 3D vs Flat model type; expect distortion toward the axis.

<p><br/></p>

**Failure modes:** assuming 3D wrapped preview is the actual motion; using a generic flat-bed post; wrong X/Y-to-A mapping; contacting chuck/tailstock; relying on surface zero for uneven stock.

<p><br/></p>

<em>More in </em>*`REF_05_3D_TwoSided_Rotary.txt`****.*

## Tutorials in this area, best evidence first (37)

- V12.5 · watched · 14:33 · **How to create a simple two sided project** → `V12.5__how-to-create-a-two-sided-project.md` · 10.5: same
- V12.5 · watched · 11:22 · **How to use the 3D Finishing Toolpath** → `V12.5__how-to-use-the-3d-finishing-toolpath.md` · 10.5: differs
- V12.5 · watched · 7:23 · **How to use the 3D Roughing Toolpath** → `V12.5__how-to-use-the-3d-roughing-toolpath.md` · 10.5: differs
- V10 · transcript · **3D Tiling** → `V10__3d-tiling.md` · 10.5: likely same
- V10 · transcript · **Creating a Fluted Column** → `V10__creating-a-fluted-column.md` · 10.5: likely same
- V10 · transcript · **Creating a Rounded Toolpath** → `V10__creating-a-rounded-toolpath-3d.md` · 10.5: likely same
- V10 · transcript · **Fleur De Lys** → `V10__fleur-de-lys__ifb9bPNLvcM.md` · 10.5: likely same

<p><br/></p>

<em>More in </em>*`REF_05_3D_TwoSided_Rotary.txt`****.*
