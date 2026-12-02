# Changelog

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
