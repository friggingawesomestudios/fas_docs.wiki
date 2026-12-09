<!-- contents -->
# Contents

- [Overview](#overview)
- [Technical Documentation](#technical-documentation)
  - [General Menu Items](#general-menu-items)
<!-- /contents -->

# Overview

Settings, resetting the UI state, and exploring AnimPolish folders.

# Technical Documentation

## General Menu Items

| Item | Description |
| --- | --- |
| Settings | Opens the Settings window. See [Settings](AnimPolish-Settings). |
| Reset UI State | Clears the remembered UI state and reopens AnimPolish with every section, field, and menu back at its default. Settings from the Settings window are not affected. See [UI State](AnimPolish-Settings#ui-state). |
| Relink Moved Caches | Relinks missing Smear, Subdue, Repel, Blubber, and Bake-N-Blend caches at the same files in this scene's Scene Data folder, such as after a shot folder was moved or copied to another drive. If a file is gone, Repel, Subdue, Smear, and Blubber can be fixed with Re-Bake + Re-Eval, but a Bake-N-Blend has to be baked again. |
| Explore AnimPolish Script Folder | Opens the folder AnimPolish is installed in with your default OS file browser. |
| Explore User Data Folder | Opens your User Data Folder where your settings, remembered UI state, copied attributes and weights, and other user data are saved, with your default OS file browser. |
| Explore Scene Data Folder | Opens the current scene's AnimPolish Scene Data Path, where caches are stored, with your default OS file browser. The scene has to be saved, and the folder is made by the first bake. |
| Explore Scene Folder | Opens the folder the current scene file is saved in with your default OS file browser. The scene has to be saved. |
| Reload Current Scene | Opens the current scene file again. If it has unsaved changes, you can **Save**, **Save As**, **Don't Save**, or **Cancel** first. |
| UI Scale | Quickly makes the whole AnimPolish UI bigger or smaller. Same as UI Scale % in the Settings window. **Larger** and **Smaller** step it by 5%, or select a preset from 75% to 150%. **View In Settings** opens the Settings window on the Appearance toolbar. |

When a scene with moved caches opens, a warning says how many there are.
