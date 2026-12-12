SDF modeling combines volumes into an editable shape. It works well for blockouts, grooves and silhouettes that need soft transitions.

## Compose and sculpt a volume

1. Open **Tools → SDF modeling…**. Add a sphere or box and use **Add** or **Subtract** to combine it with the other shapes. Select an element and use the gizmo to move, scale or rotate it.
2. Choose **Add Volume** for buildup or **Carve Volume** to cut it away. Use blend to soften transitions. **Smooth Volume** softens the surface within the selected radius.
3. For a groove, enable **Limit depth** in Carve Volume. Use the round profile for a rounded cut, or pick **Flat** or **V groove** and set width and depth. Use **Draw curve** to shape a path before committing an Add or Carve stroke.
4. Use **Volume Mask** to protect areas from later strokes. Choose **Erase** or **Clear mask** to remove protection. Enable **Adaptive detail** to keep more triangles around small details and fewer in smooth areas.
5. Choose **Save model** to keep an editable model in the `.oxb` project. Select that piece and reopen SDF modeling to edit it. **Bake mesh** creates a separate surface mesh for the sculpt brushes. [SDF modeling reference](https://github.com/crisprintsstuff/OxyBrush-Beta/blob/v6.0.0-beta.5.6/docs/rfcs/0082-sdf-modeling.md)

## Extrude text or an SVG

1. Choose **Pieces → Add → Text…** or **SVG…**. Enter text or load a plain-text file and select a font. For SVG, convert embedded text to paths before importing.
2. Choose Fill or Outline for text. For SVG, use fill, stroke, or both and adjust stroke width and alignment. Set size and depth.
3. Use a straight, circular or editable curve path. **Pick tangent** places the draft against a surface, and **Pick conformed** follows its curvature. Adjust front and back chamfers or fillets independently.
4. Check the preview from the side, then **Apply** to create a separate piece. [Text and SVG geometry guide](https://github.com/crisprintsstuff/OxyBrush-Beta/blob/v6.0.0-beta.5.6/docs/rfcs/0074-text-and-svg-geometry.md)
