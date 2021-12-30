Messages (or events) are passed between entities. Messages can either be dispatched on the frame they are created, or queued to be dispatched a certain number of frames later. The message queue has a capacity of 40 elements. When a message is dispatched, it is processed by the target entity's `handle_message` function. Some functions also iterate the queue to search for messages of certain types.
## Message struct

* Size: 0x24 (36)

| Offset | Size | Type | Name | Description |
:- | :- | :- | :- | :-
0x00 | 4 | uint | Type | Type ID
0x04 | 4 | uint | Unused4 | Appears to be an unused byte field with 3 bytes of padding
0x08 | 4 | uint | Sender | Pointer to sending entity
0x0C | 4 | uint | Target | Pointer to target entity
0x10 | 4 | uint | Param1 | Message-specific data
0x14 | 4 | uint | Param2 | Message-specific data
0x18 | 4 | uint | DispatchFrame | Frame to dispatch on
0x1C | 4 | uint | CreatedFrame | Frame created on
0x20 | 4 | uint | Processed | Boolean value for processed state

The `Processed` field is automatically set to 0 when a message is a queued, and set to 1 when it is dispatched from the queue. If the message is dispatched immediately, the field is not used. Message creation involves passing the type (and optionally, frame count) parameters along with a smaller struct containing only the `Sender`, `Target`, `Param1`, and `Param2` fields.

## Trigger volume types

| ID | Description |
:- | :-
0 | Triggered by player or beam collision
1 | Triggered by a threshold of message type 9s
2 | Can't be triggered; passes received messages to parent/child
3 | Triggers automatically (after delay, if any)
4 | Triggers based on global state bits (message 42/43)

## Message types

| ID | Type | Notes |
:- | :- | :-
0 | [None](#None) | No event | 
5 | [SetActive](#SetActive) | Activates or deactivates the target
6 | [Destroyed](#Destroyed) | Active/cooldown-related for spawners, unlinks beam, etc.
7 | Damage | 
9 | Trigger | Sent to trigger volumes of subtype 1, decrements their counter to activation
12 |  | Sound/music-related?
15 | Gravity | 
16 |  | Unlock door/force field?
17 |  | Lock door/force field?
18 | [Activate](#Activate) | Activates the target
19 |  | Sets battle timers to zero?
20 | Impact | Sent when a beam or bomb hits something or detonates
21 | Death | 
22 |  | 
23 | Ship hatch | Save point
24 |  | 
25 |  | Unk8, only in test level
26 | [ShowPrompt](#ShowPrompt) | Show game message with "ok" or "yes/no" prompt
27 | [ShowWarning](#ShowWarning) | Show game message overlay with orange palette
28 | [ShowOverlay](#ShowOverlay) | Show game message overlay with normal palette
29 |  | Spawn item here? (moves spawner/item)
30 |  | Initializes bot AI (e.g. goes from standing there in cutscene to attacking)
31 |  | Sent to objects(?)/platforms when player collides, param 2 = standing on
32 |  | Sent to platforms when beam collides, param 1 = collision result struct
33 |  | Unlock all ("non-ID") doors?
34 |  | Lock all ("non-ID") doors?
35 |  | Toggle flag to prevent player from switching forms
36 |  | Updates Gorea's phase 2 spawn location?
41 |  | 
42 |  | "Global" handling
43 |  | "Global" handling
44 |  | Sent to ship/platforms to start animation/movement?
45 |  | Sent to ship/platforms to stop animation/movement?
46 |  | Sent to player, Unk8 only in Drip Moat, also sent by platforms
50 |  | 
52 |  | 
53 |  | Update/reset for the Drip Moat platform?
54 |  | SFX-related?
55 |  | 
56 | Unlock Oubliette | Triggers the cutscene which unlocks Oubliette
57 | Checkpoint | Sets self as location for player to respawn in 1P
58 | Escape trigger | Unk8, only in boss teleporter rooms
59 |  | 
60 |  | Unk7, only in Gorea_Land
61 | Escape cancel | Only used in Fuel Stack

## None

Type: 0

| | Type | Description
:- | :- | :-
Param1 | --- | Unused
Param2 | --- | Unused

This message type is used in entity metadata to indicate that no message should be created. There are no entities which attempt to handle `None` messages.

## SetActive

Type: 5

| | Type | Description
:- | :- | :-
Param1 | bool | Target should activate if `true`, deactivate if `false`
Param2 |  | 

Instructs the target entity to change its active state.

## Destroyed

Type: 6

| | Type | Description
:- | :- | :-
Param1 |  | 
Param2 |  | Unused?

Generated when an entity is destroyed/despawned, often by returning 0 from its process function.

## Activate

Type: 18

| | Type | Description
:- | :- | :-
Param1 |  | Unused?
Param2 |  | Unused?

Instructs the target entity to activate. Entities should do the same thing when receiving this message as when receiving a `SetActive` message with `Param1` set to `true`.

## ShowPrompt

Type: 26

| | Type | Description
:- | :- | :-
Param1 | uint | Game message ID
Param2 | bool | Shows a "yes/no" prompt if `true`, "ok" prompt if `false`

Shows a dialog prompt with the specified game message ID. The prefix character of the game message is used to determine the message's appearance and sound effects.

## ShowWarning

Type: 27

| | Type | Description
:- | :- | :-
Param1 | uint | Game message ID
Param2 | uint | Duration in frames

Shows a dialog overlay with the specified game message ID using the warning color palette. The prefix character of the game message is ignored. If `Param2` is 0, it is set to a default value of 15.

## ShowOverlay

Type: 28

| | Type | Description
:- | :- | :-
Param1 | uint | Game message ID
Param2 | uint | Duration in frames

Shows a dialog overlay with the specified game message ID using the normal color palette. The prefix character of the game message is ignored.