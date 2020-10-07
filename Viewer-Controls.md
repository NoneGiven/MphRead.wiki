* [Camera](#Camera)
* [Features](#Features)
* [Selection](#Selection)

### Camera

There are two camera modes: **pivot** and **roam**. Pivot is the default when viewing individual models, and roam is the default when viewing a room.

Pivot camera controls:

| Control | Description |
:- | :-
Click & drag | Free rotate
`Up`, `Left`,<br>`Down`, `Right` | Rotate
Scroll up | Zoom in
Scroll down | Zoom out
Hold `Shift` | Fast movement
`R` | Reset camera
`P` | Switch camera mode

Roam camera controls:

| Control | Description |
:- | :-
`W`, `A`, `S`, `D` | Move forward, left, back, right
`Space`, `V` | Move up, down
Click & drag | Free look
`Up`, `Left`,<br>`Down`, `Right` | Look
Hold `Shift` | Fast movement
`R` | Reset camera
`P` | Switch camera mode

### Features

Various viewer features can be accessed with key combinations.

#### System

| Control | Description |
:- | :-
`5` | Save screenshot
`Ctrl`+`Shift`+`R` | Begin/end frame dump
`Enter` | Toggle frame advance
`.` | Advance one frame
`Ctrl`+`O` | Initiate model load prompt
`Ctrl`+`U` | Initiate model unload prompt
`Esc` | Exit the viewer

Screenshots and frame dumps will be saved to your export path. Frame dumps can be converted to videos using a tool like [ffmpeg](https://ffmpeg.org/).

Frame advance suspends all animation and allows advancing one frame at a time.

The model load/unload prompts allow you to enter text in the console window. For loading, specify a model name. For unloading, specify the index of a model already in the scene.

#### Display options

| Control | Description |
:- | :-
`T` | Toggle textures
`C` | Toggle vertex colors
`Q` | Toggle wireframe
`B` | Toggle face culling
`F` | Toggle texture filtering
`L` | Toggle lighting
`G`  | Toggle fog
`Alt`+`G` | Toggle far clip distance
`N` | Toggle room node transforms
`Alt`+`H` | Toggle kill plane
`I` | Toggle invisible entities
`E` | Toggle Scan Visor entities
`Alt`+`P` | Advance active point modules

#### Volumes

| Control | Description |
:- | :-
`Z`, `Shift`+`Z` | Cycle volume display forward/back
`Q` | Toggle volume edges

Volume display will cycle through the following options (starting with "None" by default):

* Light sources (color 1)
* Light sources (color 2)
* Trigger volumes (parent event)
* Trigger volumes (child event)
* Area volumes (inside event)
* Area volumes (exit event)
* Morph cameras
* Jump pads
* Objects
* Flag bases
* Defense nodes
* Portals

While the volume display mode is not "None," `Q` will toggle showing volume edges instead of toggling wireframe display.

### Selection

There are three selection modes in a descending hierarchy: model, node, and mesh. `M` will cycle from no selection (the default) through each of these modes in turn. Information about the selection will be displayed in the console, and various commands are available to manipulate the selected item.

Node selection mode is constrained to the nodes belonging to the selected model. In mesh selection mode, it is possible to cycle through all the meshes of the model, not just the ones belonging to the selected node (though the initially selected mesh will be the first one of the selected node).

Common selection controls:

| Control | Description |
:- | :-
`M` | Cycle selection mode
`H` | Toggle selection highlighting
`+` | Select next
`-` | Select previous
`0` | Toggle visibility of selection

Selection highlighting (enabled by default) will make the selected item flash white.

Model selection controls:

| Control | Description |
:- | :-
`Alt`+`+` | Select next node animation
`Alt`+`-` | Select previous node animation
`Ctrl`+`Alt`+`+` | Select next material animation
`Ctrl`+`Alt`+`-` | Select previous material animation
`X` | Look at selection
`Ctrl`+`X` | Look at parent entity of selection
`Ctrl`+`Shift`+`X` | Look at child entity of selection
`2` | Show next recolor of selection
`1` | Show previous recolor of selection
(Hold `Alt`)+ | 
`W`, `A`, `S`, `D` | Move model forward, left, back, right
`Space`, `V` | Move model up, down
`Up`, `Left`,<br>`Down`, `Right` | Rotate model

If the selected model is an entity, then additional controls are available to go to/look at its parent and child entities, if any. Additionally, if selection highlighting is enabled, the selected entity's parent will be highlighted in red and its child will be highlighted in blue.

Node selection controls:

| Control | Description |
:- | :-
`Shift`+`+` | Select next room node
`Shift`+`-` | Select previous room node

These controls only apply if the selected node belongs to a room model.
