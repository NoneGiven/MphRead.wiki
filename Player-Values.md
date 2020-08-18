Memory locations are for the EUR title (AMHP) and apply to player 1 (or single-player mode). Players 1-4 are contiguous in memory, so the size of the player struct (0xF30) can be used as an offset to access them.

## Player

| Offset | RAM Location | Size | Type | Description |
:- | :- | :- | :- | :-
0x0 | 0x020DB034 | 2 | ushort | Entity type
0x1C | 0x020DB050 | 4 | fx32 | X position
0x20 | 0x020DB054 | 4 | fx32 | Y position
0x24 | 0x020DB058 | 4 | fx32 | Z position
0x28 | 0x020DB050 | 4 | fx32 | Previous X position
0x2C | 0x020DB054 | 4 | fx32 | Previous Y position
0x30 | 0x020DB058 | 4 | fx32 | Previous Z position
0x34 | 0x020DB068 | 4 | fx32 | X speed
0x38 | 0x020DB06C | 4 | fx32 | Y speed
0x3C | 0x020DB070 | 4 | fx32 | Z speed
0xDA | 0x020DB10E | 2 | ushort | Health
0xDC | 0x020DB110 | 2 | ushort | Health max
0x148 | 0x020DB17C | 1 | byte | Boost Ball charge level
0x14A | 0x020DB17E | 1 | byte | Boost Ball cooldown timer
0x14C | 0x020DB180 | 2 | ushort | UA
0x14E | 0x020DB182 | 2 | ushort | Missile ammo
0x150 | 0x020DB184 | 2 | ushort | UA max
0x152 | 0x020DB186 | 2 | ushort | Missile max
0x158 | 0x020DB18C | 1 | byte | Weapon in slot 0
0x159 | 0x020DB18D | 1 | byte | Weapon in slot 1
0x15A | 0x020DB18E | 1 | byte | Weapon in slot 2
0x15B | 0x020DB18F | 1 | byte | Gun animation
0x15C | 0x020DB190 | 72 | struct | Gun model
0x2C0 | 0x020DB2F4 | 72 | struct | Hunter model
0x308 | 0x020DB33C | 72 | struct | Gun smoke model
0x400 | 0x020DB434 | 1 | byte | Hunter ID
0x434 | 0x020DB468 | 1 | byte | Frames since last shot
0x43C | 0x020DB470 | 2 | ushort | Shock Coil timer
0x440 | 0x020DB474 | 4 | uint | Last Shock Coil target
0x4B0 | 0x020DB4E4 | 2 | ushort | Double Damage timer
0x4B2 | 0x020DB4E6 | 2 | ushort | Cloak timer
0x4B4 | 0x020DB4E8 | 2 | ushort | Deathalt timer
0x4C4 | 0x020DB4F8 | 4 | uint | Some flags
0x4C8 | 0x020DB4FC | 4 | uint | More flags
0x4CE | 0x020DB502 | 1 | byte | Weapon equipped
0x4CF | 0x020DB503 | 1 | byte | Weapon selection
0x4D2 | 0x020DB506 | 1 | byte | Available weapons bit field
0x4D3 | 0x020DB507 | 1 | byte | Omega Cannon available
0x4D5 | 0x020DB509 | 1 | byte | Same as 0x4D3?
0x4D4 | 0x020DB508 | 1 | byte | Available charges bit field
0x4F4 | 0x020DB528 | 48 | mtx43 | Some matrix
0x53C | 0x020DB570 | 1 | byte | Bomb refill timer
0x53D | 0x020DB571 | 1 | byte | Bomb count
0x694 | 0x020DB6C8 | 31 | struct | Light info
0x6C0 | 0x020DB6F4 | 4 | uint | Last jump pad pointer
0x708 | 0x020DB73C | 1 | byte | Various alt form values?
0x84D | 0x020DB881 | 1 | byte | Last kill
0x860 | 0x020DB894 | 2 | ushort | Weapon charge level

Various alt form values:

* Lockjaw active bomb count
* Some Dialanche attack timer
* Something movement-related for Stinglarva

The Lockjaw bomb cooldown (and the long delay after using too many bombs) are handled by some timer other than `0x53C`.

## Weapons

| ID | Weapon |
:- | :-
0 | Power Beam
1 | Volt Driver
2 | Missile
3 | Battlehammer
4 | Imperialist
5 | Judicator
6 | Magmaul
7 | Shock Coil
8 | Omega Cannon

Field `0x4CE` holds the ID of the currently equipped weapon. Field `0x4CF` holds the ID of the weapon which will be equipped when the weapon selection menu is closed, provided it is an available weapon. In practice, this is the same as the currently equipped weapon ID, until a weapon is highlighted in the weapon selection menu.

If a bit is set in field `0x4D2`, the corresponding weapon 0-7 is available to equip. If a bit is set in field `0x4D4`, the corresponding weapon 0-7 can be charged (if it is a weapon with a charge shot). In practice, these two bit fields always have the same value, and the default value is `00000101`. If bit 0 of field `0x4D3` is set, the Omega Cannon is available to equip.

