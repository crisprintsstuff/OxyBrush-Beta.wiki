## Inspect the sculpt

- Open **View → Shading…** for **Flat shading**, hard-edge angle, backface culling, ambient occlusion, cavity, anti-aliasing and viewport lighting. Drag the title bar to move the panel. If the back of an open sheet disappears, check **Backface culling**.
- Use the axis gizmo or numpad views to align the camera. Toggle orthographic view or adjust focal length from View. **View → Split view** opens a second camera beside or above the first. Drag the separator to resize and click the pane you want to use.
- Toggle Wireframe with **Shift+W** and right-click its toolbar button to set color or opacity. The floor grid follows the model and faces the camera in snapped orthographic views. Use **View → X-ray** to fade meshes, or **View → Inactive pieces** to change how the rest of the scene reads.
- Open **View → Materials panel…** for Matcaps, Glass and Fur. Choose a built-in matcap or import an image. In **Glass**, choose Clear Glass or Frosted Glass and adjust tint, roughness and refraction. Use Absorption on a closed piece for a stronger tint in thicker areas. [Glass walkthrough](https://github.com/crisprintsstuff/OxyBrush-Beta/blob/v6.0.0-beta.5.6/docs/guides/viewport-glass.md)
- Open **Tools → Measure…**. Pick two points for a distance or three for an angle. Use vertex snapping and copy the result in millimeters or inches at the project scale. [Measure reference](https://github.com/crisprintsstuff/OxyBrush-Beta/blob/v6.0.0-beta.5.6/docs/rfcs/0080-viewport-measure.md)

## Work with references

- In **View → References**, import an image. Choose its side, set position, scale and opacity, then Apply. Use the matching camera view to line it up, or use X-ray to see through the sculpt. [Reference image planes](https://github.com/crisprintsstuff/OxyBrush-Beta/blob/v6.0.0-beta.5.6/docs/rfcs/0042-reference-image-planes.md)
- Choose **View → References → Import Gaussian PLY** for a scan. Place, crop or fade it, then Apply. **Make Mesh** generates a vertex-colored mesh. **Bind scan to active piece** lets nearby splats follow sculpt edits. Use **Bake posed crop** to keep the visible crop, **Restore original scan** to reset it, or **Export Gaussian PLY** to write the current scan. Beta.5.6 supports one scan with up to one million splats. [Gaussian scan reference](https://github.com/crisprintsstuff/OxyBrush-Beta/blob/v6.0.0-beta.5.6/docs/rfcs/0021-gaussian-splats.md)

## Stage and export a shot

1. Switch to **Presentation**. Save a named camera and choose the lens and output size. Enter camera view to adjust the shot or pick its focus point.
2. Use **View → Shading… → Light the viewport** and **Lights…** to set up a lit viewport. Use **Export viewport PNG…** for an image from the saved camera. For a window or viewport capture in PNG, JPEG or WebP, use **File → Export screenshot…**.
3. For a path-traced image, use **Materials → Render** to set each piece's base color, roughness, metallic, emission, UV maps or transmission. In Presentation, choose Studio or viewport lights, preview using CPU or GPU, and export PNG or Radiance HDR. Some material features use a CPU fallback in the GPU preview. [Presentation reference](https://github.com/crisprintsstuff/OxyBrush-Beta/blob/v6.0.0-beta.5.6/docs/rfcs/0066-path-traced-presentation.md)
