<!-- contents -->
**Contents**

- [Install](#install)
- [Shared Installs](#shared-installs)
- [Updating](#updating)
- [Uninstalling](#uninstalling)
<!-- /contents -->

Character Sidekick is included with the fRigging Awesome rigs, in your downloads on Gumroad. It doesn't use any plugins, so it can be installed at most studios and schools, as well as at home.

## Install

1. Unzip and copy the `fas_charSidekick` folder into `maya/scripts`, so the end result is `maya/scripts/fas_charSidekick`.
   - Windows: `Documents/maya/scripts`
   - macOS: `~/Library/Preferences/Autodesk/maya/scripts`
   - Linux: `~/maya/scripts`
2. Restart Maya.
3. Run the code below in a Python tab of the Script Editor, or make a shelf button by middle-mouse-dragging it to a shelf.

```python
import fas_charSidekick.ui
fas_charSidekick.ui.run(dock=1)
```

The window opens docked to the right side of Maya. Use `dock=0` instead for a floating window.

The `fas_charSidekick` folder can also go in any other folder on Maya's Python path, such as a studio scripts folder set with `PYTHONPATH` or `MAYA_APP_DIR`.

## Shared Installs

Copy Pose and Paste Pose save the copied pose to a file inside the `fas_charSidekick` folder. If multiple people run Character Sidekick from one shared folder, they'll overwrite each other's copied poses. To avoid that, set `user_data_directory` near the top of `fas_charSidekick/ui.py` to a folder for each user, such as one built from their user name.

## Updating

Replace the `fas_charSidekick` folder with the new one, and restart Maya.

## Uninstalling

Delete the `fas_charSidekick` folder, and the shelf button. Scenes aren't affected, since Character Sidekick doesn't add any nodes to them.
