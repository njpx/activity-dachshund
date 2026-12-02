# Changelog

## 2026-12-02 — Colour-split edition

Added [meditating-dachshund-colour-split.blend](meditating-dachshund-colour-split.blend) and [meditating-dachshund-colour-split.3mf](meditating-dachshund-colour-split.3mf), made from the two-piece dog. The two-piece files are unchanged. The black, olive and cream areas are now separate glue-in parts, so only the tan markings are still painted onto the body.

| Piece | Size in print orientation, mm | Volume | How it was made |
| --- | --- | ---: | --- |
| Body | 85.73 × 83.23 × 132.66 | 366.85 cm³ | Dog minus the four recess cutters |
| Nose | 16.2 × 13.1 × 7.1 | 0.72 cm³ | Cut off at the plane of the nose's colour boundary, which is flat to within ±0.7 mm; prints on its flat back |
| Headband front / back | 63.0 × 31.8 × 13.5 and 63.0 × 30.8 × 13.5 | 4.42 / 4.74 cm³ | Ring between two flat edges at −6.1 and +7.4 mm along the band axis, covering the old raised band; split front and back because a closed ring cannot pass over the crown; prints standing on its forehead edge |
| Wristband left / right | 15.9 × 14.9 × 9.25 and 15.7 × 15.1 × 8.95 | 0.41 / 0.36 cm³ | C-shaped cuffs over the visible 200° and 214° of each wrist, 1.7 and 1.6 mm thick; the rest of each band is buried against the chest and other paw and stays in the body |
| Cushion | 91.79 × 90.55 × 17.35 | 110.08 cm³ | Unchanged |

Assembly details:
- **Recesses:** the headband and cuff recesses go 1 mm below the surrounding surface, with 0.15 mm clearance on every side.
- **Nose:** it glues onto a flat face. Matching 1.9 mm holes, 3 mm deep in the nose and 4 mm in the face, take a piece of 1.75 mm filament as a locating pin.
- **Cuffs:** each cuff wraps 0.29 mm (left) and 0.17 mm (right) past halfway round the wrist, so it flexes slightly as it snaps on.

The headband and cuffs are built parametrically from the measured surfaces. Offsetting the scanned surface folded it into tens of thousands of self-intersections, so that approach was dropped.

Checks:
- Every piece is watertight with zero self-intersections. Boolean intersection found 0 mm³ of overlap between each part and the body.
- The body keeps 65 zero-area needle triangles along straight cut seams. They have no effect on printing.
- Only the body needs supports. The headband halves, cuffs and nose have no overhangs steeper than 45°, apart from the 2.8 mm² roof of the nose's pin hole.
- Reopened the saved scene. The assembled pieces and their loose copies share meshes, and all three textures are packed.

The Bambu project has one plate per colour and uses the app-tested settings of the multicolour project:
- Plate 1 holds the body, painted brown with the tan markings, with PETG as the support interface.
- Plate 2 holds the cushion and both headband halves in olive.
- Plate 3 holds the two cuffs in cream.
- Plate 4 holds the nose in black.

The command-line slicer confirmed each plate's filaments. Bambu Studio 2.8.2 opened the project and sliced all plates with no errors or warnings. Plate 1 takes 18 h 10 min and 367.5 g in the app, compared with 28 h 30 min and 520.6 g for the one-piece painted dog. Its brown/tan colour changes fall from about 950 to 551. The command-line slicer, which excludes filament-change time, gives these times:
- Plate 1: 6 h 24 min.
- Plate 2: 49 min and 43 g.
- Plate 3: 4 min and 0.9 g.
- Plate 4: 3 min and 0.6 g.

## 2026-12-02 — Multicolour project rebuilt in Bambu Studio's own layout

The previous fix still failed in the Bambu Studio app with "Purge volumes matrix do not match to the correct size", even though the command-line slicer accepted it. The app stores each filament's settings once per X2D extruder variant (36 values for six filaments), together with filament IDs and a list of settings changed from the system presets. [meditating-dachshund-two-piece-multicolor.3mf](meditating-dachshund-two-piece-multicolor.3mf) had six values, blank IDs and an empty change list. The app therefore reset the purge table to zero, could not recalculate it, and dropped the support settings back to the preset's "off".

The settings are now written in the app's layout, using an app-saved six-filament X2D project as the template:
- Filament values are taken from the stock Bambu PLA Basic and PETG Basic presets (IDs GFA00 and GFG00).
- Process values are taken from the stock 0.20mm Standard @BBL X2D preset.
- Only two overrides are listed: supports on, and filament 6 (PETG) as the support interface.
- The purge table holds Bambu Studio's own recalculated volumes for both nozzles. Changes to or from PETG are 650 mm³.

