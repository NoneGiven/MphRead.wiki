## Music Info Structs

Address `0x020FB32C` holds a pointer to a count an array of 69 structs containing music info.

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
46 | 53 | `SEQ_ENEMY_2` | Empty?
47 | 44 | `SEQ_DILL` | Multiplayer VDO
48 | 54 | `SEQ_WHITE` | Arcterra intro
49 | 20 | `SEQ_GUMBO` | Hunter battle
50 | 42 | `SEQ_GREEN` | VDO
51 | 55 | `SEQ_ENERGY_TIMER` | Empty?
52 | 18 | `SEQ_GREY` | Celestial Archives intro
53 | 56 | `SEQ_BLACK` | Oubliette ambience
54 | 54 | `SEQ_WHITE` | Arcterra intro
55 | 52 | `SEQ_OREGANO` | Escape theme
56 | 52 | `SEQ_OREGANO` | Escape theme
57 | 55 | `SEQ_ENERGY_TIMER` | Empty?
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

Address `0x020FB328` holds a pointer to a count and an array of 71 structs describing room music. The music values are indices into the global music struct array.

| Room ID | Name | Description | Music 1 | Music 2 | Music 3 |
:- | :- | :- | :- | :- | :-
27 | UNIT1_LAND | Alinos Gateway | 13 | 13 | 0
28 | UNIT1_C0 | Echo Hall | 13 | 13 | 0
29 | UNIT1_RM1 | High Ground | 13 | 13 | 0
30 | UNIT1_C4 | Magma Drop | 67 | 67 | 0
31 | UNIT1_RM6 | Elder Passage | 13 | 13 | 0
33 | UNIT1_RM4 | Combat Hall | 13 | 13 | 0
36 | UNIT1_C1 | Alimbic Gardens | 60 | 13 | 0
37 | UNIT1_C2 | Thermal Vast | 60 | 13 | 0
38 | UNIT1_C5 | Piston Cave | 60 | 13 | 0
39 | UNIT1_RM2 | Alinos Perch | 60 | 13 | 0
40 | UNIT1_RM3 | Council Chamber | 60 | 13 | 0
41 | UNIT1_RM5 | Processor Core | 60 | 13 | 0
42 | UNIT1_C3 | Crash Site | 60 | 13 | 0
45 | UNIT2_LAND | Celestial Gateway | 17 | 17 | 0
46 | UNIT2_C0 | Helm Room | 17 | 17 | 0
47 | UNIT2_C1 | Meditation Room | 17 | 17 | 0
48 | UNIT2_RM1 | Data Shrine 01 | 17 | 17 | 0
49 | UNIT2_C2 | Fan Room Alpha | 1 | 17 | 0
53 | UNIT2_C4 | Synergy Core | 1 | 17 | 0
56 | UNIT2_C6 | Tetra Vista | 59 | 1 | 0
57 | UNIT2_C7 | New Arrival Registration | 59 | 1 | 0
58 | UNIT2_RM4 | Transfer Lock | 58 | 1 | 0
59 | UNIT2_RM5 | Incubation Vault 01 | 58 | 1 | 0
60 | UNIT2_RM6 | Incubation Vault 02 | 58 | 1 | 0
61 | UNIT2_RM7 | Incubation Vault 03 | 58 | 1 | 0
62 | UNIT2_RM8 | Docking Bay | 59 | 1 | 0
65 | UNIT3_LAND | VDO Gateway | 19 | 19 | 0
66 | UNIT3_C0 | Bioweaponry Lab | 19 | 19 | 0
67 | UNIT3_C2 | Cortex CPU | 19 | 19 | 0
68 | UNIT3_RM1 | Weapons Complex | 19 | 19 | 0
69 | UNIT3_RM4 | Compression Chamber | 19 | 19 | 0
72 | UNIT3_C1 | Ascension | 53 | 19 | 0
74 | UNIT3_RM3 | Stasis Bunker | 53 | 19 | 0
77 | UNIT4_LAND | Arcterra Gateway | 48 | 48 | 0
78 | UNIT4_RM1 | Ice Hive | 14 | 48 | 0
79 | UNIT4_RM3 | Sic Transit | 48 | 48 | 0
80 | UNIT4_C0 | Frost Labyrinth | 48 | 48 | 0
83 | UNIT4_C1 | Drip Moat | 14 | 14 | 0
84 | UNIT4_RM2 | Subterranean | 54 | 14 | 0
85 | UNIT4_RM4 | Sanctorus | 14 | 14 | 0
86 | UNIT4_RM5 | Fault Line | 14 | 14 | 0
89 | Gorea_Land | Oubliette entrance | 2 | 0 | 0
91 | Gorea_b1 | Gorea first phase | 20 | 0 | 0
92 | Gorea_b2 | Gorea second phase | 34 | 0 | 0
93 | MP1 SANCTORUS | Data Shrine | 15 | 40 | 6
94 | MP2 HARVESTER | Harvester | 36 | 38 | 45
95 | MP3 PROVING GROUND | Combat Hall | 12 | 11 | 43
96 | MP4 HIGHGROUND - EXPANDED | Elder Passage | 12 | 11 | 43
97 | MP4 HIGHGROUND | High Ground | 12 | 11 | 43
98 | MP5 FUEL SLUICE | Compression Chamber | 33 | 42 | 47
99 | MP6 HEADSHOT | Head Shot | 33 | 42 | 47
100 | MP7 PROCESSOR CORE | Processor Core | 12 | 11 | 43
101 | MP8 FIRE CONTROL | Weapons Complex | 33 | 42 | 47
102 | MP9 CRYOCHASM | Ice Hive | 36 | 38 | 45
103 | MP10 OVERLOAD | Incubation Vault | 15 | 40 | 6
104 | MP11 BREAKTHROUGH | Sanctorus | 36 | 38 | 45
105 | MP12 SIC TRANSIT | Sic Transit | 36 | 38 | 45
106 | MP13 ACCELERATOR | Fuel Stack | 33 | 42 | 47
107 | MP14 OUTER REACH | Outer Reach | 33 | 42 | 47
108 | CTF1 FAULT LINE - EXPANDED | Fault Line | 36 | 38 | 45
109 | CTF1_FAULT LINE | Subterranean | 36 | 38 | 45
110 | AD1 TRANSFER LOCK BT | Transfer Lock (Expanded) | 15 | 40 | 6
111 | AD1 TRANSFER LOCK DM | TTransfer Lock | 15 | 40 | 6
112 | AD2 MAGMA VENTS | Council Chamber | 12 | 11 | 43
113 | AD2 ALINOS PERCH | Alinos Perch | 12 | 11 | 43
114 | UNIT1 ALINOS LANDFALL | Alinos Gateway | 12 | 11 | 43
115 | UNIT2 LANDING BAY | Celestial Gateway | 15 | 40 | 6
116 | UNIT 3 VESPER STARPORT | VDO Gateway | 33 | 42 | 47
117 | UNIT 4 ARCTERRA BASE | Arcterra Gateway | 36 | 38 | 45
118 | Gorea Prison | Oubliette | 34 | 34 | 35
119 | E3 FIRST HUNT | Stasis Bunker | 15 | 40 | 6
