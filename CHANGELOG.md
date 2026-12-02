# Changelog

## 2026-12-02 — Eleven-part print edition

Created [meditating-dachshund-print-parts.blend](meditating-dachshund-print-parts.blend) and [meditating-dachshund-print-parts.glb](meditating-dachshund-print-parts.glb) from the restored figure. The assembly measures **91.786 × 90.550 × 150.004 mm**. The print edition follows the ear folds, cuff rims, headband edges, and cushion crease. It has two offset seat pegs, relieved glue joints, and a flat cushion underside with about 5,725 mm² of bed contact. A local repair closed a small folded patch near the foot on the print derivative.

Reopened the Blender scene and imported the GLB in Blender 5.3.0. Both had 11 connected, watertight solids with consistent winding, positive face areas, and zero detected self-intersections. All three packed texture images match the master GLB byte for byte. Digital fit checks sampled the assembly and eight withdrawal distances along each fitting direction.

The [print pack](meditating-dachshund-print-stls.zip) contains 11 individually oriented millimetre STLs, an [assembly guide](meditating-dachshund-print-guide.md), and a [parts illustration](meditating-dachshund-parts.jpg). Reopened and checked the STL meshes and sliced each in PrusaSlicer 2.9.4. With 0.20 mm layers and a 0.4 mm nozzle, organic supports used an estimated 13.8 cm³ across the set. Physical print and fit testing are pending.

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
