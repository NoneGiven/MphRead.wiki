## Unknown8

- Size: 0x98 (152)

| Offset | Size | Type | Name | Description |
:- | :- | :- | :- | :-
0x00 | 40 | EntityDataHeader | Header | 
0x28 | 64 | CollisionVolume | Volume | Effective area
0x68 | 2 |  |  | 
0x6A | 1 | byte | Active | Boolean
0x6B | 1 |  |  | Boolean
0x6C | 1 |  |  | Boolean
0x6D | 1 |  |  | Boolean
0x6E | 2 |  |  | 0 or 1
0x70 | 4 | uint | Type | Effect type
0x74 | 2 |  |  | 
0x76 | 2 |  |  | 
0x78 | 4 |  |  | 
0x7C | 2 |  |  | 
0x7E | 2 |  |  | 
0x80 | 4 |  |  | 
0x84 | 4 |  |  | 
0x88 | 4 |  |  | 
0x8C | 2 |  |  | 
0x8E | 2 |  |  | 
0x90 | 4 |  |  | 
0x94 | 4 | uint | Flags | 

### Flags

| Bit | Mask | Flag | Description |
:- | :- | :- | :-
0 | 0x1 |  | 
1 | 0x2 |  | 
2 | 0x4 |  | 
3 | 0x8 |  | 
4 | 0x10 |  | 
5 | 0x20 |  | 
6 | 0x40 |  | 
7 | 0x80 |  | 
8 | 0x100 |  | 
9 | 0x200 | Biped | Affects biped form
10 | 0x400 | Alt | Affects alt form
11 | 0x800 |  | 
12 | 0x1000 |  | 
13 | 0x2000 |  | 
14 | 0x4000 |  | 
15 | 0x8000 |  | 
16 | 0x10000 |  | 
17 | 0x20000 |  | 
18 | 0x40000 |  | 
19 | 0x80000 |  | 
20 | 0x100000 |  | 
21 | 0x200000 |  | 
22 | 0x400000 |  | 
23 | 0x800000 |  | 
24 | 0x1000000 |  | 
25 | 0x2000000 |  | 
26 | 0x4000000 |  | 
27 | 0x8000000 |  | 
28 | 0x10000000 |  | 
29 | 0x20000000 |  | 
30 | 0x40000000 |  | 
31 | 0x80000000 |  | 

### Types

| ID | Type | Description
:- | :- | :-
0 |  | Affects jumps?
5 |  | Only in Subterranean force field maze
7 | Damage | 
15 | Gravity | 
18 |  | Camera constraint?
21 | Death | 
22 |  | 
23 | Ship hatch | 
25 |  | Only in test level
35 |  | Morph constraint?
44 | Sound effect | 
46 |  | Only in Drip Moat
56 |  | Only in Alimbic Cannon Control Room
57 |  | Event trigger?
58 | Escape trigger | Only in boss teleporter rooms

Type 22 is not found in any entity file.
