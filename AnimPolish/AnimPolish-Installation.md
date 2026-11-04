
AnimPolish doesn't use any plugins, so it can be installed at most studios and schools, as well as at home.

## Installer

1. Unzip the download.
2. Drag and drop `INSTALL_dragIntoMayaViewport.py` into a Maya viewport.
3. Choose where to install. The default is `maya/scripts`. **Browse** picks a different folder, and **Default** sets it back to `maya/scripts`.
4. Press **Install**.

The installer copies the `animPolish2` folder there, and adds an AnimPolish button to your current shelf. Keep the installer next to the `animPolish2` folder from the download, or it won't be able to find it.

AnimPolish 2 has its own `animPolish2` folder, so AnimPolish 1 (in an `animPolish` folder) can stay installed next to it.

Tested in Maya 2024+, but may work in 2022+.

## Manual Install

1. Unzip and copy the `animPolish2` folder into `maya/scripts`, so the end result is `maya/scripts/animPolish2`.
   - Windows: `Documents/maya/scripts`
   - macOS: `~/Library/Preferences/Autodesk/maya/scripts`
   - Linux: `~/maya/scripts`
2. Restart Maya.
3. Run the code below in a Python tab of the Script Editor, or make a shelf button by middle-mouse-dragging it to a shelf.

```python
import animPolish2.ui
animPolish2.ui.ui()
```

A shelf icon is included at `animPolish2/images/animpolish2_shelfIcon.png`.

The `animPolish2` folder can also go in any other folder on Maya's Python path, such as a studio scripts folder set with `PYTHONPATH` or `MAYA_APP_DIR`.

## Updating

Run the installer from the new download. If AnimPolish is already installed there, it's replaced with the new version, and the new copy is used right away. To update manually, replace the `animPolish2` folder and restart Maya.

Your settings, remembered UI state, and copied attributes are kept in your User Data Folder, which is an `animPolish/userData` folder in your Maya application folder (next to your prefs), so reinstalling never touches them. Locked settings are in `animPolish2/settings_overrides.json`, which the installer keeps when it reinstalls. If you replace the folder by hand, copy it over first.

If Check For Updates is enabled in Settings, AnimPolish checks online for a newer version once a day when it opens, and lets you know if there is one. You can always check from **Help > Check For Updates**.

## Studio Setup

Installing for a studio or school, on a shared or server install? See [Studio Admin](AnimPolish-Studio-Admin), to give each user their own settings folder, and lock settings for everyone with `settings_overrides.json`.

## Sticky Mod

AnimPolish includes Sticky Mod 2 in its Deformers tab, so the standalone version isn't needed. Both can be installed at the same time, and Sticky Mods created with either one work in both.

## Uninstalling

Delete the `animPolish2` folder, and the shelf button. Existing scenes keep working, since the tools only use stock Maya nodes.