Opened the file in Bambu Studio 2.8.2. The purge table loaded with values, supports were ticked, and plate 1 sliced with no errors or warnings, using PETG for the support interface. The app estimates 1 d 4 h 30 min and 520.6 g for plate 1 with every filament on the main nozzle, because the AMS was not synced. The command-line slicer, which excludes filament-change time, gives 8 h 55 min with 950 colour changes. Plate 2 takes about 37 min.

## 2026-12-02 — Fixed purge table and full black nose in the multicolour project

Bambu Studio refused to slice [meditating-dachshund-two-piece-multicolor.3mf](meditating-dachshund-two-piece-multicolor.3mf) with "Purge volumes matrix do not match to the correct size". The X2D has two nozzles, so the project needs a 6 × 6 purge table and a purge multiplier for each nozzle. The file had only one of each. It now has 72 purge values and two multipliers, so the "partial purging volume set to 0" warning is also gone.

The nose had brown patches on its upper left side, where baked highlights in the texture made the dark nose read as coat. The nose was repainted from the texture's dark area and the gaps along its edge were filled. It is now one black area of about 329 mm² (previously 290 mm²), matching the nose dome in the texture. 10,465 dog triangles are black.

Bambu Studio 2.8.2 sliced both plates from the command line with no errors. Plate 1 takes about 9 h 29 min with 957 colour changes, and plate 2 takes 41 min. Both estimates are for one nozzle. Supports remain on (tree, PETG interface).

## 2026-12-02 — Multicolour Bambu Studio print project

Added [meditating-dachshund-two-piece-multicolor.3mf](meditating-dachshund-two-piece-multicolor.3mf), a Bambu Studio project for the X2D 0.4 mm nozzle with the 0.20 mm Standard profile on a Textured PEI plate. Every dog triangle is colour-painted from the coat texture into these filament slots:

| Slot | Filament | Used for |
| ---: | --- | --- |
| 1 | Brown PLA | Coat |
| 2 | Tan PLA | Muzzle, cheeks, eyebrows, chest, belly, paws, feet |
| 3 | Olive PLA | Headband and cushion |
| 4 | Cream PLA | Wristbands |
| 5 | Black PLA | Nose |
| 6 | PETG Basic | Support interface |

Colours were classified by hue and brightness so baked shading and highlights don't count as markings. Patches under 6 mm² were merged into their surroundings, and the nose was selected from its tip. Plate 1 holds the dog and plate 2 the olive cushion. Tree supports print their base in brown PLA and their interface in PETG. The PLA and PETG slots use the fully resolved stock Bambu PLA Basic and PETG Basic presets. Bambu Studio assigns nozzles automatically ("Auto For Flush").

Bambu Studio 2.8.2 re-sliced the saved file from the command line with all filaments on one nozzle. Plate 1 took about 9 h 16 min with 926 colour changes and about 241 g of filament including purge. Plate 2 took 41 min with about 40 g of olive. No warnings. The command line cannot redraw the file's preview images, so re-slice in Bambu Studio with the printer and AMS synced so it can split filaments across both nozzles. The plain [two-piece 3MF](meditating-dachshund-two-piece.3mf) remains for other slicers.

## 2026-12-02 — Smoother dog body

Smoothed the scanned surface noise on the dog in the [two-piece Blender scene](meditating-dachshund-two-piece.blend), [textured GLB](meditating-dachshund-two-piece.glb), and [print plate](meditating-dachshund-two-piece.3mf). The fine streaks and mottling on the ears, back, cheeks, and body are gone, along with most small pits. Creases sharper than about 24°, such as the eyelids, smile, nostrils, paw creases, cap fold, and ear edges, were protected. The wristbands, a margin around them, and the flat base were left as built. Vertices moved only along their normals, so the texture stays in place, and the broad drift from smoothing was removed afterwards. 99% of vertices moved less than 0.08 mm and none moved more than 0.19 mm. The coat material, including its normal map, is unchanged. Repaired the touching surfaces this created in tight leg creases.

The dog measures **85.73 × 88.80 × 132.66 mm** with 599,466 triangles, and its volume is 377.17 cm³ (previously 377.00 cm³). Reopened the scene and re-imported the GLB. The mesh is watertight, with zero self-intersections and zero zero-area faces. In the 3MF, every edge of both objects has two faces. Bambu Studio sliced the plate on the X2D 0.4 mm, 0.20 mm Standard profile in 663 layers, about 3 h 15 min. With supports disabled, it gives the same floating-regions warning for the dog.

## 2026-12-02 — One-piece edition kept as a Blender scene only

