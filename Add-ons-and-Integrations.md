## Enable tools and workspaces

- Open **Plugins** for the built-in tools, including Displace, Mask by Height, Color Ramp, Array, Measure, Group by Height, Group by Angle, Hide Faces by Angle, Color by Group, Fill Holes, Simplify Mesh, Flip Faces, and Squash. Choose a tool, adjust its controls, and accept the preview if it shows one. The main viewport has a separate **Tools → Measure…** command.
- Choose **Plugins → Install add-on…** to import a compatible `.oxyaddon`. If an add-on provides a workspace, use its workflow tab or **Open workspace** in its Plugins submenu.
- The **Humanoid Rig Guide** add-on gives you another entry to the OxyPose fitter. **Voxelize Piece** previews a block-shaped copy. The **OxyCharacter** starter add-on can make a body for sculpting or open the draft in standalone OxyCharacter. [Plugin guide](https://github.com/crisprintsstuff/OxyBrush-Beta/blob/v6.0.0-beta.5.6/docs/plugins/README.md) · [Add-on workspaces](https://github.com/crisprintsstuff/OxyBrush-Beta/blob/v6.0.0-beta.5.6/docs/rfcs/0063-addon-workspaces.md)

## FBX and app round trips

- **FBX rigs.** Use **File → Import mesh as piece…** on an FBX 7.x rig and pose it in OxyPose. For export, choose **File → Export type → FBX (editable bind pose)** and **Export visible…**. This exchanges one armature with its visible skinned meshes. Subdivided skins export their base level. In Blender, **Ignore Leaf Bones** uses the end spheres as bone endpoints. [FBX rig interchange guide](https://github.com/crisprintsstuff/OxyBrush-Beta/blob/v6.0.0-beta.5.6/docs/rfcs/0076-fbx-rig-interchange.md)
- **Blender bridge.** Install the Blender extension from the Beta release. Send selected Blender mesh objects to the running OxyBrush window, make the edits, and send them back. The bridge handles the axis conversion. [Blender installation and controls](https://github.com/crisprintsstuff/OxyBrush-Beta/blob/v6.0.0-beta.5.6/integrations/blender/README.md)
- **Standalone OxyCharacter.** Use **File → Send to OxyBrush Beta** in OxyCharacter. Keep the sending project open while you sculpt the linked body or add accessories, then use **File → Send back to OxyCharacter**. Use subdivision levels for morph work that needs the base correspondence. [OxyCharacter releases](https://github.com/crisprintsstuff/OxyCharacter/releases)

## Local automation and activity

In **Preferences → AI agent**, enable the connection to let a local tool read the scene or make undoable edits. Use the local agent setup instructions for MCP or the Python SDK. **Agent connected** shows when a client is attached. This connection starts off. [Local agent setup](https://github.com/crisprintsstuff/OxyBrush-Beta/blob/v6.0.0-beta.5.6/docs/mcp.md) · [Python SDK](https://github.com/crisprintsstuff/OxyBrush-Beta/tree/v6.0.0-beta.5.6/python)

In **Preferences → General**, enable **Discord Rich Presence** to share “Sculpting in OxyBrush Beta” through the local Discord desktop client. Discord controls who sees the activity. The status uses fixed text and artwork. [Discord Rich Presence](https://github.com/crisprintsstuff/OxyBrush-Beta/blob/v6.0.0-beta.5.6/docs/rfcs/0083-discord-rich-presence.md)
