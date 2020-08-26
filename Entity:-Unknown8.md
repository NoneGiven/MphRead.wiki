## Unknown8

File struct

- Size: 0x98 (152)

| Offset | Size | Type | Name | Description |
:- | :- | :- | :- | :-
0x00 | 40 | EntityDataHeader | Header | 
0x28 | 64 | CollisionVolume | Volume | Effective area
0x68 | 2 |  |  | 
0x6A | 1 | byte | Active | Boolean
0x6B | 1 |  |  | Boolean
0x6C | 1 |  |  | Boolean
0x6D | 1 | byte | MessageDelay | Number of frames to queue outgoing message (0 or 1)
0x6E | 2 |  |  | 0 or 1
0x70 | 4 | uint | EntryEventType | Event type ID to send when player is inside
0x74 | 4 | uint | EntryEventParam1 | Event-specific data
0x78 | 4 | uint | EntryEventParam2 | Event-specific data
0x7C | 2 | ushort | ParentId | Entity ID or 65535
0x7E | 2 | --- | --- | Padding
0x80 | 4 | uint | ExitEventType | Event type ID to send when player is outside
0x84 | 4 | uint | ExitEventParam1 | Event-specific data
0x88 | 4 | uint | ExitEventParam2 | Event-specific data
0x8C | 2 | ushort | ChildId | Same as `ParentId`
0x8E | 2 |  |  | 
0x90 | 4 |  |  | 0 or 1
0x94 | 4 | uint | Flags | 

Runtime class

- Size: 0xBC (188)

| Offset | Size | Type | Name | Description |
:- | :- | :- | :- | :-
0x00 | 24 | CEntity | Entity | Runtime entity base class
0x18 | 12 | vec3 | Position | 
0x24 | 12 | vec3 | Right | Unit right vector
0x30 | 12 | vec3 | Up | Unit up vector
0x3C | 1 | byte | Active | Boolean
0x3D | 1 |  |  | 
0x3E | 1 | byte | MessageDelay | Number of frames to queue outgoing message (0 or 1)
0x3F | 4 | byte[4] | ??? | Indexed by player slot
0x43 | 4 | byte[4] | ??? | Indexed by player slot
0x47 | 1 | --- | --- | Padding
0x48 | 4 | uint | EntryEventType | Event type ID to send when player is inside
0x4C | 4 | uint | EntryEventParam1 | Event-specific data
0x50 | 4 | uint | EntryEventParam2 | Event-specific data
0x54 | 4 | uint | ExitEventType | Event type ID to send when player is outside
0x58 | 4 | uint | ExitEventParam1 | Event-specific data
0x5C | 4 | uint | ExitEventParam2 | Event-specific data
0x60 | 4 | uint | Flags | Same as file struct
0x64 | 2 |  |  | 
0x66 | 2 |  |  | 
0x68 | 8 | ushort[4] | ??? | Indexed by player slot
0x70 | 4 | uint | Parent | Pointer to parent entity (Initially set to `ParentId`)
0x74 | 4 | uint | Child | Pointer to child entity (Initially set to `ChildId`)
0x78 | 4 | uint | NodeRef | Pointer to node ref
0x7C | 64 | Collision volume | Volume | Effective area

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
44 |  | 
46 |  | Only in Drip Moat
56 |  | Only in Alimbic Cannon Control Room
57 |  | Event trigger?
58 | Escape trigger | Only in boss teleporter rooms

Type 22 is referenced by the game but is not found in any entity file.

### Type 0

<img src="https://user-images.githubusercontent.com/2163967/90986112-82a0af80-e54e-11ea-96de-57332989d153.png" height="400" alt="00-01"> <img src="https://user-images.githubusercontent.com/2163967/90986113-83394600-e54e-11ea-9168-e63becd803b1.png" height="400" alt="00-02">

### Type 5

<img src="https://user-images.githubusercontent.com/2163967/90986120-86343680-e54e-11ea-9a09-02c9ac1da1fe.png" height="400" alt="5-01">

### Type 7 - Damage

