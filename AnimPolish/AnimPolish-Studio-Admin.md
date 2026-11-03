For studios, schools, and anyone setting up AnimPolish for a group of users. AnimPolish doesn't use plugins or need admin rights, so it can go anywhere on Maya's Python path.

## Shared Install

1. Copy the `animPolish2` folder into a scripts folder everyone can read, such as one on a server that's in each user's `PYTHONPATH`.
2. Edit `animPolish2/studio_overrides.json` to force any settings, like a Scene Data Path for your pipeline (below).
3. Give users the launch code, or a shelf button with it:

```python
import animPolish2.ui
animPolish2.ui.ui()
```

The installer can also install into a shared folder. Press **Browse** in it, and pick the folder.

The install folder can be read-only. AnimPolish only writes to it to make or update `studio_overrides.json`.

One copy covers every Maya version a user has, so there's no need for a copy per version. See [Installation](AnimPolish-Installation) for the supported versions.

### Updating a Shared Install

Replace the files in the `animPolish2` folder with the new ones, and keep your `studio_overrides.json`. Users get the new version the next time they start Maya. Reopening the window isn't enough, since Maya keeps the old code loaded until it restarts.

## What It Saves and Where

| What | Where |
| --- | --- |
| Settings, remembered UI state, copied attributes, and copied paint weights | Each user's [User Data Folder](#user-data-folder). |
| Where the User Data Folder is, and update check dates | Each user's Maya prefs (`userPrefs.mel`), as optionVars starting with `animPolish_`. |
| Geometry caches | The [Scene Data Path](#scene-data-path). |
| Saved paint maps | Only where the user saves them. |
| Studio settings | `studio_overrides.json` in the `animPolish2` folder. |
| Deformers and setups | In the scene, as stock Maya nodes with a few extra attributes. |

Nothing else is written anywhere.

## Startup and Network

Nothing runs when Maya starts. AnimPolish doesn't add anything to `userSetup.py`, set environment variables, or load plugins. The installer only copies the folder and adds a shelf button. Its script jobs only run while the window is open.

The only internet access is the update check. At most once a day, when the window opens, it reads this file in the background, and sends nothing:

```
https://raw.githubusercontent.com/friggingawesomestudios/fas_updates/main/animPolish.json
```

If it can't connect, it stays quiet. Turn it off for everyone with `checkForUpdates_bool` (below). The Help menu links only open a web browser when someone clicks them.

## Studio Overrides

`studio_overrides.json` sits in the `animPolish2` folder, next to `ui.py`. It lists every setting, set to `null`, which changes nothing. Put a value in place of `null` to force that setting for everyone:

- `_bool` settings take `true` or `false`.
- `_string` settings take the exact text from their menu in the Settings window, in quotes, like `"Left"`.
- `_int` and `_float` settings take a number in the range shown below.

Forced settings are greyed out in the Settings window, their tooltips say they're set by the studio, and Restore Defaults leaves them alone. Anything misspelled or out of range is skipped, with a warning in the Script Editor saying which one and why.

This turns off update checks, docks to the left, and gives each user their own folder on a server:

```json
{
    "checkForUpdates_bool": false,
    "dockSide_string": "Left",
    "userDataPath_string": "//server/animPolish_users/%USERNAME%"
}
```

Machines with no internet access, or behind a proxy, should have `checkForUpdates_bool` set to `false`, so nobody sees a failed check.

Settings missing from the file are added back as `null`. If it's deleted, AnimPolish makes a fresh one the next time it opens, and settings added in new versions are added to it as `null`. The installer keeps it when it reinstalls or updates.

## User Data Folder

Each user's settings, remembered UI state, copied attributes, and copied paint weights are saved in their User Data Folder. By default that's an `animPolish/userData` folder in the user's Maya application folder (where their prefs are), so a shared or read-only install works with no setup. Users can move it themselves in Settings. To force one place for everyone, like a server, set `userDataPath_string`:

- Environment variables work, like `%USERNAME%`, `$USER`, or your own, like `$STUDIO_USER_DIR`. So does `~` for the home folder.
- The folder is made the first time it's used.
- If it can't be made, AnimPolish warns and uses the default folder instead.

Users can see where theirs is in **General > Settings > User Data**, and open it with **Open**.

## Scene Data Path

Smear, Subdue, Baked Smooth Iron, and Bake-n-Blend write geometry caches to the Scene Data Path. Nothing in AnimPolish uses the Maya project, so it doesn't matter whether your pipeline sets one. Each scene gets its own folder there, with a folder per tool inside, and the scene has to be saved first.

The default (Auto) is `{sceneFolder}/animPolish`, an `animPolish` folder next to the scene file. Force your own with `sceneDataPath_string`:

- `{sceneFolder}`, `{sceneName}`, `{sceneFile}`, and `{user}` stand in for the open scene's folder, its name without the extension, its file name, and the user name.
- Environment variables work, like `%SHOT%` or `$SHOT`, and so does `~`.
- The scene's name gets added as a folder unless the path already uses `{sceneName}` or `{sceneFile}`, so two versions of a scene in one folder never share caches.
- The cache sweep that runs on save only deletes files made since Maya was opened that no scene has been saved or exported with, and only in the saved scene's own folder. A file any scene was saved with is kept, so Save As versions and scenes that share a folder never lose their caches.
- If the folder can't be made, the tool warns and stops, and nothing is baked.

For example, `"sceneDataPath_string": "$SHOT_ROOT/caches/animPolish/{user}"`.

`cacheHandles_int` adds frames before and after the range to every cache, for shot handles.

## Settings

Each setting is described in [Settings and Menus](AnimPolish-Settings-and-Menus#settings-window). These are their names in `studio_overrides.json`, in the same order as the Settings window.

| Name | Values | Default |
| --- | --- | --- |
| `enableScriptJobs_bool` | `true`, `false` | `true` |
| `rememberUiState_bool` | `true`, `false` | `true` |
| `checkForUpdates_bool` | `true`, `false` | `true` |
| `showHelpSections_bool` | `true`, `false` | `true` |
| `oneSectionOpen_bool` | `true`, `false` | `true` |
| `pauseViewport_bool` | `true`, `false` | `true` |
| `useStickyMod1Tech_bool` | `true`, `false` | `false` |
| `cacheHandles_int` | 0 to 100 | 0 |
| `envelopeKeyCurve_string` | `"Linear"`, `"Spline"`, `"Ease In/Out"`, `"Stepped"` | `"Linear"` |
| `showLogo_bool` | `true`, `false` | `true` |
| `enableEmojis_bool` | `true`, `false` | `true` |
| `outlineText_bool` | `true`, `false` | `false` |
| `outlineEmoji_bool` | `true`, `false` | `true` |
| `shadeSections_bool` | `true`, `false` | `true` |
| `boldFont_bool` | `true`, `false` | `false` |
| `compactLayout_bool` | `true`, `false` | `false` |
| `shortButtons_bool` | `true`, `false` | `false` |
| `colorPalette_string` | Any name from the Color Palette menu | `"Rainbow - Default"` |
| `frameTextColor_string` | `"Auto"`, `"Black"` | `"Auto"` |
| `lockHorizontalResizing_bool` | `true`, `false` | `false` |
| `useNativeMayaStyling_bool` | `true`, `false` | `false` |
| `useNativeMayaFont_bool` | `true`, `false` | `false` |
| `forceBlackButtonText_bool` | `true`, `false` | `true` |
| `forceFeedbackColors_bool` | `true`, `false` | `true` in Maya 2025+, `false` before |
| `uiScale_int` | 75 to 200 | 100 |
| `fontScale_int` | 75 to 200 | 100 |
| `buttonHeight_int` | 60 to 200 | 100 |
| `darkenSubSections_int` | 0 to 60 | 0 |
| `pillPlacement_string` | `"Pill At Top Of UI"`, `"Common Menu"`, `"Hide All"` | `"Pill At Top Of UI"` |
| `pillMultiRow_bool` | `true`, `false` | `true` |
| `pillScale_int` | 50 to 200 | 100 |
| `pillButtonScale_int` | 50 to 200 | 100 |
| `pillPadding_float` | 0.0 to 20.0 | 4.0 |
| `pillPaintSel_bool`, `pillSculptTool_bool`, `pillDeleteDeformer_bool`, `pillMutePolish_bool`, `pillShowData_bool`, `pillJumpToSection_bool`, `pillSelectDeformer_bool`, `pillSelectPolished_bool`, `pillCollapseAll_bool`, `pillSettings_bool` | `true`, `false` | `true` |
| `inViewMessages_bool` | `true`, `false` | `true` |
| `messagePosition_string` | `"Top Left"`, `"Top Center"`, `"Top Right"`, `"Center"`, `"Bottom Left"`, `"Bottom Center"`, `"Bottom Right"` | `"Top Center"` |
| `messageTime_float` | 1.0 to 10.0 | 3.0 |
| `showTooltips_bool` | `true`, `false` | `true` |
| `launchDocked_bool` | `true`, `false` | `true` |
| `dockSide_string` | `"Right"`, `"Left"` | `"Right"` |
| `userDataPath_string` | A folder path | `animPolish/userData` in the Maya application folder |
| `sceneDataPath_string` | A folder path, with `{sceneFolder}`, `{sceneName}`, `{sceneFile}`, `{user}`, and environment variables | `""`, which is Auto: `{sceneFolder}/animPolish` |

## Sticky Mod

AnimPolish has Sticky Mod built in, and uses its own settings and overrides for it. The standalone Sticky Mod has its own `studio_overrides.json`. See [Sticky Mod Studio Admin](Sticky-Mod-Studio-Admin).

## Scenes

AnimPolish only uses stock Maya nodes, so scenes polished with it open and play on any Maya install, including render farms and machines without AnimPolish.
