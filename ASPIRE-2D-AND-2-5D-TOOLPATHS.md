---
name: Aspire 2D and 2.5D Toolpaths
description: Aspire 10.5 Material Setup, Tool Database and every 2D/2.5D toolpath (profile, pocket, drill, V-carve, prism, fluting, moulding, inlay, chamfer, thread, texture, laser) through saving with a post.
---

Use this for flat work: cut-outs, pockets, V-carved signs, prism letters, holes, grooves and engraving. It also covers the shared settings that every toolpath uses.

## Before the first toolpath

1. **Material Setup**: **Thickness**, **Side Z-Zero**, **Clearance (Z1)**, **Plunge (Z2)**, **Home / Start Position**.
2. **Tool Database**: one entry per real bit, with Dwi's cutting data.
    - The tool number must match the rack position or the manual change order.
    - Vendor feeds in imported `.vtdb` files are only starting values until a test cut confirms them.

## Settings that matter most

**Depth and passes**

- **Start Depth** is measured from the job surface. **Cut Depth** is measured from the start depth.
- **Pass Depth** comes from the tool. Aspire may adjust it by about ±15% to make the passes equal.
- **Edit Passes** sets passes exactly. **Set Last Pass Thickness** makes a thin final pass.

<p><br/></p>

**Sizing and holding**

- **Allowance Offset** leaves material (+) or removes it (−) on the side.
- **Tabs** keep parts in the sheet: set length and thickness, or use 3D ramped tabs.
- **Ramps** avoid straight plunges. **Leads** move the entry point off the finished edge.

<p><br/></p>

**Speed and reuse**

- **Order** and **Start At** change travel time. Check them in the preview.
- **Toolpath Templates** store all toolpath settings for repeat jobs: save the selected or all visible toolpaths, then load the template.
- **Merged Toolpath** joins visible paths that use the same tool.

## Typical cut order for a sign

1. Drill holes and make small inside cuts.
2. Pockets.
3. V-carve, prism or engraving.
4. Texture.
5. Outside profile cut-outs, last, while the part is still held by the sheet.

<p><br/></p>

Group tool changes where you can.

## Output

1. **Save Toolpaths** and choose the post. On a manual-change machine, save one file per tool.
2. Open the file in a text editor and check: units, tool, spindle, Z zero, safe Z.
3. Air cut before the first real part.

## Where the details are

- Full tool reference (every form option, with its manual URL), full playbook and the complete tutorial list: attachment `REF_03_Toolpaths_2D_25D.txt`.
- Step files: `Aspire_Tutorial_Steps.zip` (unzip, then `find . -name "<file>"`).

## Playbook

This is a cautious workflow framework, not a cutting recipe. Confirm cutter-specific parameters with the cutter maker and the ISMATECH/TPM 1325 controller owner. The videos' example feeds/depths are demos, not machine recommendations.

### 1. Acrylic letters: outside profile, tabs and clean edges

