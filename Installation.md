# Installation

1. Unzip the download and copy the `stickyMod` folder into your `maya/scripts` folder.
   - Windows: `Documents/maya/scripts`
   - macOS: `~/Library/Preferences/Autodesk/maya/scripts`
   - Linux: `~/maya/scripts`
2. Restart Maya.
3. Run this in a Python tab of the Script Editor:

```python
import stickyMod.ui
stickyMod.ui.ui()
```

To make a shelf button, select those two lines in the Script Editor and middle-mouse-drag them onto a shelf. A shelf icon is included at `stickyMod/images/stickyMod2_shelfIcon.png`.

If your studio uses a custom `MAYA_APP_DIR` or `PYTHONPATH`, the `stickyMod` folder can go in any folder on Maya's Python path instead.

## Updating

Replace the whole `stickyMod` folder with the new one and restart Maya. Your settings are stored in Maya's prefs (optionVars), not in the folder, so they carry over.

Sticky Mod checks for a new version once a day when it opens, if Check For Updates is enabled in Settings. You can also check anytime from **Help > Check For Updates**.

## AnimPolish users

AnimPolish already includes Sticky Mod 2 in its Deformers tab, so you don't need the standalone version. Both can be installed side by side, and Sticky Mods made with either one work with both.

## Uninstalling

Delete the `stickyMod` folder. Sticky Mods already in your scenes keep working, since they're made of stock Maya nodes.
