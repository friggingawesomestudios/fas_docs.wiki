
The **Utilities** menu in the AnimPolish menu bar holds smaller tools that don't need a section, grouped under labeled dividers, with Maya's own deformers in a submenu at the bottom. The menu and the submenu can both be torn off. Data nodes are shown or hidden with the Toggle Show/Hide Data [common button](AnimPolish-Basic-Use#common-buttons) at the top of the window, and attribute values are copied and changed with the [Modify Attributes](AnimPolish-Basic-Use#modify-attributes) common button.

Sculpt, Sticky Mod, and Flutter also have their own Utilities menus, on the wrench icon of their toolbar and at the top of the toolbar's right-click menu. See [Sculpt](AnimPolish-Sculpt), [Sticky Mod Utilities](Sticky-Mod-Utilities), and [Flutter](AnimPolish-Flutter). Convert SM2 To SM1 and Convert SM1 To SM2 are in the Sticky Mod one.

## Cameras

| Item | Description |
| --- | --- |
| Cycle Cameras | Cycles the active viewport through all cameras in the scene. |
| Cycle Cameras (Skip Ortho) | The same, skipping orthographic cameras. |

The viewport needs to be active. If it isn't, click the gray area above it.

## Rivet + Bake

| Item | Description |
| --- | --- |
| Rivet | Pins a locator to the selected vertex or curve point that follows the position and rotation of the surface underneath it. The same rivet Sticky Mods use. See [Create Rivet](Sticky-Mod-Utilities#create-rivet). |
| Quick-Bake Selected | Bakes keys on the selected objects over the playback range, with the viewport disabled for speed. |
| Rivet + Quick-Bake | Creates a rivet on the selected vertex, bakes a locator to it, and deletes the rivet, leaving a plain keyed locator. |
| Riveted Plane + Quick-Bake | The same, with a 1x1 polyPlane instead of a locator, such as for a surface to wrap or constrain to. |
| Fix Viewport | Turns viewport refresh back on, if it's still disabled after an interrupted Quick-Bake. |

## Mesh Utils

| Item | Description |
| --- | --- |
| Extract Animated Faces | Duplicates the faces selected on one mesh as a new mesh in `anipol_extractFaces_Grp`, named like `body_GEO_1_extractFaces`. It stays connected to the original, so it follows the animation, and makes a simple surface to glue other meshes to with Glue To Mesh. |
| Select Intersecting Vertices | Selects the vertices of the other selected meshes or groups that are inside the first selected mesh, such as clothing intersecting a body. It checks the current deformed pose, and works with holes, overlapping shells, and flipped normals. Vertices lying exactly on the surface aren't selected. |
| Smooth Preview + (1-Div) | Turns on Smooth Mesh Preview with 1 division on the selected objects and everything under them, and switches the smoothing algorithm to one that prevents inaccurate clipping. |
| Smooth Preview + (2-Div) | The same, with 2 divisions. |

## Misc

| Item | Description |
| --- | --- |
| Parent Cluster Inverse Matrix | Connects the parent inverse matrix of each selected cluster handle to its cluster, so it only deforms when the handle itself moves, not when its parents move. Runs on selected cluster handles. |
| Relink Moved Caches | Relinks missing Repel, Subdue, Smear, Jiggle, and Bake-n-Blend caches to the same files in the current scene's Scene Data folder, such as after a shot folder was moved or copied to another drive. If a file is gone, Repel, Subdue, Smear, and Jiggle can be re-evaluated, but a Bake-n-Blend has to be baked again. |

Smear and Subdue also relink automatically when they're re-evaluated or retimed. When a scene with moved caches opens, a warning says how many there are.

## Native Maya Deformers

Maya's own deformers from the Deform menu, with their option boxes. Each one runs on the selection the same way it does in Maya.

| Item | Description |
| --- | --- |
| Cluster | A basic paintable deformer driven by a transform. |
| Delta Mush | Similar to Smooth, but the mesh always tries to return to the vertex relationships it had in the pose the Delta Mush was created in. Recommended to create in a T-pose. |
| Tension | Like Delta Mush, but also pulls stretched and squashed edges back towards their original lengths. Useful for skin that stretches or collapses. |
| Solidify | Keeps part of a mesh rigid, holding its shape and thickness while the surface underneath deforms. Useful for buckles, armor plates, and buttons. |
| Lattice | Deforms the selected geo with a lattice cage. |
| Soft Modification | A native soft mod with a falloff around the selection. Like Sticky Mod, but simpler, and without any ride-along functionality. |
| Sculpt | Pushes geo outwards with a sphere-shaped influence object, such as for bulges and dents. |
| Shrink Wrap | Pushes the first selected mesh's components towards the surface of the last selected mesh. Useful for fixing interpenetrations. |
| Wire | Enters Wire Tool creation mode. Select the geo, press Enter, then select the curve that will deform it. |
| Jiggle | Adds secondary jiggle to the selected geo or vertices as they move. |
| Bend | Bends the selected geo along an arc. |
| Flare | Tapers or flares the selected geo along an axis. |
| Sine Wave | Sends sine waves through the selected mesh, such as for water, wind, and general noise. |
| Radial Wave | Sends ripples outwards through the selected mesh. |
| Squash | Squashes and stretches the selected geo while preserving its volume. |
| Twist | Twists the selected geo around an axis. |

Deformers that your version of Maya doesn't have are left out of the menu.
