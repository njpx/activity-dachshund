# Activity Dachshund

A Blender project for dachshund figures, keychains, inhaler cases, and clickers. Finished Blender scenes and cleaned GLB exports live at the repository root for version control. The ignored `tmp/` folder holds incoming models and temporary work.

## Separate dog and cushion

Open the [two-piece Blender scene](meditating-dachshund-two-piece.blend) to see the assembled figure at the back, with the loose dog on the front left and the cushion on the front right. Each loose piece shares its mesh with the corresponding assembled piece, so mesh edits appear in both. The [two-piece GLB](meditating-dachshund-two-piece.glb) preserves the textured dog, its flat cream wristbands, and the smooth olive cushion.

For printing, open the [two-object 3MF](meditating-dachshund-two-piece.3mf) at 100% scale. Both pieces sit on their flat faces, side by side. The wristband triangles carry a separate cream base material for multi-colour painting. The dog rests directly on the cushion’s flat top. The cushion sliced without supports on the X2D 0.4 mm profile. Check supports under the dog’s overhangs.

## Start on another computer

Install Blender (the first scene was verified with **5.2.1 LTS**) and clone the repository. A clone includes the model revisions that have been committed and pushed.

```sh
git clone https://github.com/njpx/activity-dachshund.git
cd activity-dachshund
```

Open [meditating-dachshund-clean.blend](meditating-dachshund-clean.blend) to edit the figure. Its textures are packed. To use the cleaned model in another application, import [meditating-dachshund-clean.glb](meditating-dachshund-clean.glb). Both files contain the 150 mm meditating figure.

To print the figure in one piece, open [meditating-dachshund-clean.3mf](meditating-dachshund-clean.3mf) in your slicer at 100% scale. The figure is upright with the cushion on the bed. Select your printer and filament before slicing.

## Add a model

1. Create `tmp/` beside this README if needed. Place the incoming GLB there.
2. Inspect the scale, pose, materials, and mesh in Blender. Repair defects while preserving the design.
3. Pack textures using **File → External Data → Pack Resources** and save the editable scene at the repository root. Export the cleaned GLB beside it with the same base name. Use zero numbered save versions for project saves.
4. Reopen the results, check the dimensions, geometry and materials, and record the filenames and checks in [CHANGELOG.md](CHANGELOG.md).
5. Include the root scene, export, and documentation in the project commit. Keep `tmp/` ignored.
6. Push the current branch to GitHub after every commit so the files are available from the repository.

See [AGENTS.md](AGENTS.md) for project conventions.