## Ammo

The actual missile ammo values at `0x14E` and `0x152` are 10 times the displayed amount, and the actual UA values at `0x14C` and `0x150` are 5 times the displayed amount. The costs for firing and ammo restored from pickups are also scaled as such.

## Weapon Info

- Size: 0xF0 (240)

| Offset | Size | Type | Name | Description |
:- | :- | :- | :- | :-
0x0 | 1 | byte | Id1 | 
0x1 | 1 | byte | Id2 | 
0x2 | 2 | ushort Field2 | 
0x4 | 2 | ushort | Field4 | 
0x6 | 2 | ushort | Field6 | 
0x8 | 1 | byte | Priority | 
0x9 | 1 | byte | Field9 | 
0xA | 1 | byte | FieldA | 
0xB | 1 | byte | FieldB | 
0xC | 2 | ushort | FieldC | 
0xE | 2 | ushort | FieldE | 
0x10 | 2 | ushort | Field10 | 
0x12 | 2 | ushort | Field12 | 
0x14 | 2 | ushort | Field14 | 
0x16 | 1 | byte | AmmoType | 
0x17 | 1 | byte | Field17 | 
0x18 | 1 | byte | Field18 | 
0x19 | 1 | byte | Field19 | 
0x1A | 1 | byte | Field1A | 
0x1B | 1 | byte | Field1B | 
0x1C | 2 | ushort | Field1C | 
0x1E | 2 | ushort | Field1E | 
0x20 | 2 | ushort | Field20 | 
0x22 | 2 | ushort | FullCharge | 
0x24 | 2 | ushort | Field24 | 
0x26 | 2 | ushort | AmmoCost | 
0x28 | 2 | ushort | SomeAmmo1 | 
0x2A | 2 | ushort | SomeAmmo2 | 
0x2C | 2 | ushort | Field2C | 
0x2E | 2 | ushort | Field2E | 
0x30 | 2 | ushort | Field30 | 
0x32 | 2 | ushort | Field32 | 
0x34 | 2 | ushort | Field34 | 
0x36 | 2 | ushort | Field36 | 
0x38 | 2 | ushort | Field38 | 
0x3A | 2 | ushort | Field3A | 
0x3C | 2 | ushort | Field3C | 
0x3E | 2 | ushort | Field3E | 
0x40 | 2 | ushort | Field40 | 
0x42 | 2 | ushort | Field42 | 
0x44 | 2 | ushort | Field44 | 
0x46 | 2 | ushort | Field46 | 
0x48 | 2 | ushort | Field48 | 
0x4A | 2 | ushort | Field4A | 
0x4C | 2 | ushort | Field4C | 
0x4E | 2 | ushort | Field4E | 
0x50 | 2 | ushort | Field50 | 
0x52 | 2 | ushort | Field52 | 
0x54 | 2 | ushort | Field54 | 
0x56 | 2 | ushort | Field56 | 
0x58 | 2 | ushort | Field58 | 
0x5A | 2 | ushort | Field5A | 
0x5C | 2 | ushort | Field5C | 
0x5E | 2 | ushort | Field5E | 
0x60 | 2 | ushort | Field60 | 
0x60 | 2 | ushort | Field62 | 
0x64 | 2 | ushort | Field64 | 
0x66 | 2 | ushort | Field66 | 
0x68 | 2 | ushort | Field68 | 
0x6A | 2 | ushort | Field6A | 
0x6C | 2 | ushort | Field6C | 
0x6E | 2 | ushort | Field6E | 
0x70 | 2 | ushort | Field70 | 
0x72 | 2 | ushort | Field72 | 
0x74 | 2 | ushort | Field74 | 
0x76 | 2 | ushort | Field76 | 
0x78 | 2 | ushort | Field78 | 
0x7A | 2 | ushort | Field7A | 
0x7C | 2 | ushort | Field7C | 
0x7E | 2 | ushort | Field7E | 
0x80 | 2 | ushort | Field80 | 
0x80 | 2 | ushort | Field82 | 
0x84 | 2 | ushort | Field84 | 
0x86 | 2 | ushort | Field86 | 
0x88 | 2 | ushort | Field88 | 
0x8A | 2 | ushort | Field8A | 
0x8C | 2 | ushort | Field8C | 
0x8E | 2 | ushort | Field8E | 
0x90 | 2 | ushort | Field90 | 
0x92 | 2 | ushort | Field92 | 
0x94 | 2 | ushort | Field94 | 
0x96 | 2 | ushort | Field96 | 
0x98 | 2 | ushort | Field98 | 
0x9A | 2 | ushort | Field9A | 
0x9C | 2 | ushort | Field9C | 
0x9E | 2 | ushort | Field9E | 
0xA0 | 2 | ushort | FieldA0 | 
0xA2 | 2 | ushort | FieldA2 | 
0xA4 | 2 | ushort | FieldA4 | 
0xA6 | 2 | ushort | FieldA6 | 
0xA8 | 2 | ushort | FieldA8 | 
0xAA | 2 | ushort | FieldAA | 
0xAC | 2 | ushort | FieldAC | 
0xAE | 2 | ushort | FieldAE | 
0xB0 | 2 | ushort | FieldB0 | 
0xB2 | 2 | ushort | FieldB2 | 
0xB4 | 2 | ushort | FieldB4 | 
0xB6 | 2 | ushort | FieldB6 | 
0xB8 | 2 | ushort | FieldB8 | 
0xBA | 2 | ushort | FieldBA | 
0xBC | 2 | ushort | FieldBC | 
0xBE | 2 | ushort | FieldBE | 
0xC0 | 2 | ushort | FieldC0 | 
0xC2 | 2 | ushort | FieldC2 | 
0xC4 | 2 | ushort | FieldC4 | 
0xC6 | 2 | ushort | FieldC6 | 
0xC8 | 2 | ushort | FieldC8 | 
0xCA | 2 | ushort | FieldCA | 
0xCC | 2 | ushort | FieldCC | 
0xCE | 2 | ushort | FieldCE | 
0xD0 | 2 | ushort | FieldD0 | 
0xD2 | 2 | ushort | FieldD2 | 
0xD4 | 2 | ushort | FieldD4 | 
0xD6 | 2 | ushort | FieldD6 | 
0xD8 | 2 | ushort | FieldD8 | 
0xDA | 2 | ushort | FieldDA | 
0xDC | 2 | ushort | FieldDC | 
0xDE | 2 | ushort | FieldDE | 
0xE0 | 2 | ushort | FieldE0 | 
0xE2 | 2 | ushort | FieldE2 | 
0xE4 | 2 | ushort | FieldE4 | 
0xE6 | 2 | ushort | FieldE6 | 
0xE8 | 2 | ushort | FieldE8 | 
0xEA | 2 | ushort | FieldEA | 
0xEC | 2 | ushort | FieldEC | 
0xEE | 2 | ushort | FieldEE | 

