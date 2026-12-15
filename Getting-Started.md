## Install the beta

Choose a package for your desktop from the 6.0.0-beta.5.9 release. The release also provides `SHA256SUMS.txt`. [Beta.5.9 downloads](https://github.com/crisprintsstuff/OxyBrush-Beta/releases/tag/v6.0.0-beta.5.9)

| System | Install or run |
| --- | --- |
| Windows 10 or 11, x64 | Run the `windows-x86_64-setup.exe` and launch **OxyBrush Beta**. For the portable build, unzip it and launch `oxybrush.exe`. |
| macOS 11 or later, Apple Silicon or Intel | Open the `macos-universal.dmg` and drag OxyBrush into **Applications**. Follow the macOS prompt for the first launch. |
| Linux, x64 | Install the downloaded Flatpak with `flatpak install --user ./OxyBrush-6.0.0-beta.5.9-linux-x86_64.flatpak` and launch from your app menu. Flathub supplies its runtime. You can also unpack the portable tarball and run `./oxybrush`. |

Open **About OxyBrush** to verify the version. **Preferences → Updates → Check now** checks your selected channel. Beta uses the Beta channel by default.

## Make your first sculpt

1. Start with **Sphere** in the welcome window. Drag on its surface with **Draw** to build form.
2. Drag on empty space to orbit, right-drag to pan, and use the wheel to zoom. Press **F** to frame the active piece.
3. Hold **Shift** on the sculpt to smooth, **Ctrl** to mask, or **Alt** to invert a brush that supports it. Resize with **[** and **]**.
4. Add a subdivision level with **Ctrl+D**. Use **Shift+D** to go down and **D** to go up. Try changing the silhouette low in the stack, then add fine detail at the top level.
5. Save the editable project as **.oxb** with **Ctrl+S**. Use **File → Save as…** to make a working copy for testing, or **File → Export type** to choose a mesh format.

These are the default controls. On macOS, use **Cmd** for Ctrl shortcuts and **Option** for Alt. **Preferences → Keymap** shows your active bindings. Press **F1** to see them in the app or **F2** for the searchable offline guide. [Default controls and startup help](https://github.com/crisprintsstuff/OxyBrush-Beta/blob/v6.0.0-beta.5.6/README.md#controls)

## Try the browser build

The Web Preview runs locally in a browser with WebGL 2. Open an OBJ or an ordinary-mesh OxyBrush project, sculpt or paint masks, and export OBJ or download an `.oxb` to take into desktop Beta. The browser keeps a local recovery draft and supports projects up to 250,000 triangles. The workspace menus, toolbar editor, and workflows in the desktop guides use the installed app. [Open Web Preview](https://crisprintsstuff.github.io/OxyBrush-Beta/) · [Browser build guide](https://github.com/crisprintsstuff/OxyBrush-Beta/blob/v6.0.0-beta.5.6/docs/rfcs/0077-browser-sculpt-preview.md)
