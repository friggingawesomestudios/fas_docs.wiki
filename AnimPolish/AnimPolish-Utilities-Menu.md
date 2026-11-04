
Smaller tools that don't need a section. Every submenu can be torn off. Showing and hiding data nodes moved to the Show/Hide Data [common button](AnimPolish-Basic-Use#common-buttons) at the top of the window.

## Cameras

| Item | Description |
| --- | --- |
| Cycle Cameras | Cycles the active viewport through all cameras in the scene. |
| Cycle Cameras (Skip Ortho) | The same, skipping the orthographic cameras. |

The viewport needs to be active. Click the gray area above it if it isn't.

## Rivet + Bake

| Item | Description |
| --- | --- |
| Rivet | Pins a locator to the selected vertex or curve point that follows the position and rotation of the surface underneath it. The same rivet Sticky Mods use. See [Create Rivet](Sticky-Mod-Utilities#create-rivet). |
| Quick-Bake Selected | Bakes keys on the selected objects over the playback range, with the viewport disabled for speed. |
| Rivet + Quick-Bake | Creates a rivet on the selected vertex, bakes a locator to it, and deletes the rivet, so you're left with a plain keyed locator. |
| Riveted Plane + Quick-Bake | The same, with a 1x1 polyPlane instead of a locator, such as for a surface to wrap to or constrain to. |
| Fix Viewport | Turns viewport refresh back on, if it's still disabled after an interrupted Quick-Bake. |

## Sticky Mod

| Item | Description |
| --- | --- |
| Convert SM2 To SM1 | Rebuilds the rivet and falloff nodes of the selected Sticky Mods with the Sticky Mod 1 node setup. The Sticky Mod, its offset, keys, weights, and aim are kept. |
| Convert SM1 To SM2 | The same, with the Sticky Mod 2 node setup. See [How It Works](Sticky-Mod-How-It-Works). |

## Smooth Preview

| Item | Description |
| --- | --- |
| Smooth Preview + (1-Div) | Turns on Smooth Mesh Preview with 1 division on the selected objects and everything under them, and switches the smoothing to the mode that prevents fake geo clipping. |
| Smooth Preview + (2-Div) | The same, with 2 divisions. |

## Attributes

| Item | Description |
| --- | --- |
| Copy Attrs | Saves the attributes of the selected object to a file in the User Data Folder, so Paste Attrs can put them on other objects. Works across Maya sessions. Select 1 object. |
| Copy Attrs (Keyable) | The same, with only the keyable attributes. |
| Paste Attrs | Sets the saved attributes on the selected objects. Attributes an object doesn't have are skipped. |

AnimPolish's own cache tags and tool links aren't copied or pasted, since they would make the other object pass for the first one.

## Relink Moved Caches

| Item | Description |
| --- | --- |
| Relink Moved Caches | Points Smear, Subdue, and Bake-n-Blend caches whose files are gone at the same files in this scene's Scene Data folder, such as after a shot folder was moved or copied to another drive. |

Smear and Subdue also relink on their own when they're re-evaluated or retimed. When a scene with moved caches opens, a warning says how many.

## Native Maya Deformers

Maya's own deformers from the Deform menu, with their option boxes, so they're a click away while polishing. Each one works on the selection the way it does in Maya.

| Item | Description |
| --- | --- |
| Cluster | A basic paintable deformer driven by a transform. |
| Delta Mush | Like Smooth, but the mesh always tries to return to the vertex relationships it had in the pose the Delta Mush was created in. Create it in a T-pose. |
| Tension | Like Delta Mush, but also pulls stretched and squashed edges back towards their original lengths. Useful for skin that stretches or collapses. |
| Solidify | Keeps part of a mesh rigid, holding its shape and thickness while the surface underneath deforms. Useful for buckles, armor plates, and buttons. |
| Lattice | Deforms the selected geo with a lattice cage. Useful for broad shape changes. |
| Soft Modification | A native soft mod with a falloff around the selection, and its manipulator. |
| Sculpt | Pushes geo outwards with a sphere-shaped influence object. Useful for bulges and dents. |
| Shrink Wrap | Projects the first selected mesh onto the last selected mesh. Useful for fixing interpenetrations. |
| Wire | Enters the Wire Tool. Select the geo, press Enter, then select the curve that will deform it. |
| Jiggle | Adds secondary jiggle to the selected geo or vertices as they move. |
| Bend | Bends the selected geo along an arc. |
| Flare | Tapers or flares the selected geo along an axis. |
| Sine Wave | Sends sine waves through the selected mesh. Useful for water, wind, and general noise. |
| Radial Wave | Sends ripples outwards through the selected mesh. |
| Squash | Squashes and stretches the selected geo while preserving its volume. |
| Twist | Twists the selected geo around an axis. |

Deformers that your version of Maya doesn't have are left out of the menu.

## Misc.

| Item | Description |
| --- | --- |
| Parent Cluster Inverse Matrix | Connects the parent inverse matrix of each selected cluster handle to its cluster, so it only deforms when the handle itself moves, not when its parents move. Select the cluster handles first. |