## Hunters

| ID | Weapon |
:- | :-
0 | Samus
1 | Kanden
2 | Trace
3 | Sylux
4 | Noxus
5 | Spire
6 | Weavel
7 | Guardian

## Flags

`some_flags`:

| Bit | Mask | Flag | Description |
:- | :- | :- | :-
0 | 0x1 | | 
1 | 0x2 | | 
2 | 0x4 | | 
3 | 0x8 | | 
4 | 0x10 | Surface collision | Includes platforms, standing on surface doesn't count
5 | 0x20 | | 
6 | 0x40 | | 
7 | 0x80 | Platform collision | Standing on platform does count
8 | 0x100 | Used jump | 
9 | 0x200 | Alt form | 
10 | 0x400 | Draw alt form | 
11 | 0x800 | | Set for one frame upon morphing?
12 | 0x1000 | | Set while unmorphing?
13 | 0x2000 | | Set while strafing in biped?
14 | 0x4000 | | 
15 | 0x8000 | | 
16 | 0x10000 | | Set while shooting?
17 | 0x20000 | | 
18 | 0x40000 | | 
19 | 0x80000 | | Set while gun model is open?
20 | 0x100000 | | 
21 | 0x200000 | | 
22 | 0x400000 | | Set while moving in biped?
23 | 0x800000 | | Set while moving in biped?
24 | 0x1000000 | Block aim input | Set for 6 frames after touching a button
25 | 0x2000000 | Weapon menu open | 
26 | 0x4000000 |  | 
27 | 0x8000000 |  | Almost always set?
28 | 0x10000000 |  | 
29 | 0x20000000 |  | Set during camera sequences?
30 | 0x40000000 |  | 
31 | 0x80000000 | Draw gun smoke | 

`more_flags`:

| Bit | Mask | Flag | Description |
:- | :- | :- | :-
0 | 0x1 | Weapon fully charged | Set at full charge, cleared when beginning new charge
1 | 0x2 | Hide player model | Set while respawning, game over, etc.
2 | 0x4 | Weapon firing | 
3 | 0x8 | Alt form attack hitbox | Applies to Dialanche, Triskelion, Vhoscythe, and Halfturret
4 | 0x10 |  | 
5 | 0x20 | Halfturret turret | Set while turret is active
6 | 0x40 |  | 
7 | 0x80 |  | 
8 | 0x100 |  | 
9 | 0x200 |  | 
10 | 0x400 |  | Set while in alt form?
11 | 0x800 |  | 
12 | 0x1000 |  | Set while biped form is hidden?
13 | 0x2000 |  | 
14 | 0x4000 |  | 
15 | 0x8000 |  | 
16 | 0x10000 |  | Set when spawning, cleared when firing a shot?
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

## Gun Animations

| ID | Description |
:- | :-
0 | Fully charged beam
1 | Shooting charged beam
2 | Charging beam
3 | Idle
4 | 
5 | Fully charged Missile
6 | Charging Missile
7 | Missiles closing
8 | Missiles opening
9 | 
10 | Shooting Missile
11 | Put away/raise up
12 | Shooting uncharged beam