1. Confirm job units are mm; measure stock thickness and set Z-zero to match machine setup in **Material Setup - Flat**. Verify clamps are outside the toolpath and that the acrylic is supported.
2. Make closed, clean letter outlines. Create a **Profile Toolpath**, select the correct cutter/tool record and measured cut-through depth. Choose **Outside** for external letter contours and **Inside** for internal apertures; Aspire sorts nested inner contours before outer ones (Profile manual).
3. Add appropriately placed tabs so the part stays attached. Decide 2D vs 3D tabs based on the cutter/workholding and whether a ramped bridge is acceptable. Review each tab location against a visible/finished edge.
4. If the cutter can safely enter on a ramp, choose smooth/zig-zag/spiral ramp and use a suitable lead-in to avoid a stationary plunge witness mark. If quality needs a skin, configure a small **Allowance Offset** and **Do Separate Last Pass** so rough passes leave a thin layer and the final pass cuts to size. Ensure the last pass is not overloaded and toolpath calculates.
5. Use **Order** and Toolpath List arrows to do internal cuts before outer release; inspect **Preview All Toolpaths**, tabs and perimeter. Run a material coupon and confirm edge/fit before production.
6. Save correct postprocessor output and independently inspect code, Z-zero, units, tool call and cut order before transfer to machine. References: [Profile](https://docs.vectric.com/docs/V10.0/Aspire/ENU/Help/form/uiProfileMachineForm), [Preview](https://docs.vectric.com/docs/V10.0/Aspire/ENU/Help/form/Preview%20Toolpaths), [Save Toolpaths](https://docs.vectric.com/docs/V10.0/Aspire/ENU/Help/form/Save%20Toolpaths). The Vectophone step file illustrates tabs/output but transcript contains one suspect engraving depth; don't reuse that value: `steps/V10__vectophone.md`.

### 2. ACP/ACM V-groove fold line: preserve a measured skin

1. Measure actual panel thickness and identify fold direction, edge margin, liner/core construction and desired remaining skin with a test sample. Do not infer remaining-skin value from panel nominal thickness.
2. Draw/verify the fold-line vectors and select a cutter that physically matches the groove geometry: a V-bit for a simple V groove, or an accurately defined **Form Tool** for a custom fold profile. The tool database form tool needs the right-hand half profile drawn at exact scale.
3. Use a **Profile Toolpath** On the fold vector or appropriate profile operation with measured stock surface as Z-zero. Set cut depth to measured material thickness minus the planned skin, subtracting any start depth as needed. The router's geometry, angle, panel layers and machine alignment control fold results; test a short offcut first.
4. Use conservative, verified passes/feeds supplied for the actual cutter and ACP, and preview the cross-section/depth. Confirm that no unintended full-depth cut crosses the skin, no toolpath offset moves the groove off its line, and the job datum is consistent.
5. Save and inspect output; validate a sample fold by hand before committing full-size sheets. References: [Profile Toolpath](https://docs.vectric.com/docs/V10.0/Aspire/ENU/Help/form/uiProfileMachineForm), [Tool Database](https://docs.vectric.com/docs/V10.0/Aspire/ENU/Help/form/Tool%20Database), [V10 Raised Panel video metadata](https://www.youtube.com/watch?v=f24IYbv5GY8) (form cutter example, transcript not fetched).

### 3. V-carved signs/nameplates with flat depth

1. Use closed/open vectors appropriate to letters and check overlaps, small gaps, and tiny islands. Establish a dedicated layer for each operation if you plan to automate template selection.
2. For a flat-bottom recess or a maximum-depth constraint, select **Flat Depth** in **V-Carve Toolpath** and enter a depth supported by measured stock/design. For shallow legible text, preview the chosen bit angle/diameter; tool geometry governs line width and depth.
3. If broad regions need clearing, enable **Use Clearance Tools** and order the roughing/clearance tools in the actual intended machine sequence; Aspire leaves material for the V tool. Consider vector validation first to find overlaps and unclosed vectors.
4. Inspect simulation for truncated/over-deep letters, tight regions missed by the selected cutter and residual flats. For a cavity/bottom-of-pocket operation, set Start Depth to pocket depth. References: [V-Carve Toolpath](https://docs.vectric.com/docs/V10.0/Aspire/ENU/Help/form/VCarve%20Toolpath%20Creator), [V10 VCarve guide metadata](https://www.youtube.com/watch?v=C-yyODQpYyc) (transcript blocked).

### 4. Pocket recesses and inlays

1. Set a measured start depth (zero from top unless machining a pocket floor) and intended cut depth. Use an offset or raster strategy that suits geometry and finishing requirements; verify raster angle/direction.
2. If a large tool can clear the bulk, use **Use Larger Area Clearance Tool**, retaining the smaller selected tool for the cleanup boundary. Set a small pocket allowance/profile pass if the edge needs finishing. Inspect narrow islands before output.
3. For male/female inlays, use the **same finish tool** on both components. Aspire's inlay compensation rounds corners to account for tool radius; a larger female pocket-clearance tool can be used, but finish cutter must match male tool. Decide straight, stepped, pocket or hole operation according to insert geometry and assembly direction. Leave fit allowance intentionally, and test a small sample.
4. Preview both halves and check tool changes, start/cut depths and clearances. References: [Pocket](https://docs.vectric.com/docs/V10.0/Aspire/ENU/Help/form/uiPocketMachineForm), [Inlay](https://docs.vectric.com/docs/V10.0/Aspire/ENU/Help/form/Create%20Inlay%20Toolpath), [V10 Auto Inlay video metadata](https://www.youtube.com/watch?v=E_MVi-2ZR80) (transcript blocked).

### 5. Drilling a pattern of mounting holes

1. Draw/select the hole-center circles (or use **Vector Selector** to select circles by diameter/tolerance and visible layer).
2. Open **Drilling Toolpaths**; set start depth and cut depth relative to it, and use a database drill/tool record matching the physical tool. Consider peck drilling only where material/depth/tool warrant it.
3. Choose full retract above start for better chip clearance or retract above prior pass for shorter cycle if chip evacuation is adequate. Dwell requires postprocessor support. Preview location/depth and verify the hole centers against drawing dimensions.
4. Save with correct postprocessor; check drilling cycle output, units, Z-zero, dwell, and selected drilling vectors. Reference: [Drilling Toolpaths](https://docs.vectric.com/docs/V10.0/Aspire/ENU/Help/form/Drilling%20Toolpath).

### 6. Build Dwi's metric tool database

1. Confirm project and post units in mm; keep database geometry separate from feed/speed data, which is per machine and material. Create machine entry named for the TPM 1325/controller only after confirming exact make/model/controller fields with the supplier.
2. Add material entries separately for acrylic, ACP/ACM, MDF, melamine plywood, HDPE; duplicate data only as a placeholder, not as trusted cutting conditions. For each physical cutter record, enter exact geometry/type, diameter, flute count, notes and tool number; add pass depth, stepover, RPM, feed and plunge only from verified cutter/machine/material testing.
3. Start with maker/manufacturer guidance and supervised coupon tests; compute chip load only as a consistency check, not a target by itself. Keep conservative, validated records versioned/backed up. Do not treat Vectric demo settings as recommendations.
4. Create meaningful names using tool type/diameter/material/machine variables, e.g. `{Tool Type} {Diameter} {Material Name}`; distinguish any different physical tool numbers. References: [Tool Database](https://docs.vectric.com/docs/V10.0/Aspire/ENU/Help/form/Tool%20Database), [Machine management](https://docs.vectric.com/docs/V10.0/Aspire/ENU/Help/form/tool-database-machine-management), [Material management](https://docs.vectric.com/docs/V10.0/Aspire/ENU/Help/form/tool-database-material-management), [Name formats](https://docs.vectric.com/docs/V10.0/Aspire/ENU/Help/form/tool-database-name-format).

<p><br/></p>

<em>More in </em>*`REF_03_Toolpaths_2D_25D.txt`****.*

## Tutorials in this area, best evidence first (57)

- V12.5 · watched · 5:24 · **How to create a Form Tool in the Tool Database** → `V12.5__how-to-create-a-form-tool-in-the-tool-database.md` · 10.5: unknown
- V12.5 · watched · 5:11 · **How to Edit, Duplicate, Delete and Recalculate Toolpaths** → `V12.5__how-to-edit-duplicate-delete-and-recalculate-toolpaths.md` · 10.5: same
- V12.5 · watched · 10:15 · **How to Estimate Toolpath Times** → `V12.5__how-to-estimate-toolpath-times.md` · 10.5: differs
- V12.5 · watched · 2:11 · **How to use the prism toolpath** → `V12.5__how-to-use-the-prism-toolpath.md` · 10.5: same

<p><br/></p>

<em>More in </em>*`REF_03_Toolpaths_2D_25D.txt`****.*
