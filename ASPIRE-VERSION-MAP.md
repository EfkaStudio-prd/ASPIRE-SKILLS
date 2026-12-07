---
name: Aspire Version Map
description: Which Aspire features exist in Dwi's 10.514 versus V11, V11.5, V12, V12.5 and AMM, with the 10.5 workaround for each newer feature, sourced from Vectric's What's New pages.
---

Use this whenever a tutorial, forum post or video shows a feature. It tells Dwi whether his Aspire 10.514 has the feature and what to do instead.

## How to read the tables

- **"In Aspire 10.514?" = yes**: the feature arrived in V10.5 or earlier. Use it directly.
- **no**: the feature arrived later. Give the 10.5 path from the row, or say there is none.
- **Unknown** stays unknown. Do not guess.
- Upgrading is Dwi's decision (cost, licence). Do not offer it as the default answer.

## Where the details are

Full tables with sources and notes: attachment `REF_06_Version_Map.txt`.

## In 10.514 already (V10.5 additions)

Bitmap Tracing: select colors directly from 2D view, Chamfer Toolpath, Copy Models to Other Side, Ctrl+Drag Tool Database copy, Drag Snipping, Fewer Retracts and Plunges When Profiling, Improved Level Clipping Workflow, Improved Sharp Corner Offsetting, Job Templates, Merged Toolpath with Toolpath Templates, Moulding Clearance 2D Preview, Multi-Tool Pocketing, Optimized Link-Up Moves for Open Contours, Polyline Bezier Tool, Re-Calculate All Visible, Rectangle Corner Radius Tool, Save Last Vector is Nest Boundary Setting, Shape Creation: Blend Mode (Blend to Inner Vectors), Shape Creation: New Profiles (concave and smooth S profile), Thread Milling Toolpath, Toolpath Batch Saving (visible paths to multiple files), Toolpath Group Improvements, Toolpath Tab Auto Placement (avoid corners/curves)

## Not in 10.514: feature (version) and the 10.5 route

