## Mod Settings: GlobalProperties.cfg
The global properties file contains mod settings that are identical irrelevant to world.

### Vanilla Spawning
* Empty Vanilla SpawnLists on Start {Default Value: true} - Toggles clearing the vanilla biome spawnlist on startup
* Gamerule doSpawning Off on Start {Default Value: false} - Toggles automatically enabling the gamerule /doMobSpawning on world load

### Spawning
* Entity Chunk Count Distance {Default Value: 8} - The number of chunks, from each valid player, in which entities are counted
* Entity Chunk Spawn Distance {Default Value: 8} - The number of chunks, from each valid player, in which entities are allows to be spawned
* Sort Creature By Biome {Default Value: true} - Changes the output type in <modID>.cfg files, if true they sort under the biome name then by entity name, otherwise sorting under entity name then by biome.
* Spawner Tick Spacing {Default Value: 0} - Changes the rate the minimum frequency the spawner is called. Is only useful if you decrease the default spawn rates noticeable to reduce needless fireing.

### Logging
* DEBUG Logging {Default Value: false} - Global toggle for debug output.
* SPAWNING Logging {Default Value: true} - Toggle for logging of spawn data. Provides basic formation i.e. Passive or Chunk spawn.
* SPAWNING_BIOME Logging {Default Value: true} - Includes biome location in spawn logging. Reguires SPAWNING Logging to be enabled.
* SPAWNING_NAME Logging {Default Value: true} - Includes entity names in spawn logging. Reguires SPAWNING Logging to be enabled.
* SPAWNING_POS Logging {Default Value: true} - Includes entity position in spawn logging. Reguires SPAWNING Logging to be enabled.
* SPAWNING_TYPE Logging {Default Value: true} - Includes entity type in spawn logging. Reguires SPAWNING Logging to be enabled.

### Biomeblacklist
Allows specifically excluding a biome from being functional within JAS. Setting any biome to true will disable JAS's ability to spawn entities in those biomes. Any Biome in the blacklist will not be cleared by the "Empty Vanilla SpawnLists on Start" setting.

## Save Settings: SaveConfig.cfg
This CFG allows the user to configure the name of the folder in the WorldSettings directory to save settings to (refered to as the SaveName). Two worlds can have the same name (and thus share teh same settings files). You can also specify default a default 'SaveName'.

* Default Save_Name {Default Value: {$world}} - The default name to give to the folder that holds the world save settings. {$world} is replaced during loading with the actual World Name.
* Import_Name {No Default Value} - The save folder (in WorldSettings) to import. Files are only imported if the save folder is missing. Files inside the save folder can be missing, but only if the folder itself is nonexistent will importing be done.
* World Specific Setings
    * Save_Name {Default Value is 'Default Save_Name'} - The name of the folder in WorldSettings that where this worlds settings should be saved.
	* Sort Creature By Biome {Default Value: false} - Whether the spawnlist entries in the entity CFGs should be sorted by biome [true] or the entity [false].
	* Universal Entity CFG {Default Value: false} - Toggles whether their are multiple entity files in the /ModEntitySettings/ directory (by 'modID', see LivingGroups) or if a single Universal.CFG should be used instead.

## World-Mod Settings: WorldGlobalProperties.cfg
A World specific alternative to GlobalProperties. 
* Min Despawn Distance {Default Value: 32} - Minimum distance from a player an entity must be before being eligible to despawn.

## Entity Categories: CreatureType.cfg
The category config allows for altering the category settings on a per world basis. For each Entity category there are the following options:
* Creature Spawn Cap - Alters the cutoff amount after which new entities of this category will not be spawned.
* Chunk Spawn Chance - The chance that a chunk spawn will occur. Zero is never, One is every chunk.
* Spawn Rate - Changes the rate of [[Passive Spawning | Spawning-101#passive-spawning]].
* Optional Tags - [[Tags#entity-category | Tags]] that specify the conditions under which entities of this type can spawn. Type spawn conditions must be met for LivingHandler and SpawnListEntry conditions are invoked.

## Entity Categories: LivingGroup.cfg
Name is self explanatory, for implementation details see [[LivingGroups]].

## Entity Categories: BiomeGroup.cfg
Name is self explanatory, for implementation details see [[BiomeGroups]].

## Entity Settings: Vanilla.cfg & `<modID>`.cfg
The Entity specific configs that hold the [[LivingHandler| JAS-Spawner#livinghandler]] and biome data of the entities.

### Living Handler
For the living handler section, each entities has a string of the form:
```
<EntityName> = "CreatureType-ShouldSpawn"
```

* Creature Type {This by default is interpreted from the vanilla entity type} - Controls what spawnlist this entity is spawned from and counts towards that categories cap. Valid values are: Monster, Ambient, Creature, WaterCreature, Underground, and Opensky. They are not case-sensitive.
* Should Spawn {Defaults to false} - Sets if Spawnlist entries, which allow customizaion of biomes to spawn in, should be generated in the config for this entity. If this is false it will not spawn through JAS.

It also possible to append tags to the aforementioned properties. For configuring these properties see [[Optional LivingHandler Settings | Optional-LivingHandler-Settings]].

### Spawn List Entry
The 'biome data' is created for every combination of living group and biome group. It can toggled to be sorted by Living Group or Biome Group.
```
=WeightedChance-PassivePackSize-MinChunkSpawn-MaxChunkSpawn
```
* WeightedChance {Default imported from vanilla entry} - Relative chance this entity will spawn. Larger is more likely. Overall chance depends on the total weight of all potential spawns.
* PassivePackSize {Default imported from vanilla entry} - Max number of this entity that can spawn during passive spawning.
* MinChunkSpawn {Default imported from vanilla entry} - Min number of this entity that can spawn during chunk spawning.
* MaxChunkSpawn {Default imported from vanilla entry} - Max number of this entity that can spawn during chunk spawning.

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
                                            / WorldSettings        / <SaveName>  / CreatureType.cfg 
																				/ BiomeGroups.cfg
																				/ BiomeGroups.cfg
                                                                                / LivingGroups.cfg    
																				/ WorldGlobalProperties
                                                                                / ModEntitySettings / Vanilla.cfg
                                                                                                    / <modID>.cfg
```