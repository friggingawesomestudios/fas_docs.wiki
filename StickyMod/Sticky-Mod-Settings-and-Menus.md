
## General menu

| Item | Description |
| --- | --- |
| Settings | Opens the Settings window. |
| Convert Selected To SM1 Tech | Rebuilds the rivet and falloff nodes of the selected Sticky Mods with the Sticky Mod 1 node setup. See [How It Works](Sticky-Mod-How-It-Works). |
| Convert Selected To SM2 Tech | Same, with the Sticky Mod 2 node setup. |
| Reset UI State | Clears the remembered UI state and reopens Sticky Mod with the window back at its defaults. Settings are not affected. |
| Browse Sticky Mod Script Folder | Opens the folder Sticky Mod is installed in. |

## Help menu

| Item | Description |
| --- | --- |
| Documentation | Opens this wiki. |
| AnimPolish Store Page | Opens the AnimPolish store page. |
| Sticky Mod Store Page | Opens the Sticky Mod store page, where new versions are downloaded. |
| Contact | Opens the fRigging Awesome support page, for bug reports and questions. |
| Check For Updates | Checks online for a newer version of Sticky Mod. |

## Settings window

Every setting is saved in Maya's prefs as an optionVar starting with `stickyMod_`. **Apply** saves and keeps the window open, **Okay** saves and closes it, and Sticky Mod reloads if needed. **Restore Defaults** resets every setting, but nothing changes until you press Apply or Okay.

### General

| Setting | Default | Description |
| --- | --- | --- |
| Remember UI State | Off | Saves the state of the UI (options and open sections) when it closes, and restores it next time. |
| Check For Updates | On | Checks online for a newer version once a day when Sticky Mod opens. |
| In-View Messages | On | Shows a short message at the top of the viewport when a Sticky Mod is created or changed. The same message is always printed to the command line too. |

### Docking

| Setting | Default | Description |
| --- | --- | --- |
| Launch Docked | Off | Opens Sticky Mod docked to the side of Maya. Turn off to open it as a floating window. It can always be dragged in or out of Maya's side docks. |
| Dock Side | Right | Which side of Maya Sticky Mod docks to. |

### Appearance

| Setting | Default | Description |
| --- | --- | --- |
| UI Scale % | 100 | Scales the text, buttons, fields, and tabs together. |
| Font Scale % | 100 | Scales the text. 100 matches Maya's text size at your Interface Scaling. |
| Button Height % | 100 | Scales the height of buttons. |
| Color Palette | Rainbow - Default | Colors for the section headers and buttons. **Choose With Preview** next to it opens pictures of every palette; clicking one uses it right away. |
| Emojis | On | Shows emojis in section titles and menus. Turn off if they show up as boxes. |
| Black Text Outlines | Off | Outlines section title text in black. |
| Black Emoji Outlines | On | Outlines section title emojis in black. |
| Shade Open Sections | On | Fills each open section with a slightly darker gray. |
| Bold Font | Off | Makes all text bold. |
| Lock Horizontal Resizing | Off | Locks the window to its default width. When docked, it locks the dock's width too. |
| Native Maya Styling | Off | Uses Maya's native look instead of Sticky Mod's own fonts, colors, and rounded buttons. Turn on if the UI looks broken in your version of Maya. |
| Native Maya Font | Off | Uses Maya's native font, but keeps the rest of the styling. |

### Studio Overrides

Studios can force settings for everyone with `studio_overrides.json` in the `stickyMod` folder. Sticky Mod makes it the first time it opens, with every setting set to `null`, which changes nothing. Put a value in place of `null` to force that setting: `true` or `false` for checkboxes, the exact menu text in quotes (like `"Left"`), or a number. Forced settings are greyed out in the Settings window, and Restore Defaults leaves them alone. Anything misspelled or out of range is skipped with a warning in the Script Editor.

```json
{
    "checkForUpdates_bool": false,
    "uiScale_int": 110,
    "dockSide_string": "Left"
}
```
