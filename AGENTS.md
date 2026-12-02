# Activity Dachshund

This repository is a Blender workspace for dachshund-themed 3D products, including keychains, inhaler cases, clickers, and figures.

- The user places incoming GLB models in the repository's `tmp/` folder. Use that folder for source uploads and temporary work. Save each finished editable .blend and cleaned .glb at the repository root for version control. Never stage or commit files from `tmp/`.
- Use Blender for model cleanup. Inspect the supplied mesh and preserve its pose, scale, recognizable features, and materials. Verify the cleaned result by reopening it.
- Treat cleanup and product design as separate requests. Add attachment loops, case cavities, clicker mechanisms, or part splits when requested.
- Skip backup copies. Disable Blender's numbered save versions in project scripts or working sessions.
- Use repository-relative paths in documentation. Pack textures into editable Blender scenes so they travel with the file.
- Update `CHANGELOG.md` after each model or product change. Record the filenames, dimensions, and checks that matter for the next session. Update `README.md` when the setup or transfer process changes.
