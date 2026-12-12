Sculpt Patches send editable changes to a piece from a shared starting point. Use them to send a 3D paintover, compare an idea, or review a collaborator's strokes locally.

## Create and review a patch in beta.5.6

1. In **Preferences → General**, enable **Living strokes: keep strokes editable** and **Save strokes with the project**. Select a visible, editable single-level piece with at most 500,000 vertices.
2. Open **Tools → Sculpt versions → Sculpt patches (Beta)…**. Choose **Create checkpoint**, then save a copy of the project for each person. Both copies need that checkpoint.
3. Sculpt after the checkpoint. Use **Export patch…** to write an `.oxypatch`. Share that file with the recipient who has the checkpoint copy.
4. On the recipient's piece, choose **Review patch…**. Use **Strength**, **Solo on checkpoint** and **Show overlap** to see the effect. Open **Compare and paint** to see Mine, Merged and Theirs. Paint in Merged with **Keep mine**, **Keep theirs**, **Blend** or **Erase** where the two sets of positional edits overlap.
5. Apply to add an editable Living Strokes group in one Undo step, or Cancel to keep the original project. Use **Edit patch resolution** to revisit an exact-match resolution. [Sculpt Patches reference for beta.5.6](https://github.com/crisprintsstuff/OxyBrush-Beta/blob/v6.0.0-beta.5.6/docs/rfcs/0070-sculpt-patches.md)

## Replay on a rebuilt piece

On a remeshed copy that still has the shared checkpoint, choose **Replay on current surface** after opening the patch. Review **Show projected coverage** and **Skipped strokes** before applying. Supported recipes project near their saved position. Export before rebuilding the source if a rebuild would bake the strokes you want to share. The [Beta Release Guide](Beta-Release-Guide#sculpt-patches-after-the-beta56-tag) lists additional replay, selective review and named checkpoint tools developed after beta.5.6.

## Controls added after beta.5.6

Check the notes for your build before using these steps. [Beta Release Guide](Beta-Release-Guide#sculpt-patches-after-the-beta56-tag)

- **VDM replay.** Enable Living Strokes before stamping. A newly recorded VDM stamp in a build with VDM replay stores its map and orientation in the recipe. Export the patch and use **Replay on current surface** on the rebuilt checkpoint copy. The patch carries the map the recipient needs.
- **Selective review.** Check the strokes to keep, use **Solo** to preview an individual stroke, or click **Pick in viewport** and point to its effect. Apply the selected strokes. Use **Save draft and close**, save the project, then select **Resume review draft** to continue. Opening the same file again offers the strokes that remain.
- **Named checkpoints.** In **Named checkpoints**, enter a name and click **Capture**. **Fork piece here** opens that version in its own project. After exporting an initial pass, capture another named checkpoint to mark the end of that pass. Sculpt the next pass, then use **Export follow-up…** and choose the earlier shared checkpoint as the recipient's base.

## Compare a whole sculpt variant with OxyMorph

1. Open **Tools → Sculpt versions → OxyMorph (Beta)** on the source piece. Fork a second variant from A or choose an aligned piece as B.
2. Use **Compare A / Mix / B**, then paint **Keep A**, **Keep B**, or **Erase** in Mix. Use the mix slider to balance the unpainted areas. If the two pieces have different topology, use **Project B onto A**, then inspect the fit.
3. Choose **Create piece from mix** when you want a separate result. You can blend vertex paint or materials, save an unfinished session, or use **Export animated mix** for a GLB transition. [OxyMorph reference](https://github.com/crisprintsstuff/OxyBrush-Beta/blob/v6.0.0-beta.5.6/docs/rfcs/0056-sculpt-variants.md)
