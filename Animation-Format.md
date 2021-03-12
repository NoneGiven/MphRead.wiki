| Structs |
| :- |
| <ul><li>[AnimationHeader](#AnimationHeader)</li><li>[NodeAnimationGroup](#NodeAnimationGroup)</li><li>[MaterialAnimationGroup](#MaterialAnimationGroup)</li><li>[TexcoordAnimationGroup](#TexcoordAnimationGroup)</li><li>[TextureAnimationGroup](#TextureAnimationGroup)</li></ul> | 

There are four types of animation: node, material, texcoord, and texture. Each of these types has a corresponding animation group type which holds the LUT values and other information, and which references one or more animation definitions which specify what portion of the LUTs to use and which model element to apply them to.

LUT lengths are not specified in the file, so to read all the values, either compare various offset fields to infer the end point, or compare the start index and length values from each animation definition to see what the maximum index is.

### Node Animation

Node animations control the translation, rotation, and scale of [[nodes|Model Format#Node]]. Unlike other animation types, node animation definitions are implicitly associated with nodes by index, rather than having a name which specifies the element they apply to.

### Material Aniamtion

Material animations control the diffuse, ambient, and specular colors and opacity of [[materials|Model Format#Material]]. Each animation definition has a name string which identifies the material it applies to.

### Texcoord Animation

Texcoord animations control the translation, rotation, and scale of texture coordinates (UVs). Each animation definition has a name string which identifies the material it applies to.

### Texture Animations

Texture animations control the active texture and palette used by a [[material|Model Format#Material]]. Each animation definition has a name string which identifies the material it applies to. Texture animations are only used in First Hunt.

## AnimationHeader

- Size: 0x18 (24)

| Offset | Size | Type | Name | Description |
:- | :- | :- | :- | :-
0x00 | 4 | uint | NodeGroupOffset | Offset to node group offsets
0x04 | 4 | uint | UnusedGroupOffset | Offset to unused group offsets
0x08 | 4 | uint | MaterialGroupOffset | Offset to material group offsets
0x0C | 4 | uint | TexcoordGroupOffset | Offset to texcoord group offsets
0x10 | 4 | uint | TextureGroupOffset | Offset to texture group offsets
0x14 | 2 | ushort | Count | Maximum count of any group type
0x16 | 2 | --- | --- | Padding

At each group type offset is a list of offsets with length equal to `Count`. The first `n` entries in each list will be offsets to a group of the given type, where `n` is the actual count of that group type, which is always less than or equal to `Count`. The remaining entries will be 0, so `n` can be determined by reading values until 0 is encountered. If there are no groups of a given type in the file, all the entries in the list will be 0; this is always the case for the unused group type.

## NodeAnimationGroup

- Size: 0x14 (20)

| Offset | Size | Type | Name | Description |
:- | :- | :- | :- | :-
0x00 | 4 | uint | FrameCount | Animation length in frames
0x04 | 4 | uint | ScaleLutOffset | Offset to scale LUT
0x08 | 4 | uint | RotateLutOffset | Offset to rotation LUT
0x0C | 4 | uint | TranslateLutOffset | Offset to translation LUT
0x10 | 4 | uint | AnimationOffset | Offset to animation definitions

Unlike other group types, this struct does not contain an animation definition count. Instead, this value can be assumed to be equal to the number of nodes in the model.

## MaterialAnimationGroup

- Size: 0x14 (20)

| Offset | Size | Type | Name | Description |
:- | :- | :- | :- | :-
0x00 | 4 | uint | FrameCount | Animation length in frames
0x04 | 4 | uint | ColorLutOffset | Offset to color LUT
0x08 | 4 | uint | AnimationCount | Number of animation definitions
0x0C | 4 | uint | AnimationOffset | Offset to animation definitions
0x10 | 2 | ushort | AnimationFrame | Current animation frame at runtime
0x12 | 2 | ushort |  | 

## TexcoordAnimationGroup

- Size: 0x1C (28)

| Offset | Size | Type | Name | Description |
:- | :- | :- | :- | :-
0x00 | 4 | uint | FrameCount | Animation length in frames
0x04 | 4 | uint | ScaleLutOffset | Offset to scale LUT
0x08 | 4 | uint | RotateLutOffset | Offset to rotation LUT
0x0C | 4 | uint | TranslateLutOffset | Offset to translation LUT
0x10 | 4 | uint | AnimationCount | Number of animation definitions
0x14 | 4 | uint | AnimationOffset | Offset to animation definitions
0x18 | 2 | ushort | AnimationFrame | Current animation frame at runtime
0x1A | 2 | ushort |  | 

## TextureAnimationGroup

- Size: 0x20 (32)

| Offset | Size | Type | Name | Description |
:- | :- | :- | :- | :-
0x00 | 2 | uint | FrameCount | Animation length in frames
0x02 | 2 | uint | FrameIndexCount | Number of frame indices
0x04 | 2 | uint | TextureIdCount | Number of texture indices
0x06 | 2 | uint | PaletteIdCount | Number of palette indices
0x08 | 2 | uint | AnimationCount | Number of animation definitions
0x0A | 2 | --- | --- | Padding
0x0C | 4 | uint | FrameIndexOffset | Offset to frame indices
0x10 | 4 | uint | TextureIdOffset | Offset to texture indices
0x14 | 4 | uint | PaletteIdOffset | Offset to palette indices
0x18 | 4 | uint | AnimationOffset | Offset to animation definitions
0x1A | 2 | ushort | AnimationFrame | Current animation frame at runtime
0x1C | 2 | ushort |  | 
