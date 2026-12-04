<!-- contents -->
# Contents

- [Overview](#overview)
- [Technical Documentation](#technical-documentation)
  - [Pages](#pages)
  - [Modules](#modules)
  - [Selection and Undo](#selection-and-undo)
  - [Attribute Names](#attribute-names)
  - [UI Functions](#ui-functions)
  - [Tools In Their Own Windows](#tools-in-their-own-windows)
  - [Finding Polish](#finding-polish)
<!-- /contents -->

# Overview

The AnimPolish API, for running the tools with Python commands from scripts, shelf buttons, hotkeys, and pipeline tools. Each tool is its own module in the `animPolish2` package, like `import animPolish2.glue as glue`.

# Technical Documentation

## Pages

- [Sculpt](AnimPolish-API-Sculpt)
- [Sticky Mod](Sticky-Mod-API)
- [Glue](AnimPolish-API-Glue)
- [Repel](AnimPolish-API-Repel)
- [Iron and Inflate](AnimPolish-API-Iron)
- [Subdue](AnimPolish-API-Subdue)
- [Smear](AnimPolish-API-Smear)
- [Jiggle](AnimPolish-API-Jiggle)
- [Flutter](AnimPolish-API-Flutter)
- [Deformer Overview](AnimPolish-API-Deformer-Overview)
- [Transform Jiggle and Arc Tracker](AnimPolish-API-Transform-Jiggle)
- [Bake-n-Blend](AnimPolish-API-Bake-n-Blend)
- [Cache Pipeline](AnimPolish-API-Cache-Pipeline)
- [Weights](AnimPolish-API-Weights)
- [Utilities and Settings](AnimPolish-API-Utilities)

## Modules

```python
import animPolish2.sculptPose as sculptPose
import animPolish2.sculptLattice as sculptLattice  # Silhouette Lattice
import animPolish2.rivetStuff as rivetStuff      # Sticky Mod
import animPolish2.glue as glue
import animPolish2.repel as repel
import animPolish2.iron as iron
import animPolish2.inflate as inflate
import animPolish2.subdue as subdue
import animPolish2.smear as smear
import animPolish2.jiggle as jiggle
import animPolish2.flutter as flutter
import animPolish2.sceneOverview as sceneOverview
import animPolish2.assignColors as assignColors
import animPolish2.transformJiggle as transformJiggle
import animPolish2.arcTracker as arcTracker
import animPolish2.bakeNBlend as bakeNBlend
import animPolish2.caching as caching          # Cache Pipeline, with the cache modules below
import animPolish2.cacheFiles as cacheFiles
import animPolish2.cacheExport as cacheExport
import animPolish2.cacheImport as cacheImport
import animPolish2.cacheSwap as cacheSwap
import animPolish2.cacheAttach as cacheAttach
import animPolish2.cacheCams as cacheCams
import animPolish2.paintTools as paintTools
import animPolish2.duplicateDeformer as duplicateDeformer
import animPolish2.copyPasteAttrs as copyPasteAttrs
import animPolish2.hideData as hideData
import animPolish2.quickBake as quickBake
import animPolish2.cycleCam as cycleCam
import animPolish2.smoothPreview as smoothPreview
import animPolish2.intersectingVerts as intersectingVerts
import animPolish2.shared as shared            # Helpers most tools use
```

## Selection and Undo

- Functions ending in `_sel` use the current selection, and the channel box where the button does, the same as the UI. Each one is a single undo, and prints the same messages and warnings as the UI.
- The other functions take node names, and most of them don't open their own undo chunk. Wrap a script in `cmds.undoInfo(openChunk=True)` and `cmds.undoInfo(closeChunk=True)` to make it a single undo.
- Functions that read the channel box, such as Re-Eval and Rename, need the tool's attribute selected there, or just the mesh selected when it has only one of that tool. Delete functions always need the attribute selected. Select it with `cmds.channelBox('mainChannelBox', e=True, select=['body_GEO.iron_1_envelope'])`, or call the lower-level function on the `(mesh, attr)` pair instead.

## Attribute Names

The channel box shows Nice names. Scripts use the long names.

| Tool | Long name | Nice name |
| --- | --- | --- |
| Standard sculpt | `fr1001_1_Scu` (`frm12_1_Scu` for frame -12) | `Sculpt \| Fr 1001 1 \| World` |
| P2P sculpt | `lv1_fr1001_1_P2P`, or `lv1_Jaw_fr1001_1_P2P` on a level named Jaw | `P2P Sculpt \| Lv1 \| Fr 1001 1 \| World`, or `P2P Sculpt \| Lv1 Jaw \| Fr 1001 1 \| World` |
| P2P envelope | `p2pLv1Envelope`, or `p2pLv1_JawEnvelope` | `P2P Envelope \| Lv1`, or `P2P Envelope \| Lv1 Jaw` |
| Glue | `fr1001_1_glue`, `fr1001_1_glue_shrink` | `Glue \| Fr 1001 1`, `Glue \| Fr 1001 1 Shrink` |
| Repel | `repel_1`, and `repel_1_iron` with Iron Deformation | `Repel 1 (Others)`, with the Mode in brackets, and `Repel 1 (Others): Iron` |
| Iron | `iron_1_envelope`, `iron_1_iterations` | `Iron 1`, `Iron 1 Iterations` |
| Inflate | `inflate_1` | `Inflate 1` |
| Subdue | `subdue1`, or `subdue_tail` | `Subdue1`, or `Subdue Tail` |
| Simple Smear | `smear_1`, `smear_1_delay` | `Smear 1 (Smpl)`, `Smear 1 Delay` |
| Advanced Smear | `smear_1`, `smear_1_delay` | `Smear 1 (Adv)`, `Smear 1 Delay` |
| Simple Jiggle | `jiggle_1` | `Jiggle 1 (Smpl)` |
| Advanced Jiggle | `jiggle_1` | `Jiggle 1 (Adv)` |
| Simple Transform Jiggle | `transformJiggle_1`, `transformJiggle_1_delay` | `Transform Jiggle 1 (Smpl)`, `Transform Jiggle 1 Delay` |
| Advanced Transform Jiggle | `transformJiggle_1`, `transformJiggle_1_delay` | `Transform Jiggle 1 (Adv)`, `Transform Jiggle 1 Delay` |
| Flutter envelope | `flutter1`, or `tree_Flut` | `Flutter1`, or `Tree Flut` |
| Bake-n-Blend | `bakeNBlend` | `Bake-n-Blend` |

A Name takes the place of the number, like `iron_tail_envelope`. Sculpt Nice names end in ` | Local` or ` | World` while Show Space In Attr is on, and have no space at the end with it off.

## UI Functions

The functions in `animPolish2.ui` read the current UI parameters, so they only work while AnimPolish is open, or while their tool is open in its own window. They're what the buttons call, so they're the easiest way to make hotkeys and shelf buttons that match the UI. Middle-click any button to print its command in the Script Editor.

```python
import animPolish2.ui as ui
ui.ui()                 # Opens or rebuilds the window
```

| Section | Functions |
| --- | --- |
| Common buttons | `paint_selected()`, `sculpt_tool()`, `delete_deformer()`, `toggle_data()`, `duplicate_deformer()`, `mute_polish()`, `jump_to_section()`, `select_polished()`, `select_deformer()`, `select_hiddenTransforms()`, `select_localDeformed()`, `select_stickyOnMeshes()` |
| Sculpt | `scu_sculpt()`, `scu_sculptFromZero()`, `scu_editSculpt()`, `scu_applyEdit()`, `scu_abortSculpt()`, `scu_apply()`, `scu_apply_p2p()`, `scu_createP2PZero()`, `scu_createP2PHold()`, `scu_delete()`, `scu_updateCurves()`, `scu_updateKeys()`, `scu_bsRefresh()`, `scu_newStandard()`, `scu_bsRename()`, `scu_levelFromSelected()`, `scu_levelRename()`, `scu_rename()`, `scu_nameSync()`, `scu_mirror('+X to -X')`, `scu_setSpace(local)`, `scu_spaceNames()`, `scu_sortCB()`, `scu_export()`, `scu_import()`, `scu_import(here=True)`, `scu_blendEngage()`, `scu_blendCommit()`, `scu_blendAbort()`, `scu_blendFollow()` (Refresh Selection), `scu_latticeEngage()`, `scu_latticeUpdate()`, `scu_latticeCommit()`, `scu_latticeAbort()` |
| Sticky Mod | `sticky_create()`, `sticky_update()`, `sticky_mirror('x')`, `sticky_attach()`, `sticky_copy()`, `sticky_rename()`, `sticky_rivet()`, `sticky_listRefresh()` |
| Glue | `glue_glueToMesh()`, `glue_glueToWorld()`, `glue_loadTarget()`, `glue_clearTarget()`, `glue_selectTarget()`, `glue_targetFromDeformer()`, `glue_loadVerts()`, `glue_clearVerts()`, `glue_selectVerts()`, `glue_vertsFromDeformer()`, `glue_update()`, `glue_reevaluate()` (Re-Glue), `glue_rename()` |
| Repel | `repel_run()`, `repel_rebake()` (Re-Bake + Re-Eval), `repel_reeval()` (Re-Eval), `repel_load('A')`, `repel_clear('A')`, `repel_select('A')`, `repel_fromDeformer('A')`, `repel_blend()`, `repel_rename()` |
| Iron | `iron_run()`, `misc_rename()` |
| Inflate | `inflate_run()`, `inflate_rename()` |
| Subdue | `subdue_run()`, `subdue_hiFreq()`, `subdue_rebake()`, `subdue_reeval()`, `subdue_blend()`, `subdue_rename()` |
| Smear | `smear_create()` (in the current Mode), `smear_run(advanced=False)`, `smear_rebake()`, `smear_reeval()`, `smear_convert()`, `smear_blend()`, `smear_rename()` |
| Jiggle | `jiggle_create()`, `jiggle_rebake()`, `jiggle_reeval()`, `jiggle_convert()`, `jiggle_blend()`, `jiggle_rename()` |
| Flutter | `flutter_create()`, `flutter_addGeo()`, `flutter_removeGeo()`, `flutter_update()`, `flutter_rename()`, `flutter_getSections()`, `flutter_loadTarget()`, `flutter_clearTarget()`, `flutter_constrain()`, `flutter_unconstrain()`, `flutter_reset()`, `flutter_copyMap()`, `flutter_createFromPreset()`, `flutter_fillFromPreset()`, `flutter_applyPreset()`, `flutter_savePreset()`, `flutter_updatePreset()`, `flutter_deletePreset()`, `flutter_whichPreset()`, `flutter_fitBounds()`, `flutter_rebuild()` |
| Deformer Overview | `ov_refresh(keep=True, grab=True)`, `ov_move('up')`, `ov_move('down')`, `ov_move('top')`, `ov_jump()`, `ov_listInputs()`, `ov_sortCB()`, `ov_defaults()` |
| Shader Colors | `assignColor('red')`, `randomColors()`, `ac_lambert1()` |
| Transform Jiggle | `transformJiggle_create()` (in the current Mode), `transformJiggle_run(advanced=False)`, `transformJiggle_rebake()`, `transformJiggle_reeval()`, `transformJiggle_convert()`, `transformJiggle_blend()`, `transformJiggle_limits(True)` (Add Translate Limits, or `False` to remove them), `transformJiggle_rename()` |
| Arc Tracker | `arc_run()`, `arc_update()` (Re-Eval), `arc_dots()`, `arc_width()`, `arc_through()` |
| Bake-n-Blend | `bnb_run()`, `bnb_unmute()`, `bnb_delete()` |
| Cache Pipeline | `cache_refresh(create=False)`, `cache_resetDir()`, `cache_browseDir()`, `cache_addAsset()`, `cache_loadGeo()`, `cache_loadCams()`, `cache_exportGeo()`, `cache_exportCams()`, `cache_importGeo()`, `cache_importCams()`, `cache_swap()`, `cache_attach()`, `cache_delete()`, `cache_deleteData()`, `cache_renameData()`, `cache_renameScene()`, `cache_selectGeo()`, `cache_editAssets()`, `cache_explore()` |
| Weights menu | `paint_copy()`, `paint_paste()`, `paint_invert()`, `paint_flood(0)`, `paint_flood(1)`, `paint_fromVerts()`, `paint_gradient()`, `paint_gradient(reverse=True)`, `paint_gradWindow('hair')`, `paint_gradWindow('proj')`, `paint_smooth()`, `paint_mirror('+X to -X')`, `paint_save()`, `paint_load()`, `paint_invertSelection()`, `paint_clearRecent()` |
| Toolbar icons and menu | `focus_section('anipol_iron_fl')` (Focus), `force_open('anipol_iron_fl')` (Force Open), `tear_off('anipol_iron_fl')` (Tear Off), `dock_back('anipol_iron_fl')` (Reattach To Main UI), `reset_section('anipol_iron_fl')` (Reset), `load_section('anipol_iron_fl')` (Load Parameters From Selection), `select_toolGrp('anipol_iron_fl')` (Select Transform Group), `expand_subs('anipol_iron_fl')` (Expand Sub-Tools), and `collapse_subs('anipol_iron_fl')` (Collapse Sub-Tools), given the toolbar's control name. A sub-toolbar's `reset_sub`, `load_sub`, and `focus_sub` take the toolbar's and the sub-toolbar's control names, like `load_sub('anipol_sculptPose_fl', 'anipol_scuLattice_fl')`. |
| Shared fields and sub-toolbars | `points_load('anipol_subdue_deform')`, `points_select(...)`, `points_fromDeformer(...)`, and `points_clear(...)` for an Evaluated Verts or Flood Verts field, given its name without `_tf`, like `'anipol_smear_flood'`, and `range_update('smear')` (Update Cache From Frame Range), given the tool's key |
| General and Utilities menus | `resetUi()`, `browseScriptFolder()`, `fixViewport()`, `pim()`, `relinkCaches()` |

A hotkey that applies the sculpt mesh with the current UI parameters:

```python
import animPolish2.ui as ui
ui.scu_apply()
```

## Tools In Their Own Windows

`tear_off` opens one tool in its own window, without opening the rest of AnimPolish. It's what the toolbar's Tear Off button and the shelf button's right-click menu call. With the main UI open, the tool moves out of it, and closing the window puts it back with the same parameters.

```python
import animPolish2.ui as ui
ui.tear_off('Smear')               # The tool's name, its short name ('smear'), or its toolbar's control name ('anipol_smear_fl')
ui.tear_off('Deformer Overview')
ui.dock_back('anipol_smear_fl')    # Closes the window and puts the tool back in the main UI, opening it if needed
ui.shelf_items()                   # (label, command) for every tool, like the shelf button's right-click menu
```

The window loads Settings and the saved field values each time it opens. A tool's fields are only ever in one window at a time and save from there, so the main UI and the tool's own window share them. See [Tear Off](AnimPolish-Basic-Use#tear-off) for the window itself.

## Finding Polish

```python
import animPolish2.bakeNBlend as bakeNBlend
import animPolish2.sceneOverview as sceneOverview

bakeNBlend.polished_meshes()       # Every mesh or curve with AnimPolish tools, Sticky Mods, or Flutters on it
bakeNBlend.polished(geo)           # True if the mesh has an AnimPolish attribute
sceneOverview.mesh_items(geo)      # Everything on one mesh, in deformer order
```

See [API: Deformer Overview](AnimPolish-API-Deformer-Overview) for what `mesh_items` returns.
