Entities are game objects which follow a common class pattern to update and draw every frame. Almost everything which is not a [[room|Rooms]] or [[effect|Effects]] is an entity.

## MPH Entities

| ID | Entity | Notes |
:--|:--|:--
0 | Platform | Internally referred to as "mover"
1 | Object | 
2 | Player Spawn | 
3 | Door | 
4 | Item Spawn | 
5 | Item | Not found in entity files
6 | Enemy Spawn | 
7 | [Trigger](https://github.com/NoneGiven/MphRead/wiki/Entity:-Trigger) | 
8 | [Area Volume](https://github.com/NoneGiven/MphRead/wiki/Entity:-AreaVolume)| 
9 | Jump Pad | 
10 | Point Module | Unused leftover from FH
11 | Morph Camera | 
12 | Octolith Flag | 
13 | Flag Base | 
14 | Teleporter | 
15 | Defense Node | 
16 | Light Source | 
17 | Artifact | 
18 | Camera Sequence | 
19 | Force Field | 
21 | Beam Effect | Not found in entity files
22 | Bomb | Not found in entity files
23 | Enemy | Not found in entity files
24 | Halfturret | Not found in entity files
25 | Player | Not found in entity files
26 | Beam Projectile | Not found in entity files

Entity 20 appears to be missing/unused. Entity type 27 is used internally to indicate the head item of an entity list.

## FH Entities

| ID | Entity | Notes |
:--|:--|:--
0 | Unknown 0 | Unused
1 | Player Spawn | 
2 | Unknown 2 | Unused
3 | Door | 
4 | Item Spawn | 
5 | Item | Not found in entity files
6 | Enemy Spawn | 
7 | Effect | Not found in entity files
8 | Bomb | Not found in entity files
9 | Trigger | 
10 | Area Volume | 
11 | Platform | Internally referred to as "mover"
12 | Jump Pad | 
13 | Point Module | 
14 | Morph Camera | 
15 | Enemy | Not found in entity files
16 | Player | Not found in entity files
17 | Beam Projectile | Not found in entity files

The unused entities 0 and 2 appear to be partially implemented and may have contained debug-only code. Entity type 18 is used internally to indicate the head item of an entity list.