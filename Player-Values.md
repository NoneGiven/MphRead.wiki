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
3 | Default
4 | 
5 | Fully charged Missile
6 | Charging Missile
7 | Missiles closing
8 | Missiles opening
9 | 
10 | Shooting Missile
11 | Put away/raise up
12 | Shooting uncharged beam
