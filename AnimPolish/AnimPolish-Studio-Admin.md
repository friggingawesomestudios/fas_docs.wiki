<!-- contents -->
**Contents**

- [Shared Install Instructions](#shared-install-instructions)
  - [Shelf Button](#shelf-button)
  - [Menu Buttons](#menu-buttons)
  - [Updating a Shared Install](#updating-a-shared-install)
- [What It Saves and Where](#what-it-saves-and-where)
- [Startup and Network](#startup-and-network)
- [Settings Overrides](#settings-overrides)
  - [From the Settings Window](#from-the-settings-window)
  - [Settings Overrides Window](#settings-overrides-window)
  - [Recommended Overrides](#recommended-overrides)
- [User Data Folder](#user-data-folder)
- [Scene Data Path](#scene-data-path)
- [Flutter Presets Folder](#flutter-presets-folder)
- [Settings Overrides Names](#settings-overrides-names)
  - [main_settings](#main_settings)
  - [menus](#menus)
  - [sculpt](#sculpt)
  - [sticky_mod](#sticky_mod)
  - [glue](#glue)
  - [repel](#repel)
  - [iron](#iron)
  - [inflate](#inflate)
  - [subdue](#subdue)
  - [smear](#smear)
  - [jiggle](#jiggle)
  - [flutter](#flutter)
  - [deformer_overview](#deformer_overview)
  - [shader_colors](#shader_colors)
  - [transform_jiggle](#transform_jiggle)
  - [arc_tracker](#arc_tracker)
  - [bake_n_blend](#bake_n_blend)
  - [cache_pipeline](#cache_pipeline)
- [Sticky Mod](#sticky-mod)
- [Scenes](#scenes)
<!-- /contents -->

Instructions for studios, schools, and anyone setting up AnimPolish for a group of users. Note that AnimPolish doesn't use plugins or need admin rights, so it can be installed anywhere on Maya's Python path.

## Shared Install Instructions

1. Copy the `animPolish2` folder into a scripts folder everyone can read, such as one on a server that's in each user's `PYTHONPATH`. Alternatively, use the included [INSTALL_dragIntoMayaViewport.py](AnimPolish-Installation#installer), which lets you pick a custom install path.
2. If you want each user's [User Data Folder](#user-data-folder) to be stored somewhere other than their personal Maya application folder, such as a server, change and lock it in the Settings UI under **Settings Overrides (Advanced)**, or manually in `animPolish2/settings_overrides.json`. Either way, it can use the user name, like `"//server/animPolish_users/%USERNAME%"`. It's also recommended to set `animPolish2/settings_overrides.json` to read only to prevent users from modifying it.
3. In the same `Settings Overrides` UI/JSON mentioned above, you can set and lock nearly any setting or tool parameter in the UI from user access. Some recommendations can be found [here](#recommended-overrides).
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

If the daily check can't connect, nothing is shown. A check run from **Help > Check For Updates** shows a message if it fails. Turn the daily check off for everyone with `main_settings > general > check_for_updates` (below). The Help menu links only open a web browser when someone clicks them.

## Settings Overrides

`settings_overrides.json` sits in the `animPolish2` folder, next to `ui.py`. It lists every Settings window setting, Weights menu option, and UI parameter, all set to `null`, which changes nothing. Fields that pick things in the scene, like the ones with a Load button and custom frame ranges, aren't in it. Put a value in place of `null` to lock it for everyone:

- `true` and `false` for checkboxes and on/off settings.
- The exact text from the menu or mode picker, in quotes, like `"Left"`.
- A number, in the range of the field.
- A path or text, in quotes.

Locked settings are greyed out in the UI, their tooltips start with ‘Locked in settings_overrides.json.’, and Restore Defaults doesn't change them. Anything misspelled or out of range is skipped, with a warning in the Script Editor.

The file is nested like the UI: `main_settings` has a section for each part of the Settings window, `menus` has the Weights menu's options, and each tool has its own section, with a section inside it for each sub-toolbar. This example turns off update checks, docks to the left, gives each user their own folder on a server, and keeps Sculpt's Vis Toggle on:

```json
{
    "main_settings": {
        "general": {
            "check_for_updates": false
        },
        "docking": {
            "dock_side": "Left"
        },
        "user_data": {
            "user_data_folder": "//server/animPolish_users/%USERNAME%"
        }
    },
    "sculpt": {
        "vis_toggle": true
    }
}
```

On machines with no internet access, or behind a proxy, set `check_for_updates` to `false` to skip the daily check.

Settings missing from the file are added back as `null`. If it's deleted or emptied, AnimPolish creates a new one the next time it opens, and settings added in new versions are added to it as `null`. The tools' sections get their names from the toolbar titles and labels in the UI, so they're added the first time the UI opens. Options that were renamed or removed in a new version drop out of the file when they're still `null`. If one was set, it stays, with a warning that it isn't a setting. The installer preserves the file when it reinstalls or updates.

### From the Settings Window

The **Settings Overrides (Advanced)** section of the Settings window has buttons for the file:

- **Adjust Settings Overrides JSON Visually** opens the AnimPolish Settings Overrides window (below).
- **Open Settings Overrides JSON** opens the file in your default text editor.
- **Reset Settings Overrides** sets everything in it back to `null`, so nothing is locked.

Once it's set up, make `settings_overrides.json` read-only (or the whole install folder). The buttons are greyed out when the file is read-only, so the locks can't be changed from the Settings window.

### Settings Overrides Window

Lists everything in the file in **Feature**, **Value**, and **Lock** columns, nested the same way as the file.

| Control | What It Does |
| --- | --- |
| **Filter** | Only shows settings with every word you type in their names, in any order. The Clear icon empties it. |
| **Lock** | Locks the setting to the value next to it, once you press **Commit**. The checkbox in the **Lock** header locks or unlocks every setting in the list. |
| **Value** | The value the setting gets locked to. |
| **Open Settings Overrides JSON** | Opens the file in your default text editor. |
| **Reset Settings Overrides** | Sets everything in the file back to `null`, so nothing is locked. |
| **Refresh Values From Current UI State** | Resets every value to the current state of your UI, so you can set things up in AnimPolish first. |
| **Update Main UI From Overrides UI** | Applies the values from this window to the UI and Settings window, to try them out before committing them. Locked settings keep their locked values. |
| **Commit** | Saves the locked settings to `settings_overrides.json`, and sets the rest back to `null`. |

### Recommended Overrides

Settings worth locking for a group of users. Every name is listed in [Settings Overrides Names](#settings-overrides-names).

| Name | Recommendation |
| --- | --- |
| `main_settings > general > check_for_updates` | `false`, so users stay on the version you installed. It also skips the daily check on machines with no internet access. |
| `main_settings > user_data > user_data_folder` | A server folder with the user name in it, for users who move between machines. See [User Data Folder](#user-data-folder). |
| `main_settings > user_data > scene_data_path` | A path in your shot or cache folders, so geometry caches are written where your pipeline expects. See [Scene Data Path](#scene-data-path). |
| `main_settings > user_data > flutter_presets_folder` | One network folder, so everyone shares the same Flutter presets. See [Flutter Presets Folder](#flutter-presets-folder). |
| `main_settings > general > cache_handle_frames` | Your shot handle length, so baked caches cover the frames outside the cut. |
| `menus > weights > paint_options > include_referenced_deformers` | `false` (the default), so rig deformers, like skin clusters, stay out of the Paint Deformer Weights list. |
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

## Settings Overrides Names

Each setting is described in [Settings and Menus](AnimPolish-Settings-and-Menus#settings-window), and each UI parameter on its tool's page. These are their names in `settings_overrides.json` as of this version, in the same order as the file. A `>` is a section inside a section.

### main_settings

The [Settings window](AnimPolish-Settings-and-Menus#settings-window), one section per part of it. The checkboxes under Buttons in Common Buttons show or hide each Common Button.

| Name | Label | Values |
| --- | --- | --- |
| `general > script_jobs` | Script Jobs | `true`, `false` |
| `general > remember_ui_state` | Remember UI State | `true`, `false` |
| `general > check_for_updates` | Check For Updates | `true`, `false` |
| `general > one_at_a_time_ui_focus` | One-At-A-Time UI Focus | `"Main Toolbars"`, `"Sub-Toolbars"`, `"Both"`, `"None"` |
| `general > mode_picker_style` | Mode Picker Style | `"Modern Pill"`, `"Classic Radio"` |
| `general > buttons_on_active_toolbars` | Buttons On Active Toolbars | `true`, `false` |
| `general > use_subframes_for_in_scene_caches` | Use Subframes For In-Scene Caches | `true`, `false` |
| `general > subframes_per_frame` | Per Frame (Use Subframes For In-Scene Caches) | 1 to 9 |
| `general > pause_viewport_on_bakes` | Pause Viewport On Bakes | `true`, `false` |
| `general > cache_pipeline_always_export_normals` | Cache Pipeline: Always Export Normals | `true`, `false` |
| `general > use_sticky_mod_1_tech` | Use Sticky Mod 1 Tech | `true`, `false` |
| `general > cache_pipeline_always_export_subframes` | Cache Pipeline: Always Export Subframes | `true`, `false` |
| `general > never_hide_data` | Never Hide Data | `true`, `false` |
| `general > auto_envelope_key_tangent` | Auto-Envelope Key Tangent | `"Linear"`, `"Spline"`, `"Ease In/Out"`, `"Stepped"` |
| `general > cache_handle_frames` | Cache Handle Frames | 0 to 100 |
| `appearance > ui_drawing_style` | UI Drawing Style | `"Rounded Modern (Slow Launch, Recommended)"`, `"Maya Native - Emulated (Faster Launch)"`, `"Maya Native - True (Fastest Launch, High Compatibility)"` |
| `appearance > show_logo` | Show Logo | `true`, `false` |
| `appearance > emojis` | Emojis | `true`, `false` |
| `appearance > black_text_outlines` | Black Text Outlines | `true`, `false` |
| `appearance > black_emoji_outlines` | Black Emoji Outlines | `true`, `false` |
| `appearance > shade_open_sections` | Shade Open Sections | `true`, `false` |
| `appearance > bold_font` | Bold Font | `true`, `false` |
| `appearance > compact_layout` | Compact Layout | `true`, `false` |
| `appearance > only_use_short_buttons` | Only Use Short Buttons | `true`, `false` |
| `appearance > color_palette` | Color Palette | A name from its menu, like `"Colorful - Default"`, `"Colorful - Vibrant"`, `"Colorful - Faded"` |
| `appearance > toolbar_text_color` | Toolbar Text Color | `"Auto"`, `"Black"` |
| `appearance > lock_horizontal_resizing` | Lock Horizontal Resizing | `true`, `false` |
| `appearance > force_black_button_text` | Force Black Button Text (Native) | `true`, `false` |
| `appearance > force_colored_warnings` | Force Colored Warnings | `true`, `false` |
| `appearance > ui_scale` | UI Scale % | 75 to 150 |
| `appearance > font_scale` | Font Scale % | 75 to 150 |
| `appearance > padding_scale` | Padding Scale % | 25 to 200 |
| `appearance > button_height` | Button Height % | 60 to 200 |
| `appearance > darken_sub_sections` | Darken Sub-Sections % | 0 to 60 |
| `appearance > rounded_edges_buttons` | Rounded Edges - Buttons % | 0 to 100 |
| `appearance > rounded_edges_misc` | Rounded Edges - Misc % | 0 to 100 |
| `common_buttons > show_common_buttons` | Show Common Buttons | `true`, `false` |
| `common_buttons > common_buttons_allow_multiple_rows` | Allow Multiple Rows | `true`, `false` |
| `common_buttons > pill_scale` | Pill Scale % | 50 to 200 |
| `common_buttons > common_button_scale` | Button Scale % | 50 to 200 |
| `common_buttons > common_button_padding` | Padding | 0 to 20 |
| `common_buttons > rounded_edges` | Rounded Edges % | 0 to 100 |
| `common_buttons > common_button_paint_deformer_weights` | Paint Deformer Weights | `true`, `false` |
| `common_buttons > common_button_sculpt_geometry_tool` | Sculpt Geometry Tool | `true`, `false` |
| `common_buttons > common_button_delete_deformers` | Delete AnimPolish Systems | `true`, `false` |
| `common_buttons > common_button_mute_deformers` | Mute Deformers | `true`, `false` |
| `common_buttons > common_button_select_polished_meshes` | Select Polished Meshes | `true`, `false` |
| `common_buttons > common_button_jump_to_section` | Jump To Section | `true`, `false` |
| `common_buttons > common_button_duplicate_deformers` | Duplicate Deformers | `true`, `false` |
| `common_buttons > common_button_show_hide_data` | Show/Hide Data | `true`, `false` |
| `common_buttons > common_button_settings` | Settings | `true`, `false` |
| `help_messages > viewport_messages` | Viewport Messages | `true`, `false` |
| `help_messages > message_position` | Position | `"Top Left"`, `"Top Center"`, `"Top Right"`, `"Center"`, `"Bottom Left"`, `"Bottom Center"`, `"Bottom Right"` |
| `help_messages > message_time` | Message Time (sec) | 1 to 10 |
| `help_messages > help_messages_on_ui_hover` | Help Messages On UI Hover | `true`, `false` |
| `help_messages > help_messages_on_menu_hover` | Help Messages On Menu Hover | `true`, `false` |
| `docking > launch_docked` | Launch Docked | `true`, `false` |
| `docking > dock_side` | Dock Side | `"Right"`, `"Left"` |
| `user_data > user_data_folder` | User Data Folder | Text in quotes |
| `user_data > scene_data_path` | Scene Data Path | Text in quotes |
| `user_data > flutter_presets_folder` | Flutter Presets Folder | Text in quotes |

### menus

The Weights menu's options. Paint Options are in its Paint Deformer Weights Options submenu.

| Name | Label | Values |
| --- | --- | --- |
| `weights > paint_options > native_map_list` | Native Map List | `true`, `false` |
| `weights > paint_options > include_referenced_deformers` | Include Referenced Deformers | `true`, `false` |
| `weights > paint_options > include_pre_skin_deformers` | Include Pre-Skin Deformers | `true`, `false` |
| `weights > paint_options > include_non_animpolish_deformers` | Include Non-AnimPolish Deformers | `true`, `false` |
| `weights > paint_options > categorize` | Categorize | `true`, `false` |
| `weights > paint_options > sort` | Sort | `"Deformation Order"`, `"Alphabetical"` |
| `weights > paste_mode` | Paste Mode | `"Replace"`, `"Add"`, `"Subtract"`, `"Multiply"`, `"Max"` |
| `weights > smooth_count` | Smooth Count | A whole number from 0 up |

### sculpt

The Sculpt section.

| Name | Label | Values |
| --- | --- | --- |
| `sculpt_color` | Sculpt Color | A name from its menu, like `"None"`, `"Red"`, `"Orange"` |
| `from_zero` | From Zero | `"All Sculpts"`, `"Standard"`, `"P2P"`, `"Current P2P Lv"` |
| `space` | Space | `"World"`, `"Local"` |
| `key_curves` | Key Curves | `"Linear"`, `"Spline"`, `"Ease In/Out"`, `"Stepped"` |
| `show_space_in_attr` | Show Space In Attr | `true`, `false` |
| `vis_toggle` | Vis Toggle | `true`, `false` |
| `hide_data` | Hide Data | `true`, `false` |
| `sculpt_mode` | Standard / Pose-To-Pose | `"Standard"`, `"Pose-To-Pose"` |
| `blend_in` | Blend In | A whole number from 0 up |
| `hold` | Hold | A whole number from 0 up |
| `blend_out` | Blend Out | A whole number from 0 up |
| `prefix` | Prefix | Text in quotes |
| `automatic_blend_shape_assignment` | Automatic Blend Shape Assignment | `true`, `false` |
| `level` | Level (Pose-To-Pose) | A whole number from 1 up |
| `name` | Name (Pose-To-Pose Level) | Text in quotes |
| `update_sculpt_names_on_key_shift` | Update Sculpt Names On Key Shift (Sculpt Utilities menu) | `true`, `false` |
| `blend_sculpt > blend_to` | Blend To | A name from its menu, like `"Erase All Sculpts"`, `"Erase In-Progress Sculpt"`, `"Previous/Next Sculpt"` |
| `blend_sculpt > blend_style` | Blend Style | `"Replace"`, `"Add"`, `"Subtract"` |
| `blend_sculpt > blend_in_mirror` | Blend In Mirror | `"+X to -X"`, `"-X to +X"`, `"+Y to -Y"`, `"-Y to +Y"`, `"+Z to -Z"`, `"-Z to +Z"` |
| `blend_sculpt > blend_in_smeared` | Blend In Smeared | `"Last Frame"`, `"Last Sculpt"`, `"Custom"` |
| `blend_sculpt > frame` | Frame | Any whole number |
| `blend_sculpt > directional_shaping_smoothness` | Directional Shaping Smoothness | 0 to 1 |
| `silhouette_lattice > space` | Space | `"Camera"`, `"World"`, `"Object"` |
| `silhouette_lattice > camera` | Camera | `"Active Viewport"`, or a camera name |
| `silhouette_lattice > density` | Density | 2 to 15 |
| `silhouette_lattice > padding` | Padding % | 0 to 50 |
| `silhouette_lattice > falloff` | Falloff | A number from 0.01 up |
| `silhouette_lattice > create_controls` | Create Controls | `true`, `false` |

### sticky_mod

The Sticky Mod section.

| Name | Label | Values |
| --- | --- | --- |
| `falloff_radius` | Falloff Radius | A number from 0.01 up |
| `smooth_map` | Smooth Map | A whole number from 0 up |
| `mod_color` | Mod Color | A name from its menu, like `"Default"`, `"Red"`, `"Orange"` |
| `offset_color` | Offset Color | A name from its menu, like `"Red"`, `"Orange"`, `"Yellow"` |
| `mod_style` | Mod Style | A name from its menu, like `"Display Handle"`, `"Cube"`, `"Sphere"` |
| `nurbs_scale` | Nurbs Scale | A number from 0.01 up |
| `show_offset_sphere` | Show Offset Sphere | `true`, `false` |
| `show_axis` | Show Axis | `true`, `false` |
| `force_display` | Force Display | `true`, `false` |
| `create_layer` | Create Layer | `true`, `false` |
| `hide_data` | Hide Data | `true`, `false` |
| `naming > name` | Name | Text in quotes |
| `naming > suffix` | Suffix | Text in quotes |
| `naming > underscore_stripping` | Underscore Stripping | A whole number from 0 up |
| `naming > custom_stripping` | Custom Stripping | Text in quotes |
| `list > highlight_active_on_current_frame` | Highlight Active On Current Frame | `true`, `false` |
| `list > list_height` | List Height | `"Short"`, `"Medium"`, `"Tall"` |

### glue

The Glue section.

| Name | Label | Values |
| --- | --- | --- |
| `smooth_map` | Smooth Map | A whole number from 0 up |
| `hide_data` | Hide Data | `true`, `false` |
| `shrink_wrap_attribute` | Shrink Wrap Attribute | `true`, `false` |
| `wrap_falloff` | Wrap Falloff | A whole number from 0 up |
| `re_glue_from_current_frame` | Re-Glue From Current Frame | `true`, `false` |
| `naming > name` | Name | Text in quotes |

### repel

The Repel section.

| Name | Label | Values |
| --- | --- | --- |
| `hide_data` | Hide Data | `true`, `false` |
| `repel_mode` | Mode | `"Others"`, `"Self (Auto)"`, `"Self (Manual)"` |
| `custom_neutral_frame` | Custom Neutral Frame (checkbox) | `true`, `false` |
| `repel_neutral` | Custom Neutral Frame (field) | Any whole number |
| `update_components_on_re_eval` | Update Components On Re-Eval | `true`, `false` |
| `gap` | Gap | A number from 0 up |
| `softness` | Softness | A whole number from 0 up |
| `ease` | Ease | A number from 0 up |
| `iterations` | Iterations | A whole number from 1 to 16 |
| `persistent_repel` | Persistent Repel | `true`, `false` |
| `direction` | Direction (Persistent Repel) | `"In"`, `"Out"` |
| `subdue_motion` | Subdue Motion (checkbox) | `true`, `false` |
| `repel_motion` | Subdue Motion (field) | A whole number from 1 up |
| `iron_deformation` | Iron Deformation (checkbox) | `true`, `false` |
| `repel_iron` | Iron Deformation (field) | A whole number from 1 to 100 |
| `frame_range > frame_range` | Frame Range | `"Playback Range"`, `"Animation Range"`, `"Custom"` |
| `frame_range > blend_start_end` | Blend Start/End | A whole number from 0 up |
| `naming > name` | Name | Text in quotes |

### iron

The Iron section.

| Name | Label | Values |
| --- | --- | --- |
| `iterations` | Iterations | A whole number from 1 up |
| `smooth_map` | Smooth Map | A whole number from 0 up |
| `hide_data` | Hide Data | `true`, `false` |
| `naming > name` | Name | Text in quotes |

### inflate

The Inflate section.

| Name | Label | Values |
| --- | --- | --- |
| `value` | Value | A number from 0 up |
| `smooth_map` | Smooth Map | A whole number from 0 up |
| `hide_data` | Hide Data | `true`, `false` |
| `naming > name` | Name | Text in quotes |

### subdue

The Subdue section.

| Name | Label | Values |
| --- | --- | --- |
| `subdue_mode` | Mode | `"Subdue Motion"`, `"Denoise"`, `"Both"` |
| `subdue_motion` | Subdue Motion | A whole number from 1 up |
| `smooth_map` | Smooth Map | A whole number from 0 up |
| `update_evaluated_verts_on_re_eval` | Update Evaluated Verts On Re-Eval | `true`, `false` |
| `hide_data` | Hide Data | `true`, `false` |
| `select_high_frequency_vertices` | Select High Frequency Vertices | A number from 0 up |
| `frame_range > frame_range` | Frame Range | `"Playback Range"`, `"Animation Range"`, `"Custom"` |
| `frame_range > blend_start_end` | Blend Start/End | A whole number from 0 up |
| `naming > name` | Name | Text in quotes |

### smear

The Smear section.

| Name | Label | Values |
| --- | --- | --- |
| `smear_mode` | Simple / Advanced | `"Simple"`, `"Advanced"` |
| `delay` | Delay | A number from 0.1 up |
| `smooth_map` | Smooth Map | A whole number from 0 up |
| `update_evaluated_verts_on_re_eval` | Update Evaluated Verts On Re-Eval | `true`, `false` |
| `hide_data` | Hide Data | `true`, `false` |
| `ease_in_out` | Ease In/Out | A number from 1 up |
| `max_stretch` | Max Stretch | A number from 0 up |
| `directionally_aware_smearing` | Directionally Aware Smearing | `true`, `false` |
| `directional_shaping_smoothness` | Directional Shaping Smoothness | 0 to 1 |
| `frame_range > frame_range` | Frame Range | `"Playback Range"`, `"Animation Range"`, `"Custom"` |
| `frame_range > blend_start_end` | Blend Start/End | A whole number from 0 up |
| `naming > name` | Name | Text in quotes |

### jiggle

The Jiggle section.

| Name | Label | Values |
| --- | --- | --- |
| `jiggle_mode` | Simple / Advanced | `"Simple"`, `"Advanced"` |
| `smooth_map` | Smooth Map | A whole number from 0 up |
| `update_evaluated_verts_on_re_eval` | Update Evaluated Verts On Re-Eval | `true`, `false` |
| `hide_data` | Hide Data | `true`, `false` |
| `strength` | Strength | A number from 0 up |
| `settle` | Settle | A number from 0 up |
| `bounces` | Bounces | A number from 0 up |
| `max_stretch` | Max Stretch | A number from 0 up |
| `subdue_motion` | Subdue Motion | A whole number from 0 up |
| `frame_range > frame_range` | Frame Range | `"Playback Range"`, `"Animation Range"`, `"Custom"` |
| `frame_range > blend_start_end` | Blend Start/End | A whole number from 0 up |
| `naming > name` | Name | Text in quotes |

### flutter

The Flutter section.

| Name | Label | Values |
| --- | --- | --- |
| `flutter` | Flutter | `true`, `false` |
| `flap` | Flap | `true`, `false` |
| `turbulence` | Turbulence | `true`, `false` |
| `ripple` | Ripple | `true`, `false` |
| `squash` | Squash | `true`, `false` |
| `flare` | Flare | `true`, `false` |
| `twist` | Twist | `true`, `false` |
| `text_color` | Text Color | `"White"`, `"Black"` |
| `gui_position` | GUI Position | `"Center"`, `"Left"`, `"Right"`, `"Top"`, `"Bottom"`, `"Front"`, `"Back"` |
| `hide_data` | Hide Data | `true`, `false` |
| `thick_nurbs_curves` | Thick Nurbs Curves | `true`, `false` |
| `naming > name` | Name | Text in quotes |
| `presets > flutter_preset_mode` | AnimPolish Presets / Custom Presets | `"AnimPolish Presets"`, `"Custom Presets"` |
| `presets > preset` | Preset | A name from its menu |
| `constraint > constraint_type` | Constraint Type | `"Parent"`, `"Point"`, `"Orient"` |
| `constraint > maintain_offset` | Maintain Offset | `true`, `false` |

### deformer_overview

The Deformer Overview section.

| Name | Label | Values |
| --- | --- | --- |
| `meshes` | Meshes | `"All"`, `"All Deformed"`, `"All Polished"`, `"Selected"` |
| `deformers` | Deformers | A name from its menu, like `"All"`, `"All AP"`, `"Sculpt"` |
| `list_settings > show_referenced_deformers` | Show Referenced Deformers | `true`, `false` |
| `list_settings > show_skin_clusters` | Show Skin Clusters | `true`, `false` |
| `list_settings > show_pre_skin_blend_shapes` | Show Pre-Skin Blend Shapes | `true`, `false` |
| `list_settings > list_sculpts_individually` | List Sculpts Individually | `true`, `false` |
| `list_settings > list_flutter_maps_individually` | List Flutter Maps Individually | `true`, `false` |
| `list_settings > use_nice_names` | Use Nice Names | `true`, `false` |
| `list_settings > show_deformer_type` | Show Deformer Type | `true`, `false` |
| `list_settings > show_keyed_range` | Show Keyed Range | `true`, `false` |
| `list_settings > show_namespaces_on_name_conflict` | Show Namespaces On Name Conflict | `true`, `false` |
| `list_settings > always_show_namespaces` | Always Show Namespaces | `true`, `false` |
| `list_settings > gray_out_muted_deformers` | Gray Out Muted Deformers | `true`, `false` |
| `list_settings > highlight_active_on_current_frame` | Highlight Active On Current Frame | `true`, `false` |
| `list_settings > select_in_list_selects_in_scene` | Select In List Selects In Scene | `true`, `false` |
| `list_settings > select_in_list_selects_in_channel_box` | Select In List Selects In Channel Box | `true`, `false` |
| `list_settings > select_deformer_transforms_when_available` | Select Deformer Transforms When Available | `true`, `false` |
| `list_settings > sort_channel_box_on_re_order` | Sort Channel Box On Re-Order | `true`, `false` |
| `list_settings > re_order_grouped_deformers_together` | Re-Order Grouped Deformers Together | `true`, `false` |
| `list_settings > sort_meshes` | Sort Meshes | `"Alphabetical"`, `"Hierarchy"` |
| `list_settings > list_height` | List Height | `"Short"`, `"Medium"`, `"Tall"` |

### shader_colors

The Shader Colors section.

| Name | Label | Values |
| --- | --- | --- |
| `color_mode` | Lambert / Blinn | `"Lambert"`, `"Blinn"` |

### transform_jiggle

The Transform Jiggle section.

| Name | Label | Values |
| --- | --- | --- |
| `transform_jiggle_mode` | Simple / Advanced | `"Simple"`, `"Advanced"` |
| `delay` | Delay | A number from 0 up |
| `hide_data` | Hide Data | `true`, `false` |
| `strength` | Strength | A number from 0 up |
| `settle` | Settle | A number from 0 up |
| `bounces` | Bounces | A number from 0 up |
| `drag` | Drag | A number from 0 up |
| `subdue_motion` | Subdue Motion | A whole number from 0 up |
| `default_translate_limit` | Default Translate Limit | A number from 0 up |
| `add_translate_limits_on_create` | Add Translate Limits On Create | `true`, `false` |
| `frame_range > frame_range` | Frame Range | `"Playback Range"`, `"Animation Range"`, `"Custom"` |
| `frame_range > blend_start_end` | Blend Start/End | A whole number from 0 up |
| `naming > name` | Name | Text in quotes |

### arc_tracker

The Arc Tracker section.

| Name | Label | Values |
| --- | --- | --- |
| `interval` | Interval | A number from 0.01 up |
| `average_into_one_arc` | Average Into One Arc | `true`, `false` |
| `create_layer` | Create Layer | `true`, `false` |
| `frame_range > frame_range` | Frame Range | `"Playback Range"`, `"Animation Range"`, `"Custom"` |
| `arc_display > color` | Color | `"Yellow"`, `"Cyan"`, `"Magenta"`, `"Orange"`, `"Lime"`, `"Red"`, `"White"` |
| `arc_display > line_width` | Line Width | A whole number from 1 up |
| `arc_display > frame_dots` | Frame Dots | `true`, `false` |
| `arc_display > click_through_arcs` | Click Through Arcs | `true`, `false` |

### bake_n_blend

The Bake-n-Blend section.

| Name | Label | Values |
| --- | --- | --- |
| `remove_non_animpolish_deformers` | Remove Non-AnimPolish Deformers | `true`, `false` |
| `mute_deformers_instead_of_deleting` | Mute Deformers Instead Of Deleting | `true`, `false` |
| `frame_range > frame_range` | Frame Range | `"Playback Range"`, `"Animation Range"`, `"Custom"` |

### cache_pipeline

The Cache Pipeline section.

| Name | Label | Values |
| --- | --- | --- |
| `settings > adjust_frame_range_on_import` | Adjust Frame Range On Import | `true`, `false` |
| `settings > export_normals` | Export Normals | `true`, `false` |
| `settings > import_normals` | Import Normals | `true`, `false` |
| `settings > use_subframes` | Use Subframes | `true`, `false` |
| `settings > per_frame` | Per Frame (Use Subframes) | 1 to 9 |
| `settings > shader_mode` | Shader Mode | `"None"`, `"Random Colors (Lambert)"`, `"Random Colors (Blinn)"`, `"Reassign Textures (Lambert)"`, `"Reassign Textures (Blinn)"` |
| `settings > sort_lists` | Sort Lists | `"Alphabetical"`, `"Date Created"`, `"Date Modified"` |
| `settings > list_height` | List Height | `"Short"`, `"Medium"`, `"Tall"` |
| `settings > highlight_attached_caches` | Highlight Attached Caches | `true`, `false` |
| `settings > gray_out_muted_caches` | Gray Out Muted Caches | `true`, `false` |

## Sticky Mod

AnimPolish has Sticky Mod built in, and uses its own settings and overrides for it. The standalone Sticky Mod has its own `settings_overrides.json`. See [Sticky Mod Studio Admin](Sticky-Mod-Studio-Admin).

## Scenes

AnimPolish only uses stock Maya nodes, so scenes polished with it open and play on any Maya install, including render farms and machines without AnimPolish.
