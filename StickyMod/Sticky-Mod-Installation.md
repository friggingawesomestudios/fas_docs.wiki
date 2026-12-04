<!-- contents -->
# Contents

- [Overview](#overview)
- [Technical Documentation](#technical-documentation)
  - [Installer](#installer)
  - [Manual Install](#manual-install)
  - [Updating](#updating)
  - [Studio Setup](#studio-setup)
  - [Uninstalling](#uninstalling)
<!-- /contents -->

# Overview

Sticky Mod doesn't use any plugins, so it can be installed at most studios and schools, as well as at home. Drag the installer into a Maya viewport, or copy the `stickyMod` folder into `maya/scripts` by hand.

Tested in Maya 2023+, but may work in 2022+.

# Technical Documentation

## Installer

1. Unzip the download.
2. Drag and drop `INSTALL_dragIntoMayaViewport.py` into a Maya viewport.
3. Choose where to install. The default is `maya/scripts`. **Browse** selects a different folder, and **Default** sets it back to `maya/scripts`.
4. Select a shelf in **Add button to shelf**, or ‘None’ for no shelf button. If a shelf already has a Sticky Mod button, selecting a different shelf moves it.
5. Press **Install**, then **Launch Sticky Mod**.

The installer copies the `stickyMod` folder from next to it into the chosen folder, so keep the two together. To install into a folder Maya doesn't load scripts from on startup, press **Install Anyway** when asked.

## Manual Install

1. Unzip and copy the `stickyMod` folder into `maya/scripts`, so the end result is `maya/scripts/stickyMod`.
   - Windows: `Documents/maya/scripts`
   - macOS: `~/Library/Preferences/Autodesk/maya/scripts`
   - Linux: `~/maya/scripts`
2. Restart Maya.
3. Run the code below in a Python tab of the Script Editor, or middle-mouse-drag it to a shelf to make a shelf button.

```python
import stickyMod.ui
stickyMod.ui.ui()
```

A shelf icon is included at `stickyMod/images/stickyMod2_shelfIcon.png`. The `stickyMod` folder can also go in any other folder on Maya's Python path, such as a studio scripts folder set with `PYTHONPATH` or `MAYA_APP_DIR`.

## Updating

Run the installer from the new download. If Sticky Mod is already installed in that folder, it's replaced, and the new copy is used right away. To update manually, replace the `stickyMod` folder and restart Maya.

Settings are stored in Maya's prefs as optionVars, not in the `stickyMod` folder, so they're preserved when updating. With Check For Updates on in Settings, Sticky Mod checks for a newer version once a day when it opens.

## Studio Setup

For a shared or server install, and locking settings for everyone with `settings_overrides.json`, see [Studio Admin](Sticky-Mod-Studio-Admin).

## Uninstalling

Delete the `stickyMod` folder and the shelf button. Sticky Mods in existing scenes keep working, since they only use stock Maya nodes.
