# Activity Dachshund

This repository is a Blender workspace for dachshund-themed 3D products, including keychains, inhaler cases, clickers, and figures.

- The user places incoming GLB models in the repository's `tmp/` folder. Use that folder for source uploads and temporary work. Save each finished editable .blend and cleaned .glb at the repository root for version control. Never stage or commit files from `tmp/`.
- By default, start from the user's supplied GLB. Use Blender to remove stray geometry and simplify excess triangles while preserving the silhouette, surface detail, pose, scale, and materials. Verify the cleaned result by reopening it.
- Aim for very smooth printable surfaces on every model. Inspect broad curves under angled light, smooth unintended ripples in the mesh itself, and preserve intentional creases and raised details. Also check the textured view for bumps introduced by the material.
- Treat cleanup and product design as separate requests. Add attachment loops, case cavities, clicker mechanisms, or part splits when requested.
- For 3D-printed designs, consider how each piece will sit on the print bed and minimize the support material it needs. When the user requests a split, aim for one printable part per color where practical. If a color-based split makes printing difficult, choose a division that prints more easily and explain the tradeoff.
- For split models, show the assembled model at the back of the editable Blender scene and one linked copy of each loose piece in front. Frame the opening view so every part is visible. Include only the required physical pieces in print exports.
- Skip backup copies. Disable Blender's numbered save versions in project scripts or working sessions.
- Keep only one Blender instance open at a time. Reuse the existing session to open or reload a scene, preserving any unsaved edits first.
- Use repository-relative paths in documentation. Pack textures into editable Blender scenes so they travel with the file.
- Update `CHANGELOG.md` after each model or product change. Record the filenames, dimensions, and checks that matter for the next session. Update `README.md` when the setup or transfer process changes.
- When the work is complete or the user says “good,” save any Blender edits to the editable `.blend` file and commit the task's changes, including any updated models, code, and documentation.
- After every commit, push the current branch to GitHub and verify that the commit is visible on the remote branch.
