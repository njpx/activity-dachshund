# Activity Dachshund

A Blender project for dachshund figures, keychains, inhaler cases, and clickers. Finished Blender scenes and cleaned GLB exports live at the repository root for version control. The ignored `tmp/` folder holds incoming models and temporary work.

## Separate dog and cushion

Open the [two-piece Blender scene](meditating-dachshund-two-piece.blend) to see the assembled figure at the back, with the loose dog on the front left and the cushion on the front right. Each loose piece shares its mesh with the corresponding assembled piece, so mesh edits appear in both. The [two-piece GLB](meditating-dachshund-two-piece.glb) preserves the textured dog, its flat cream wristbands, and the smooth olive cushion.

For printing, open the [two-object 3MF](meditating-dachshund-two-piece.3mf) at 100% scale. Both pieces sit on their flat faces, side by side. The wristband triangles carry a separate cream base material for multi-colour painting.

For a multicolour print on a Bambu printer, open the [multicolour project](meditating-dachshund-two-piece-multicolor.3mf) in Bambu Studio. Plate 1 is the painted dog: brown, tan, olive, cream and black PLA, with PETG as the support interface (slot 6). Plate 2 is the olive cushion. Sync the AMS, map each slot to a spool (slots may share a spool), use a Textured PEI plate, and slice before printing. The dog rests directly on the cushion’s flat top. The cushion sliced without supports on the X2D 0.4 mm profile. Check supports under the dog’s overhangs.

## Colour-split edition

The [colour-split Blender scene](meditating-dachshund-colour-split.blend) shows the assembled figure at the back and every printable piece in front, lying in its print orientation:
- **Body:** brown with painted tan markings.
- **Nose:** black.
- **Headband:** olive, in front and back halves.
- **Wristband cuffs:** cream, one per wrist.
- **Cushion:** olive.

Each small part sits in a recess in the body with 0.15 mm of clearance for glue. The cuffs snap over the wrists. The nose lines up on a pin: push a 2 cm piece of 1.75 mm filament into the 1.9 mm holes in the nose and the face.

Open the [colour-split Bambu project](meditating-dachshund-colour-split.3mf) in Bambu Studio. It has one plate per colour:

| Plate | Pieces | Filament |
| ---: | --- | --- |
| 1 | Body | Slot 1 brown and slot 2 tan, with slot 6 PETG as the support interface |
| 2 | Cushion and both headband halves | Slot 3 olive |
| 3 | Both wristband cuffs | Slot 4 cream |
| 4 | Nose | Slot 5 black |

## Start on another computer

Install Blender (the first scene was verified with **5.2.1 LTS**) and clone the repository. A clone includes the model revisions that have been committed and pushed.

```sh
git clone https://github.com/njpx/activity-dachshund.git
cd activity-dachshund
```

Open [meditating-dachshund-clean.blend](meditating-dachshund-clean.blend) to edit the one-piece 150 mm figure. Its textures are packed. Only the Blender scene is kept for the one-piece edition. To use it in another application or slicer, export a GLB or 3MF from Blender.

## Add a model

1. Create `tmp/` beside this README if needed. Place the incoming GLB there.
2. Inspect the scale, pose, materials, and mesh in Blender. Repair defects while preserving the design.
3. Pack textures using **File → External Data → Pack Resources** and save the editable scene at the repository root. Export the cleaned GLB beside it with the same base name. Use zero numbered save versions for project saves.
4. Reopen the results, check the dimensions, geometry and materials, and record the filenames and checks in [CHANGELOG.md](CHANGELOG.md).
5. Include the root scene, export, and documentation in the project commit. Keep `tmp/` ignored.
6. Push the current branch to GitHub after every commit so the files are available from the repository.

See [AGENTS.md](AGENTS.md) for project conventions.
