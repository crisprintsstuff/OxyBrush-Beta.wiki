## Keep an editable project

Use **File → Save** for an `.oxb` with pieces, masks, groups, materials and levels. Editable strokes save when Living Strokes and saving strokes with projects are enabled. Save named copies before experiments that change topology.

Work across project tabs and use **Ctrl+C** and **Ctrl+V** to move pieces between them. **Preferences → General** controls session restore. **File → Revert** reloads the saved project. Use the recent project list to switch between saved files. [Tabbed projects reference](https://github.com/crisprintsstuff/OxyBrush-Beta/blob/v6.0.0-beta.5.6/docs/rfcs/0027-tabbed-projects.md)

Use **Ctrl+Z** and **Ctrl+Shift+Z** for Undo and Redo. **Ctrl+Alt+Z** undoes on the active piece. In **Preferences → General**, enable **Undo works on the active piece** if you want the usual Undo shortcut to stay on that piece. Check the History section to see recent edits.

## Exchange mesh files

1. Choose **File → Import mesh as piece…** to add glTF/GLB, OBJ, STL, PLY, FBX, or a supported ZBrush `.ztl` or `.zpr`. Check the scene scale and the piece list after import.
2. If **Inspect import** appears, review the topology findings. Use **Repair faces** for bad faces and **Close holes** for openings you want closed.
3. Hide pieces you want to leave out. Choose **File → Export type**, then **Export visible…**. Use GLB or glTF for scenes and materials. Use the **glTF compression** menu when you need a smaller file. Use OBJ or PLY for mesh exchange and STL or 3MF for printing. UVs are kept for supported imports and exports when the mesh retains them. Check before exporting if you remeshed or decimated.
4. Choose **Make LOD chain** for several lightweight copies, or use `oxybrush-cli` for batch conversion and mesh processing. For the rigged FBX option, see [Add-ons and Integrations](Add-ons-and-Integrations#fbx-and-app-round-trips). [File formats and pipeline options](https://github.com/crisprintsstuff/OxyBrush-Beta/blob/v6.0.0-beta.5.6/README.md#files-and-pipeline)

## Prepare a print

1. Open **Mesh → 3D print…** on the piece. Set or verify its physical size in millimeters, check that the surface is closed, and inspect volume and material estimates.
2. Use **Wall thickness** to find thin areas. **Hollowing** creates a shell of the chosen thickness and provides drain hole controls. Recheck the result before exporting.
3. Use **Split for printing** when the piece is larger than the build plate. Pick an axis and cut position. Add registration pins and matching sockets if the parts need to line up.
4. Export 3MF for the project's physical units, or STL if your slicer requires it. Check size, wall thickness, orientation and split fit in the slicer. [Print tools](https://github.com/crisprintsstuff/OxyBrush-Beta/blob/v6.0.0-beta.5.6/README.md#3d-printing)
