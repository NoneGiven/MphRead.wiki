There are 9 arrays of 10 shorts located at `0x0212087A`.

|  | Power Beam | Volt Driver | Missile | Battlehammer | Imperialist | Judicator | Magmaul | Shock Coil | Omega Cannon | 
:- | :- | :- | :- | :- | :- | :- | :- | :- | :-
00 | BEAM_CHARGE1 | LOB_GUN_CHARGE1 | MISSILE_CHARGE1 | SHOTGUN_CHARGE1 | LOB_GUN_CHARGE1 | SHOTGUN_CHARGE1 | MORTAR_CHARGE1 | MORTAR_CHARGE1 | N/A
01 | BEAM | LOB_GUN | MISSILE | JACKHAMMER2 | SNIPER | SHOTGUN | MORTAR | * | *
02 | N/A | N/A | N/A | N/A | N/A | * | * | N/A | N/A
03 | BEAM_CHARGE2 | LOB_GUN_CHARGE2 | MISSILE_CHARGE2 | GOREA_ATTACK1 | SNIPER | SHOTGUN_CHARGE2 | MORTAR_CHARGE2 | * | *
04 | BEAM_HIT | LOB_GUN_HIT | MISSILE_HIT | JACKHAMMER_HIT | SNIPER_HIT | SHOTGUN_HIT | MORTAR_HIT | N/A | N/A
05 | BEAM_HIT | LOB_GUN_HIT2 | MISSILE_HIT | JACKHAMMER_HIT | SNIPER_HIT | SHOTGUN_HIT | MORTAR_CHARGE_HIT | N/A | N/A
06 | N/A | LOB_GUN_DRY | MISSILE_DRY | N/A | N/A | N/A | N/A | N/A | N/A
07 | BEAM_SWITCH | BEAM_SWITCH | N/A | BEAM_SWITCH | BEAM_SWITCH | BEAM_SWITCH | BEAM_SWITCH | BEAM_SWITCH | N/A
08 | N/A | N/A | MISSILE_CHARGE3 | N/A | N/A | N/A | MORTAR_LOOP | N/A | N/A
09 | BEAM_CHARGE2 | LOB_GUN_CHARGE2_KANDEN | MISSILE_CHARGE2 | JACKHAMMER | SNIPER | SHOTGUN_CHARGE2_NOX | MORTAR_CHARGE2_SPIRE | * | N/A

\* TODO: More masking stuff with 0x4000 and 0x8000

|  | Power Beam | Volt Driver | Missile | Battlehammer | Imperialist | Judicator | Magmaul | Shock Coil | Omega Cannon | 
:- | :- | :- | :- | :- | :- | :- | :- | :- | :-
00 | 137 | 151 | 154 | 180 | 151 | 180 | 169 | 169 | -1
01 | 135 | 146 | 140 | 159 | 162 | 184 | 168 | 32815 | 16473
02 | -1 | -1 | -1 | -1 | -1 | 32812 | 32811 | -1 | -1
03 | 138 | 152 | 155 | 311 | 162 | 182 | 170 | 32815 | 16473
04 | 136 | 147 | 141 | 160 | 164 | 185 | 173 | -1 | -1
05 | 136 | 148 | 141 | 160 | 164 | 185 | 172 | -1 | -1
06 | -1 | 219 | 218 | -1 | -1 | -1 | -1 | -1 | -1
07 | 139 | 139 | -1 | 139 | 139 | 139 | 139 | 139 | -1
08 | -1 | -1 | 156 | -1 | -1 | -1 | 220 | -1 | -1
09 | 138 | 153 | 155 | 158 | 162 | 183 | 171 | 32815 | -1