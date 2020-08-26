Messages (or events) are passed between entities. Messages can either be dispatched on the frame they are created, or queued to be dispatched a certain number of frames later. The message queue has a capacity of 40 elements. When a message is dispatched, it is processed by the target entity's `handle_message` function.

## Message struct

* Size: 0x24 (36)

| Offset | Size | Type | Name | Description |
:- | :- | :- | :- | :-
0x00 | 4 | uint | Type | Type ID
0x04 | 4 |  |  | Unused?
0x08 | 4 | uint | Sender | Pointer to sending entity
0x0C | 4 | uint | Target | Pointer to target entity
0x10 | 4 | uint | Param1 | Event-specific data
0x14 | 4 | uint | Param2 | Event-specific data
0x18 | 4 | uint | DispatchFrame | Frame to dispatch on
0x1C | 4 | uint | CreatedFrame | Frame created on
0x20 | 4 |  |  | Unused?

Messages creation involves passing a smaller struct containing only the `Sender`, `Target`, `Param1`, and `Param2` fields.

## Message types

| ID | Type | Description
:- | :- | :-
0 |  | Affects jumps?
5 | SetActive | Activates or deactivates the target
7 | Damage | Unk8
9 |  | Unk7
15 | Gravity | Unk8
18 | Activate | Activates the target
21 | Death | Unk8
22 |  | 
23 | Ship hatch | Unk8
25 |  | Unk8, only in test level
35 |  | Unk8, morph constraint?
42 |  | 
43 |  | 
44 |  | 
46 |  | Unk8, only in Drip Moat
56 |  | Unk8, only in Alimbic Cannon Control Room
57 |  | Unk8, event trigger?
58 | Escape trigger | Unk8, only in boss teleporter rooms
