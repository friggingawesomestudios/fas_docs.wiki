<!-- contents -->
**Contents**

- [Optimize For FBX](#optimize-for-fbx)
- [Export FBX](#export-fbx)
- [Steps](#steps)
<!-- /contents -->

Cleans up a character and its animation for FBX export to a game engine. Use the Game version of the rig for this. It's built to stay within game engine limits, such as fewer skin influences and no non-uniform scale on its controls.

## Optimize For FBX

Run these in order on a copy of the scene, since most of them can't be undone easily.

| Control | Description |
| --- | --- |
| Check For Non-Uniform Scale | Lists every joint with children that's scaled unevenly, which causes issues in game engines. The list prints in the Script Editor. Spine joints are skipped. |
| Bake Reference To Scene | Imports the character's reference, so it becomes part of the scene. |
| Remove Namespace | Removes the character's namespace. |
| Delete Unused Geo | Deletes all the hidden geo, such as unused clothing and hair options. |
| Delete Unused Joints | Deletes the joints that only the hidden geo was using. The joints it deleted print in the Script Editor. |

Delete Unused Geo and Delete Unused Joints can't be run on a reference. Use Bake Reference To Scene first. Set up the outfit you want with `options_CTRL` before deleting anything.

## Export FBX

| Control | Description |
| --- | --- |
| Unlock Geo | Sets `options_CTRL.geoLock` to Unlocked, so the geo can be selected. |
| Select Relevant Geo + Joints | Selects every bind joint and every visible mesh, ready for export. |
| Bake Animation | Bakes keys on the selected objects over the playback range. |
| Launch Maya Game Exporter | Opens Maya's Game Exporter. |

In the Game Exporter, choose **Export Selection**, turn off **Input Connections**, and turn on **Animation**.

## Steps

1. Open a copy of the animated scene.
2. Run **Check For Non-Uniform Scale**, and fix any joints it finds.
3. Press **Bake Reference To Scene**, then **Remove Namespace** if your engine needs plain names.
4. Press **Delete Unused Geo**, then **Delete Unused Joints**.
5. Press **Unlock Geo**, then **Select Relevant Geo + Joints**.
6. Press **Bake Animation**.
7. Press **Launch Maya Game Exporter**, and export.
