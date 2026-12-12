A vector displacement map moves vertices sideways as well as along the surface normal. Use it for directional details such as raised seams, scales, or shapes that overhang the original surface. Subdivide until the surface has enough vertices for the stamp's smallest detail.

## Import and place an EXR

1. In the Sculpt inspector, open **Stroke → Load VDM EXR…**. Choose a flat signed floating-point RGB or RGBA OpenEXR with 2–2048 pixels on each axis. The app selects **Draw** and **VDM stamp**.
2. Click the piece to stamp at the brush size, or drag to set the size and angle. Release to apply, or press **Esc** to cancel the preview.
3. Adjust brush strength, pressure, falloff, masking, or symmetry to control the result. Red moves sideways across the stamp, green moves up in its frame, and blue moves along the surface normal. Zero means no displacement. [VDM map conventions](https://github.com/crisprintsstuff/OxyBrush-Beta/blob/v6.0.0-beta.5.6/docs/rfcs/0084-vdm-stamps.md#first-pass)

## Bake your own stamp

1. Add a flat Plane or import a flat mesh with a single unmirrored rectangular UV island. Add any subdivision you need before capture.
2. Select the plane and choose **Stroke → Bake VDM → Capture flat base**.
3. Sculpt the reference detail without rebuilding its topology or changing its UV layout. Save the `.oxb` and reopen it to continue the sculpt if needed.
4. Choose **Bake EXR…**, select the longest image side and save. Import the EXR on a second piece and test its direction. For a close match to the plane, use Constant falloff at full strength and align the stamp to the captured plane's U and V directions. [Bake requirements](https://github.com/crisprintsstuff/OxyBrush-Beta/blob/v6.0.0-beta.5.6/docs/rfcs/0084-vdm-stamps.md#bake-a-stamp)

## Save and share a preset

While the VDM is active, open **Presets…** and save it with a name. Recall it from the library or add it to a [named brush shelf](Workspaces-and-Brush-Shelves#named-brush-shelves). Use **Export to a file…** to share an `.oxbrush` with the map embedded, and **Import file…** to load it on another machine. You can test portability by moving the source EXR and reloading the preset. [Portable VDM presets](https://github.com/crisprintsstuff/OxyBrush-Beta/blob/v6.0.0-beta.5.6/docs/rfcs/0084-vdm-stamps.md#reuse-and-share)
