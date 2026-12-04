<!-- contents -->
# Contents

- [Overview](#overview)
- [Technical Documentation](#technical-documentation)
  - [Shared Install](#shared-install)
    - [Updating a Shared Install](#updating-a-shared-install)
  - [What It Saves and Where](#what-it-saves-and-where)
  - [Startup and Network](#startup-and-network)
  - [Settings Overrides](#settings-overrides)
  - [Settings](#settings)
  - [Scenes](#scenes)
<!-- /contents -->

# Overview

For studios, schools, and anyone setting up Sticky Mod for a group of users. Sticky Mod doesn't use plugins or need admin rights, so it can go anywhere on Maya's Python path.

# Technical Documentation

## Shared Install

1. Copy the `stickyMod` folder into a scripts folder everyone can read, such as one on a server that's in each user's `PYTHONPATH`.
2. Edit `stickyMod/settings_overrides.json` to lock any settings (below), then make it read-only.
3. Give users the launch code, or a shelf button with it:

```python
import stickyMod.ui
stickyMod.ui.ui()
```

The installer can also install into a shared folder. Press **Browse** in it, and select the folder.

Each user's settings are saved in their own Maya prefs, as optionVars starting with `stickyMod_`, so a shared install needs no per-user setup. The install folder can be read-only. Sticky Mod only writes to it to make or update `settings_overrides.json`.

One copy covers every Maya version a user has, so there's no need for a copy per version. See [Installation](Sticky-Mod-Installation) for the supported versions.

### Updating a Shared Install

Replace the files in the `stickyMod` folder with the new ones, and keep your `settings_overrides.json`. Users get the new version the next time they restart Maya. Reopening the window isn't enough, since Maya keeps the old code loaded until it restarts.

## What It Saves and Where

| What | Where |
| --- | --- |
| Settings, remembered UI state, and paint options | Each user's Maya prefs (`userPrefs.mel`), as optionVars starting with `stickyMod_`. These are stored separately for each Maya version. |
| Copied paint weights | `<user>_stickyMod_paint_clipboard.json` in the user's temp folder. The file is named per user, so users sharing a machine don't share it. |
| Exported weights and settings | Only where the user saves them. |
| Locked settings | `settings_overrides.json` in the `stickyMod` folder. |
| Sticky Mods | In the scene, as stock Maya nodes with a few extra attributes. |

Nothing else is written anywhere.

## Startup and Network

Nothing runs when Maya starts. Sticky Mod doesn't add anything to `userSetup.py`, set environment variables, or load plugins. The installer only copies the folder and adds a shelf button.

The only internet access is the update check. At most once a day, when the window opens, it reads this file in the background, and sends nothing:

```
https://raw.githubusercontent.com/friggingawesomestudios/fas_updates/main/stickyMod.json
```

If the daily check can't connect, nothing is shown. A check run from **Help > Check For Updates** shows a message if it fails. Turn the daily check off for everyone with `checkForUpdates_bool` (below). The Help menu links only open a web browser when someone clicks them.

## Settings Overrides

`settings_overrides.json` sits in the `stickyMod` folder. It lists every Settings window setting, set to `null`, which changes nothing. Put a value in place of `null` to lock that setting for everyone:

- `_bool` settings take `true` or `false`.
- `_string` settings take the exact text from their menu in the Settings window, in quotes, like `"Left"`.
- `_int` and `_float` settings take a number in the range shown below.

Locked settings are greyed out in the Settings window, their tooltips start with ‘Locked in settings_overrides.json.’, and Restore Defaults doesn't change them. Anything misspelled or out of range is skipped, with a warning in the Script Editor saying which one and why.

This turns off update checks and the AnimPolish ad, and docks to the left at a larger size:

```json
{
    "checkForUpdates_bool": false,
    "showAnimPolishAd_bool": false,
    "launchDocked_bool": true,
    "dockSide_string": "Left",
    "uiScale_int": 110
}
```

On machines with no internet access, or behind a proxy, set `checkForUpdates_bool` to `false` to skip the daily check.

Settings missing from the file are added back as `null`, including settings added in new versions. If the file is deleted, Sticky Mod makes a new one the next time it opens. The installer preserves it when reinstalling or updating. Values from an older `studio_overrides.json` are moved into it automatically, with the same names.

## Settings

Each setting is described in [Settings and Menus](Sticky-Mod-Settings-and-Menus#settings-window). These are their names in `settings_overrides.json`, in the same order as the file. The checkboxes under Buttons in Common Buttons show or hide each Common Button.

| Name | Label | Values | Default |
| --- | --- | --- | --- |
| `rememberUiState_bool` | Remember UI State | `true`, `false` | `false` |
| `checkForUpdates_bool` | Check For Updates | `true`, `false` | `true` |
| `showAnimPolishAd_bool` | Show AnimPolish Ad | `true`, `false` | `true` |
| `oneSectionOpen_bool` | One-At-A-Time UI Focus | `true`, `false` | `true` |
| `useStickyMod1Tech_bool` | Use Sticky Mod 1 Tech | `true`, `false` | `false` |
| `showLogo_bool` | Show Logo | `true`, `false` | `true` |
| `enableEmojis_bool` | Emojis | `true`, `false` | `true` |
| `outlineText_bool` | Black Text Outlines | `true`, `false` | `false` |
| `outlineEmoji_bool` | Black Emoji Outlines | `true`, `false` | `true` |
| `shadeSections_bool` | Shade Open Sections | `true`, `false` | `true` |
| `boldFont_bool` | Bold Font | `true`, `false` | `false` |
| `lockHorizontalResizing_bool` | Lock Horizontal Resizing | `true`, `false` | `false` |
| `useNativeMayaStyling_bool` | Native Maya Styling | `true`, `false` | `false` |
| `forceBlackButtonText_bool` | Force Black Button Text (Native) | `true`, `false` | `true` |
| `colorPalette_string` | Color Palette | Any name from the Color Palette menu | `"Colorful - Default"` |
| `frameTextColor_string` | Toolbar Text Color | `"Auto"`, `"Black"` | `"Auto"` |
| `uiScale_int` | UI Scale % | 75 to 150 | 100 |
| `fontScale_int` | Font Scale % | 75 to 150 | 100 |
| `buttonHeight_int` | Button Height % | 60 to 200 | 100 |
| `compactLayout_bool` | Compact Layout | `true`, `false` | `false` |
| `shortButtons_bool` | Only Use Short Buttons | `true`, `false` | `false` |
| `pillPlacement_string` | Common Button Placement | `"Pill At Top Of UI"`, `"Common Menu"`, `"Hide All"` | `"Pill At Top Of UI"` |
| `pillMultiRow_bool` | Allow Multiple Rows | `true`, `false` | `true` |
| `pillScale_int` | Pill Scale % | 50 to 200 | 100 |
| `pillButtonScale_int` | Button Scale % | 50 to 200 | 100 |
| `pillPadding_float` | Padding | 0.0 to 20.0 | 4.0 |
| `pillPaintSel_bool` | Paint Deformer Weights | `true`, `false` | `true` |
| `pillDeleteSel_bool` | Delete Sticky Mods | `true`, `false` | `true` |
| `pillMute_bool` | Mute Sticky Mods | `true`, `false` | `true` |
| `pillSelectMeshesAll_bool` | Select Meshes | `true`, `false` | `true` |
| `pillSelectDeformer_bool` | Select Deformer | `true`, `false` | `true` |
| `pillShowData_bool` | Show/Hide Data | `true`, `false` | `true` |
| `pillSettings_bool` | Settings | `true`, `false` | `true` |
| `inViewMessages_bool` | Viewport Messages | `true`, `false` | `true` |
| `messagePosition_string` | Position | `"Top Left"`, `"Top Center"`, `"Top Right"`, `"Center"`, `"Bottom Left"`, `"Bottom Center"`, `"Bottom Right"` | `"Top Center"` |
| `messageTime_float` | Message Time (sec) | 1.0 to 10.0 | 3.0 |
| `showTooltips_bool` | Help Messages On UI Hover | `true`, `false` | `true` |
| `showMenuTooltips_bool` | Help Messages On Menu Hover | `true`, `false` | `true` |
| `launchDocked_bool` | Launch Docked | `true`, `false` | `false` |
| `dockSide_string` | Dock Side | `"Right"`, `"Left"` | `"Right"` |

## Scenes

Sticky Mods only use stock Maya nodes, so scenes with them open and play on any Maya install, including render farms and machines without Sticky Mod.
