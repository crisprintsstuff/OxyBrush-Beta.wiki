**Custom** is a top-level desktop menu between **Plugins** and **Help**. On macOS it appears in the system menu bar. The menu editor applies to your current built-in workspace. [Workspaces reference](https://github.com/crisprintsstuff/OxyBrush-Beta/blob/v6.0.0-beta.5.6/docs/rfcs/0062-desktop-workspaces.md#custom-menus)

## Create a menu

1. Choose a workspace, then open **Custom → Edit custom menus…**.
2. Click **New menu** and replace *Untitled menu* with a name such as *Surface cleanup*.
3. Expand **Menu contents**. Choose **Add command…** and search by command name or menu path. For example, add **Topology diagnostics…** and **Decimate…**.
4. Use **New submenu** to nest related commands. Drag a grip or use the move buttons to reorder entries.
5. Open **Custom** and choose your menu. Its commands use the original tool's enabled and checked states. If a command is greyed out, check what the original tool needs, such as an active piece or a finished preview.

## Open your menu at the pointer

Expand **Menu contents** for the menu or submenu and click **Set shortcut…**. Press an available key combination. In the viewport, press that shortcut to open the menu at the pointer, or press **Esc** to dismiss it. The shortcut is saved for that workspace. If a later keymap change uses the same shortcut for a built-in tool, choose another shortcut for the custom menu.

![An assigned shortcut opens the Quick Volume menu beside the pointer](https://raw.githubusercontent.com/wiki/crisprintsstuff/OxyBrush-Beta/assets/custom-menu-shortcut.jpg)

## Pin buttons to the toolbar

1. Select **Workspaces** under **Preferences → Appearance → Layout & Scale**.
2. Open **Custom → Edit custom menus…** and expand **Toolbar**.
3. Search for a command. Click the result to pin it, or drag it onto the toolbar.
4. In the default Workspaces arrangement, the pinned row is **directly below the project and workflow tabs, above the brush sliders**. Drag a pinned button to reorder it. Use the move buttons or **×** in the editor to move or remove a pin. Scroll the row horizontally when it fills.

![SDF modeling pinned above the brush sliders and below the project tabs](https://raw.githubusercontent.com/wiki/crisprintsstuff/OxyBrush-Beta/assets/custom-toolbar.jpg)

Menus group commands you open when needed. The toolbar keeps the individual commands you pin within reach. **Layout → Save workspace layout…** saves both and their shortcuts in an `.oxlayout` file. [Workspaces and Brush Shelves](Workspaces-and-Brush-Shelves)
