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

At each of the group type offsets is a list of offsets with length equal to `Count`. The first `n` entries in each list will be offsets to a group of the given type, where `n` is the actual count of that group type, which is always less than or equal to `Count`. The remaining entries will be 0, so `n` can be determined by reading values until 0 is encountered. If there are no groups of a given type in the file, all the entries in the list will be 0; this is always the case for the unused group type.