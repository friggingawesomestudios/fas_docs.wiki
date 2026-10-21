
AnimPolish doesn't use any plugins, so it can be installed at most studios and schools, as well as at home.

## Installer

1. Unzip the download.
2. Drag and drop `INSTALL_dragIntoMayaViewport.py` into a Maya viewport.
3. Choose where to install. The default is `maya/scripts`. **Browse** picks a different folder, and **Default** sets it back to `maya/scripts`.
4. Press **Install**.

The installer copies the `animPolish` folder there, and adds an AnimPolish button to your current shelf. Keep the installer next to the `animPolish` folder from the download, or it won't be able to find it.

Tested in Maya 2024+, but likely compatible in 2022+.

## Manual Install

1. Unzip and copy the `animPolish` folder into `maya/scripts`, so the end result is `maya/scripts/animPolish`.
   - Windows: `Documents/maya/scripts`
   - macOS: `~/Library/Preferences/Autodesk/maya/scripts`
   - Linux: `~/maya/scripts`
2. Restart Maya.
3. Run the code below in a Python tab of the Script Editor, or make a shelf button by middle-mouse-dragging it to a shelf.

```python
import animPolish.ui
animPolish.ui.ui()
```

A shelf icon is included at `animPolish/images/animpolish2_shelfIcon.png`.

The `animPolish` folder can also go in any other folder on Maya's Python path, such as a studio scripts folder set with `PYTHONPATH` or `MAYA_APP_DIR`.

## Updating

Run the installer from the new download. If AnimPolish is already installed there, it's replaced with the new version, and the new copy is used right away. To update manually, replace the `animPolish` folder and restart Maya.

Your settings, remembered UI state, and copied attributes are kept in `animPolish/userData`, and studio settings in `animPolish/studio_overrides.json`. The installer keeps both when it reinstalls. If you replace the folder by hand, copy them over first.

If Check For Updates is enabled in Settings, AnimPolish checks online for a newer version once a day when it opens, and lets you know if there is one. You can always check from **Help > Check For Updates**.

## Studio Setup

Each user's settings are saved in their User Data Folder, which is `animPolish/userData` by default. On a shared install that would be one folder for everyone, so studios and schools should move it per user, with `userDataPath_string` in `studio_overrides.json`. See [Settings and Menus](AnimPolish-Settings-and-Menus#studio-overrides).

## Sticky Mod

AnimPolish includes Sticky Mod 2 in its Deformers tab, so the standalone version isn't needed. Both can be installed at the same time, and Sticky Mods created with either one work in both.

## Uninstalling

Delete the `animPolish` folder, and the shelf button. Existing scenes keep working, since the tools only use stock Maya nodes.
