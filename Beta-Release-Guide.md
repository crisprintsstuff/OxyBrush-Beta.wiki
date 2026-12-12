## What shipped in 6.0.0-beta.5.6

- Build a work-specific menu, assign a shortcut that opens it at the pointer, and pin commands to the Workspaces toolbar. [Custom Menus and Toolbars](Custom-Menus-and-Toolbars)
- Make named sets that combine built-in brushes and your saved presets. [Workspaces and Brush Shelves](Workspaces-and-Brush-Shelves#named-brush-shelves)
- Export a VDM preset as an `.oxbrush` containing the map. Save an unfinished VDM bake in `.oxb` and resume after reopening. [VDM Stamps](VDM-Stamps)
- Project onto the active subdivision level or add up to five projected levels to an unrigged target. [Project Sculpt Detail](Project-Sculpt-Detail)

This handbook also covers the features from earlier betas that are in this build. [Feature Index](Feature-Index) · [Full beta.5.6 release notes and downloads](https://github.com/crisprintsstuff/OxyBrush-Beta/releases/tag/v6.0.0-beta.5.6)

## Sculpt Patches after the beta.5.6 tag

Check your version in **About OxyBrush** before following an example that uses these controls. The tagged beta.5.6 download has the shared-checkpoint review and supported surface replay described in [Sculpt Patches](Sculpt-Patches). These follow-ups were developed after the tag:

| Change | Development record |
| --- | --- |
| Carry recorded VDM maps and their orientation through patch replay. | [VDM replay PR](https://github.com/crisprintsstuff/OxyBrush-Beta/pull/244) |
| Accept individual strokes, save a review draft, and return for the remaining strokes. | [Selective review PR](https://github.com/crisprintsstuff/OxyBrush-Beta/pull/245) |
| Capture named checkpoints, fork a piece into a new project, and send a follow-up patch. | [Named checkpoints PR](https://github.com/crisprintsstuff/OxyBrush-Beta/pull/246) |
| Apply a patch at the matching subdivision level and carry the change through finer detail. | [Multiresolution patches PR](https://github.com/crisprintsstuff/OxyBrush-Beta/pull/247) |
| Reposition missed strokes and paint overlap with edits made after a rebuild. | [Rebuilt-surface review PR](https://github.com/crisprintsstuff/OxyBrush-Beta/pull/248) |

Use the release notes to check which changes are in a packaged build. [Beta releases](https://github.com/crisprintsstuff/OxyBrush-Beta/releases)
