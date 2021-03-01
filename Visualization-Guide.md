MphRead can visualize various forms of information that are hidden during gameplay, such as invisible entities, collision meshes, and entity volumes. Refer to the [[Viewer Controls]] guide for a full list of the keyboard shortcuts available for navigating these visualization modes.

Contents

* [Invisible Entities](#Invisible%20Entities)

## Invisible Entities

Several entity types are always invisible, and a few others can either have models or be invisible. Invisible entities still have a position in 3D space, and often have an orientation value as well. Toggling invisible entity display with `I` will make MphRead render these entities with a recolored version of [pick_wpn_missile](https://user-images.githubusercontent.com/2163967/93549020-7550c800-f936-11ea-80d4-6b944e62d6ef.png), an unused model in MPH.

### Platform

Always invisible: **No**

Invisible platforms are used for spawning beams hazards, or as targets for the beam hazards spawned by other platforms.

### Object

Always invisible: **No**

Invisible objects are used to spawn [[effects]], or as scan points for environmental features.

Note that invisible scan point objects are not the same as the objects used for lore scans. The former have no model, while the latter use the [AlimbicGhost_01](https://user-images.githubusercontent.com/2163967/87832725-a2a8c900-c854-11ea-9925-5265f93056b7.png) model while the Scan Visor is active. Additionally, some objects use the [GhostSwitch](https://user-images.githubusercontent.com/2163967/88707497-4fe6d100-d0e0-11ea-8c9b-1654cd287c17.png) model while the Scan Visor is active.

### Player Spawn

Always invisible: **Yes**

Player spawns are invisible entities located at coordinates where players can spawn. The player receives the orientation value of the chosen spawn point as well as its position when spawning there.

### Item Spawn

Always invisible: **No**

Item spawns hold information for spawning item instances. Most are invisible, but some in single-player mode use the [items_base](https://user-images.githubusercontent.com/2163967/87885123-6a82c100-c9e1-11ea-84e6-7a93b80b5e44.png) model.

### Enemy Spawn

Always invisible: **No**

Enemy spawns hold information for spawning enemy instancs. Enemy spawns that are not invisible usually use the [EnemySpawner](https://user-images.githubusercontent.com/2163967/93549011-741f9b00-f936-11ea-991f-c4fe65884dd7.png) model, but a few use the [PlantCarnivarous_Pod](https://user-images.githubusercontent.com/2163967/94982877-2bf2a200-050c-11eb-9341-ad7e29490624.png) model.

### Trigger

Always invisible: **Yes**

Triggers are invisible entities which send [[messages|Entity Messaging]] to other entities. There are four different [[subtypes|Entity-Messaging#trigger-volume-types]], one of which has an associated volume that serves as the trigger area. When triggered, the entity sends one message to its parent entity if any, and one message to its child entity if any.