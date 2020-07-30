Model files begin with one `Header` struct.

- [Header](#Header)
- [Mesh](#Mesh)
- [DisplayList](#DisplayList)

See also: [[Types]]

## Header

- Size: 0x64 (100)

| Offset | Size | Type | Name | Description
:- | :- | :- | :- | :-
0x00 | 4 | uint | ScaleFactor | See `ScaleBase`
0x04 | 4 | fx32 | ScaleBase | `Scale = ScaleBase * (1 << ScaleFactor)`
0x08 | 4 |   |   | 
0x0C | 4 |   |   | 
0x10 | 4 | uint | MaterialOffset | Offset to `Material` metadata
0x14 | 4 | uint | DlistOffset | Offset to `DisplayList` metadata
0x18 | 4 | uint | NodeOffset | Offset to `Node` metadata
0x1C | 2 | ushort | NodeAnimationCount | ?
0x1E | 1 | byte | Flags | ?
0x1F | 1 |   |   | 
0x20 | 4 |   |   | 
0x24 | 4 | uint | MeshOffset | Offset to `Mesh` metadata
0x28 | 2 | ushort | TextureCount | Number of `Texture` structs
0x2A | 2 |   |   | 
0x2C | 4 | uint | TextureOffset | Offset to `Texture` metadata
0x30 | 2 | ushort | PaletteCount | Number of `Palette` structs
0x32 | 2 |   |   | 
0x34 | 4 | uint | PaletteOffset | Offset to `Palette` metadata
0x38 | 4 |   |   | 
0x3C | 4 |   |   | 
0x40 | 4 | uint | NodeInitialPosition | ?
0x44 | 4 | uint | NodePosition | ?
0x48 | 2 | ushort | MaterialCount | Number of `Material` structs
0x4A | 2 | ushort | NodeCount | Number of `Node` structs
0x4C | 4 | uint | TextureMatrixOffset | Offset to `TextureMatrix` metadata
0x50 | 4 | uint | NodeAnimationOffset | Offset to `NodeAnimationGroup` metadata
0x54 | 4 | uint | TextureCoordinateAnimations | Offset to `TexcoordAnimationGroup` metadata
0x58 | 4 | uint | MaterialAnimations | Offset to `MaterialAnimationGroup` metadata
0x5C | 4 | uint | TextureAnimations | Offset to `TextureAnimationGroup` metadata
0x60 | 2 | ushort | MeshCount | Number of `Mesh` structs
0x62 | 2 | ushort | MatrixCount | Number of `TextureMatrix` structs

## Mesh

- Size: 0x4 (4)

| Offset | Size | Type | Name | Description
:- | :- | :- | :- | :-
0x00 | 2 | ushort | MaterialId | Index of this mesh's `Material`
0x02 | 2 | ushort | DlistId | Index of this mesh's `DisplayList`

## DisplayList

- Size: 0x20 (32)

| Offset | Size | Type | Name | Description
:- | :- | :- | :- | :-
0x00 | 4 | uint | Offset | Offset to render instruction data
0x04 | 4 | uint | Size | Size of data in bytes
0x08 | 12 | vec3fx32 | MinCoordinates | Minimum vertex coordinates
0x14 | 12 | vec3fx32 | MaxCoordinates | Maximum vertex coordinates