Kept [meditating-dachshund-clean.blend](meditating-dachshund-clean.blend) at the user's request and removed its GLB and 3MF exports from the project. The scene is unchanged from commit `5a13405`. The two-piece files are unaffected.

## 2026-12-02 — Rebuilt clean wristbands

Replaced both scanned wristbands with clean modelled bands in the [two-piece Blender scene](meditating-dachshund-two-piece.blend), [textured GLB](meditating-dachshund-two-piece.glb), and [print plate](meditating-dachshund-two-piece.3mf). The old bands had notched, wavy rims and cream paint bleeding onto the fur. Each new band follows the fitted forearm axis and the old band's taper, with straight rims and 0.3 mm rounded top edges. It sits about 0.1 mm proud of the old band surface and was fused into the dog with a boolean union, so the dog stays one solid. The left band is 9.25 mm wide and the right band is 8.95 mm wide, about 0.85 mm wider than before so they cover the old ragged rims. The bands use a new flat **Cream Wristband** material, like the cushion's flat olive. Repainted a 1.3 mm strip of fur texture beside each rim with the neighbouring fur colour and flattened the scanned normal map there. From above, the paw-side rims now show a crisp edge where the old bands blended into the paws.

Also repaired 12 small self-intersections around the ears, cap, arms, and legs, plus 3 degenerate slivers under the dog, moving no point more than 0.03 mm.

| Part | Dimensions in mm, width × depth × height | Triangles |
| --- | --- | ---: |
| Dog | 85.73 × 88.79 × 132.65 | 599,466 (65,618 cream) |
| Cushion | 91.79 × 90.55 × 17.35 | 56,832 |

Reopened the saved scene and re-imported the GLB. The dog is one watertight mesh shared by the assembled and loose copies. It has zero self-intersections and zero zero-area faces, and its volume is 377.0 cm³. All three textures are packed. In the 3MF, every edge of both objects has two faces, and both pieces sit at Z = 0. The 3MF tags the wristband triangles with a cream base material, the rest of the dog with brown and the cushion with olive. Bambu Studio sliced both parts with the X2D 0.4 mm nozzle, 0.20 mm Standard profile, and Bambu PLA Basic: 663 layers, about 3 h 15 min. With supports disabled, it warns that the dog has floating regions.

## 2026-12-02 — Smoother cream wristbands

Refined the raised rims on both wrists in the [two-piece Blender scene](meditating-dachshund-two-piece.blend), [textured GLB](meditating-dachshund-two-piece.glb), and [print plate](meditating-dachshund-two-piece.3mf). The largest local mesh adjustment was 0.503 mm. Filtered the color texture and softened the scanned normal detail locally around the cream edges. The assembled and loose dogs share the revised mesh. The assembled height is 150.001 mm.

Inspected both wrists under angled light. Reopened the saved files and compared the dog’s triangle coordinates and texture across all three formats. Bambu Studio sliced the two manifold parts with the X2D 0.4 mm nozzle and 0.20 mm Standard profile. The dog still triggers an overhang warning with supports disabled.

## 2026-12-02 — Blender layout for inspecting split parts

Set the opening view in [the two-piece Blender scene](meditating-dachshund-two-piece.blend) to show the assembled figure at the back and both loose parts on the ground in front. The dog sits on the left and the cushion on the right. Reopened the saved scene data and verified four objects in the collection and view layer, sharing two meshes. The printable 3MF contains one of each physical piece.

## 2026-12-02 — Separate dog and smooth cushion

Added [an editable assembly](meditating-dachshund-two-piece.blend), [a textured GLB](meditating-dachshund-two-piece.glb), and [a print plate with two independent objects](meditating-dachshund-two-piece.3mf). The original one-piece edition remains available. The new cushion has an untextured olive material, a rounded elliptical rim, and flat top and bottom faces. The mating plane is 17.35 mm above the assembled base. The dog has a flat underside for printing and gluing.

| Part | Dimensions in mm, width × depth × height | Triangles |
| --- | --- | ---: |
| Dog | 85.73 × 88.78 × 132.65 | 543,202 |
| Cushion | 91.79 × 90.55 × 17.35 | 56,832 |

Reopened the Blender data and checked both scene objects, their mesh coordinates, face indices, and material assignments. The dog’s seat lies wholly inside the cushion’s flat top. Inspected assembled and separated previews from the GLB. Bambu Studio 2.8.2 identified each 3MF object as one manifold part and sliced both on the X2D 0.4 mm Standard 0.20 mm profile. With supports disabled it flagged overhangs on the dog. Physical print testing is pending.


