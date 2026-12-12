## Protect or reveal part of the sculpt

- **Mask.** Hold **Ctrl** and brush the area to protect. Pick Rectangle, Lasso, Circle, Ellipse or Curve in the selection shape picker and draw a region. Add **Alt** to remove mask. Use the **Mask** menu to clear, invert, grow, shrink, sharpen or blur it, or create one from cavities, peaks, a group or an edge.
- **Visibility.** Hold **Ctrl+Shift** and draw a region to isolate it. Add **Alt** to hide the selected region. Click a face group with **Ctrl+Shift** to isolate it, or click empty space to show all again.
- **Face groups.** Use **Paint Groups** or **Groups → Group from mask** to mark a region you will need again. Use **G** to see group colors. Group boundaries can guide selections, painting, and mesh operations.
- **Extract a shell.** Paint a mask, open **Extract mask…** from the Mask menu, adjust thickness in the preview, then apply to add a piece. For support loops around a hard feature, use **Edge loop at mask border** from Mask or Mesh. [Selection and masking controls](https://github.com/crisprintsstuff/OxyBrush-Beta/blob/v6.0.0-beta.5.6/README.md#controls)

## Transform and organize pieces

1. In **Pieces**, click **Add** and choose a primitive. Adjust its preview as needed. Select a piece by name in the list, or **Alt+click** it in the viewport.
2. Press **T** for move, turn and scale handles. Hold **Shift** to snap. Mask the area you want to keep fixed for a partial transform. Use the pivot controls to change where the motion starts.
3. Choose X, Y or Z mirror axes in the header, or radial symmetry in the brush settings. Use **Recentre** or **World origin** to change the symmetry center. **Tools → Symmetrize** copies one half to the other and welds the seam. Choose the side to preserve first.
4. Use the Pieces panel or menu to duplicate, mirror, join, parent, or split pieces. **Duplicate** gives a copy you can sculpt independently. A **linked copy** follows source geometry while keeping its own placement. Use Split when separating loose, masked or hidden regions. Use a [boolean](Mesh-Modeling-and-Topology#cleanup-and-rebuild) when you want a fused or cut volume.
5. Use **Show Only** to work on the active piece and toggle it off to restore the prior visibility. **Ctrl+C** and **Ctrl+V** copy and paste a piece between project tabs. [Pieces and groups reference](https://github.com/crisprintsstuff/OxyBrush-Beta/blob/v6.0.0-beta.5.6/README.md#pieces-masks-and-groups)

## Repeat a detail with surface instances

Open **Instances** in the right panel. Choose a source piece, then choose faces, points, a face group, the masked area, or a scatter distribution for placement. Adjust size, orientation and variation. **Edit source** updates the copies together, and **Make real** turns the instances into ordinary geometry. [Surface instances guide](https://github.com/crisprintsstuff/OxyBrush-Beta/blob/v6.0.0-beta.5.6/docs/rfcs/0022-surface-instances.md)