<img src="https://user-images.githubusercontent.com/2163967/90986124-86cccd00-e54e-11ea-89ce-20a706fceed6.png" height="400" alt="7-01"> <img src="https://user-images.githubusercontent.com/2163967/90986125-87656380-e54e-11ea-9f34-d87398dab312.png" height="400" alt="7-02">
<img src="https://user-images.githubusercontent.com/2163967/90986126-87656380-e54e-11ea-8c87-dbe368494565.png" height="400" alt="7-03">

### Type 15 - Gravity

<img src="https://user-images.githubusercontent.com/2163967/90986128-8a605400-e54e-11ea-8a28-6d76a140194c.png" height="400" alt="15-01"> <img src="https://user-images.githubusercontent.com/2163967/90986129-8a605400-e54e-11ea-8986-a71f168ec85c.png" height="400" alt="15-02">

### Type 18

<img src="https://user-images.githubusercontent.com/2163967/90986130-8af8ea80-e54e-11ea-8daf-fb89833f185f.png" height="400" alt="18-01"> <img src="https://user-images.githubusercontent.com/2163967/90986131-8af8ea80-e54e-11ea-8dfe-bfb27e0c4179.png" height="400" alt="18-02">
<img src="https://user-images.githubusercontent.com/2163967/90986132-8b918100-e54e-11ea-8cd3-0215cb8debbd.png" height="400" alt="18-03">

### Type 21 - Death

<img src="https://user-images.githubusercontent.com/2163967/90986134-8d5b4480-e54e-11ea-8218-f5e083916e33.png" height="400" alt="21-01"> <img src="https://user-images.githubusercontent.com/2163967/90986137-8e8c7180-e54e-11ea-8c6a-83dbd127fc51.png" height="400" alt="21-02">
<img src="https://user-images.githubusercontent.com/2163967/90986139-90eecb80-e54e-11ea-8cb7-5dfc4e9335b1.png" height="400" alt="21-03">

### Type 23 - Ship hatch

<img src="https://user-images.githubusercontent.com/2163967/90986140-91876200-e54e-11ea-975d-4f940ed9f2db.png" height="400" alt="23-01">

### Type 25

<img src="https://user-images.githubusercontent.com/2163967/90986141-921ff880-e54e-11ea-89c6-8eac26bfdda8.png" height="400" alt="25-01">

### Type 35

<img src="https://user-images.githubusercontent.com/2163967/90986142-93512580-e54e-11ea-8995-f5f48046aa0c.png" height="400" alt="35-01"> <img src="https://user-images.githubusercontent.com/2163967/90986143-93e9bc00-e54e-11ea-8827-0ed78a9c9d30.png" height="400" alt="35-02">
<img src="https://user-images.githubusercontent.com/2163967/90986145-94825280-e54e-11ea-805e-72230ff43f38.png" height="400" alt="35-03">

### Type 44

<img src="https://user-images.githubusercontent.com/2163967/90986146-94825280-e54e-11ea-9051-697219cb3bde.png" height="400" alt="44-01"> <img src="https://user-images.githubusercontent.com/2163967/90986147-951ae900-e54e-11ea-8156-dd6ba0d9d5ed.png" height="400" alt="44-02">

### Type 46

<img src="https://user-images.githubusercontent.com/2163967/90986151-9a783380-e54e-11ea-9587-5536a8cba3cf.png" height="400" alt="46-01">

### Type 56

<img src="https://user-images.githubusercontent.com/2163967/90986152-9a783380-e54e-11ea-9b1c-67ed4428ca80.png" height="400" alt="56-01">

### Type 57

<img src="https://user-images.githubusercontent.com/2163967/90986153-9b10ca00-e54e-11ea-9594-4524a0e3d1d0.png" height="400" alt="57-01"> <img src="https://user-images.githubusercontent.com/2163967/90986154-9ba96080-e54e-11ea-81a4-0b9e55bb52ac.png" height="400" alt="57-02">
<img src="https://user-images.githubusercontent.com/2163967/90986159-9ea45100-e54e-11ea-936e-254a97e26ca4.png" height="400" alt="57-03">

### Type 58 - Escape trigger

Offset 0x74 holds the number of seconds for the escape timer.

<img src="https://user-images.githubusercontent.com/2163967/90986160-9ea45100-e54e-11ea-8ae0-d5cf60dc3cba.png" height="400" alt="58-01">