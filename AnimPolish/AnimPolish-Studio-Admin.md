For studios, schools, and anyone setting up AnimPolish for a group of users. AnimPolish doesn't use plugins or need admin rights, so it can go anywhere on Maya's Python path.

## Shared Install

1. Copy the `animPolish` folder into a scripts folder everyone can read, such as one on a server that's in each user's `PYTHONPATH`.
2. Edit `animPolish/studio_overrides.json` to give each user their own User Data Folder (below), and force any other settings.
3. Give users the launch code, or a shelf button with it:

```python
import animPolish.ui
animPolish.ui.ui()
```

The installer can also install into a shared folder. Press **Browse** in it, and pick the folder.

The install folder can be read-only. AnimPolish only writes to it to make or update `studio_overrides.json`, and to save settings when the User Data Folder hasn't been moved.

## Studio Overrides

`studio_overrides.json` sits in the `animPolish` folder, next to `ui.py`. It lists every setting, set to `null`, which changes nothing. Put a value in place of `null` to force that setting for everyone:

- `_bool` settings take `true` or `false`.
- `_string` settings take the exact text from their menu in the Settings window, in quotes, like `"Left"`.
- `_int` and `_float` settings take a number in the range shown below.

Forced settings are greyed out in the Settings window, their tooltips say they're set by the studio, and Restore Defaults leaves them alone. Anything misspelled or out of range is skipped, with a warning in the Script Editor saying which one and why.

This turns off the Extra menu and update checks, docks to the left, and gives each user their own folder on a server:

```json
{
    "checkForUpdates_bool": false,
    "showExtraMenu_bool": false,
    "dockSide_string": "Left",
    "userDataPath_string": "//server/animPolish_users/%USERNAME%"
}
```

Settings missing from the file are added back as `null`. If it's deleted, AnimPolish makes a fresh one the next time it opens, and settings added in new versions are added to it as `null`. The installer keeps it when it reinstalls or updates.

## User Data Folder

Each user's settings, remembered UI state, and copied attributes are saved in their User Data Folder, which is `animPolish/userData` by default. On a shared install that would be one folder for everyone, so move it per user with `userDataPath_string`:

- Environment variables work, like `%USERNAME%`, `$USER`, or your own, like `$STUDIO_USER_DIR`. So does `~` for the home folder.
- The folder is made the first time it's used.
- If it can't be made, AnimPolish warns and uses `animPolish/userData` instead.

Users can see where theirs is in **General > Settings > User Data Folder**, and open it with **Open**.

## Settings

Each setting is described in [Settings and Menus](AnimPolish-Settings-and-Menus#settings-window). These are their names in `studio_overrides.json`, in the same order as the Settings window.

| Name | Values | Default |
| --- | --- | --- |
| `enableScriptJobs_bool` | `true`, `false` | `true` |
| `rememberUiState_bool` | `true`, `false` | `true` |
| `checkForUpdates_bool` | `true`, `false` | `true` |
| `showHelpSections_bool` | `true`, `false` | `true` |
| `showExtraMenu_bool` | `true`, `false` | `true` |
| `oneSectionOpen_bool` | `true`, `false` | `true` |
| `pauseViewport_bool` | `true`, `false` | `true` |
| `envelopeKeyCurve_string` | `"Linear"`, `"Spline"`, `"Ease In/Out"`, `"Stepped"` | `"Linear"` |
| `showLogo_bool` | `true`, `false` | `true` |
| `enableEmojis_bool` | `true`, `false` | `true` |
| `outlineText_bool` | `true`, `false` | `false` |
| `outlineEmoji_bool` | `true`, `false` | `true` |
| `shadeSections_bool` | `true`, `false` | `true` |
| `coloredTabs_bool` | `true`, `false` | `false` |
| `boldFont_bool` | `true`, `false` | `false` |
| `compactLayout_bool` | `true`, `false` | `false` |
| `shortButtons_bool` | `true`, `false` | `false` |
| `colorPalette_string` | Any name from the Color Palette menu | `"Rainbow - Default"` |
| `frameTextColor_string` | `"White"`, `"Black"` | `"White"` |
| `lockHorizontalResizing_bool` | `true`, `false` | `false` |
| `useNativeMayaStyling_bool` | `true`, `false` | `false` |
| `useNativeMayaFont_bool` | `true`, `false` | `false` |
| `forceFeedbackColors_bool` | `true`, `false` | `true` in Maya 2025+, `false` before |
| `uiScale_int` | 60 to 200 | 100 |
| `fontScale_int` | 60 to 200 | 100 |
| `buttonHeight_int` | 50 to 200 | 100 |
| `darkenSubSections_int` | 0 to 60 | 0 |
| `inViewMessages_bool` | `true`, `false` | `true` |
| `messagePosition_string` | `"Top Left"`, `"Top Center"`, `"Top Right"`, `"Center"`, `"Bottom Left"`, `"Bottom Center"`, `"Bottom Right"` | `"Top Center"` |
| `messageTime_float` | 0.25 to 10.0 | 3.0 |
| `showTooltips_bool` | `true`, `false` | `true` |
| `launchDocked_bool` | `true`, `false` | `true` |
| `dockSide_string` | `"Right"`, `"Left"` | `"Right"` |
| `userDataPath_string` | A folder path | `animPolish/userData` |

## Sticky Mod

AnimPolish has Sticky Mod built in, and uses its own settings and overrides for it. The standalone Sticky Mod has its own `studio_overrides.json`. See [Sticky Mod Studio Admin](Sticky-Mod-Studio-Admin).

## Scenes

AnimPolish only uses stock Maya nodes, so scenes polished with it open and play on any Maya install, including render farms and machines without AnimPolish.
