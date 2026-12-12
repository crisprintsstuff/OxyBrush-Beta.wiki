## Simulate cloth

1. Select the cloth mesh and mask the parts you want to pin. Open **Tools → Cloth Filter…**. Start with **Gravity** to drape, or try **Inflate**, **Expand**, **Scale**, and **Pinch**. For Pinch, click the cloth to set its point.
2. Choose visible **Colliders** and set **Ground plane** height if needed. Adjust stretch and bend resistance. **Preserve size** resists stretching and area changes, and targets the starting volume on each closed, consistently wound shell.
3. Change mode to add an effect to the ordered preview. **Apply** commits the preview and leaves the panel open. **Repeat** applies the selected effect again to the new shape. Use a single Undo for each pass.
4. For local folds, turn on **Tools → Cloth Brush** and drag with the current brush radius. The default cloth limit is 24,000 triangles on the active level. **Tools → Allow dense cloth meshes** raises it to 250,000 for the session. A warning appears at 100,000 combined collider triangles. **Use base levels for colliders** can make a dense collision setup cheaper. [Cloth controls and limits](https://github.com/crisprintsstuff/OxyBrush-Beta/blob/v6.0.0-beta.5.6/docs/rfcs/0065-cloth-sculpting.md)

## Grow and groom fur

1. Select the piece and open **Materials → Fur**. Choose **Visible faces**, a masked region, or a face group. Set length, width and spacing in **Growth settings**, then click **Grow fur**.
2. Drag **Comb** across the surface or through free strands beyond the silhouette. Use **Sculpt fur** for Grab, Smooth and Pinch. Under **Length tools**, choose **Scissors**, **Razor**, or **Extend** and drag over the strands to change their lengths.
3. Choose **Coat color** for a solid color or separate tip color. Under **Locks**, make a new lock from nearby roots. Edit guide points, **Twist** one lock, or **Braid** three nearby locks.
4. Save the `.oxb` with the groom. Use **Rebind coat** after remeshing to try transferring the groom to nearby faces. Choose **Print bake → Bake for print** to turn thick tufts into a separate solid mesh. [Fur guide](https://github.com/crisprintsstuff/OxyBrush-Beta/blob/v6.0.0-beta.5.6/docs/rfcs/0059-surface-fur.md)

## Cut or detail a surface

- In the brush shelf, select **Plane Clip** to flatten a region, **Line Split** to mark a new face group, or **Cut Away** to remove and cap a region. Pick Line, Curve or an area shape in the selection tile. Hold **Alt** to choose the other side. Use **Limit to Segment** on Line Split for a bounded cut.
- Choose **Tools → Surface detail → Surface Noise…**. Pick a procedural pattern or import a tiled alpha then adjust scale, strength and orientation. Mask an area to protect it, preview, and Apply. [Surface Noise](https://github.com/crisprintsstuff/OxyBrush-Beta/blob/v6.0.0-beta.5.6/docs/rfcs/0045-surface-noise.md)
- Choose **Tools → Surface detail → Scale cover…**. Pick a built-in plate or a source piece, restrict the placement by mask or group, and tune plate size and spacing. Use **Vary along axis** to change those values along the sculpt. [Scale cover](https://github.com/crisprintsstuff/OxyBrush-Beta/blob/v6.0.0-beta.5.6/docs/rfcs/0046-scale-cover.md)
