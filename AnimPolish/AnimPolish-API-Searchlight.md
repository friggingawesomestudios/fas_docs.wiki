<!-- contents -->
# Contents

- [Overview](#overview)
- [Technical Documentation](#technical-documentation)
  - [Items](#items)
  - [Listing](#listing)
  - [Acting On Items](#acting-on-items)
  - [Example](#example)
<!-- /contents -->

# Overview

Python functions to list the deformers on the meshes in the scene, grouped by mesh in deformer stack order, plus the Whiplashes on transforms, and to move, select, and sort them. Import the module with `import animPolish2.sceneOverview as sceneOverview`.

# Technical Documentation

## Items

Searchlight works on items. Each item is a dict for one deformer on one mesh:

| Key | Value |
| --- | --- |
| `geo` | The mesh, as a long name. For Whiplashes, the transform. |
| `attr` | The AnimPolish attribute on the mesh, or `None` for Sticky Mods, Flutters, and Non-AP deformers. |
| `kind` | What it's shown as: `'Sculpt'`, `'P2P Sculpt'`, `'P2P Level'`, `'Iron'`, `'Inflate'`, `'Subdue'`, `'Smear'`, `'Advanced Smear'`, `'Blubber'`, `'Advanced Blubber'`, `'Glue'`, `'Repel'`, `'Sticky Mod'`, `'Flutter'`, `'Whiplash'`, `'Advanced Whiplash'`, or `'Non-AP'`. |
| `name` | The attribute, handle, or deformer name. |
| `nodes` | The deformer nodes it drives, which are what gets muted. |
| `dups` | The helper meshes it made. |
| `handle` | The Sticky Mod handle, a Flutter's bounds cube, or `None`. |
| `keys` | The `(first, last)` key on it, or `None`. |
| `baked` | `True` if Bake-N-Blend muted it. |
| `node_type`, `referenced`, `front_blend` | Non-AP deformers only. |
| `flutter`, `members` | Flutter items only: the system's name, and one `'Flutter Map'` item for each of its deformers on the mesh. |
| `tjiggle` | `True` on Whiplash items. |

## Listing

| Function | Returns |
| --- | --- |
| `mesh_items(geo)` | Everything on one mesh, in deformer order. |
| `tjiggle_items(x)` | One item per Whiplash on a transform, in the order they were added. Whiplashes go on transforms, not meshes, so the list shows them in their own Whiplashes part. |
| `scene_items(geos=None, keep_empty=False, sort='Alphabetical', quick=False, changed=())` | `(geo, items)` for every polished mesh, or for `geos`. `keep_empty` includes meshes with nothing on them, and `sort` is `'Alphabetical'` or `'Hierarchy'`. `quick` reuses the last scan, except on the meshes in `changed` and on meshes with deformers added or removed since. |
| `all_meshes()` | Every mesh and curve in the scene, skipping Bake-N-Blend's own duplicates and Swap's hidden copies. |
| `group_sculpts(items)` | The items with a mesh's sculpts swapped for one `'Sculpt Blend Shape'` item per sculpt blendShape, the way the list shows them. Each one has its sculpts under `members`. |
| `expand(items)` | The reverse: the items with each `'Sculpt Blend Shape'` item swapped for its sculpts. |
| `flat(items)` | One mesh's items with each Flutter swapped for its `'Flutter Map'` items, in deformer order, so each map can be moved on its own. |
| `of_type(item, choice)` | `True` if the item belongs under a Type menu choice, one of `sceneOverview.TYPES`, like `'All AP'` or `'Smear'`. |
| `kind(a)` | The kind for an AnimPolish attribute name, or `None`. |
| `is_muted(item)` | `True` if every node of the item is muted. |
| `is_active(item)` | `True` if the item is keyed and above 0 on the current frame. |

## Acting On Items

| Function | Description |
| --- | --- |
| `move(items, how)` | Moves the items' deformers in their mesh's stack, as a single undo. `how` is `'up'`, `'down'`, or `'top'`. |
| `select(items, geos=(), transforms=True, channel_box=True)` | Selects the items, and their attributes in the channel box. `transforms` selects handles when there are any, and `geos` are extra meshes to select. |
| `sort_cb(geos)` | Sorts the AnimPolish attributes in the channel box into deformer order on the meshes. Needs undo on. |

## Example

```python
import animPolish2.sceneOverview as sceneOverview

# Select every Smear in the scene
items = [i for geo, items in sceneOverview.scene_items() for i in items if i['kind'] in ('Smear', 'Advanced Smear')]
sceneOverview.select(items)
```
