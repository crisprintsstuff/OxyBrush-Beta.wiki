## Paint directly on vertices

1. In **Paint → Vertex color**, choose a color and paint on the mesh. Vertex paint works without UVs and takes its detail from the mesh density. Use **Shift** to blend colors and **Alt** to erase.
2. Use masks and symmetry to control coverage, or enable **Also paint** on a supported sculpt brush to color while changing the surface. Use **Color Jitter** to vary hue, saturation, and value by stroke or dab.
3. For an image stamp, choose **Load paint image…**, open a PNG or JPEG, and drag on the piece to orient and size it. Enable **View → Shading… → Show vertex color** to inspect the result. [Image-driven vertex paint](https://github.com/crisprintsstuff/OxyBrush-Beta/blob/v6.0.0-beta.5.6/docs/rfcs/0067-texture-paint.md#image-driven-vertex-paint)

## Edit UVs

1. Open **Paint → UV view**. If you do not see the Paint tab, choose **Workspaces** under **Preferences → Appearance → Layout & Scale**. If the UV pane is out of view, widen the window or close a side panel.
2. Select a visible, single-level mesh with up to 500,000 triangles. Choose **Mark seam** and click interior edges on the 3D model to split the layout along those edges. Use **Clear seam** to remove a mark. Seam marks save with the project.
3. Click **Unwrap and pack…** to preview the packed islands and the model’s checker pattern. The preview fits the islands into one UV tile. Choose **Apply UV layout** to commit in one Undo step, or **Cancel** to keep the previous layout. Applying a new layout changes where any existing textures appear.
4. In **Inspect**, click an island in the UV pane to highlight it on the model. Turn on **Pick islands** to select from the model, and **Checker** to spot stretching. Turn both off when you are ready to paint. [UV view and unwrap](https://github.com/crisprintsstuff/OxyBrush-Beta/blob/v6.0.0-beta.5.9/docs/rfcs/0067-texture-paint.md#linked-uv-inspection)

## Paint with texture layers

1. Open **Paint → Texture paint → Texture layers** on a piece with UVs. Load a base map if you have one. Use **Add fill** for a uniform value and **Add paint** for local brush strokes. Reorder layers and adjust their visibility and opacity.
2. Pick Base color, Roughness, or Metallic. To make a metallic surface with worn areas, put a metallic Fill below a Paint layer. Select Metallic and brush a lower value on the Paint layer where the metal is worn. Use a Fill's mask to remove the fill's coverage entirely in a region.
3. Choose **Add mask** and paint with **Hide** or **Reveal**. **Mask from…** can start the mask from the sculpt mask, face groups, cavities or peaks. A layer's mask affects its channels.
4. In **Stencil**, load and position an image. Use **Preview stamp → Apply** to place it or **Brush through** to transfer it selectively. Use **Eyedropper** to sample color, **Clone** to copy a sample, and **Blur** to soften painted transitions.
5. Use **Bake vertex color…** to sample existing vertex colors into an editable Paint layer. Export base color or **Export metallic-roughness PNG…** when ready. Save the `.oxb` to keep the editable layers. [Texture layers and material channels](https://github.com/crisprintsstuff/OxyBrush-Beta/blob/v6.0.0-beta.5.6/docs/rfcs/0067-texture-paint.md)
