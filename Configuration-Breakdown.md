## Mod Settings: GlobalProperties.cfg
The global properties file contains mod settings that are identical irrelevant to world. Currently there are 3 options:
* Debug Mode {Default Value:  false} - Toggles the Logger to output additional log data which, in theory at least, assists with debugging issues.
* Sort Creature By Biome {Default Value: true} - Changes the output type in <modID>.cfg files, if true they sort under the biome name then by entity name, otherwise sorting under entity name then by biome.
* Spawner Tick Spacing {Default Value: 0} - Changes the rate the minimum frequency the spawner is called. Is only useful if you decrease the default spawn rates noticeable to reduce needless fireing.

## Entity Categories: CreatureType.cfg
The category config allows for altering the category settings on a per world basis. For each Entity category there are the following options:
* Creature Spawn Cap - Alters the cutoff amount after which new entities of this category will not be spawned.
* Do Chunk Spawning - Toggles whether these entities should populate newly generated chunks. See [[Spawning-101#chunk-spawning]] section on Chunk Spawning.
* Spawn Rate - Changes the rate of [[Passive Spawning | Spawning-101#passive-spawning]].

## Entity Settings: Vanilla.cfg & `<modID>`.cfg
The Entity specific configs that hold the [[LivingHandler| JAS-Spawner#livinghandler]] and biome data are split by modID of the entities. Any Entities that are not mod specific entities are placed inside Vanilla.cfg.

As of JAS 3.0, ForceDespawn and UseModLocation are optional strings. For configuring these properties see [[Optional LivingHandler Settings | Optional-LivingHandler-Settings]]. Creature Type and Should Spawn remain unchanged.

For the living handler section, each entities has a string of the form:
```
<EntityName> = "CreatureType-ShouldSpawn-ForceDespawn-UseModLocationCheck"
```
As with other Forge configuration files, the string on the left of the equals sign cannot be edited.

* Creature Type {This by default is interpreted from the vanilla entity type} - Controls what spawnlist this entity is spawned from and counts towards that categories cap. Valid values are: Monster, Ambient, Creature, WaterCreature, Underground, and Opensky. They are not case-sensitive.
* Should Spawn {Defaults to false} - Sets if Spawnlist entries, which allow customizaion of biomes to spawn in, should be generated in the config for this entity. If this is false it will not spawn through JAS.
* ForceDespawn {Defaults to false} - If true this entity will be forced to despawn using the normal minecraft despawning algorithm. The only exception is that it does not respect the persistence Required NBT tag. See also [[ JAS Spawner | JAS-Spawner#forcedespawn]].
* UseModLocationCheck {Defaults to true} - Toggles between using the modder set getCanSpawnHere for a location check or if a simpler check that only accounts for the bounding box should be used. See also [[ JAS Spawner | JAS-Spawner#use-mod-location-check]].

## Entity Structure Spawn Overrides: StructureSpawns.cfg
The Structure spawn configuration files allows for customizing what entities and the relative amount are spawned in special structures that [[override the biome spawn list| Structure-Spawns]].
* `<StructureName>`: {Defaults Vary By Structure}
There is one spawn entry for every structure with a custom spawn list. A string as the value is simply the entities to be spawns separated by a comma. There should be no spaces or other special characters unless it is part of the entity's names. Example:
```
S:NetherBridge=Blaze,PigZombie,Skeleton,LavaSlime
```
* `<structureID>`:SpawnListEntry
Every structure has its own category consisting of spawn list enties. These only generate if the entity is enabled to spawn in JAS. Identical behaviour for spawn list entries generated for passive and chunk spawning. These contain the same values as well, controlling spawn wieght, max passive pack, min chunk pack, and max chunk pack.

## Configuration locations: Directory Structure
```
Forge Config Directory / JustAnotherSpawner / GlobalProperties.cfg
                                            / WorldSettings        / Master      / CreatureType.cfg 
                                                                                 / StructureSpawns.cfg    
                                                                                 / ModEntitySettings / Vanilla.cfg
                                                                                                     / <modID>.cfg  
                                                                   / <WorldName> / CreatureType.cfg    
                                                                                 / StructureSpawns.cfg
                                                                                 / ModEntitySettings / Vanilla.cfg
                                                                                                     / <modID>.cfg
```