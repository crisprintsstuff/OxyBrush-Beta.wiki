## Choose a brush

Open the brush shelf or press **Space** and search by name. Start on a sphere with a large brush and reduce its radius as the form becomes more defined.

| Goal | Brushes to try |
| --- | --- |
| Build mass and establish planes | **Draw**, **Clay**, **Clay Strips**, and **Inflate** add form. **Flatten**, **Polish**, and **Planar Trim** level the surface. Toggle **Raise / Carve** to switch direction. |
| Change the silhouette | Pull with **Grab**, extend a shape with **Snake Hook**, or use **Topological Move** to move connected surface. In **Kelvin Grab**, start with **Adaptive**. **Kelvin Twist** drags sideways to turn an area and **Kelvin Scale** drags vertically to scale it. |
| Shape small features | **Pinch** narrows a ridge. **Crease** cuts a softer groove and **Sharp Crease** cuts a crisp V. Use **Layer** for a raised pass, **Amplify** to increase existing contrast, and **Noise** for irregular detail. |
| Transfer nearby surface form | Show the source piece and use **Scene Project** on the target. Hold **Alt** to project along the surface normal. Use [Project Sculpt Detail](Project-Sculpt-Detail) for a whole piece. |

Use **[** and **]** to adjust radius or **−** and **=** to adjust strength with the default keymap. In brush settings, choose an on-screen radius or size the radius on the model. Hold **Shift** to Smooth, or choose Smooth directly and click its strength value to type up to 4.00. **Surface** mode limits shrinkage on curved forms. Use low strength for a gradual pass around sharp features. **Accumulate** lets successive dabs build height on supported brushes. Turn it off to cap buildup per point for a single stroke.

## Set the stroke and alpha

- In **Stroke → Mode**, choose **Freehand** for responsive drawing, **Space** for evenly spaced dabs, **Line** for straight strokes, **Stamp** for a single placed image, or **Curve** for an editable path. Adjust the stabilizer or spacing before drawing. Space can finish queued dabs after pen-up. For a Curve, edit its points, size or strength, then accept the preview.
- Pick an alpha to shape each dab. Use **Load image…** to import an alpha, or **Capture from view** to make one from the viewport. Adjust rotation, **Tile**, **Roll**, or jitter in Alpha. **Export alpha…** writes a 16-bit PNG.
- In Stroke, tune the current brush's pressure for size and strength. Use **Preferences → Pen & tablet** to set defaults and test the pen. **Settings per brush** remembers each brush's falloff and alpha. **Size per brush** also keeps its radius. Add **Gravity** in the brush settings for downward sag.
- Open **Presets…** to keep a setup. Recall it from the library, use a named shelf, or export an `.oxbrush` file. Standard presets can also use brush codes. For vector displacement, see [VDM Stamps](VDM-Stamps).

## Edit earlier strokes and reuse details

1. In **Preferences → General**, enable **Living strokes: keep strokes editable**. Turn on **Save strokes with the project** to retain editable strokes in `.oxb`.
2. In the Layers panel, choose **Strokes…**. Fade, hide, delete, or solo a stroke. Group strokes in a named layer and use **Sculpt into** to direct new strokes to it.
3. Use **Edit…** to adjust a supported stroke's brush settings or path. Use **View → Recipe Box** to place saved details onto a piece. Drag an entry onto the surface and adjust its placement.
4. Check the Living Strokes memory budget before a long session. Topology-changing tools can bake some records. Keep a project copy if you want to retain the editable originals. [Living Strokes](https://github.com/crisprintsstuff/OxyBrush-Beta/blob/v6.0.0-beta.5.6/docs/rfcs/0017-living-strokes.md) · [Portable detail and Recipe Box](https://github.com/crisprintsstuff/OxyBrush-Beta/blob/v6.0.0-beta.5.6/docs/rfcs/0026-parts-bin.md)

For a whole-piece change, open **Tools → Deform…**. Mask the portion to hold, then adjust Bend, Twist, Taper, Spherize, Relax or another control. Drag to preview and release to apply. **Curve Move** lets you draw a path along a limb or tail and drag its points to bend the surface. [Deform tools](https://github.com/crisprintsstuff/OxyBrush-Beta/blob/v6.0.0-beta.5.6/docs/rfcs/0016-deform-window.md) · [Curve Move](https://github.com/crisprintsstuff/OxyBrush-Beta/blob/v6.0.0-beta.5.6/docs/rfcs/0005-curve-move.md)
