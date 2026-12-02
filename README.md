# Activity Dachshund

A Blender project for dachshund figures, keychains, inhaler cases, and clickers. Finished Blender scenes and cleaned GLB exports live at the repository root for version control. The ignored `tmp/` folder holds incoming models and temporary work.

## Start on another computer

Install Blender (the first scene was verified with **5.2.1 LTS**) and clone the repository. A clone includes the model revisions that have been committed and pushed.

```sh
git clone https://github.com/njpx/activity-dachshund.git
cd activity-dachshund
```

Open [meditating-dachshund-clean.blend](meditating-dachshund-clean.blend) to edit the figure. Its textures are packed. To use the cleaned model in another application, import [meditating-dachshund-clean.glb](meditating-dachshund-clean.glb). Both files contain the 150 mm meditating figure.

## Print the 11-part figure

Extract the [STL print pack](meditating-dachshund-print-stls.zip) and import the pieces in millimetres. The archive groups them by filament color. The [illustrated print guide](meditating-dachshund-print-guide.md) covers bed placement, supports, and assembly. To edit the parts in their assembled positions, open [the split Blender scene](meditating-dachshund-print-parts.blend) or import [the split GLB](meditating-dachshund-print-parts.glb).

## Add a model

1. Create `tmp/` beside this README if needed. Place the incoming GLB there.
2. Inspect the scale, pose, materials, and mesh in Blender. Repair defects while preserving the design.
3. Pack textures using **File → External Data → Pack Resources** and save the editable scene at the repository root. Export the cleaned GLB beside it with the same base name. Use zero numbered save versions for project saves.
4. Reopen the results, check the dimensions, geometry and materials, and record the filenames and checks in [CHANGELOG.md](CHANGELOG.md).
5. Include the root scene, export, and documentation in the project commit. Keep `tmp/` ignored.

See [AGENTS.md](AGENTS.md) for project conventions.
