MphRead can visualize various forms of information that are hidden during gameplay, such as invisible entities, collision meshes, and entity volumes. Refer to the [[Viewer Controls]] guide for a full list of the keyboard shortcuts available for navigating these visualization modes.

Contents:

* [Invisible Entities](#Invisible-Entities)
* [Volumes & Planes](#Volumes--Planes)

## Invisible Entities

Several entity types are always invisible, and a few others can either have models or be invisible. Invisible entities still have a position in 3D space, and often have an orientation value as well. Toggling invisible entity display with `I` will make MphRead render these entities with a recolored version of [pick_wpn_missile](https://user-images.githubusercontent.com/2163967/93549020-7550c800-f936-11ea-80d4-6b944e62d6ef.png), an unused model in MPH.

### Platform

Always invisible: **No**

<a href="https://user-images.githubusercontent.com/2163967/109569442-76298080-7ab6-11eb-8851-662349ed1cce.png"><img src="https://user-images.githubusercontent.com/2163967/109569442-76298080-7ab6-11eb-8851-662349ed1cce.png" height="300" alt="platform-1"></a> <a href="https://user-images.githubusercontent.com/2163967/109569443-76c21700-7ab6-11eb-8c4c-604b8714aeb3.png"><img src="https://user-images.githubusercontent.com/2163967/109569443-76c21700-7ab6-11eb-8c4c-604b8714aeb3.png" height="300" alt="platform-2"></a>

Invisible platforms are used for spawning beams hazards, or as targets for other entities to track (such as effect-spawning objects, or beams spawned by other platforms).

### Object

Always invisible: **No**

<a href="https://user-images.githubusercontent.com/2163967/109569787-fe0f8a80-7ab6-11eb-8273-404b32a6f71c.png"><img src="https://user-images.githubusercontent.com/2163967/109569787-fe0f8a80-7ab6-11eb-8273-404b32a6f71c.png" height="300" alt="object-1"></a> <a href="https://user-images.githubusercontent.com/2163967/109569788-fe0f8a80-7ab6-11eb-8dd8-b5473b20fa2e.png"><img src="https://user-images.githubusercontent.com/2163967/109569788-fe0f8a80-7ab6-11eb-8dd8-b5473b20fa2e.png" height="300" alt="object-2"></a>

Invisible objects are used to spawn [[effects]], or as scan points for environmental features.

Note that invisible scan point objects are not the same as the objects used for lore scans. The former have no model, while the latter use the [AlimbicGhost_01](https://user-images.githubusercontent.com/2163967/87832725-a2a8c900-c854-11ea-9925-5265f93056b7.png) model while the Scan Visor is active. Additionally, some objects use the [GhostSwitch](https://user-images.githubusercontent.com/2163967/88707497-4fe6d100-d0e0-11ea-8c9b-1654cd287c17.png) model while the Scan Visor is active.

### Player Spawn

Always invisible: **Yes**

<a href="https://user-images.githubusercontent.com/2163967/109569834-0ff12d80-7ab7-11eb-8033-2f34adee756f.png"><img src="https://user-images.githubusercontent.com/2163967/109569834-0ff12d80-7ab7-11eb-8033-2f34adee756f.png" height="300" alt="player-1"></a> <a href="https://user-images.githubusercontent.com/2163967/109569836-1089c400-7ab7-11eb-9dcd-d1f2e767d403.png"><img src="https://user-images.githubusercontent.com/2163967/109569836-1089c400-7ab7-11eb-9dcd-d1f2e767d403.png" height="300" alt="player-2"></a>

Player spawns are invisible entities located at coordinates where players can spawn. The player receives the orientation value of the chosen spawn point as well as its position when spawning there.

### Item Spawn

Always invisible: **No**

<a href="https://user-images.githubusercontent.com/2163967/109569856-1c758600-7ab7-11eb-9b39-70fd402d9f74.png"><img src="https://user-images.githubusercontent.com/2163967/109569856-1c758600-7ab7-11eb-9b39-70fd402d9f74.png" height="300" alt="item-1"></a> <a href="https://user-images.githubusercontent.com/2163967/109569858-1c758600-7ab7-11eb-83a2-562374531867.png"><img src="https://user-images.githubusercontent.com/2163967/109569858-1c758600-7ab7-11eb-83a2-562374531867.png" height="300" alt="item-2"></a>

Item spawns hold information for spawning item instances. Most are invisible, but some in single-player mode use the [items_base](https://user-images.githubusercontent.com/2163967/87885123-6a82c100-c9e1-11ea-84e6-7a93b80b5e44.png) model.

### Enemy Spawn

Always invisible: **No**

<a href="https://user-images.githubusercontent.com/2163967/109569938-4038cc00-7ab7-11eb-8d04-290a749007a8.png"><img src="https://user-images.githubusercontent.com/2163967/109569938-4038cc00-7ab7-11eb-8d04-290a749007a8.png" height="300" alt="enemy-1"></a>

Enemy spawns hold information for spawning enemy instances. Enemy spawns that are not invisible usually use the [EnemySpawner](https://user-images.githubusercontent.com/2163967/93549011-741f9b00-f936-11ea-991f-c4fe65884dd7.png) model, but a few use the [PlantCarnivarous_Pod](https://user-images.githubusercontent.com/2163967/94982877-2bf2a200-050c-11eb-9341-ad7e29490624.png) model.

### Trigger

Always invisible: **Yes**

<a href="https://user-images.githubusercontent.com/2163967/109569956-475fda00-7ab7-11eb-9830-6b0620c9d295.png"><img src="https://user-images.githubusercontent.com/2163967/109569956-475fda00-7ab7-11eb-9830-6b0620c9d295.png" height="300" alt="trigger-1"></a>

Triggers are invisible entities which send [[messages|Entity Messaging]] to other entities. There are four different [[subtypes|Entity-Messaging#trigger-volume-types]], one of which has an associated volume that serves as the trigger area.

### [[Area Volume|Entity: AreaVolume]]

Always invisible: **Yes**

<a href="https://user-images.githubusercontent.com/2163967/109569974-4e86e800-7ab7-11eb-8ae4-e41fa3b5bdc7.png"><img src="https://user-images.githubusercontent.com/2163967/109569974-4e86e800-7ab7-11eb-8ae4-e41fa3b5bdc7.png" height="300" alt="area-1"></a>

Area volumes are invisible entities which are similar to the volume subtype of triggers. They have an associated volume and send [[messages|Entity Messaging]] when the volume is entered or exited.

### Morph Camera

Always invisible: **Yes**

<a href="https://user-images.githubusercontent.com/2163967/109569990-53e43280-7ab7-11eb-9d8d-518bf08c9243.png"><img src="https://user-images.githubusercontent.com/2163967/109569990-53e43280-7ab7-11eb-9d8d-518bf08c9243.png" height="300" alt="morph-1"></a>

Morph camera entities are invisible entities with an associated volume. The camera game becomes fixed at this point and swivels to face the player while they are within the volume and in alt form.

### Flag Base

Always invisible: **No**

<a href="https://user-images.githubusercontent.com/2163967/109570011-5d6d9a80-7ab7-11eb-982f-daabeb5820b8.png"><img src="https://user-images.githubusercontent.com/2163967/109570011-5d6d9a80-7ab7-11eb-982f-daabeb5820b8.png" height="300" alt="flag-1"></a>

A flag base entity is the dropoff point for scoring in Capture and Bounty modes. In Capture mode, an invisible flag base entity is located at the same position as each team's Octolith flag entity.

In Capture mode, the visible [flagbase_ctf](https://user-images.githubusercontent.com/2163967/87858033-346a1200-c8f9-11ea-8c18-b115442a0d37.png) model is not part of the flag base entity, but is drawn by the Octolith flag entity. This differs from Bounty mode, where there is a single visible flag base entity using the [flagbase_cap](https://user-images.githubusercontent.com/2163967/94982716-ee414980-050a-11eb-913b-b10ca6507490.png) model, while the Octolith flag entity draws the [flagbase_bounty](https://user-images.githubusercontent.com/2163967/94982715-ee414980-050a-11eb-9d17-bdc4d7b3ee41.png) model at the pickup point.

### Teleporter

Always invisible: **No**

<a href="https://user-images.githubusercontent.com/2163967/109570062-75451e80-7ab7-11eb-9d2a-3a0c71f6d0b6.png"><img src="https://user-images.githubusercontent.com/2163967/109570062-75451e80-7ab7-11eb-9d2a-3a0c71f6d0b6.png" height="300" alt="teleporter-1"></a>

Teleporters are usually visible, and use one of the [TeleporterMP](https://user-images.githubusercontent.com/2163967/93549031-771a8b80-f936-11ea-8c56-f7bc6091d479.png), [TeleporterSmall](https://user-images.githubusercontent.com/2163967/87833315-9c671c80-c855-11ea-9aa1-b5f490ceec13.png), or [Teleporter](https://user-images.githubusercontent.com/2163967/87833312-9c671c80-c855-11ea-9d04-7672a5a65ec7.png) models. In practice, invisible small teleporters only are used in single-player.

<a href="https://user-images.githubusercontent.com/2163967/109570081-82faa400-7ab7-11eb-9b92-ee4659f605e5.png"><img src="https://user-images.githubusercontent.com/2163967/109570081-82faa400-7ab7-11eb-9b92-ee4659f605e5.png" height="300" alt="destination-1"></a>

In multiplayer, each teleporter has an invisible destination point within the arena, and this can also be visualized by MphRead.

### Light Source

Always invisible: **Yes**

<a href="https://user-images.githubusercontent.com/2163967/109570088-87bf5800-7ab7-11eb-8942-c79af73db052.png"><img src="https://user-images.githubusercontent.com/2163967/109570088-87bf5800-7ab7-11eb-8942-c79af73db052.png" height="300" alt="light-1"></a>

Light source entities are associated with volumes which override the room light colors on player entities inside them.

### Camera Sequence

Always invisible: **Yes**

<a href="https://user-images.githubusercontent.com/2163967/109570108-8db53900-7ab7-11eb-926d-f631bbb3a185.png"><img src="https://user-images.githubusercontent.com/2163967/109570108-8db53900-7ab7-11eb-926d-f631bbb3a185.png" height="300" alt="camera-1"></a> <a href="https://user-images.githubusercontent.com/2163967/109570110-8db53900-7ab7-11eb-9f09-54aca64dbf36.png"><img src="https://user-images.githubusercontent.com/2163967/109570110-8db53900-7ab7-11eb-9f09-54aca64dbf36.png" height="300" alt="camera-2"></a>

Some camera sequence entities are responsible for initiating in-game cutscenes, while others behave similarly to morph camera entities. The latter entity type overrides the game camera in order to track the player in alt form, but unlike morph cameras, the camera is not fixed at one point. All camera sequence entities must be activated externally (usually by a trigger volume) as they don't have associated volumes of their own.

## Volumes & Planes

Many entities have associated volumes that are used to check for collision with the player or other entities. MphRead can cycle through various types of volume and plane display with `Z`.

Note: `Alt+H` can be used to limit volume display to the selected entity, if any. See the section below for information about entity selection.

### Light Volumes

TODO