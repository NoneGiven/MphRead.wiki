Effects are the way MPH draws particle systems, bullet decals, some beam graphics, and various other things. Effect data is found in `*_PS.bin` files in the `effects` directory as well as in the `effects` archive. Related model files are found in the `effectsBase` archive and the `models` folder. See [[Effect IDs]] for more information.

## PS File Format

The `PS` files each contain one effect definition, where an effect is defined as a collection of effect elements, with function metadata and parameter lists.

### Header

* Size: 0x24 (28)

| Offset | Size | Type | Name | Description |
:- | :- | :- | :- | :-
0x00 | 4 | uint | Unused | Always has a value of `0xCCCCCCCC`
0x04 | 4 | uint | Function Count | Number of function metadata blocks
0x08 | 4 | uint | Function Offset | Offset to function metadata offset list
0x0C | 4 | uint | Unused Count | Also a number of functions, but not used
0x10 | 4 | uint | Unused Offset | Also an offset to functions, but not used
0x14 | 4 | uint | Element Count | Number of effect elements
0x18 | 4 | uint | Element Offset | Offset to effect element offset list

The unused function count and offsets are processed by the game when loading the file, but they are never used for anything after that.

### Functions

The function offset at `0x08` of the header points to a list of offsets with length equal to the function count at `0x04`. Each of these offsets points to a function metadata block, but not strictly to the start of the data. The blocks have the following format:

```
param 0 value
param 1 value
param 2 value
...
param n value
func ID
param offset
```

The offsets in the aforementioned list point to the func ID. All fields are 4 byte `uint`.

To locate the parameters, add 4 to the func ID offset to reach the location of the param offset value. If this value is 0, the function has no parameter list. If the value is non-zero, it is an offset to the param 0 value. To determine the number of parameters, subtract the param offset from the func ID offset and divide by 4.

Example from `blastCapHit_PS.bin`:

```
 0x04: 0D 00 00 00 (13 functions)
 0x08: 24 02 00 00 (offsets at 0x224)

 0xA8: 00 00 00 00 (param 0 = 0)
 0xAC: 00 40 00 00 (param 1 = 0x4000)
 0xB0: 00 00 00 00 (param 2 = 0)
 0xB4: 28 00 00 00 (func ID 40)
 0xB8: A8 00 00 00 (param offset 0xA8)

0x224: B4 00 00 00 (func 0 ID at 0xB4)
0x228: BC 00 00 00 (func 1 ID at 0xBC)
0x22C: DC 00 00 00 (func 2 ID at 0xDC)
...
```

### Elements

The element offset at `0x18` of the header points to a list of offsets with length equal to the element count at `0x14`. Each of these offsets points to an effect element struct.

* Size: 0x74 (132)

| Offset | Size | Type | Name | Description |
:- | :- | :- | :- | :-
0x00 | 32 | char[] | Name | Name of the effect element
0x20 | 32 | char[] | Model Name | Name of the model for this element's particle graphics
0x40 | 4 | uint | Particle Count | Number of particle definitions
0x44 | 4 | uint | Particle Offset | Offset to list of particle name offsets
0x48 | 4 | uint | Flags | Effect element flags
0x4C | 12 | vec3 | Acceleration | Acceleration value for spawned particles
0x58 | 4 | uint | Child Effect ID | Effect spawned when a particle expires
0x5C | 4 | fx32 | Lifespan | Length of time over which the effect will spawn particles
0x60 | 4 | fx32 | Drain Time | Extra decrease value for lifespan
0x64 | 4 | fx32 | Buffer Time | Extra increase value for lifespan
0x68 | 4 | uint | Draw Type | ID for method by which particles will be drawn
0x6C | 4 | uint | Function Count | Number of functions this element uses
0x70 | 4 | uint | Function Offset | Offset to list of element function metadata

* Effect element flags

| Bit | Mask | Flag | Description |
:- | :- | :- | :-
0 | 0x1 | Use transform | Particles will update with the element's transform (e.g. rotation) each frame
1 | 0x2 | Use acceleration | The element acceleration value will be added to particle speed each frame
2 | 0x4 | Use mesh | Particles will draw a mesh from their model rather than a flat texture
3 | 0x8 | Unit spawn vecs | Unit X/Y vecs will be used instead of the spawn vectors passed to the element
4 | 0x10 | Keep alive | While set, an expired element will stay alive until its particles have all expired
5 | 0x20 | Extend particles | Use drain/buffer times to extend particle lifespans
6 | 0x40 | Check collision | Expire/destroy particle if it collides while moving
7 | 0x80 | Spawn child | Spawn child effect on particle expiration
8 | 0x100 | Destroy on detach | When set, detaching an effect element entry will destroy it immediately
19 | 0x80000 | Extend element | Use drain/buffer times to extend element lifespan
20 | 0x100000 | Draw enabled | Draw if set, skip drawing if cleared
