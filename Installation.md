
Sticky Mod doesn't use any plugins, so it can be installed at most studios and schools, as well as at home.

## Installer

1. Unzip the download.
2. Drag and drop `INSTALL_dragIntoMayaViewport.py` into a Maya viewport.
3. Choose where to install. The default is `maya/scripts`. **Browse** picks a different folder, and **Default** sets it back to `maya/scripts`.
4. Press **Install**.

The installer copies the `stickyMod` folder there, and adds a Sticky Mod button to your current shelf. If the button already exists on that shelf from an older install, it's replaced, so there aren't two.

- The installer has to stay next to the `stickyMod` folder from the download. If it can't find a complete `stickyMod` folder next to it, it stops without changing anything.
- If you choose a folder Maya doesn't source on startup, it warns you first. Installing there is only recommended for advanced users, who will need to source the custom folder, and/or write custom launcher code.
- If the shelf button can't be made, the installer shows the launch code with a **Copy Code** button, so you can make your own.
- Tested in Maya 2024+, but likely compatible in 2022+. Versions older than Maya 2022 show a message instead of installing.

## Manual Install

1. Unzip and copy the `stickyMod` folder into `maya/scripts`, so the end result is `maya/scripts/stickyMod`.
   - Windows: `Documents/maya/scripts`
   - macOS: `~/Library/Preferences/Autodesk/maya/scripts`
   - Linux: `~/maya/scripts`
2. Restart Maya.
3. Run the code below in a Python tab of the Script Editor, or make a shelf button by middle-mouse-dragging it to a shelf.

```python
import stickyMod.ui
stickyMod.ui.ui()
```

A shelf icon is included at `stickyMod/images/stickyMod2_shelfIcon.png`.

The `stickyMod` folder can also go in any other folder on Maya's Python path, such as a studio scripts folder set with `PYTHONPATH` or `MAYA_APP_DIR`.

## Updating

Run the installer from the new download. If Sticky Mod is already installed there, it's replaced with the new version, and you'll be asked to restart Maya. To update manually, replace the `stickyMod` folder and restart Maya.

Settings are stored in Maya's prefs as optionVars, not in the `stickyMod` folder, so they're kept when reinstalling or updating.

If Check For Updates is enabled in Settings, Sticky Mod checks online for a newer version once a day when it opens, and lets you know if there is one. You can always check from **Help > Check For Updates**.

## AnimPolish

AnimPolish includes Sticky Mod 2 in its Deformers tab, so the standalone version isn't needed. Both can be installed at the same time, and Sticky Mods created with either one work in both.

## Uninstalling

Delete the `stickyMod` folder, and the shelf button. Sticky Mods in existing scenes keep working, since they only use stock Maya nodes.
