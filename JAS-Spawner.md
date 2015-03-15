This assumes you are vanilla familiar with the Vanilla Spawn system. If you are not please read [[Spawning 101]] and/or the [[Minecraft Wiki Spawning Article| http://www.minecraftwiki.net/wiki/Spawn]]. For groupings see [[LivingGroups (LivingGroups.cfg) | LivingGroups]] and [[BiomeGroups (BiomeGroups.cfg) | BiomeGroups]].

* [[Imported Spawnlist | JAS-Spawner#Imported-Spawnlists ]]
* [[Global Properties | JAS-Spawner#Global-Properties ]]
* [[Logging | JAS-Spawner#Logging ]]
* [[Biome Blacklist | JAS-Spawner#Biome-Blacklist ]]
* [[Save Config | JAS-Spawner#Save-Config]]
* [[ EntityTypes | JAS-Spawner#Entity-Types]]
* [[ EntityHandler | JAS-Spawner#EntityHandler]] 
* [[ SpawnListEntry | JAS-Spawner#SpawnListEntry]] 
* [[ StructureSpawns | JAS-Spawner#Structure-Spawns]] 

## Imported Spawnlists
JAS imports settings from the vanilla spawnlist. ImportedSpawnlists.cfg is a printout of the spawnlist JAS imports to use as default values. It is an output provided for user benefit. Editing this file has not effect and will be overwritten the next time JAS loads.

## Global Properties
Found in GlobalProperties.cfg

### Global Settings
These are Global properties to set their World-Specific counterparts.

```
  "Sort entities by biome": true,
```

### Vanilla Compatibility
As JAS is an independent spawner, these options are intended to disable the vanilla system in a desireable way.

```
  "Turn gamerule spawning off on start": false, // This will automatically upon joining a world set the gamerule doMobSpawning to true
  "Empty vanilla spawnlists": true, // This will remove all entities from every biome spawnlist that is not blacklisted
  "Disable Vanilla Chunk Spawning": true, // Cancels the vanilla chunkSpawn event, preventing the vanilla system from performing chunk spawning
```

### Spawning 
These options set properties of the spawner.

```
  "Spawner Tick Spacing": 0,
  "Distance (in Chunks) to perform entity spawning": 8,
  "Distance (in Chunks) to perform entity counting": 8,
  "Generate Zero-Weight Spawn Entries": true
```

## Logging
Found in LoggingProperties.cfg

```
  "SPAWNING":		// Toggles whether spawning is logged
  "DEBUG":			// Toggles debug logging
  "SPAWNING_NAME":  // Toggles whether the entity name is included in the spawning log data
  "SPAWNING_TYPE":  // Toggles whether the entity type is included in the spawning log data
  "SPAWNING_POS":   // Toggles whether the enitty pos is included in the spawning log data
  "SPAWNING_BIOME": // Toggles whether the biome is included in the spawning log data
```

## Biome Blacklist
Found in BiomeBlacklist.cfg. JAS's typical use is smoothing the rough edges cause by multiple modders adding entities and biomes without regard to each other. Experiences crafted by a single author such as Twilight Forest do not usually need this and it can be desirable to mark those biomes and have JAS ignore them. Setting any biome to true will disable JAS's ability to spawn entities in those biomes. Any Biome in the blacklist will not be cleared by the "Empty Vanilla SpawnLists on Start" setting.
```
"BLACKLIST": {
  "net.aetherteam.aether.worldgen.BiomeGenAether.Aether": false, // Toggles whether the named biome should be ignored by JAS
}
```

## Save Config
Found in SaveConfigGson.cfg in the WorldSettings folder. Controls where world data is saved for each playable world and how the data is formatted. Two worlds can have the same 'savename' (and thus share the same settings files).

```
{
  "DefaultProfile": { 					// Default Profile
    "Save_Folder_Name": "DEFAULT",		// Folder name under WorldSettings where configuration data is loaded/saved
    "Use_Universal_Entity_CFG": false,	// Whether livinghandler and spawnlist entry data is stored in a single file or split based on modID
    "Sort_Creature_By_Biome": true		// Whether spawnlist data is sorted by Biome-Type-Entity or Type-Entity-Biome
  },
  "WorldProfiles": {
	  "WorldName": { // If the loaded world corresponds to this name this save data will be used instead of default
	    "Save_Folder_Name": "CUSTOM1",		
        "Use_Universal_Entity_CFG": false,
        "Sort_Creature_By_Biome": true
	  }
  }
}
```

## Entity Types
Entity Types can be customized via the CreatureType CFG located in `JustAnotherSpawner\WorldSettings\<saveName>\CreatureType.cfg`. Each field has its own line under the type name, as below.

```
"TYPE_NAME": {
  "Spawn Rate": 1, // Integer that determines how often this type of entity will spawn in ticks
  "Spawn Cap": 15, // Integer that determines the max amount of this entity that can spawn passively
  "Chunk Spawn Chance": 0.0, // Chance 0 being never and 1 being always to try to spawn an entity on a new chunk being generated
  "Spawn Medium": "air", // The material the spawn block must be for this entity to spawn
  "Iterations Per Chunk": 3, // Integer that determines number of spawn attempts see [Passive Spawning](#passive)
  "Iterations Per Pack": 4, // Integer that determines number of spawn attempts see [Passive Spawning](#passive)
  "Spawn Tag": "!solidside(1,{0,0,0},{0,-1,0})||liquid({0,0,0},{0,0,0})||normal({0,0,0},{0,0,0})||normal({0,0,0},{0,1,0})||!opaque({0,0,0},{0,-1,0})", // MVEL see [[Tags | Tags-(New-System,-Post-1.7.10)]]
  "Default Biome Cap": -1, // Default biome cap, -1 being non existent. A Biomecap is a cap over a 3x3 chunk square
  "Biome Caps": {} // Set biome cap for specific biomes
},
```

## EntityHandler
EntityHandler configuration files are stored in `JustAnotherSpawner\WorldSettings\<saveName>\EntityHandlers\`. There are usually many files separating each by the modID (this behaviour can be toggled in SaveConfigGson.cfg). EntityHandler's hold spawn data for an selected group of entities. For a EntityHandler to be valid to create spawn list entries for the 'shouldSpawn' field must be true and the entityType must not be NONE.

### Basic Entity Groupings
Strictly speaking an entity could belong to multiple handlers. This is discouraged unless the effect is understood.

1. An Entity should belong to only a single handler (a handler can contain any number of entities). There are two guidelines for begginers.
2. If an Entity that belongs to multiple groups:
	a. each group should have the same entity type (i.e. CREATURE, MONSTER, etc.)
	b. tags should only be applied to one of group

### Advanced Multiple Entities
These are not hard rules recommended only to those wishing not to concern themselved with particular details. Technically it is possible to have the same entity in multiple groups. This is a valid and supported operation. There are some quirks that should be noted, noteably when counting entity caps. An entity will only count towards a given cap once, but can count towards multiple caps at the same time. Consider if Skeleton belongs to three groups GroupA(MONSTER), GroupB(MONSTER), and GroupC(AMBIENT). When counting creature caps, if there are only 50 skeletons in the worlds, there would be 50 monsters and 50 ambient.

This could cause complications if the different types have different caps. Consider if GroupA=Skeleton and GroupC=Skeleton,Bat. Monster has a cap of 70, Ambient a cap of 10. Initially some skeletons and bats would spawn, filling the ambient cap and then skeletons would continue to spawn filling the monster cap. Afterwards the bats would despawn but never be able to respawn as Skeletons are filling the cap.

There are also issues with despawning. An entity in the world has no knowleadge of what group it was spawned by. Thus the despawning of every group is applied to each
entity, leading to odd results. Consider if GroupA has {do not despawn if on a grassBlock} and GroupC has {despawn if the sky is visible} and the entity is on grass that
can see the sky. Every despawn tick the despawn age would tick up due to GroupC and be set to 0 by GroupA resulting in the entity not despawning. If the player went far enough away to trigger instant despawn GroupA would usually cause the entity not despawn, but since GroupC is saying its okay to despawn the entity would immediately despawn.

Thus it is recommended to only have one entity belong to a single group. A group can contain an unlimited number of entities without any ill effect. It is fairly safe once the specifics of how they are handled are understood.

### Fields

Some of these fields are absent if empty and must be added by the user.
```
"Creeper": {
  "Type-Enabled": "MONSTER-false", // EntityType-WhetherTheEntityShouldSpawn
  "Contents": [ 
	"Creeper"  // String value containing Attribtues (marked with A|) or mapping names from LivingGroups.CFG to indicate which 
	           // entities this should spawn. Multiple entities are chosen randomly to spawn with equal weights
  ],
  "Spawn Operand": "OR", // Whether LH Spawn Tag is && or || with SpawnListEntry.
  "Spawn Tag": "", // MVEL spawn expression. Expects a boolean value. Absent if empty.
  "Despawn Tags": "", // MVEL despawn expression. Expects a boolean value. Absent if empty.
  "PostSpawn Tags": "", // MVEL postspawn expression. Expects a boolean value. Absent if empty.
  "Entity Cap": "", // MVEL spawn expression. Overrides what Entity this LH should spawn. Expects a String value, a JAS mapping. Absent if empty.
  "Min Despawn Range": 60, // Minimum range the entity should be before being eligible for despawning.
  "Max Despawn Range": 60, // Range this entity should instantly despawn at.
  "Despawn Age": 600, // Minimum age the entity should be before being eligible for despawning.
  "Despawn Rate": 30, // Rate at which this entity should despawn once eligible.
  "Entity Cap": 20, //  Maximum number of this entity that should be allowed to spawn in loaded chunks. (Separate from EntityType caps)
},
```

## SpawnListEntry
They control the biome speciifc spawnlist settings such as spawn weight, and min and max chunks spawns. The configuration files are found under `JustAnotherSpawner\WorldSettings\<saveName>\SpawnListEntries\` usually divided by modID.

### Fields
```
"SPAWN_LIST_ENTRIES": {
  "Aether": {
    "AMBIENT": {
      "Bat": {
	    "Weight-PassivePackMax-ChunkPackMin-ChunkPackMax": "0-4-0-4", // Weight is probably this entry is selected from biome spawn list, 
																	  // PassivePackMax is the maximum number of this entity that will spawn per chunk per spawn loop
																	  // ChunkPackMin / ChunkPackMax: random number between min/max of entities spawns during chunk generation
		"Spawn Operand": "OR", // Whether SpawnListEntry SpawnTags is && or || with EntityHandler SpawnTags.
		"Spawn Tag": "", // MVEL spawn expression. Expects a boolean value. Absent if empty.
		"PostSpawn Tags": "" // MVEL postspawn expression. Expects a boolean value. Absent if empty.
	  }
    },
  }
}
```

## Structure Spawns
Structure spawns are configured via the StructureSpawns.cfg configuration file. Each structure has its own spawnlist of entities. They are edited in the same manner as biome spawn list entries. If a structure spawnlist is empty it defaults to the biome spawn list.

