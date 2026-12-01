
Makes a mesh swing past and settle to a stop when its motion changes, like a belly or cheeks after a landing. Each Jiggle adds a keyable attribute to the mesh, from 0 to 1, with a paintable map. Steady motion doesn't drag behind, so only starts, stops, and turns jiggle.

## Basic Use

1. Choose **Simple** or **Advanced** at the top of the section.
2. For Simple, select one vertex on each mesh, or one CV on each Nurbs Curve. For Advanced, select the meshes or Nurbs Curves.
3. Set Strength, Settle, Bounces, and the Frame Range, then press **Create Simple Jiggle** or **Create Advanced Jiggle**. The button's label follows the choice.

To only affect part of the mesh, load those vertices into **Evaluated Verts** first, or paint the Jiggle's map afterwards.

## Modes

**Simple Jiggle** follows one vertex. That vertex's motion is baked over the Frame Range, and the whole mesh moves with the spring, scaled by the map. Use it for parts that move as one piece, such as a belly or a pouch. It doesn't write cache files, so it works in an unsaved scene.

**Advanced Jiggle** springs every vertex on its own. The mesh is cached over the Frame Range, and each vertex with weight on the map gets its own spring, so it follows deformation, such as an arm swinging or a cheek squashing. The scene has to be saved first.

Both types use the same attribute name, `jiggle_1`. Only the nice name in the channel box shows the type, `Jiggle 1 (Smpl)` or `Jiggle 1 (Adv)`.

**Convert Simple <--> Advanced** switches the Jiggles selected in the channel box between the two types, and bakes them again. The settings, map, keys, and spot in the deformer stack are preserved. A new Simple Jiggle follows the vertex selected on its mesh, or the one it used before.

## Re-Evaluate

A Jiggle is baked, so it doesn't update with the animation.

| Control | Description |
| --- | --- |
| Re-Evaluate | Re-bakes the Jiggles selected in the channel box from the current animation. Each keeps its own frame range, and its Evaluated Verts unless Update Evaluated Verts On Re-Evaluate is on. Settings and keys are preserved. If nothing is selected in the channel box, it runs on the selected mesh's only Jiggle. |

## Settings

For both types of Jiggle.

| Control | Description |
| --- | --- |
| Evaluated Verts | Optional. If filled, only these vertices jiggle, and all other vertices are flooded to 0 on the map. |
| Flood Verts | Optional. If filled, the map is flooded to 1 on these vertices and smoothed by Smooth Map. If empty, the Evaluated Verts are flooded. |
| Smooth Map | How many times the map is smoothed after flooding the Flood Verts, or the Evaluated Verts. 0 leaves a hard edge. |
| Update Evaluated Verts On Re-Evaluate | If enabled, Re-Evaluate uses the Evaluated Verts and Flood Verts fields instead of the ones saved on each Jiggle. If they changed, the map is flooded again with the current Smooth Map, which replaces painted weights. Off by default. |
| Hide Data | Hides the Jiggle's blendShape from the channel box. |

On the Evaluated Verts and Flood Verts rows, **Load** puts the selected vertices in the field, and selected edges and faces load their vertices. The menu button next to it has **Select In Scene**, **Load From Selected Deformer**, which loads the vertices saved on the Jiggle selected in the channel box, and **Clear**.

## Strength, Settle, Bounces, and Max Stretch

These apply to both types. The fields set new Jiggles, and **Re-Evaluate Post-Processing** applies them to existing ones.

| Control | Description |
| --- | --- |
| Strength | The amount of added deformation. 1 is the default size, 2 is twice as big, and 0 is off. |
| Settle | How many frames the jiggle takes to settle to a stop after the motion changes, 12 by default. It only changes the timing, not the size. 0 is off. |
| Bounces | How many times it overshoots in the Settle time, 2 by default. 0 settles in without swinging past. |
| Max Stretch | A hard limit on how far any vertex can jiggle away from the animation, in scene units, whatever the Strength. 0 is off. |
| Subdue Motion | How many frames the motion is blurred over before the spring follows it, like [Subdue](AnimPolish-Subdue), so jitter in the animation doesn't shake the jiggle. The animation itself doesn't change. 0 is off, and the default. |
| Re-Evaluate Post-Processing | Applies the current Strength, Settle, Bounces, Max Stretch, and Subdue Motion to the Jiggles selected in the channel box, or to the selected mesh's only Jiggle. It's quick, since the baked motion is reused. Use the main Re-Evaluate button after the animation or frame range change. |

