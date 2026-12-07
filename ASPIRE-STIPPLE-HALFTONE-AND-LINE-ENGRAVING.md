---
name: Aspire Stipple, Halftone and Line Engraving
description: NeilMakes-style stipple, dot halftone, variable-width line, wave and op-art V-carving for Dwi's TPM 1325 in Aspire 10.5, with the DEG generator, PhotoVCarve, templates, gadget R0 and the calibration coupon.
---

Use this when Dwi wants engraved art made of dots or lines (stipple portraits, halftone hole panels, line portraits, wave grooves, optical illusions) or wants a photo turned into such a design.

## Research summary (30 Nov 2026)

- NeilMakesStencils (Etsy, 828 items, 277 animals), [artstencils.co.uk](http://artstencils.co.uk) and NeilMakesCNC (Etsy) are all Neil Southwood (neil_makes_, Sherborne, UK).
- Stencils: Mylar "stipple art", about 300 mm. Style: white dots on black, near-uniform dot size, density follows tone, dot chains along edges.
- CNC files (listing 4588829383 "Geometric Optical Illusion CNC Project"): ZIP with SVG, DXF, 4000 px PNG and inverted PNG. Made with his own software, tested in VCarve Pro. His instruction: import the vector, make a **V-Carve** toolpath with a flat of about 5 mm. About 2 to 3 hours of machining.
- Licence (Small Batch): up to 25 physical pieces, no online sales of physical products, attribution, no redistribution of files.
- Every style is plain vectors (circles, closed ribbons) cut by V-Carve. Depth follows width: depth = (width / 2) / tan(angle / 2). With V90, depth = half the width.

## Pick the route

<table><tbody><tr><th width="220" cell-bg-color="grey"><p><strong>Family</strong></p></th><th width="220" cell-bg-color="grey"><p><strong>Make it with</strong></p></th><th width="220" cell-bg-color="grey"><p><strong>Machine route</strong></p></th></tr><tr><td width="220"><p><span>Dots / halftone / stipple</span></p></td><td width="220"><p><span>DEG </span><code>halftone</code><span>, </span><code>stipple</code><span>, </span><code>phyllo</code><span>, </span><code>dots</code></p></td><td width="220"><p><span>direct G-code or Aspire V-Carve</span></p></td></tr><tr><td width="220"><p><span>Variable-width lines</span></p></td><td width="220"><p><span>DEG </span><code>lines</code><span>, or </span><strong>Photo V-Carve Toolpath</strong><span> Raster</span></p></td><td width="220"><p><span>direct G-code, V-Carve or PhotoVCarve</span></p></td></tr><tr><td width="220"><p><span>Wave / ripple / op-art lines</span></p></td><td width="220"><p><span>DEG </span><code>lines</code><span> with amp or ripple, gadget R0, or PhotoVCarve </span><strong>Selected Vectors</strong></p></td><td width="220"><p><span>direct G-code or V-Carve</span></p></td></tr><tr><td width="220"><p><span>Line-art to trace (fingerprint, zebra, contour, woodcut, typography)</span></p></td><td width="220"><p><span>DEG </span><code>trace</code></p></td><td width="220"><p><span>Aspire V-Carve only, Flat Depth about 3 mm</span></p></td></tr></tbody></table>

<p><br/></p>

Aspire 10.5 has no stipple generator. **PhotoVCarve** is the only built-in image-to-carving tool (Raster, Hatch, Selected Vectors). CorelDRAW has no vector stipple feature: open the DEG SVG, or use Halftone bitmap conversion plus PowerTRACE (rough, many nodes).

## Geometry rules (DEG guarantees them)

- mm, origin = bottom-left of the design, DXF R12 layer `VCARVE` (CIRCLE and closed POLYLINE).
- Border in a separate `_BORDER.dxf` on layer `BORDER_DO_NOT_CARVE`: never V-Carve it, a full box carves the whole background.
- Dots keep at least 0.6 mm of material between holes. Line ribbons are capped by the distance to the neighbouring lines minus 0.5 mm, so they never overlap. Overlapping closed vectors break V-Carve: **Weld** them first if Dwi edits by hand.
- V-bit diameter must cover the widest feature (V90 12.7 mm covers 12.7 mm wide, 6.35 mm deep).

## Route A: Aspire V-Carve from the DXF

1. **File > New**, **Job Setup**: **Single Sided**, size = panel, measured thickness, **Z Zero** on **Material Surface**, **XY Datum** bottom-left, mm.
2. **File > Import > Import Vectors**, pick the DEG DXF. Move the vectors if the panel is larger than the design and note the offset.
3. **Material Setup**: safe Z (example 8 mm).
4. **V-Carve / Engraving** toolpath: **Start Depth** 0, V-bit 90 from the Tool Database, **Flat Depth** per the table, **Use Clearance Tools** only for wide trace areas. Select vectors with **Edit > Vector Selector** (layer `VCARVE`) and tick **Associate with toolpath**.
5. **Calculate**, **Preview Toolpaths**, **Toolpath Summary**, **Save Toolpaths** with Dwi's post.

<p><br/></p>

<table><tbody><tr><th width="220" cell-bg-color="grey"><p><strong>Design</strong></p></th><th width="220" cell-bg-color="grey"><p><strong>Tool</strong></p></th><th width="220" cell-bg-color="grey"><p><strong>Flat Depth</strong></p></th><th width="220" cell-bg-color="grey"><p><strong>Clearance</strong></p></th></tr><tr><td width="220"><p><span>Dots, stipple, halftone</span></p></td><td width="220"><p><span>V90</span></p></td><td width="220"><p><span>off</span></p></td><td width="220"><p><span>no</span></p></td></tr><tr><td width="220"><p><span>Line ribbons</span></p></td><td width="220"><p><span>V90 (V60 for thin lines)</span></p></td><td width="220"><p><span>off</span></p></td><td width="220"><p><span>no</span></p></td></tr><tr><td width="220"><p><span>Traced line-art</span></p></td><td width="220"><p><span>V90</span></p></td><td width="220"><p><span>3 mm (Neil: about 5 mm)</span></p></td><td width="220"><p><span>End Mill 3.175 mm where wide</span></p></td></tr><tr><td width="220"><p><span>Very fine typography / fingerprint</span></p></td><td width="220"><p><span>V60, or scale the design up</span></p></td><td width="220"><p><span>2 to 3 mm</span></p></td><td width="220"><p><span>no</span></p></td></tr></tbody></table>

<p><br/></p>

Starting values only, untested on the TPM 1325: 18 000 rpm, feed 2 500 mm/min, plunge 700 to 800 mm/min. First coupon: feed 1 500, plunge 600.

## Route B: PhotoVCarve

1. **Import Bitmap**, size it, select it, open **Photo V-Carve Toolpath**.
2. **Start Depth** 0, **Max Carving Depth** (V90 2 mm = 4 mm max line width), **Stepover Retract** 2 mm.
3. **Strategy**: **Raster** with **Line Angle** (90 vertical, -35 diagonal), **Hatch** (about twice the time), or **Selected Vectors** with guide lines (DEG wave/ripple guide DXFs or a **Vector Texture**). Select the bitmap and the vectors together (Shift).
4. **Line Spacing** 100% is dense; higher is faster with less detail.
5. Dark image areas become wider grooves (V10 tutorial). For a black panel where grooves must read light, invert the photo first. An invert option in the 10.514 form is not confirmed.

## Route C: direct G-code from DEG

- Files: `gcode/<name>_V90.nc` and `<name>_V90_AIRCUT_Zplus10.nc`. G21 G90 G17, G0/G1 only, M3 S18000, M5, M30, comments in brackets. X0 Y0 = bottom-left of the design, Z0 = top of the finished surface.
- Gate, never skipped: load and check the controller preview, then AIRCUT, then coupon C1 on scrap, then the real panel. If the controller rejects the file, use Route A and Aspire's post.
- DEG checks every file: XY inside the design, Z within the limit, spindle on before the first cut, M5 and M30, and a virtual V-bit re-carve compared with the design (IoU about 1.0 for dots, 0.91 to 0.95 for lines at 4 px/mm, limited by raster resolution).

## Coupon C1 (200 x 80 mm)

Top row: dots 1 to 8 mm, left to right. Middle: width ramp 0.4 to 5.4 mm. Bottom: 3 mm wave, amplitude 4, wavelength 30. Measure the real dot sizes: a constant shortfall means a Z0 error or a flat V-bit tip. Where the ramp starts to show is the smallest usable width.

## Save as templates

- **Toolpaths > Templates > Save Selected Toolpath as Template** or **Save All Visible Toolpaths as Template**. Reuse with **Toolpaths > Templates > Load Template...** and recalculate.
- **File > Save As Template** makes a `.CRVT` job template. Start orders with **File > New File from Templates**, import the new DXF to `VCARVE`, recalculate, then **File > Save As** a separate `.crv`.

## Gadget DEG Optical Patterns R0 (untested in Aspire)

- Draws **Bulge dots** (magnified hex ball) or **Ripple lines** on layer `DEG_VCARVE`. It does not read photos.
- Install: **File > Open Application Data Folder**, open **Gadgets**, copy the `DEG_Optical_Patterns` folder, restart Aspire, run it from **Gadgets**. Job in mm with XY datum bottom-left.
- Defaults: dots pitch 7, max 6.3, min 0.9, strength 0.42. Lines pitch 5, max 4.5, min 0.35, amplitude 3.2, wavelength 34.
- Host calls come from public V10.x gadgets. Only a block check and a Python mirror were run, so test it on an empty job first.

## DEG generator (Python 3, numpy, opencv-python, pillow, scipy)

- Quick: `python deg.py --image photo.jpg --preset stipple_neil --width 400 --carve light`. `--carve light` cuts the bright parts (black panel), `--carve dark` cuts the dark parts (white panel). `--vbit 60` for V60.
- Presets: `stipple_neil`, `stipple_sized`, `halftone_hex`, `phyllo`, `lines_vertical`, `lines_diagonal`, `wave_lines`, `trace_lineart`.
- Batch: `python deg.py --batch deg_batch_samples.json --src src --out out`. Outputs per job: DXF, SVG, `_BORDER.dxf`, V-carve preview PNG, `_info.json`, and G-code for dots and lines.
- Ask before installing Python packages on Dwi's PC.

## Materials and finish

- Carve light: MDF painted matt black before carving, or black-faced board. Grooves show light MDF. Clear coat after.
- Carve dark: white melamine or white paint. Fill the grooves with black paint, then sand or wipe the face.
- Surface the spoilboard: 0.2 mm of Z error changes a V90 dot by 0.4 mm.

## Copyright

Designs rebuilt from other people's images (watermarked art, celebrity portraits) are for practice and machine tests only. For sale, use original art or get permission. Bought NeilMakesCNC files follow his Small Batch licence.

## Attachment

`DEG_Generator_R1_1.zip`: `generator/` (`deg.py`, presets, sample batch, lion source, .bat files, README), `gadget/` (Lua + HTML, README, Python mirror, previews), `guides_photovcarve/` (wave and ripple guide DXFs), `coupon/` (C1 DXF, SVG, preview and G-code).