## 2026-12-02 — Flat print base for the meditating dachshund

Flattened the recessed cushion underside to Z = 0 in [the Blender scene](meditating-dachshund-clean.blend), [the GLB](meditating-dachshund-clean.glb), and [the one-piece print file](meditating-dachshund-clean.3mf). The bed contact measures **86.50 × 84.16 mm** and covers **5,702 mm²**. The rounded side blends into the flat base within the lowest 4.8 mm. The flat area uses a smooth brown sampled from the original underside. Overall dimensions are **91.786 × 90.550 × 150.001 mm**.

Reopened all three files for a geometry comparison and matched all 722,104 triangles and their texture coordinates. The contact surface has one perimeter and no holes. Horizontal sections at 0.10 and 0.20 mm each form one closed outline. Bambu Studio 2.8.2 sliced the 3MF as one manifold part in 750 layers using the X2D 0.4 mm nozzle and 0.20 mm Standard profile. Its support-disabled test flagged overhangs higher on the figure.

## 2026-12-02 — One-piece 3MF print export

Exported [meditating-dachshund-clean.3mf](meditating-dachshund-clean.3mf) from the restored Blender scene. The figure sits upright on its cushion and measures **91.786 × 90.550 × 150.004 mm**. Reopened the 3MF with lib3mf and verified all 722,104 triangles against the scene, the embedded coat texture against the GLB, and the base at Z = 0.

PrusaSlicer 2.9.4 reported one manifold part and generated 750 layers in a test slice with a 0.4 mm nozzle, 0.20 mm layers, organic supports, and a 5 mm brim.

## 2026-12-02 — Returned to the one-piece figure

Retired the eleven-part edition from the project. The full [Blender scene](meditating-dachshund-clean.blend) and [GLB export](meditating-dachshund-clean.glb) match the preferred pre-split revision `7f2f761` byte for byte. Reopened both in Blender and confirmed one mesh with 722,104 triangles, three embedded textures, and dimensions of **91.786 × 90.550 × 150.004 mm**.

## 2026-12-02 — Restored the preferred surface

Restored [meditating-dachshund-clean.blend](meditating-dachshund-clean.blend) and [meditating-dachshund-clean.glb](meditating-dachshund-clean.glb) from `c66482c` at the user's request. Both files match that revision byte for byte, including the original coat shading and the 722,104-triangle mesh. The figure measures **91.786 × 90.550 × 150.004 mm** (width × depth × height).

## 2026-12-02 — Smoother meditating dachshund

Smoothed the printable surface in [meditating-dachshund-clean.blend](meditating-dachshund-clean.blend) and [meditating-dachshund-clean.glb](meditating-dachshund-clean.glb). Matching close-ups under angled light show reduced rippling on the arm and ear while the paw creases and cuff remain distinct. Set the coat's normal-map strength to zero. All three texture images remain packed in the scene and embedded byte-for-byte in the GLB.

Repaired a small self-intersecting patch where the leg meets the base. Reopened the scene and imported the export in Blender 5.3.0. Each contains one connected, watertight mesh with **722,072 triangles** and measures **91.786 × 90.550 × 150.004 mm** (width × depth × height). Both passed checks for consistent winding, positive face area, and zero self-intersections. Across 100,000 sampled vertices from the previous figure, 99% were within 0.147 mm of the revised surface.

## 2026-12-02 — Meditating Dachshund

Created the first editable Blender scene and textured GLB from `tmp/meditating dog 3d model.glb`. The cleanup welded coincident vertices, repaired 606 zero-area triangles, and simplified the surface for editing. The source GLB remains available locally.

| Measurement | Source | Cleaned |
| --- | ---: | ---: |
| Triangles | 4,814,646 | 722,104 |
| Height | 150.000 mm | 150.004 mm |
| Zero-area triangles | 606 | 0 |
| Connected components | 1 | 1 |

Reopened the scene in Blender 5.2.1 LTS. The cleaned figure measures **91.786 × 90.550 × 150.004 mm** (width × depth × height). Mesh checks found zero non-manifold vertices and consistent winding. In the exported GLB, every geometric edge has two incident faces and all three embedded texture images match the originals byte for byte.

A shape comparison sampled 100,000 source vertices against the cleaned surface. The 99th-percentile distance was 0.004 mm and the largest sampled distance was 0.096 mm.

Added the [setup and transfer guide](README.md) and [project instructions](AGENTS.md). The finished files are [meditating-dachshund-clean.blend](meditating-dachshund-clean.blend) and [meditating-dachshund-clean.glb](meditating-dachshund-clean.glb) at the repository root. Git ignores temporary inputs and Blender numbered save versions.
