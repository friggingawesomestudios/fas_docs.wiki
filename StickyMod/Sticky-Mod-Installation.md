
Sticky Mod doesn't use any plugins, so it can be installed at most studios and schools, as well as at home.

## Installer

1. Unzip the download.
2. Drag and drop `INSTALL_dragIntoMayaViewport.py` into a Maya viewport.
3. Choose where to install. The default is `maya/scripts`. **Browse** picks a different folder, and **Default** sets it back to `maya/scripts`.
4. Pick a shelf in **Add button to shelf**, or None for no shelf button. It starts on your current shelf, or on None if a shelf already has a Sticky Mod button from an earlier install. Picking a different shelf moves that button.
5. Press **Install**, then **Launch Sticky Mod** to open it.

The installer copies the `stickyMod` folder there, and adds the shelf button. Keep the installer next to the `stickyMod` folder from the download, or it won't be able to find it. If you pick a folder Maya doesn't load scripts from on startup, it warns you first, and **Install Anyway** installs there regardless.

Tested in Maya 2024+, but may work in 2022+.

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

Run the installer from the new download. If Sticky Mod is already installed there, it's replaced with the new version, and the new copy is used right away. To update manually, replace the `stickyMod` folder and restart Maya.

Settings are stored in Maya's prefs as optionVars, not in the `stickyMod` folder, so they're kept when reinstalling or updating.

If Check For Updates is enabled in Settings, Sticky Mod checks online for a newer version once a day when it opens, and lets you know if there is one. You can always check from **Help > Check For Updates**.

## Studio Setup

Installing for a studio or school, on a shared or server install? See [Studio Admin](Sticky-Mod-Studio-Admin), to force settings for everyone with `settings_overrides.json`.

## Uninstalling

Delete the `stickyMod` folder, and the shelf button. Sticky Mods in existing scenes keep working, since they only use stock Maya nodes.
