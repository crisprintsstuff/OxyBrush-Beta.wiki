## Reproduce and report a problem

1. Open **About OxyBrush** and note the full version. Work on a copy of a project when testing a new workflow.
2. Write the actions in order, including the starting mesh, selected piece, relevant settings and what happened. Say what you expected and whether a fresh project behaves the same way.
3. Use **Help → Copy system info**. For brush or viewport lag, repeat the action, then use **Help → Copy performance report**. For a crash, use **Help → Open log folder** and include the relevant log when it is available.
4. Attach a screenshot, short recording, or minimal `.oxb` if it helps reproduce the issue. Report Beta-specific issues in the Beta repository. [OxyBrush Beta issue tracker](https://github.com/crisprintsstuff/OxyBrush-Beta/issues) · [Testers on Discord](https://discord.gg/Vfm7Km7xvG)

## Try a beta.5.6 smoke test

- **Menus and toolbar.** Make a custom menu, assign a shortcut, pin a command, then save and reload an `.oxlayout`. Switch to another workspace and back. Verify the shortcut opens the menu at the pointer. [Custom Menus and Toolbars](Custom-Menus-and-Toolbars)
- **Brush shelves.** Add a built-in brush and a saved preset to a shelf. Restart the app, choose the shelf, and pick the same preset again. [Workspaces and Brush Shelves](Workspaces-and-Brush-Shelves#named-brush-shelves)
- **VDM.** Capture and sculpt a plane, save and reopen, then bake. Save a preset, export it, move the source EXR, and import the preset to test that it carries the map. [VDM Stamps](VDM-Stamps)
- **Projection.** Add one projected level to a clean piece, switch down to check the original shape, then try Undo and Redo. [Project Sculpt Detail](Project-Sculpt-Detail)
- **Paint.** Use a Metallic Fill with a Paint layer above it. Brush changes over only part of a model, save and reopen, then compare the result under viewport lights. [Painting and UVs](Painting-and-UVs)

## Compare dense mesh performance

Compare the same project, display settings, active subdivision level, viewport size and GPU backend across builds. Record the triangle or quad count, RAM and VRAM, and the action that was slow. For an orbit test, zoom close, let it settle, return to a full view, then copy the performance report before moving again. **Preferences → General → Progressive preview for dense sculpts** lets you compare how the viewport returns to full detail. [Dense sculpt profiling and capacity probes](https://github.com/crisprintsstuff/OxyBrush-Beta/blob/v6.0.0-beta.5.6/docs/TESTING_GUIDE.md#profiling-dense-sculpt-strokes)
