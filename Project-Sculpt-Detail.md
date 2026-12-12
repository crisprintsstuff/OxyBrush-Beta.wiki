Use Project Detail to move a clean target mesh toward the original sculpt. Keep both pieces in the same scene and line them up before projecting.

## Project an existing level

1. Select the clean piece as the target. Keep the detailed sculpt as a separate source.
2. If the target has subdivision levels, step to the level you want to project. Mask any area that should stay in place.
3. Choose **Mesh → Project onto…** and pick the source, or show the desired sources and choose **Mesh → Project detail** to use all other visible pieces.
4. Enable **Mesh → Transfer vertex color** first if you want the projected surface to pick up vertex paint. Projection keeps the target's topology and subdivision stack. Use Undo to compare the result with the original target.

## Add levels and project in one operation

1. Select an unrigged target and switch it to its highest existing level.
2. Choose **Mesh → Subdivide and project…**. Pick the **Source**, or leave **Other visible pieces** selected.
3. Set **Levels to add** from 1 to 5. Check the estimated triangle count and enable **Transfer vertex color** if needed.
4. Click **Subdivide and project**. Switch down after it finishes to check the original and coarser levels. A single Undo restores the previous stack.

Use one source when nearby pieces could attract vertices away from the intended surface. If the new level has more triangles than you need, undo and use fewer levels. [Project Detail reference](https://github.com/crisprintsstuff/OxyBrush-Beta/blob/v6.0.0-beta.5.6/docs/rfcs/0051-detail-reproject.md)
