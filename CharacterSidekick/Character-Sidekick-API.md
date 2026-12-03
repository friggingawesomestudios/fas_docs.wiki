<!-- contents -->
**Contents**

- [Before Scripting](#before-scripting)
- [Window](#window)
- [Selection](#selection)
- [Anim](#anim)
- [Copy and Paste Pose](#copy-and-paste-pose)
- [Presets](#presets)
- [Custom](#custom)
- [Game](#game)
- [Utils](#utils)
<!-- /contents -->

Every button in the UI calls a Python function, so Character Sidekick can be run from scripts, shelf buttons, and hotkeys.

```python
import fas_charSidekick.ui as ui
import fas_charSidekick.tool_utils as tool_utils
import fas_charSidekick.selection as selection
import fas_charSidekick.attr_utils as attr_utils
import fas_charSidekick.ikFk as ikFk
import fas_charSidekick.copyPasteAttrs as copyPasteAttrs
import fas_charSidekick.gameExport as gameExport
import fas_charSidekick.performance as performance
import fas_charSidekick.shading as shading
```

## Before Scripting

- Most functions read the character menu and the Auto-Update From Object Selection checkbox, so the window needs to be open. The ones that don't are marked below.
- Keep Auto-Update From Object Selection on when calling `selCtrls`, `ikToFk`, or `fkToIk`. With it on, they work on the character of the last selected object, or the one in the menu if nothing is selected.
- Control names are passed without the namespace, IE: `L_arm_CTRL`. The loaded character's namespace is added for you.
- Functions don't open their own undo chunk. Wrap a script in `cmds.undoInfo(openChunk=True)` and `cmds.undoInfo(closeChunk=True)` to make it a single undo.

## Window

| Function | Description |
| --- | --- |
| `ui.run(dock=1)` | Opens the window, docked to the right side of Maya. `dock=0` opens it floating. |
| `tool_utils.fill_chars()` | Refreshes the character menu, the same as Refresh. |
| `tool_utils.fill_ui()` | Rebuilds the Selection, IK/FK Matching, and Appearance sections for the character in the menu. |
| `tool_utils.autoSwapChar(feed=0)` | Loads the character of the last selected object, the same as Update From Object Selection, and returns its namespace. `feed=1` prints which character was loaded. |
| `tool_utils.getAssetName()` | Returns `[asset, namespace]` for the character in the menu, IE: `['ricardo', 'ricardo1:']`, or `'No Character Loaded'`. |

## Selection

| Function | Description |
| --- | --- |
| `selection.selCtrls(ctrls)` | Selects the controls or sets in the list, IE: `['L_arm_CTRL_SET']` or `['*_CTRL']`. Holding Ctrl or Shift changes how it selects, the same as the buttons. |
| `selection.selOpposite()` | Selects the control on the opposite side of each selected control. |

## Anim

| Function | Description |
| --- | --- |
| `attr_utils.resetPose()` | Resets the selected controls to the character's default pose. |
| `attr_utils.mirror_local()` | Local Mirror on the selected controls. |
| `attr_utils.mirror_world()` | World Mirror on the selected controls. |
| `attr_utils.mirror_scale()` | Face Mirror on the selected controls. |
| `attr_utils.subVis(val=1)` | Shows (`1`) or hides (`0`) the sub controls. |
| `attr_utils.copyWorldSpace()` | Copies the world space position and rotation of the selected control. Doesn't need the window. |
| `attr_utils.pasteWorldSpace()` | Pastes it onto the selected controls. Doesn't need the window. |
| `attr_utils.attrsToTrans()` | Transfer Attrs To Transforms on the selected hand or ankle IK controls. |
| `ikFk.ikToFk(['L_arm_CTRL'])` | Matches the limb's FK controls to its IK pose, and switches it to FK. Takes the limb's `*_arm_CTRL`, `*_leg_CTRL`, or `*_wing_CTRL`. |
| `ikFk.fkToIk(['L_arm_CTRL'], flipX=0)` | Matches the limb's IK controls to its FK pose, and switches it to IK. Use `flipX=1` for right side limbs, the same as the buttons. Reads the FK To IK Flip Fix checkbox. |

## Copy and Paste Pose

These don't need the window.

| Function | Description |
| --- | --- |
| `copyPasteAttrs.copy(path='', k=0)` | Saves the attributes of the selected object to `user_copyPasteAttrs.py`. `k=1` saves only the keyable ones, the same as Copy Pose. `path` is the folder to save in, and defaults to the `fas_charSidekick` folder. |
| `copyPasteAttrs.paste(path='')` | Sets the saved attributes on the selected objects. Use the same `path` as `copy`. |

## Presets

Each character preset and Mecha-Mech shader preset is its own module with a `run` function, so presets can be applied without the window.

```python
import fas_charSidekick.presets.characters.ricardo.Black_Business as preset
preset.run(namespace='ricardo1')

import fas_charSidekick.presets.shaderColors.mechaMech.Mech_Red as preset
preset.run(namespace='mechaMech1')
```

Leave `namespace` empty for a character without one. The preset files are in `fas_charSidekick/presets`.

## Custom

| Function | Description |
| --- | --- |
| `attr_utils.clipping()` | Fix Camera Clipping, on the active viewport. Doesn't need the window. |
| `shading.selectShader('skin_SHD')` | Selects the shader on the loaded character, and opens the Attribute Editor. |

## Game

| Function | Description |
| --- | --- |
| `gameExport.check_nonUniformScale()` | Prints the joints with non-uniform scale in the Script Editor. |
| `gameExport.importRef()` | Bake Reference To Scene. |
| `gameExport.deleteNamespace()` | Remove Namespace. |
| `gameExport.delUnusedGeo()` | Delete Unused Geo. |
| `gameExport.delUnusedJnts()` | Delete Unused Joints. |
| `gameExport.unlockGeo()` | Unlock Geo. |
| `gameExport.selForExport()` | Select Relevant Geo + Joints. |
| `gameExport.bake()` | Bakes keys on the selected objects over the playback range. Doesn't need the window. |

## Utils

| Function | Description |
| --- | --- |
| `performance.toggleProxy(1)` | Turns Proxy Mode on (`1`) or off (`0`). |
| `performance.selAllGeo()` | Selects every mesh on the character. |
| `performance.smoothPrev(div=1)` | Sets Smooth Preview on the selected objects and everything under them. `0` turns it off. Doesn't need the window. |
| `performance.textureQuality('medium')` | Sets the viewport texture quality: `'lite'`, `'low'`, `'medium'`, `'high'`, or `'ultra'`. Doesn't need the window. |
