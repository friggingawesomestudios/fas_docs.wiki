
## General menu

| Item | Description |
| --- | --- |
| Settings | Opens the Settings window. |
| Convert SM2 To SM1 | Rebuilds the rivet and falloff nodes of the selected Sticky Mods with the Sticky Mod 1 node setup. See [How It Works](Sticky-Mod-How-It-Works). |
| Convert SM1 To SM2 | Same, with the Sticky Mod 2 node setup. |
| Reset UI State | Clears the remembered UI state and reopens Sticky Mod with the window back at its defaults. Settings are not affected. |
| Browse Sticky Mod Script Folder | Opens the folder Sticky Mod is installed in. |

## Common menu

Only there while Common Button Placement in Settings is Common Menu. It has the same buttons as the pill of round buttons at the top of the window, with their icons, in the same order, except Paint Deformer Weights, which is always first in the Weights menu. Buttons with a right-click menu become submenus: the click action first, then the right-click items under a line. See [Common Buttons](Sticky-Mod-Basic-Use#common-buttons).

## Weights menu

For the deformer map being painted, or the one picked with Paint Deformer Weights. Everything but Copy, Export Weights, and Flood Selected: 1 / Unselected: 0 only changes the selected components, if there are any on the mesh.

| Item | Description |
| --- | --- |
| Paint Deformer Weights | Lists the deformers on the selected meshes to pick one to paint. See [Paint Deformer Weights](Sticky-Mod-Basic-Use#paint-deformer-weights). |
| Paint Options | Which deformers Paint Deformer Weights lists, and in what order. |
| Invert | Inverts the map, so 0 becomes 1 and 1 becomes 0. |
| Copy | Copies the weights of the map. |
| Paste | Pastes the copied weights onto the map, combined according to Paste Mode. Works across meshes, as long as the vertex count matches. |
| Paste Mode | How pasted or imported weights combine with the existing weights: Replace, Add, Subtract, Multiply, or Max. |
| Flood: 0 and Flood: 1 | Sets the map to 0 or 1. |
| Flood Selected: 1 / Unselected: 0 | Sets the selected vertices to 1 and all others to 0. |
| Smooth | Smooths the map. The option box sets how many times. Works without the paint tool open. |
| Mirror | Mirrors the map from one side of the mesh to the other, such as +X to -X. Works on symmetrical meshes, even while posed. With components selected, only mirrors those vertices and the ones across from them, so either side can be selected. |
| Export Weights | Saves the weights of the map to a file. |
| Import Weights | Loads weights from a file onto the map, combined according to Paste Mode. The vertex count needs to match the mesh they were exported from. |
| Invert Component Selection | Inverts the vertex selection. If nothing is selected, selects all vertices. |

## Help menu

| Item | Description |
| --- | --- |
| Documentation | Opens this wiki. |
| AnimPolish Store Page | Opens the AnimPolish store page. |
| Sticky Mod Store Page | Opens the Sticky Mod store page, where new versions are downloaded. |
| Contact | Opens the fRigging Awesome support page, for bug reports and questions. |
| Check For Updates | Checks online for a newer version of Sticky Mod. |
| fRigging Awesome Studios - Website | Opens the fRigging Awesome Studios website. |
| fRigging Awesome Studios - Gumroad | Opens the fRigging Awesome Studios Gumroad store. |
| Launch AnimPolish / Download AnimPolish | Opens AnimPolish if it's installed, otherwise its store page. |

The **Help** section at the bottom of the window has short instructions for the tool.

## Settings window

Every setting is saved in Maya's prefs as an optionVar starting with `stickyMod_`. **Apply** saves and keeps the window open, **Okay** saves and closes it, and **Cancel** closes it without saving. Sticky Mod reloads if needed. **Restore Defaults** resets every setting, but nothing changes until you press Apply or Okay. **Export** saves every setting to a .json file, to keep or share with other animators, and **Import** fills the window from one. Settings that do nothing with your other choices are greyed out right away, and hovering over one says which setting is greying it out.

### General

| Setting | Default | Description |
| --- | --- | --- |
| Remember UI State | Off | Saves the state of the UI (options and open sections) when it closes, and restores it next time. |
| Check For Updates | On | Checks online for a newer version once a day when Sticky Mod opens. |
| Show AnimPolish Ad | On | Shows an AnimPolish section at the bottom of the window, with a link to its store page. It only shows when AnimPolish isn't installed. |
| One-At-A-Time UI Focus | On | Opening a section closes the other sections, and scrolls the open one to the top. |
| Use Sticky Mod 1 Tech | Off | New Sticky Mods get built with the Sticky Mod 1 node setup, for scenes that have to stay compatible with Sticky Mod 1. Existing ones aren't changed. **Convert SM2 To SM1** and **Convert SM1 To SM2** in the General menu switch them. |

### Appearance

| Setting | Default | Description |
| --- | --- | --- |
| Show Logo | On | Shows the Sticky Mod logo at the top of the window. Turn off to save space. |
| Emojis | On | Shows emojis in section titles and menus. Turn off if they show up as boxes. |
| Black Text Outlines | Off | Outlines section title text in black. |
| Black Emoji Outlines | On | Outlines section title emojis in black. |
| Shade Open Sections | On | Fills each open section with a slightly darker gray. |
| Bold Font | Off | Makes all text bold. |
| Lock Horizontal Resizing | Off | Locks the window to its default width. When docked, it locks the dock's width too. |
| Native Maya Styling | Off | Uses Maya's native look instead of Sticky Mod's own fonts, colors, and rounded buttons. Turn on if the UI looks broken in your version of Maya. The settings it doesn't use get greyed out. |
| Force Black Button Text (Native) | On | Only works while Native Maya Styling is on. Newer versions of Maya draw light gray text on icon buttons, even light colored ones. This gives them black or white text the way older versions of Maya did, so light buttons get black text. |
| Color Palette | Rainbow - Default | Colors for the section headers and buttons. **Choose With Preview** next to it opens pictures of every palette; clicking one uses it right away. |
| Section Header Text Color | Auto | The text color on the colored section bars. Auto uses the Color Palette's own text color, which is white for most palettes. Black always uses black. |
| UI Scale % | 100 | Scales the text, buttons, fields, and tabs together, from 75 to 200. UI Scale times Font Scale can't go over 250%, so the window doesn't get too wide. |
| Font Scale % | 100 | Scales the text, from 75 to 200. 100 matches Maya's text size at your Interface Scaling. Raising it raises Button Height too when needed, so the text still fits in the buttons. |
| Button Height % | 100 | Scales the height of buttons, from 60 to 200. It can't go below 60% of Font Scale, or 80% with Compact Layout on, so the text still fits. |
| Compact Layout | Off | Less empty room inside sections and around the lines between them, so more fits on screen. |
| Only Use Short Buttons | Off | Makes the tall buttons the same height as the short ones, and scales their icons down to fit. Always on while Compact Layout is enabled. |

### Common Buttons

The common buttons are the pill of round buttons at the top of the window. See [Common Buttons](Sticky-Mod-Basic-Use#common-buttons) for what each one does. UI Scale and Compact Layout size the pill along with the rest of the UI. Button Height doesn't; these settings do.

| Setting | Default | Description |
| --- | --- | --- |
| Common Button Placement | Pill At Top Of UI | **Pill At Top Of UI** keeps the round buttons at the top. **Common Menu** puts the same buttons in a Common menu after General instead, with their right-click items as submenus. **Hide All** takes them away. |
| Allow Multiple Rows | On | Lets the pill go to two rows when the buttons get too wide for the window. Off keeps one row and shrinks the buttons to fit. |
| Pill Scale % | 100 | Makes the whole pill bigger or smaller: the buttons, the room between them, and the padding around them, from 50 to 200. |
| Button Scale % | 100 | Makes the buttons bigger or smaller on their own, from 50 to 200, leaving the room between them and the padding as they are. |
| Padding | 4 | The room between the buttons and the edge of the pill, in pixels at 100%. Compact Layout halves it. |
| Buttons | All on | One checkbox per button. Unticked ones don't show in the pill or the Common menu. |

### Help Messages

| Setting | Default | Description |
| --- | --- | --- |
| Viewport Messages | On | Shows a short message in the viewport when a Sticky Mod is created or changed. The same message is always printed to the command line too. **Position** sets where in the viewport it shows up. Default is Top Center. |
| Message Time (sec) | 3 | How many seconds each message stays up before it fades, from 1 to 10. |
| Help Messages On UI Hover | On | Shows popup tips when you hover over a control. With it off, the same text only shows in Maya's Help Line. |

### Docking

| Setting | Default | Description |
| --- | --- | --- |
| Launch Docked | Off | Opens Sticky Mod docked to the side of Maya. Turn off to open it as a floating window. It can always be dragged in or out of Maya's side docks. |
| Dock Side | Right | Which side of Maya Sticky Mod docks to. |

### Settings Overrides

Studios and schools can force any of these settings for everyone with `settings_overrides.json`. See [Studio Admin](Sticky-Mod-Studio-Admin).

