<!-- contents -->
# Contents

- [Overview](#overview)
- [Technical Documentation](#technical-documentation)
  - [Installer](#installer)
  - [Manual Install](#manual-install)
  - [Updating](#updating)
  - [Studio Setup](#studio-setup)
  - [Sticky Mod](#sticky-mod)
  - [Uninstalling](#uninstalling)
<!-- /contents -->

# Overview

AnimPolish doesn't use any plugins, so it can be installed at most studios and schools, as well as at home. Drag the installer into a Maya viewport, choose a folder and a shelf, and press **Install**.

Tested in Maya 2023+, but may work in 2022+.

# Technical Documentation

## Installer

1. Unzip the download.
2. Drag and drop `INSTALL_dragIntoMayaViewport.py` into a Maya viewport.
3. Choose where to install. The default is `maya/scripts`. **Browse** selects a different folder, and **Default** sets it back to `maya/scripts`.
4. Choose a shelf in **Add button to shelf**, or ‘None’. It starts on your current shelf, or on ‘None’ if a button from an earlier install is already on a shelf. ‘None’ preserves that button.
5. Press **Install**. The message after it has a **Launch** button that opens AnimPolish right away.

The installer copies the `animPolish2` folder there, and adds an AnimPolish button to the chosen shelf, replacing a button from an older install. It needs to stay next to the `animPolish2` folder from the download. A folder Maya doesn't load scripts from on startup (not on `MAYA_SCRIPT_PATH` or `PYTHONPATH`) asks to **Install Anyway** first, since you'd need your own launcher code to run it from there. Right-click the shelf button to open any tool in its own window. See [Tear Off](AnimPolish-Basic-Use#tear-off).

AnimPolish 2 has its own `animPolish2` folder, so AnimPolish 1 (in an `animPolish` folder) can stay installed next to it.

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

A shelf icon is included at `animPolish2/images/animpolish2_shelfIcon.png`. The `animPolish2` folder can also go in any other folder on Maya's Python path, such as a studio scripts folder set with `PYTHONPATH` or `MAYA_APP_DIR`.

## Updating

Run the installer from the new download. It replaces the installed version, and the new copy is used right away. To update manually, replace the `animPolish2` folder and restart Maya.

Your settings, remembered UI state, copied attributes and weights, and other user data are saved in your User Data Folder, an `animPolish/userData` folder in your Maya application folder, so reinstalling doesn't affect them. Locked settings are in `animPolish2/settings_overrides.json`, which the installer preserves. If you replace the folder manually, copy that file over first.

If Check For Updates is enabled in Settings, AnimPolish checks for a newer version once a day when it opens.

## Studio Setup

For a shared or server install at a studio or school, see [Studio Admin](AnimPolish-Studio-Admin). It covers giving each user their own settings folder, locking settings for everyone with `settings_overrides.json`, recommended locks, and shelf and menu launchers.

## Sticky Mod

AnimPolish includes Sticky Mod 2 in its Deformers tab, so the standalone version isn't needed. Both can be installed at the same time, and Sticky Mods created with either one work in both.

## Uninstalling

Delete the `animPolish2` folder and the shelf button. To remove your settings too, delete the User Data Folder (**General > Explore User Data Folder** opens it). Existing scenes keep working, since the tools only use stock Maya nodes.
