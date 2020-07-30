## Fixed

- Size: 0x4 (4)

`Fixed` (`fx32`) is a fixed-point number, usually represented as a signed integer. MPH's fixed-point numbers have 12 fractional digits, so `4096` (`1 << 12`) is equal to floating-point `1.0`.

To convert to floating-point, divide the integer by `1 << 12` as a float. To convert back, multiply the float by `1 << 12` and truncate to an integer.

## Vector3Fx

- Size: 0xC (12)

`Vector3Fx` (`vec3fx32`) is a 3-element vector of `Fixed` values.

| Offset | Size | Type | Name
:- | :- | :- | :-
0x00 | 4 | fx32| X
0x04 | 4 | fx32 | Y
0x08 | 4 | fx32 | Z