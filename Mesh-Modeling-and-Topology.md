## Choose how to add detail

| Tool | When to use it |
| --- | --- |
| **Add subdivision level** | Use **Ctrl+D** to add a level, **Shift+D** to step down, and **D** to step up. Work low for silhouette changes and high for small detail. Choose Catmull–Clark quads or Loop triangles, and turn off smoothing when you want to split faces in place. |
| **Subdivide masked** | Mask the area to refine, then choose **Subdivide masked** in Mask or Mesh. Use this when a local patch needs more faces. It produces a single mesh. [Local subdivision walkthrough](https://github.com/crisprintsstuff/OxyBrush-Beta/blob/v6.0.0-beta.5.6/docs/guides/detail-on-one-part.md) |
| **Dynamic detail** | Turn it on in **Topology** for a single-level mesh. Adjust the detail setting and sculpt where more triangles are needed. A piece with a subdivision stack can use **Keep this level only** when you want to work on a single mesh. |
| **Smooth preview** | Use Topology or Poly Edit on a low-density cage to see its smoothed surface. Choose **Subdivide (smooth)** when you are ready to apply it. |
| **Project detail** | Recover the shape or paint of an existing sculpt onto a cleaner piece. Use [Project Sculpt Detail](Project-Sculpt-Detail) to keep an existing stack or add projected levels. |

## Cleanup and rebuild

- **Voxel remesh.** Use **Ctrl+R** or the mesh controls to rebuild an even surface. Set resolution and adaptivity, and use **Show remesh density** to preview cell size. To thicken or hollow a surface, choose **Shell** and set its direction and thickness.
- **OxyRemesh.** Use **Mesh → OxyRemesh** for a lighter, field-aligned mesh. Adjust adaptivity or anisotropy. A freehand guide or a mask can influence the result. Check the output around close surfaces and thin features.
- **Decimate.** Choose **Mesh → Decimate…**, set a triangle target or reduction, and compare **Original** and **Reduced** before applying. Keep a copy of the source if you need its UVs or levels, since applying decimation removes them.
- **Booleans.** Select the target and choose another piece from **Mesh → Boolean** or the Pieces panel. Choose Union, Difference or Intersection for the desired volume. Increase **Seam blend** to round the join.
- **Repair.** Use **Mesh → Topology diagnostics…** to check borders, non-manifold edges and bad triangles. After import, open **Inspect import** from the status bar. Use **Repair faces** for face defects or **Close holes** to fill borders that should be closed. [Detail and topology reference](https://github.com/crisprintsstuff/OxyBrush-Beta/blob/v6.0.0-beta.5.6/README.md#detail-and-topology)

## Build a cage or edit its polygons

1. Open **Mesh → Retopology** over the source sculpt. Place points on its surface and **Shift+click** to make quads. **Tab+drag** extends a border edge. **Ctrl+click** inserts a loop and **Shift+drag** relaxes points. Use **Contour** to bridge two rings or **Draw strip** for a stroke-based strip with adjustable width and segments. Apply the cage, then project the sculpt's detail if needed. [Retopology guide](https://github.com/crisprintsstuff/OxyBrush-Beta/blob/v6.0.0-beta.5.6/docs/rfcs/0012-retopology.md)
2. Open **Mesh → Poly Edit** on a low-density piece. **1** selects Faces, **2** Edges, **3** Points, and **4** Auto. Use Ctrl/Cmd to extend a pick or a shape tool for area selection. Pick faces to extrude, inset or flip normals. Pick edges to insert or slide loops, bevel, dissolve, bridge or close a border. Pick points to move, weld or round with **To Circle**.
3. Use **Knife** to cut across faces, or **T** for the transform gizmo on the current pick. **Soft selection** moves nearby geometry with a falloff. Preview smooth subdivision before applying. [Poly Edit reference](https://github.com/crisprintsstuff/OxyBrush-Beta/blob/v6.0.0-beta.5.6/docs/rfcs/0018-poly-edit.md)

For a tube, select **Tube** and draw a path, then edit its points and thickness before applying. Use the Profile editor to shape the cross-section, or try **Twist**, **Spin**, and **Braid**. Reopen an existing tube with **Edit tube…** in Pieces. [Tube workflow](https://github.com/crisprintsstuff/OxyBrush-Beta/blob/v6.0.0-beta.5.6/docs/rfcs/0009-tube-tool.md)