Keep Settle divided by Bounces at 4 frames or more. Swings closer together than that can flicker.

## Frame Range

| Control | Description |
| --- | --- |
| Frame Range | The frames that get baked. **Playback Range** uses the time slider, **Animation Range** uses the full range, and **Custom** uses the Start and End fields. Outside the range, the first and last frames are held. |
| Blend Start/End | Eases the Jiggle in and out over this many frames at the start and end of its range, so it doesn't pop. 0 is off. **Update Blend Keys** applies it to the Jiggles selected in the channel box. |
| Update Cache From Frame Range | Changes the Jiggles selected in the channel box to the Frame Range above. Frames outside it are dropped, and only new frames are worked out from the animation. |

The eyedropper next to Frame Range loads the frame range saved on the Jiggle selected in the channel box. With Script Jobs on, this also happens when the selection changes. Re-Evaluate always uses each Jiggle's saved frame range. With a range shift-selected on the timeline, creating and Re-Evaluate ask whether to run on it instead. See [Shift-Selected Frame Ranges](AnimPolish-Basic-Use#shift-selected-frame-ranges).

## Naming

| Control | Description |
| --- | --- |
| Name | Names new Jiggles with this instead of a number. IE: `belly` makes `jiggle_belly`. Letters and numbers only. **Rename** applies it to the Jiggles selected in the channel box and all associated nodes, and **Clear** empties the field. |

## How It Works

Each Jiggle adds a blendShape on top of the mesh's deformer stack, named like `belly_GEO_1_Jgl_Bs`, and the Jiggle attribute drives its envelope. The settings, frame range, Evaluated Verts, and Flood Verts are saved on the blendShape.

A Simple Jiggle steps through the Frame Range once and saves the driver vertex's world position on each frame to the blendShape. The blendShape has three targets, `jiggleX`, `jiggleY`, and `jiggleZ`, that move the whole mesh 1 cm along its own X, Y, and Z, and the spring is keyed on their weights.

An Advanced Jiggle creates a hidden duplicate of the mesh in `anipol_jiggle_Grp` and caches it over the Frame Range to an Alembic (.abc) file, in the scene's folder in the Scene Data Path (see Settings), under `<scene>/jiggle`. The spring is added to a processed copy of the cache, which is why Re-Evaluate Post-Processing is fast and Re-Evaluate isn't. A clamp node holds the first and last frames outside the range. Since the cache is Alembic, Cached Playback still works with Jiggles in the scene.

While a Jiggle bakes, any Smears, Jiggles, and Repels above it in the deformer stack are muted, so they don't end up in its bake.

## Extra Tips

- Convert, Rename, and Load From Selected Deformer run on the Jiggle attributes selected in the channel box. Re-Evaluate, Re-Evaluate Post-Processing, Update Blend Keys, and Update Cache From Frame Range do too, or run on a selected mesh's only Jiggle when nothing is selected in the channel box.
- The eyedropper on the Jiggle toolbar loads the type, Strength, Settle, Bounces, Max Stretch, Subdue Motion, Evaluated Verts, Flood Verts, and Smooth Map from the Jiggle selected in the channel box. The Frame Range sub-toolbar's eyedropper loads the Frame Range and Blend Start/End.
- An Advanced Jiggle only jiggles the vertices that had weight on the map when it was last evaluated. After painting weight onto vertices that had none, Re-Evaluate it.
- For a drag and then an overshoot, put a Jiggle on top of a [Smear](AnimPolish-Smear). After re-evaluating the Smear, Re-Evaluate the Jiggle too.
- Multiple Jiggles can be stacked on one mesh, such as a slow one on the belly and a quick one on the cheeks. Re-Evaluated together, they're re-baked from the bottom of the stack up.
- Jiggles go on top of the deformer stack, so they jiggle everything under them. If other deformers are added on top of one later, move the Jiggle back to the top in the [Deformer Overview](AnimPolish-Deformer-Overview), then Re-Evaluate it.
- Delete a Jiggle with the **Delete AnimPolish Systems** common button, with its attribute selected in the channel box. An Advanced Jiggle's cache files stay on disk, unless no scene was ever saved with them. Those are removed the next time the scene is saved.
