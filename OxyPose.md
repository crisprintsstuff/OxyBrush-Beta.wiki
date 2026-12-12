## Build a guide and bind the sculpt

1. Start with **Pieces → Add → OxySpheres…**. Drag from a sphere to extend a branch. Use **Shift+drag** to move a sphere and **Ctrl+drag** to resize it. **Keep spheres** saves the guide for binding. **Make mesh** generates a piece if you are using the spheres to build a blockout.
2. For an upright humanoid in an A- or T-pose, you can select the mesh and use **Tools → OxyPose (Beta)… → Suggest humanoid guide**. Check the proposed joints before binding.
3. Select the sculpt, open **OxyPose (Beta)…**, and bind it to the guide. The resulting **Armature** appears in Pieces. You can bind a compatible piece with subdivision levels and pose it while retaining its finer detail. [Sculpt pose rigs](https://github.com/crisprintsstuff/OxyBrush-Beta/blob/v6.0.0-beta.5.6/docs/rfcs/0069-sculpt-pose-rigs.md)

For a blockout, choose **Output → Voxel skin** or try **Quad base mesh** to retain loops along limb chains. Adjust **Resolution**, **Blend**, and the quad subdivision level before **Make mesh**. If the quad output rejects a crowded junction, adjust the guide or use Voxel skin. [OxySpheres quad base mesh](https://github.com/crisprintsstuff/OxyBrush-Beta/blob/v6.0.0-beta.5.6/docs/rfcs/0038-oxyspheres-quad-base-mesh.md)

## Pose and refine weights

- Select the armature and drag a joint marker to pull a limb. Click a joint to rotate around it, or click a bone to rotate that branch around the parent pivot. **Local** and **World** change the gizmo axes.
- Use **Pin joint** on a foot or hand to hold it in place while posing. Choose **Rename…** beside the joint picker to give a joint an identifiable name. **Use mask** protects masked skin during posing.
- Select a skinned piece and choose **Paint weights** on its base level. Use **Add**, **Subtract**, or **Smooth**. **Transfer to** lets you give subtracted weight to a particular joint. Choose Brush, Rectangle, Lasso, Circle or Ellipse under **Shape**. **Hide fur** helps reveal the weight overlay on a coated piece.
- Use **Copy weights** and **Paste weights** between pieces with the same ordered base topology and a compatible armature. **Bind with empty weights** starts a skin you can weight yourself. [Pose authoring and weight painting](https://github.com/crisprintsstuff/OxyBrush-Beta/blob/v6.0.0-beta.5.6/docs/rfcs/0071-pose-authoring.md)

## Save poses or attach props

In **Pose library**, save your applied pose under a name. Use **Apply saved pose** to return to it after working on another pose. Save the `.oxb` to keep the library with the rig.

For a solid prop, right-click its piece and choose **Joint attachment…**, then pick the armature and joint. Adjust its offset with the piece gizmo. **Detach from joint** keeps the prop where it is. See [Add-ons and Integrations](Add-ons-and-Integrations#fbx-and-app-round-trips) for FBX rig exchange.
