## AnimationHeader

- Size: 0x18 (24)

| Offset | Size | Type | Name | Description |
:- | :- | :- | :- | :-
0x00 | 4 | uint | NodeGroupOffset | Offset to node group offsets
0x04 | 4 | uint | UnusedGroupOffset | Offset to unused group offsets
0x08 | 4 | uint | MaterialGroupOffset | Offset to material group offsets
0x0C | 4 | uint | TexcoordGroupOffset | Offset to texcoord group offsets
0x10 | 4 | uint | TextureGroupOffset | Offset to texture group offsets
0x14 | 2 | ushort | Count | Number of groups of each type
0x16 | 2 | --- | --- | Padding