- **Multiple Sheet Support** (V11.0): Keep separate jobs/files for material types/sizes; duplicate/organize manually.
- **Spell Checker** (V11.0): Proofread text manually before toolpathing.
- **Swap Sides in 2-Sided Jobs** (V11.0): Reassign/transform geometry manually, then verify both sides and datum.
- **Online Post-Processor & Machine Management** (V11.0): Manage machine/post selection and tool data manually; validate installed post with supplier.
- **Delete Multiple Layers** (V11.0): Select and delete layers individually.
- **Resize Vectors Individually** (V11.0): Resize each vector separately rather than applying per-object sizing in one operation.
- **Text Kerning - Whole Line** (V11.0): Adjust individual letter spacing manually.
- **Component Brush Sculpting** (V11.0): Use available sculpting/modeling tools and manually build texture/detail.
- **3D Import Segmenting** (V11.0): Use external mesh slicing or split geometry in CAD, import slices separately.
- **Variable Thickness Relief Slicing** (V11.0): Create equal/manual slices in external CAD and verify fit individually.
- **Highlight Undercuts Imported 3D Model** (V11.0): Inspect model from multiple views or in external mesh software.
- **Re-Import 3D Models** (V11.0): Re-import and re-orient/scale manually; update component/toolpaths carefully.
- **Create Shape - Custom Profile** (V11.0): Use available standard profiles or build the shape with rails/components.
- **Create Shape - Sweep** (V11.0): Use Two Rail Sweep and vectors/components manually.
- **Rest Machining for Finish Toolpaths** (V11.0): Create separate successive finish passes/boundaries with smaller cutters; preview each.
- **3D Roughing - Avoid Machined Areas** (V11.0): Use standard roughing strategy and manually arrange passes/boundaries; inspect redundant cuts.
- **Chamfer Toolpath - Overcut & Cut Direction** (V11.0): Manually set profile offset/cutter geometry and choose direction where available; test on scrap.
- **Moulding Toolpath Templates** (V11.0): Create and recalculate moulding paths manually; reuse only template-supported settings.
- **3D Roughing - Raster Angle** (V11.0): Choose X or Y raster direction (V10.5 roughing options); change job orientation if appropriate.
- **Ramping on VCarve End Mills** (V11.0): Use conservative ramp-capable operations/toolpaths where available or staged clearance; verify the toolpath.
- **Define Circular Leads By Angle** (V11.55): Set lead distance manually and preview/test the entry.
- **Overscan for Laser Toolpathing** (V11.55): Adjust laser geometry/operation manually; add margin outside artwork and test burn.
- **New Laser Geometry Selector & Toolpath Templates** (V11.55): Select laser vectors manually and reuse settings by hand.
- **Twiddle while Simulating** (V11.5): Stop/finish preview, adjust camera, then re-run preview.
- **Toolpath Calculation Speed Improvements** (V11.5): Use existing calculation workflow; reduce complexity or calculate paths individually if needed.
- **Filler Nesting** (V11.55): Estimate quantity, nest manually, then fill remaining space with copies.
- **Freehand Drawing Tool** (V11.5): Draw Bezier/polyline vectors or trace bitmap manually.
- **Select Duplicates** (V11.5): Use visual/vector selection and delete duplicates manually.
- **Pre-populated File Templates** (V11.55): Create/save a job template manually with required stock setup.
- **Remote Tool Database** (V11.55): Export/share tool database by a controlled manual process; reconcile updates manually.
- **Tool Database Improvements (clickable notes links)** (V11.55): Store supplier URL as plain text in notes and open it manually.
- **Custom variables in tool geometry/tool naming** (V11.5): Encode manufacturer/coating/tool details manually in tool names/notes.
- **3D View Visual Improvements** (V11.5): Use the prior 3D view and lower resolution if performance is limited.
- **Opening of Vectric and third-party model/vector files** (V11.5): Open Aspire first, then use supported File > Import commands.
- **Support reading SVG files that contain images** (V11.5): Extract/import embedded bitmap separately and import vectors separately.
- **Machine & Toolpath Menu without a project** (V11.5): Open/create a temporary job to access machine/toolpath controls.
- **Sculpting over the full model and two-sided** (V11.5): Use prior component overlay workflow and inspect results by switching views.
- **Create Shape Preserving Sharp Internal Corners** (V11.5): Use vector editing/alternative profile, then repair corners manually.
- **Live manipulation of components in 3D view** (V11.5): Use component properties and numerical move/scale/rotate controls.
- **Replace Below Plane Dragging** (V11.5): Set plane position via prior dialog controls/numeric entry.
- **STL Import Speed Improvement** (V11.5): Import normally; reduce mesh complexity externally if performance requires it.
- **Level Deletion when it contains components** (V11.5): Move/delete components first, then remove the empty level.
- **Improved UI** (V12.0): Continue using the V10.5 panels/tabs and view controls.
- **New Theme** (V12.0): Use V10.5 theme/interface; no direct functional workaround.
- **Components Dropdown** (V12.0): Manage levels and visibility in the Component Tree.
- **Orthographic View Mode** (V12.0): Use standard 3D perspective/2D view controls.
- **View Control** (V12.0): Use mouse/keyboard and existing view toolbar.
- **View Toolbar** (V12.0): Toggle visibility through existing tabs/toolpath list/layer controls.
- **Sheet Dropdown** (V12.0): Switch sheets through the available sheet interface; if absent, manage separate jobs.
- **Unified Import** (V12.0): Use the specific File > Import command for each file type.
- **Sketch Carving** (V12.0): Use V-Carve/PhotoVCarve workflows where appropriate; not equivalent to automatic sketch carving.
- **VCarve Inlay Toolpath** (V12.0): Build plug/pocket with traditional V-carve geometry and toolpaths; manually mirror/adjust.
- **Keep-Out Zones** (V12.0): Keep clamps outside path manually; use safe Z, boundary vectors, and preview.
- **Four New 3D Shape Tools** (V12.0): Use the V10.5 Create Shape tool and component properties.
- **Create Angled Shape** (V12.0): Use older Create Shape/tilt and component editing controls.
- **Create Rounded Shape** (V12.0): Use older Create Shape profile and vectors.
- **Create Smooth Shape** (V12.0): Use standard profiles and manual sculpting.
- **Create Flat Plane** (V12.0): Use zero-plane/component tools and numeric tilt/fade controls.
- **3D Cross-Section Tool** (V12.0): Draw/import section vectors manually or extract cross-section in external CAD.
- **Drawing in the 3D View** (V12.0): Switch to 2D view for drawing operations.
- **Vectors in the 3D View** (V12.0): Inspect vectors in 2D view alongside the 3D preview.
- **3D Sketch Carving Preview** (V12.5): Preview using available toolpath preview methods; sketch carving itself is V12+ only.
- **Preview Surface Colour** (V12.5): Use existing material preview colour; manually visualize laminated surfaces.
- **Optimized Pocketing for Fewer Retracts** (V12.5): Use standard pocket strategy; optimize links/retracts manually and verify.
- **Acceleration-Aware Time Estimation** (V12.5): Use existing time estimates as rough guidance and calibrate with machine-run history.
- **Transfer toolpaths between sheets** (V12.5): Recreate/copy toolpaths manually on target sheet and verify geometry.
- **Laser Sketch Engraving** (V12.5): Use Laser Module workflows available for the installed version; no equivalent sketch-engraving workflow establ
- **Visual Toolpath Status** (V12.5): Recalculate/inspect toolpath list manually.
- **Sheet Specific Toolpaths** (V12.5): Manage toolpaths by sheet manually and verify active sheet before saving.
- **Tool inclusive naming** (V12.5): Name toolpaths manually with cutter ID/name.
- **Peck Drilling Visualization** (V12.5): Review drilling parameters and standard preview; verify peck behavior in controller/toolpath.
- **Vector editing in the 3D View** (V12.5): Switch to 2D for node/span editing; return to 3D to inspect.
- **Text creation in the 3D View** (V12.5): Create text in 2D view, then position/preview in 3D.
- **Fillet tool in 3D view** (V12.5): Switch to 2D or use existing vector fillet tool and inspect model.
- **Trim tool in 3D view** (V12.5): Trim vectors in 2D, then preview in 3D.
- **Edit Dimension objects** (V12.5): Recreate/edit dimensions in the prior dimension dialog and verify labels.
- **Smart part selection** (V12.5): Manually select/group vectors inside boundaries.
- **Duplicate Sheet with all contents** (V12.5): Copy contents and toolpaths manually to a new sheet/job.
- **Quick Node Editing with Shapes** (V12.5): Switch tools/modes manually to edit nodes.
- **Flexible Nesting Options** (V12.5): Use existing nesting workflow and manage sheet destination manually.
- **Polyline Enhancements** (V12.5): Use existing polyline form/coordinate entry; enter nodes manually.
- **Enhanced Plate Production** (V12.5): Create plate jobs/sheets manually and manage output separately.
- **WebP Support** (V12.5): Convert WebP to a supported bitmap format before import.
- **Color preserving Bitmap Fading** (V12.5): Use prior bitmap fading controls; accept prior appearance or edit externally.
- **Snap Grid and Guide lines in 3D view** (V12.5): Use 2D snap/grid or manual alignment, then inspect in 3D.
- **Re-sizeable Interface Elements** (V12.5): Use fixed interface layout and scroll/dropdown navigation.
- **Rotary Import Orientation** (V12.5): Set model orientation using the V10.5 import controls and inspect from multiple views.
- **Duplicate Layers** (V12.5): Copy layer objects manually to a new layer.
- **Drag and Drop Layer Management** (V12.5): Reorder/manage layers via existing controls.
- **Layer Filtering** (V12.5): Hide/show layers manually.
- **Quick Component Baking** (V12.5): Use existing component tree baking commands; open the relevant modeling tool/menu.

<p><br/></p>

<em>More in </em>*`REF_06_Version_Map.txt`****.*
