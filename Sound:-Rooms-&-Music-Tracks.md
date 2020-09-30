## Music Track

Address `0x020FB32C` holds a pointer to a count an array of 69 structs containing music track info. This data is loaded from `data/sound/INTERMUSICINFO.DAT`.

TODO: Document how music tracks work and what the additional parameters are besides the sequence ID.

| ID | Music ID | Name | Description |
-: | :- | :- | :-
0 | N/A | --- | ---
1 | 05 | `SEQ_YELLOW` | Celestial Archives
2 | 14 | `SEQ_AMBIENT_1` | Stronghold Void
3 | 20 | `SEQ_GUMBO` | Hunter battle
4 | 09 | `SEQ_GARLIC` | Cretaphid boss battle
5 | 15 | `SEQ_TELEPORT` | After boss
6 | 02 | `SEQ_MP2` | Multiplayer Celestial Archives
7 | 20 | `SEQ_GUMBO` | Hunter battle
8 | 11 | `SEQ_PARASITE_X` | Magma/Ice Spawn battle (alternate)
9 | 26 | `SEQ_INTRO_SPIRE` | Spire intro
10 | 20 | `SEQ_GUMBO` | Hunter battle
11 | 01 | `SEQ_MP1` | Multiplayer Alinos
12 | 01 | `SEQ_MP1` | Multiplayer Alinos
13 | 12 | `SEQ_RED` | Alinos
14 | 13 | `SEQ_BLUE` | Arcterra
15 | 02 | `SEQ_MP2` | Multiplayer Celestial Archives
16 | 03 | `SEQ_PARASITE` | Magma/Ice Spawn battle
17 | 18 | `SEQ_GREY` | Celestial Archives intro
18 | 40 | `SEQ_GUARDIAN` | Guardian battle
19 | 42 | `SEQ_GREEN` | VDO
20 | 45 | `SEQ_GOREA_1` | Gorea phase 1
21 | 45 | `SEQ_GOREA_1` | Gorea phase 1
22 | 45 | `SEQ_GOREA_1` | Gorea phase 1
23 | 45 | `SEQ_GOREA_1` | Gorea phase 1
24 | 45 | `SEQ_GOREA_1` | Gorea phase 1
25 | 45 | `SEQ_GOREA_1` | Gorea phase 1
26 | 45 | `SEQ_GOREA_1` | Gorea phase 1
27 | 45 | `SEQ_GOREA_1` | Gorea phase 1
28 | 46 | `SEQ_ENEMY_1` | Enemy battle 1
29 | 19 | `SEQ_SAFFRON` | Slench boss battle
30 | 25 | `SEQ_INTRO_KANDEN` | Kanden intro
31 | 43 | `SEQ_CHUTNEY` | Main menu
32 | 47 | `SEQ_GOREA_2` | Gorea phase 2
33 | 44 | `SEQ_DILL` | Multiplayer VDO
34 | 47 | `SEQ_GOREA_2` | Gorea phase 2
35 | 47 | `SEQ_GOREA_2` | Gorea phase 2
36 | 48 | `SEQ_PEPPER` | Multiplayer Arcterra
37 | 20 | `SEQ_GUMBO` | Hunter battle
38 | 48 | `SEQ_PEPPER` |  Multiplayer Arcterra
39 | 20 | `SEQ_GUMBO` | Hunter battle
40 | 02 | `SEQ_MP2` | Multiplayer Celestial Archives
41 | 20 | `SEQ_GUMBO` | Hunter battle
42 | 44 | `SEQ_DILL` | 	Multiplayer VDO
43 | 01 | `SEQ_MP1` | Multiplayer Alinos
44 | 13 | `SEQ_BLUE` | Arcterra
45 | 48 | `SEQ_PEPPER` | Multiplayer Arcterra
46 | 53 | `SEQ_ENEMY_2` | Enemy battle 2
47 | 44 | `SEQ_DILL` | Multiplayer VDO
48 | 54 | `SEQ_WHITE` | Arcterra intro
49 | 20 | `SEQ_GUMBO` | Hunter battle
50 | 42 | `SEQ_GREEN` | VDO
51 | 55 | `SEQ_ENERGY_TIMER` | Fuel Stack sequence
52 | 18 | `SEQ_GREY` | Celestial Archives intro
53 | 56 | `SEQ_BLACK` | Oubliette ambience
54 | 54 | `SEQ_WHITE` | Arcterra intro
55 | 52 | `SEQ_OREGANO` | Escape theme
56 | 52 | `SEQ_OREGANO` | Escape theme
57 | 55 | `SEQ_ENERGY_TIMER` | Fuel Stack sequence
58 | 18 | `SEQ_GREY` | Celestial Archives intro
59 | 57 | `SEQ_INDIGO` | Space ambience
60 | 12 | `SEQ_RED` | Alinos
61 | 18 | `SEQ_GREY` | Celestial Archives intro
62 | 12 | `SEQ_RED` | Alinos
63 | 54 | `SEQ_WHITE` | Arcterra intro
64 | 56 | `SEQ_BLACK` | Oubliette ambience
65 | 58 | `SEQ_CREDITS` | Credits theme
66 | 58 | `SEQ_CREDITS` | Credits theme
67 | 00 | `SEQ_BRINSTAR` | Bubbling ambiance
68 | 43 | `SEQ_CHUTNEY` | Main menu

