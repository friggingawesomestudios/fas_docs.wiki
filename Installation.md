
1. Unzip and copy the `stickyMod` folder into `maya/scripts`.
   - Windows: `Documents/maya/scripts`
   - macOS: `~/Library/Preferences/Autodesk/maya/scripts`
   - Linux: `~/maya/scripts`
2. Restart Maya.
3. Run the code below in a Python tab, or make a shelf button by middle-mouse-dragging it from the Script Editor to a shelf.

```python
import stickyMod.ui
stickyMod.ui.ui()
```

A shelf icon is included at `stickyMod/images/stickyMod2_shelfIcon.png`.

The `stickyMod` folder can also go in any other folder on Maya's Python path, such as a studio scripts folder set with `PYTHONPATH` or `MAYA_APP_DIR`.

## Updating

Replace the `stickyMod` folder with the new one and restart Maya. Settings are stored in Maya's prefs as optionVars, not in the folder, so they're kept.

If Check For Updates is enabled in Settings, Sticky Mod checks online for a newer version once a day when it opens, and lets you know if there is one. You can always check from **Help > Check For Updates**.

## AnimPolish

AnimPolish includes Sticky Mod 2 in its Deformers tab, so the standalone version isn't needed. Both can be installed at the same time, and Sticky Mods created with either one work in both.

## Uninstalling

Delete the `stickyMod` folder. Sticky Mods in existing scenes keep working, since they only use stock Maya nodes.
