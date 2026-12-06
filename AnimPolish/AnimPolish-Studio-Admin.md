<!-- contents -->
# Contents

- [Overview](#overview)
- [Technical Documentation](#technical-documentation)
  - [Shared Install Instructions](#shared-install-instructions)
    - [Shelf Button](#shelf-button)
    - [Menu Buttons](#menu-buttons)
    - [Updating a Shared Install](#updating-a-shared-install)
  - [What It Saves and Where](#what-it-saves-and-where)
  - [Startup and Network](#startup-and-network)
  - [Settings Overrides](#settings-overrides)
    - [Common Studio Settings](#common-studio-settings)
  - [User Data Folder](#user-data-folder)
  - [Scene Data Path](#scene-data-path)
  - [Flutter Presets Folder](#flutter-presets-folder)
  - [Sticky Mod](#sticky-mod)
  - [Scenes](#scenes)
<!-- /contents -->

# Overview

Instructions for studios, schools, and anyone setting up AnimPolish for a group of users. Note that AnimPolish doesn't use plugins or need admin rights, so it can be installed anywhere on Maya's Python path.

# Technical Documentation

## Shared Install Instructions

1. Copy the `animPolish2` folder into a scripts folder everyone can read, such as one on a server that's in each user's `PYTHONPATH`. Alternatively, use the included [INSTALL_dragIntoMayaViewport.py](AnimPolish-Installation#installer), which lets you pick a custom install path.
2. If you want each user's [User Data Folder](#user-data-folder) to be stored somewhere other than their personal Maya application folder, such as a server, change and lock it in the Settings UI under **Settings Overrides (Advanced)**, or manually in `animPolish2/settings_overrides.json`. Either way, it can use the user name, like `"//server/animPolish_users/%USERNAME%"`. It's also recommended to set `animPolish2/settings_overrides.json` to read only to prevent users from modifying it.
3. In the same `Settings Overrides` UI/JSON mentioned above, you can set and lock nearly any setting or tool parameter in the UI from user access. The most common ones can be found [here](#common-studio-settings).
4. See the [shelf button](#shelf-button) section below to make a shelf launcher, complete with right click buttons to launch stand-alone windows for each tool. If you would prefer to make a menu launcher, consider using/modifying the code in the [menu buttons](#menu-buttons) section below.

When the installer is pointed at a folder that isn't in `PYTHONPATH` or `MAYA_SCRIPT_PATH`, it warns first, since users' Maya won't find AnimPolish there until that folder is added.

The install folder can be read-only. AnimPolish only writes to it to make or update `settings_overrides.json`.

One copy covers every Maya version a user has, so there's no need for a copy per version. See [Installation](AnimPolish-Installation) for the supported versions.

### Shelf Button

The launch code is:

```python
import animPolish2.ui
animPolish2.ui.ui()
```

The installer's shelf button has the AnimPolish icon, and right-clicking it opens any tool in its own window. Run either of these in a user's Maya to add the same button to the shelf that's showing. Both get the icon and the tool list from the installed copy, so they always match its version. The Deformers and Workflows items are headers, and turn grey once AnimPolish opens.

Maya saves the shelf when it closes, so run it once per user, not on every startup.

Python:

```python
import os
import maya.cmds as cmds
import maya.mel as mel
import animPolish2.ui

# Adds the button to the shelf that's showing
top = mel.eval('global string $gShelfTopLevel; $anipolShelfTop = $gShelfTopLevel')
shelf = top + '|' + cmds.tabLayout(top, q=True, st=True)
icon = os.path.dirname(animPolish2.ui.__file__).replace(os.sep, '/') + '/images/animpolish2_shelfIcon.png'
items = animPolish2.ui.shelf_items()
cmds.shelfButton(parent=shelf, label='animPolish2', annotation='Launch AnimPolish 2!', docTag='animPolish2',
    style='iconOnly', image=icon, image1=icon, sourceType='python',
    command='import animPolish2.ui\nanimPolish2.ui.ui()',
    menuItem=items, menuItemPython=list(range(len(items))))
```

MEL:

```mel
// Adds the button to the shelf that's showing
global string $gShelfTopLevel;
string $shelf = $gShelfTopLevel + "|" + `tabLayout -q -st $gShelfTopLevel`;
python("import os, animPolish2.ui");
string $icon = python("os.path.dirname(animPolish2.ui.__file__).replace(os.sep, '/') + '/images/animpolish2_shelfIcon.png'");
string $labels[] = python("[item[0] for item in animPolish2.ui.shelf_items()]");
string $commands[] = python("[item[1] for item in animPolish2.ui.shelf_items()]");
string $menu = "";
for ($i = 0; $i < size($labels); $i++)
    $menu += " -mi \"" + encodeString($labels[$i]) + "\" \"" + encodeString($commands[$i]) + "\" -mip " + $i;
eval("shelfButton -p \"" + $shelf + "\" -l \"animPolish2\" -ann \"Launch AnimPolish 2!\" -dtg \"animPolish2\""
    + " -style \"iconOnly\" -i \"" + $icon + "\" -i1 \"" + $icon + "\" -stp \"python\""
    + " -c \"import animPolish2.ui\\nanimPolish2.ui.ui()\"" + $menu);
```

### Menu Buttons

To launch AnimPolish from Maya's main menu bar instead, run one of these from your pipeline's Maya startup code, such as a studio module or launcher. A `userSetup.py` or `userSetup.mel` works too. Maya doesn't save menus the way it saves shelves, so it has to run every time Maya starts. To add the items to a studio menu you already have, call `anipol_menu_fill` (`anipolMenuFill` in MEL) with that menu's name. The menu has **Launch AnimPolish** under a Main AnimPolish UI divider, then every tool under Standalone Deformer UI and Standalone Workflow UI dividers, each opening in its own window. It fills in the first time it's opened, so AnimPolish isn't loaded while Maya starts, and the tool list always matches the installed version.

Python:

```python
import maya.cmds as cmds
import maya.mel as mel


def anipol_menu_fill(menu):
    # Runs the first time the menu opens, so AnimPolish isn't loaded on startup
    import animPolish2.ui
    cmds.menuItem(parent=menu, divider=True, dividerLabel='Main AnimPolish UI')
    cmds.menuItem(parent=menu, label='Launch AnimPolish', sourceType='python',
        command='import animPolish2.ui\nanimPolish2.ui.ui()')
    headers = {'Deformers': 'Standalone Deformer UI', 'Workflows': 'Standalone Workflow UI'}
    for label, command in animPolish2.ui.shelf_items():
        if command == 'pass':
            cmds.menuItem(parent=menu, divider=True, dividerLabel=headers.get(label, label))
        else:
            cmds.menuItem(parent=menu, label=label, sourceType='python', command=command)


def anipol_menu():
    # Adds an AnimPolish menu to Maya's main menu bar
    main = mel.eval('global string $gMainWindow; $anipolMain = $gMainWindow')
    if cmds.menu('animPolishMenu', exists=True):
        cmds.deleteUI('animPolishMenu')
    menu = cmds.menu('animPolishMenu', parent=main, label='AnimPolish', tearOff=True)
    cmds.menu(menu, e=True, postMenuCommandOnce=True, postMenuCommand=lambda *args: anipol_menu_fill(menu))


cmds.evalDeferred(anipol_menu, lowestPriority=True)
```

MEL:

```mel
// Runs the first time the menu opens, so AnimPolish isn't loaded on startup
global proc anipolMenuFill(string $menu)
{
    python("import animPolish2.ui");
    menuItem -p $menu -divider true -dividerLabel "Main AnimPolish UI";
    menuItem -p $menu -l "Launch AnimPolish" -stp "python" -c "import animPolish2.ui\nanimPolish2.ui.ui()";
    string $labels[] = python("[item[0] for item in animPolish2.ui.shelf_items()]");
    string $commands[] = python("[item[1] for item in animPolish2.ui.shelf_items()]");
    for ($i = 0; $i < size($labels); $i++) {
        if ($commands[$i] == "pass") {
            string $header = $labels[$i];
            if ($header == "Deformers")
                $header = "Standalone Deformer UI";
            else if ($header == "Workflows")
                $header = "Standalone Workflow UI";
            menuItem -p $menu -divider true -dividerLabel $header;
        }
        else
            menuItem -p $menu -l $labels[$i] -stp "python" -c $commands[$i];
    }
}

// Adds an AnimPolish menu to Maya's main menu bar
global proc anipolMenu()
{
    global string $gMainWindow;
    if (`menu -exists animPolishMenu`)
        deleteUI animPolishMenu;
    menu -p $gMainWindow -l "AnimPolish" -to true animPolishMenu;
    menu -e -pmo true -pmc "anipolMenuFill animPolishMenu" animPolishMenu;
}

evalDeferred -lp "anipolMenu";
```

### Updating a Shared Install

Replace the files in the `animPolish2` folder with the new ones, and keep your `settings_overrides.json`. Users get the new version the next time they start Maya. You can also use [INSTALL_dragIntoMayaViewport.py](AnimPolish-Installation#installer) to update the install without overriding overrides or user data.

## What It Saves and Where

| What | Where |
| --- | --- |
| Settings, remembered UI state, copied attributes, copied paint weights, recent Cache Pipeline paths, and where each Tear Off window was last | Each user's [User Data Folder](#user-data-folder). |
| Where the User Data Folder is, update check dates, and a few menu and window options, such as the Weights menu's Paste Mode and Smooth Count | Each user's Maya prefs (`userPrefs.mel`), as optionVars starting with `animPolish_` or `anipol_`. |
| Geometry caches | The [Scene Data Path](#scene-data-path). |
| Cache Pipeline caches | The Path in the [Cache Pipeline](AnimPolish-Cache-Pipeline) section. It's saved in the scene as typed, so environment variables still work on other machines. |
| Saved paint maps and exported settings | Only where the user saves them. |
| Flutter presets | The [Flutter Presets Folder](#flutter-presets-folder). |
| Recent paint maps | In the scene, on an `anipol_recentPaintMaps` node. |
| Locked settings | `settings_overrides.json` in the `animPolish2` folder. |
| Deformers and setups | In the scene, as stock Maya nodes with a few extra attributes. |

Nothing else is written anywhere.

## Startup and Network

Nothing runs when Maya starts. AnimPolish doesn't add anything to `userSetup.py`, set environment variables, or load plugins. The [menu buttons](#menu-buttons) code is your own startup code, and only loads AnimPolish once the menu is opened. The installer only copies the folder and adds a shelf button. Its script jobs only run while the window is open. Once a tool bakes a cache, a scene save callback stays until Maya closes, to clean up unused cache files (see [Scene Data Path](#scene-data-path)).

The only internet access is the update check. At most once a day, when the window opens, it reads this file in the background, and sends nothing:

```
https://raw.githubusercontent.com/friggingawesomestudios/fas_updates/main/animPolish.json
```

If the daily check can't connect, nothing is shown. A check run from **Help > Check For Updates** shows a message if it fails. Turn the daily check off for everyone with `main_settings > general > check_for_updates` (see [Settings Overrides](AnimPolish-Settings-Overrides)). The Help menu links only open a web browser when someone clicks them.

## Settings Overrides

Lock nearly any setting or UI parameter for everyone using the install with `settings_overrides.json` in the `animPolish2` folder, and make it read-only once it's set up. See [Settings Overrides](AnimPolish-Settings-Overrides) for how it works and the name of every setting.

### Common Studio Settings

Settings worth locking for a group of users. Every name is listed in [Settings Overrides JSON Keys](AnimPolish-Settings-Overrides#settings-overrides-json-keys). To see just these in the Settings Overrides window, press **Filter For Common Studio Settings** next to the Filter field.

| Name | Recommendation |
| --- | --- |
| `main_settings > general > check_for_updates` | `false`, so users stay on the version you installed. It also skips the daily check on machines with no internet access. |
| `main_settings > general > long_launch_popup` | `false`, so users aren't offered the Compatibility Wizard after slow launches, such as when you've already set the UI Drawing Style for them. |
| `main_settings > general > os_compatibility_popup` | `false` once you've checked the UI on your studio's operating system, so users aren't asked to walk through the Compatibility Wizard. |
| `main_settings > user_data > user_data_folder` | A server folder with the user name in it, for users who move between machines. See [User Data Folder](#user-data-folder). |
| `main_settings > user_data > scene_data_path` | A path in your shot or cache folders, so geometry caches are written where your pipeline expects. See [Scene Data Path](#scene-data-path). |
| `main_settings > user_data > flutter_presets_folder` | One network folder, so everyone shares the same Flutter presets. See [Flutter Presets Folder](#flutter-presets-folder). |
| `main_settings > general > cache_handle_frames` | Your shot handle length, so baked caches cover the frames outside the cut. |
| `cache_pipeline > settings > export_normals` | Usually left unlocked. The intended workflow is for artists to export without normals while working, then turn them back on for the final export in cache-based pipelines, where renders or other software read the caches directly. That leaves room for user error, so lock it to `true` if a final export without normals is a risk, at the cost of slower exports. |
| `cache_pipeline > settings > import_normals` | `false` (the default), so cached scenes play back faster while polishing. Depending on the mesh, normals slow playback to some degree. `true` only if hard-surface parts need to shade like the original. |
| `main_settings > appearance > ui_drawing_style` | `"Maya Native - True (Fastest Launch, High Compatibility)"` if the UI looks broken on your machines. It also launches the fastest. |

## User Data Folder

Each user's settings, remembered UI state, copied attributes, copied paint weights, recent Cache Pipeline paths, and Tear Off window positions are saved in their User Data Folder. By default that's an `animPolish/userData` folder in the user's Maya application folder (where their prefs are), so a shared or read-only install works with no setup. Users can move it themselves in Settings. To force one location for everyone, such as a server, set `main_settings > user_data > user_data_folder`:

- Environment variables work, such as `%USERNAME%`, `$USER`, or your own, like `$STUDIO_USER_DIR`. So do `~` for the home folder and `{anipol_user}` for the user name.
- The folder is created the first time it's used.
- If it can't be created, the default folder is used instead, with a warning.
- Empty quotes (`""`) lock everyone to the default folder.

Users can see where theirs is in **General > Settings > User Data**, and open it with the **Explore** icon next to the field. When a user moves their User Data Folder, their files are copied to the new folder and left in the old one. Files already in the new folder aren't replaced.

## Scene Data Path

Repel, Subdue, Smear, Jiggle, and Bake-n-Blend write geometry caches to the Scene Data Path. Nothing in AnimPolish uses the Maya project, so it doesn't matter whether your pipeline sets one. Each scene gets its own folder there, with a folder per tool inside, and the scene has to be saved first.

The default (Auto) is `{anipol_sceneFolder}/animPolish`, an `animPolish` folder next to the scene file. Force your own with `main_settings > user_data > scene_data_path`:

- `{anipol_sceneFolder}`, `{anipol_sceneName}`, `{anipol_sceneFile}`, `{anipol_user}`, and `{anipol_userDataFolder}` stand in for the open scene's folder, its name without the extension, its file name, the user name, and the user's User Data Folder.
- Environment variables work, such as `%SHOT%` or `$SHOT`, and so does `~`.
- The scene's name is added as a folder unless the path already uses `{anipol_sceneName}` or `{anipol_sceneFile}`, so two versions of a scene in one folder don't share caches.
- The cache cleanup that runs on save only deletes files made since Maya was opened that no scene has been saved or exported with, and only in the saved scene's own folder. A file any scene was saved with is preserved, so Save As versions and scenes that share a folder don't lose their caches.
- If the folder can't be created, the tool stops with a warning, and nothing is baked.

For example: `"scene_data_path": "$SHOT_ROOT/caches/animPolish/{anipol_user}"`.

`main_settings > general > cache_handle_frames` adds frames before and after the range to every cache, for shot handles.

## Flutter Presets Folder

Flutter presets are saved and read here. The default is `{anipol_userDataFolder}/flutterPresets`, a `flutterPresets` folder in each user's User Data Folder, so it follows the User Data Folder. Presets already saved aren't copied when the User Data Folder moves, so copy the `flutterPresets` folder over by hand. To share presets, point everyone at the same network folder with `main_settings > user_data > flutter_presets_folder`. It can use `{anipol_userDataFolder}`, `{anipol_user}`, environment variables, and `~`.

## Sticky Mod

AnimPolish has Sticky Mod built in, and uses its own settings and overrides for it. The standalone Sticky Mod has its own `settings_overrides.json`. See [Sticky Mod Studio Admin](Sticky-Mod-Studio-Admin).

## Scenes

AnimPolish only uses stock Maya nodes, so scenes polished with it open and play on any Maya install, including render farms and machines without AnimPolish.
