## Paint directly on vertices

1. In **Paint → Vertex color**, choose a color and paint on the mesh. Vertex paint works without UVs and takes its detail from the mesh density. Use **Shift** to blend colors and **Alt** to erase.
2. Use masks and symmetry to control coverage, or enable **Also paint** on a supported sculpt brush to color while changing the surface. Use **Color Jitter** to vary hue, saturation, and value by stroke or dab.
3. For an image stamp, choose **Load paint image…**, open a PNG or JPEG, and drag on the piece to orient and size it. Enable **View → Shading… → Show vertex color** to inspect the result. [Image-driven vertex paint](https://github.com/crisprintsstuff/OxyBrush-Beta/blob/v6.0.0-beta.5.6/docs/rfcs/0067-texture-paint.md#image-driven-vertex-paint)

## Inspect or create UVs

1. Open **Paint → UV view**. Click a chart to highlight it on the model. Turn on **Pick islands** to select from the mesh, or use **Checker** to spot stretching.
2. On a single-level piece, mark or clear seams in the UV view. Choose **Unwrap and pack…** to preview the checker and packed islands, then Apply when the charts look right.
3. Turn off **Pick islands** when you are ready to paint. Check the texture and UVs again after changing topology. [UV view and unwrap](https://github.com/crisprintsstuff/OxyBrush-Beta/blob/v6.0.0-beta.5.6/docs/rfcs/0067-texture-paint.md#linked-uv-inspection)

## Paint with texture layers

1. Open **Paint → Texture paint → Texture layers** on a piece with UVs. Load a base map if you have one. Use **Add fill** for a uniform value and **Add paint** for local brush strokes. Reorder layers and adjust their visibility and opacity.
2. Pick Base color, Roughness, or Metallic. To make a metallic surface with worn areas, put a metallic Fill below a Paint layer. Select Metallic and brush a lower value on the Paint layer where the metal is worn. Use a Fill's mask to remove the fill's coverage entirely in a region.
3. Choose **Add mask** and paint with **Hide** or **Reveal**. **Mask from…** can start the mask from the sculpt mask, face groups, cavities or peaks. A layer's mask affects its channels.
4. In **Stencil**, load and position an image. Use **Preview stamp → Apply** to place it or **Brush through** to transfer it selectively. Use **Eyedropper** to sample color, **Clone** to copy a sample, and **Blur** to soften painted transitions.
5. Use **Bake vertex color…** to sample existing vertex colors into an editable Paint layer. Export base color or **Export metallic-roughness PNG…** when ready. Save the `.oxb` to keep the editable layers. [Texture layers and material channels](https://github.com/crisprintsstuff/OxyBrush-Beta/blob/v6.0.0-beta.5.6/docs/rfcs/0067-texture-paint.md)