## Room Music

Address `0x020FB328` holds a pointer to a count and an array of 71 structs describing room music. The music values are indices into the global music struct array, which can provide different values concerning the music "layers" given the same room ID. This data is loaded from `data/sound/ASSIGNMUSIC.DAT`.

In 1P mode, the first track is used initially, and the second track is used once the area's boss has been defeated. TODO: What determines the tracks used in multiplayer mode?

* Bounty/Capture modes switch to track 2 when the flag is picked up by an opponent, and switch back to track 1 when it is dropped.

| ID | Name | Description | Track 1 | Track 2 | Track 3 |
:- | :- | :- | :- | :- | :-
27 | UNIT1_LAND | Alinos Gateway | `SEQ_RED` (13) | `SEQ_RED` (13) | N/A
28 | UNIT1_C0 | Echo Hall | `SEQ_RED` (13) | `SEQ_RED` (13) | N/A
29 | UNIT1_RM1 | High Ground | `SEQ_RED` (13) | `SEQ_RED` (13) | N/A
30 | UNIT1_C4 | Magma Drop | `SEQ_BRINSTAR` (67) | `SEQ_BRINSTAR` (67) | N/A
31 | UNIT1_RM6 | Elder Passage | `SEQ_RED` (13) | `SEQ_RED` (13) | N/A
33 | UNIT1_RM4 | Combat Hall | `SEQ_RED` (13) | `SEQ_RED` (13) | N/A
36 | UNIT1_C1 | Alimbic Gardens | `SEQ_RED` (60) | `SEQ_RED` (13) | N/A
37 | UNIT1_C2 | Thermal Vast | `SEQ_RED` (60) | `SEQ_RED` (13) | N/A
38 | UNIT1_C5 | Piston Cave | `SEQ_RED` (60) | `SEQ_RED` (13) | N/A
39 | UNIT1_RM2 | Alinos Perch | `SEQ_RED` (60) | `SEQ_RED` (13) | N/A
40 | UNIT1_RM3 | Council Chamber | `SEQ_RED` (60) | `SEQ_RED` (13) | N/A
41 | UNIT1_RM5 | Processor Core | `SEQ_RED` (60) | `SEQ_RED` (13) | N/A
42 | UNIT1_C3 | Crash Site | `SEQ_RED` (60) | `SEQ_RED` (13) | N/A
45 | UNIT2_LAND | Celestial Gateway | `SEQ_GREY` (17) | `SEQ_GREY` (17) | N/A
46 | UNIT2_C0 | Helm Room | `SEQ_GREY` (17) | `SEQ_GREY` (17) | N/A
47 | UNIT2_C1 | Meditation Room | `SEQ_GREY` (17) | `SEQ_GREY` (17) | N/A
48 | UNIT2_RM1 | Data Shrine 01 | `SEQ_GREY` (17) | `SEQ_GREY` (17) | N/A
49 | UNIT2_C2 | Fan Room Alpha | `SEQ_YELLOW` (1) | `SEQ_GREY` (17) | N/A
53 | UNIT2_C4 | Synergy Core | `SEQ_YELLOW` (1) | `SEQ_GREY` (17) | N/A
56 | UNIT2_C6 | Tetra Vista | `SEQ_INDIGO` (59) | `SEQ_YELLOW` (1) | N/A
57 | UNIT2_C7 | New Arrival Registration | `SEQ_INDIGO` (59) | `SEQ_YELLOW` (1) | N/A
58 | UNIT2_RM4 | Transfer Lock | `SEQ_GREY` (58) | `SEQ_YELLOW` (1) | N/A
59 | UNIT2_RM5 | Incubation Vault 01 | `SEQ_GREY` (58) | `SEQ_YELLOW` (1) | N/A
60 | UNIT2_RM6 | Incubation Vault 02 | `SEQ_GREY` (58) | `SEQ_YELLOW` (1) | N/A
61 | UNIT2_RM7 | Incubation Vault 03 | `SEQ_GREY` (58) | `SEQ_YELLOW` (1) | N/A
62 | UNIT2_RM8 | Docking Bay | `SEQ_INDIGO` (59) | `SEQ_YELLOW` (1) | N/A
65 | UNIT3_LAND | VDO Gateway | `SEQ_GREEN` (19) | `SEQ_GREEN` (19) | N/A
66 | UNIT3_C0 | Bioweaponry Lab | `SEQ_GREEN` (19) | `SEQ_GREEN` (19) | N/A
67 | UNIT3_C2 | Cortex CPU | `SEQ_GREEN` (19) | `SEQ_GREEN` (19) | N/A
68 | UNIT3_RM1 | Weapons Complex | `SEQ_GREEN` (19) | `SEQ_GREEN` (19) | N/A
69 | UNIT3_RM4 | Compression Chamber | `SEQ_GREEN` (19) | `SEQ_GREEN` (19) | N/A
72 | UNIT3_C1 | Ascension | `SEQ_BLACK` (53) | `SEQ_GREEN` (19) | N/A
74 | UNIT3_RM3 | Stasis Bunker | `SEQ_BLACK` (53) | `SEQ_GREEN` (19) | N/A
77 | UNIT4_LAND | Arcterra Gateway | `SEQ_WHITE` (48) | `SEQ_WHITE` (48) | N/A
78 | UNIT4_RM1 | Ice Hive | `SEQ_BLUE` (14) | `SEQ_WHITE` (48) | N/A
79 | UNIT4_RM3 | Sic Transit | `SEQ_WHITE` (48) | `SEQ_WHITE` (48) | N/A
80 | UNIT4_C0 | Frost Labyrinth | `SEQ_WHITE` (48) | `SEQ_WHITE` (48) | N/A
83 | UNIT4_C1 | Drip Moat | `SEQ_BLUE` (14) | `SEQ_BLUE` (14) | N/A
84 | UNIT4_RM2 | Subterranean | `SEQ_WHITE` (54) | `SEQ_BLUE` (14) | N/A
85 | UNIT4_RM4 | Sanctorus | `SEQ_BLUE` (14) | `SEQ_BLUE` (14) | N/A
86 | UNIT4_RM5 | Fault Line | `SEQ_BLUE` (14) | `SEQ_BLUE` (14) | N/A
89 | Gorea_Land | Oubliette entrance | `SEQ_AMBIENT_1` (2) | N/A | N/A
91 | Gorea_b1 | Gorea first phase | `SEQ_GOREA_1` (20) | N/A | N/A
92 | Gorea_b2 | Gorea second phase | `SEQ_GOREA_2` (34) | N/A | N/A
93 | MP1 SANCTORUS | Data Shrine | `SEQ_MP2` (15) | `SEQ_MP2` (40) | `SEQ_MP2` (6)
94 | MP2 HARVESTER | Harvester | `SEQ_PEPPER` (36) | `SEQ_PEPPER` (38) | `SEQ_PEPPER` (45)
95 | MP3 PROVING GROUND | Combat Hall | `SEQ_MP1` (12) | `SEQ_MP1` (11) | `SEQ_MP1` (43)
96 | MP4 HIGHGROUND<br>- EXPANDED | Elder Passage | `SEQ_MP1` (12) | `SEQ_MP1` (11) | `SEQ_MP1` (43)
97 | MP4 HIGHGROUND | High Ground | `SEQ_MP1` (12) | `SEQ_MP1` (11) | `SEQ_MP1` (43)
98 | MP5 FUEL SLUICE | Compression Chamber | `SEQ_DILL` (33) | `SEQ_DILL` (42) | `SEQ_DILL` (47)
99 | MP6 HEADSHOT | Head Shot | `SEQ_DILL` (33) | `SEQ_DILL` (42) | `SEQ_DILL` (47)
100 | MP7 PROCESSOR CORE | Processor Core | `SEQ_MP1` (12) | `SEQ_MP1` (11) | `SEQ_MP1` (43)
101 | MP8 FIRE CONTROL | Weapons Complex | `SEQ_DILL` (33) | `SEQ_DILL` (42) | `SEQ_DILL` (47)
102 | MP9 CRYOCHASM | Ice Hive | `SEQ_PEPPER` (36) | `SEQ_PEPPER` (38) | `SEQ_PEPPER` (45)
103 | MP10 OVERLOAD | Incubation Vault | `SEQ_MP2` (15) | `SEQ_MP2` (40) | `SEQ_MP2` (6)
104 | MP11 BREAKTHROUGH | Sanctorus | `SEQ_PEPPER` (36) | `SEQ_PEPPER` (38) | `SEQ_PEPPER` (45)
105 | MP12 SIC TRANSIT | Sic Transit | `SEQ_PEPPER` (36) | `SEQ_PEPPER` (38) | `SEQ_PEPPER` (45)
106 | MP13 ACCELERATOR | Fuel Stack | `SEQ_DILL` (33) | `SEQ_DILL` (42) | `SEQ_DILL` (47)
107 | MP14 OUTER REACH | Outer Reach | `SEQ_DILL` (33) | `SEQ_DILL` (42) | `SEQ_DILL` (47)
108 | CTF1 FAULT LINE<br>- EXPANDED | Fault Line | `SEQ_PEPPER` (36) | `SEQ_PEPPER` (38) | `SEQ_PEPPER` (45)
109 | CTF1_FAULT LINE | Subterranean | `SEQ_PEPPER` (36) | `SEQ_PEPPER` (38) | `SEQ_PEPPER` (45)
110 | AD1 TRANSFER LOCK BT | Transfer Lock (Expanded) | `SEQ_MP2` (15) | `SEQ_MP2` (40) | `SEQ_MP2` (6)
111 | AD1 TRANSFER LOCK DM | TTransfer Lock | `SEQ_MP2` (15) | `SEQ_MP2` (40) | `SEQ_MP2` (6)
112 | AD2 MAGMA VENTS | Council Chamber | `SEQ_MP1` (12) | `SEQ_MP1` (11) | `SEQ_MP1` (43)
113 | AD2 ALINOS PERCH | Alinos Perch | `SEQ_MP1` (12) | `SEQ_MP1` (11) | `SEQ_MP1` (43)
114 | UNIT1 ALINOS LANDFALL | Alinos Gateway | `SEQ_MP1` (12) | `SEQ_MP1` (11) | `SEQ_MP1` (43)
115 | UNIT2 LANDING BAY | Celestial Gateway | `SEQ_MP2` (15) | `SEQ_MP2` (40) | `SEQ_MP2` (6)
116 | UNIT 3 VESPER STARPORT | VDO Gateway | `SEQ_DILL` (33) | `SEQ_DILL` (42) | `SEQ_DILL` (47)
117 | UNIT 4 ARCTERRA BASE | Arcterra Gateway | `SEQ_PEPPER` (36) | `SEQ_PEPPER` (38) | `SEQ_PEPPER` (45)
118 | Gorea Prison | Oubliette | `SEQ_GOREA_2` (34) | `SEQ_GOREA_2` (34) | `SEQ_GOREA_2` (35)
119 | E3 FIRST HUNT | Stasis Bunker | `SEQ_MP2` (15) | `SEQ_MP2` (40) | `SEQ_MP2` (6)
