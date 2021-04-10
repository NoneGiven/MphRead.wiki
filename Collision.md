## Header

- Size: 0x54 (84)

| Offset | Size | Type | Name | Description |
:- | :- | :- | :- | :-
0x00 | 4 | char[] | Magic | `wc01`
0x04 | 4 | uint | PointCount | Count of point vectors
0x08 | 4 | uint | PointOffset | Offset to point vectors
0x0C | 4 | uint | PlaneCount | Count of plane structs
0x10 | 4 | uint | PlaneOffset | Offset to plane structs
0x14 | 4 | uint | PointIndexCount | Counts of point indices
0x18 | 4 | uint | PointIndexOffset | Offset to point indices
0x1C | 4 | uint | DataCount | Count of data structs
0x20 | 4 | uint | DataOffset | Offset to data structs
0x24 | 4 | uint | DataIndexCount | Count of data indices
0x28 | 4 | uint | DataIndexOffset | Offset to data indices
0x2C | 4 | uint |  | 
0x30 | 4 | uint |  | 
0x34 | 4 | uint |  | 
0x38 | 12 | vec3 | BasePosition | Origin for the collision mesh
0x44 | 4 | uint | EntryCount | Count of entry structs
0x48 | 4 | uint | EntryOffset | Offset to entry structs
0x4C | 4 | uint | PortalCount | Count of portal structs
0x50 | 4 | uint | PortalOffset | Offset to portal structs
