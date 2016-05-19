This assumes you are familiar with the Vanilla Spawn system. If you are not please read [[Spawning 101]] and/or the [[Minecraft Wiki Spawning Article| http://www.minecraftwiki.net/wiki/Spawn]].

Now we begin to work the the JAS spawning system. We will demonstrate how simple and complex it can be and thus begin our journey on mastering its many uses, in [[JAS 102 | JAS 102]] we will dissect files and commands along with more detailed examples.

###### Found inside the main JustAnotherSpawner folder 
.minecraft>config>JustAnotherSpawner
* [[Biome Blacklist | JAS main folder#biome-blacklist ]]
* [[Global Properties | JAS main folder#global-properties ]]
* [[Imported Spawnlist | JAS main folder#imported-spawnlists ]]
* [[Logging | JAS main folder#logging ]]

###### Found inside the BASIC folder 
.minecraft>config>JustAnotherSpawner>WorldSettings>BASIC
* [[Save Config | JAS main folder#save-config]]

###### Found inside the DEFAULT folder 
.minecraft>config>JustAnotherSpawner>WorldSettings>BASIC>DEFAULT
* [[ CreatureTypes | JAS-101#creature-types]]
* [[ EntityHandler | JAS-101#entityhandler]] 
* [[ SpawnListEntry | JAS-101#spawnlistentry]] 
* [[ StructureSpawns | JAS-101#structure-spawns]] 
* [[ BIOME Groups | JAS-101#biome-groups]]
* [[ LIVING Groups | JAS-101#living-groups]]
* [[ World Global Properties | JAS-101#world-global-properties]]



## Biome Blacklist
Inside the main JustAnotherSpawner folder are the first set of files, some are global in nature while others are simply informative, used internally, or there just to make you wonder why. :)
Found in BiomeBlacklist.cfg. JAS uses this to allow users to determine if they don't want JAS to work with a biome or set of biomes.  Every Biome should be listed here. Any biome in this list set to TRUE tells JAS to NOT control spawns in that biome. So the spawnlist will NOT be emptied and whatever mods you have installed that call for entity spawning will be performed by that mods specs not JAS'. This is useful to make a biome or set of biomes behave differently or in the case of mods that don't need JAS intervention like Twilight Forest to let that mod do all the spawning.  

The following line tells JAS to control spawning in the Aether biome as indicated by the "false" statement.

```
"BLACKLIST": {
  "net.aetherteam.aether.worldgen.BiomeGenAether.Aether": false,
}
```
IF a biome is not present, this should be a red flag. I would go to the forum and post. This will allow you to get help and that in turn will cause the author to possibly adjust the mod and/or make adjustments to this wiki. 


## Global Properties
Found in GlobalProperties.cfg .  


**Global Settings**
The following is a Global property. You can globally tell JAS to sort entities in EH (EntityHandlers.cfg) and SLE (SpawnListEntries.cfg) by Biome or by Entity

```
  "Sort entities by biome": true,
```

**Vanilla Compatibility**
As JAS is an independent spawner, these options are intended to disable the vanilla system in a non aggressive way.

```
  "Turn gamerule spawning off on start": false, 
// Upon joining a world this will set the gamerule doMobSpawning to true
  "Empty vanilla spawnlists": true, 
// This will remove all entities from every biome spawnlist that is not blacklisted
  "Disable Vanilla Chunk Spawning": true, 
// Cancels the vanilla chunkSpawn event, preventing the vanilla system from performing chunk spawning
```

****Spawning ****
Spawning in Minecraft works through "ranges". 
Inside 16 blocks mob spawners activate (this is the type of spawning JAS does NOT work for).

16 - 32 blocks away mobs spawn randomly

32 - 128 blocks away mobs don't move when spawned and despawn randomly

128 + mobs despawn instantly

Keep all that in mind as you determine how far away you want mobs to spawn.


These options set properties of the spawner itself.

```
 "Spawner Tick Spacing": 10,
  "Distance (in Chunks) to perform entity spawning": 8, 
  "Distance (in Chunks) to perform entity counting": 8, 
  "Generate Zero-Weight Spawn Entries": true 
```

**"Spawner Tick Spacing": 10,** <--How many game ticks to put in between JAS ticks.  Imagine adding the amount here 
                          to ALL tick amounts in JAS instead of going to each place and adding that amount.
                          It can help if JAS is overloading your system with tick requests or you just want to
                          experiment by adding tick time to all entries quick and easy. More on this in JAS 103

**"Distance (in Chunks) to perform entity spawning": 8,**<--this would put mobs spawning at 128 blocks 
                  away which is the maximum for spawning so if you move away, any mobs that spawned 
                  at the 128th block will instantly despawn.

**"Distance (in Chunks) to perform entity counting": 8,** <--This would be what JAS uses to determine 
                  if caps are met so if you set this closer than the spawning distance you would technically
                  have more mobs than your caps have accounted for.

**"Generate Zero-Weight Spawn Entries": true** <---In SpawnListEntries, mobs are listed with their allowable 
spawning biomes. In that list are entries to determine the "weight" of the spawns which is the percent of 
that mob vs other mobs allowed to spawn in that biome given the cap (mouthful there). If true, weights 
don't matter and only Minecraft knows what it uses to determine what spawns and how much. Since JAS 
controls the spawning of other mods, this being allowed could simply tell JAS to use the original mods 
system or requirements for spawning.



## Imported Spawnlists
JAS imports settings from the vanilla spawnlist. ImportedSpawnlists.cfg is a printout of the spawnlist JAS imports to use as default values. It is an output provided for user benefit. Editing this file has no effect and will be overwritten the next time JAS loads.


## Logging
Found in LoggingProperties.cfg

```
  "SPAWNING":	    // Toggles whether spawning is logged
  "DEBUG":	    // Toggles debug logging
  "SPAWNING_NAME":  // Toggles whether the entity name is included in the spawning log data
  "SPAWNING_TYPE":  // Toggles whether the entity type is included in the spawning log data
  "SPAWNING_POS":   // Toggles whether the enitty pos is included in the spawning log data
  "SPAWNING_BIOME": // Toggles whether the biome is included in the spawning log data
```

## Save Config
Found in SaveConfigGson.cfg in the WorldSettings folder. Controls where world data is saved for each playable world and how the data is formatted. Two worlds can have the same 'savename' (and thus share the same settings files).

```
{
  "DefaultProfile": { 			// Default Profile
    "Save_Folder_Name": "DEFAULT",      // Folder name under WorldSettings where configuration data is loaded/saved
    "Use_Universal_Entity_CFG": false,	// Whether livinghandler and spawnlistentry data is stored in a single file or split based on modID
    "Sort_Creature_By_Biome": true	// Whether spawnlist data is sorted by Biome-Type-Entity or Type-Entity-Biome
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

## Creature Types
Creature Types can be customized via the CreatureType.CFG. Each field has its own line under the type name, as below.

```
"TYPE_NAME": {
  "Spawn Rate": 1, 
  "Spawn Cap": 15, 
  "Chunk Spawn Chance": 0.0, 
  "Spawn Medium": "air", 
  "Iterations Per Chunk": 3, 
  "Iterations Per Pack": 4, 
  "Spawn Tag": "!solidside(1,{0,0,0},{0,-1,0})||liquid({0,0,0},{0,0,0})||normal({0,0,0},{0,0,0})||normal({0,0,0},{0,1,0})||!opaque({0,0,0},{0,-1,0})", 
  "Default Biome Cap": -1, 
  "Biome Caps": {} 
},
```
**"Spawn Rate"**: 1, // Integer that determines how often this type of entity will spawn in game ticks

**"Spawn Cap"**: 15, // Integer that determines the max amount of this entity that can spawn passively

**"Chunk Spawn Chance"**: 0.0, // 0 = never and 1 = always try to spawn entity on new chunk being generated.

**"Spawn Medium": "air"**, // The material the spawn block must be for this entity to spawn

**"Iterations Per Chunk"**: 3, // Integer that determines number of spawn attempts see [[ Iterations per Chunk | JAS-102#iterations-per-chunk ]]

**"Iterations Per Pack"**: 4, // Integer that determines number of spawn attempts see  [[ Iterations per Pack | JAS-102#iterations-per-pack ]]

**"Spawn Tag"**: "!solidside(1,{0,0,0},{0,-1,0})||liquid({0,0,0},{0,0,0})||normal({0,0,0},{0,0,0})||normal({0,0,0},{0,1,0})||!opaque({0,0,0},{0,-1,0})", // see [[spawn tags | JAS-201#spawn-ths ]]

**"Default Biome Cap"**: -1, // Default biome cap, -1 being non existent. A Biomecap is a cap over a 3x3 chunk square

**"Biome Caps"**: {} // Set biome cap for specific biomes


## EntityHandler
In a previous section we covered the SaveConfigGson.cfg, in this file there is a line.
"Use_Universal_Entity_CFG": **false**, <---setting this to false causes each mod with mobs to create its own separate cfg file in the EntityHandler folder. This means that animals+ will have its own cfg for its own mobs, BOP will have its own.

if "Use_Universal_Entity_CFG": **True**, <---setting this to true causes ALL mods with mods to be put in a singel cfg file called **Universal.cfg**. there is NO difference in the function of the file in either format. I personally prefer the latter as it makes searching easier.

EntityHandler's hold spawn data for each entity, including whether JAS should take control or if it should spawn depending on the mod it belongs to. E.g. some mods have their own spawning system built in and that means they will handle their own mobs unless you tell JAS to do it. For an EntityHandler to have JAS handle the entity (hence entityhandler) the 'shouldSpawn' field must be true and the entityType must not be set to a valid group like MONSTER.

### Basic Entity Groupings
Strictly speaking an entity could belong to multiple handlers. This is discouraged unless the effect is understood.

1. An Entity should belong to only a single group (a group can contain any number of entities). There are two guidelines to remember
2. If an Entity that belongs to multiple groups:
	a. each group should have the same entity type (i.e. CREATURE, MONSTER, etc.)
	b. tags should only be applied to one of group

### Advanced Entity Groupings
It is of course possible for and entity to belong to more than one group. One must understand the purpose of both the groups and entities relationship.

A) Groups for a common set of rules and conditions for ALL entities that belong to that group and the group settings tell the group what to do to the entity is has named.

B) Entities that belong to a group are subject to the conditions and rules that affect the group but entities are NEVER "members" of a group.

e.g. If a skeleton belongs to 2 groups, BADGUYS and UNDEAD the skeleton is subject to the conditions and rules of both groups at the same time so if BADGUYS has a setting that says there can only be 2 skeletons in existence and UNDEAD says there can be 200 then if UNDEAD calls skeletons first it will allow 200 and then when BADGUYS calls it will then call to destroy 198 so there are 2 left. If the groups run in reverse order there will be 2 called for BADGUYS, then UNDEAD will call 198 more.

The end lesson is that in saying an entity belongs to a group is in fact incorrect. To belong to a group, each entity called by that group would need the group name as part of it. E.G. BADGUY.skeleton or UNDEAD.skeleton and this is not the case. THE GROUP MERELY DETERMINES WHAT SHOULD HAPPEN TO ALL ENTITIES LISTED AS THAT GROUP.  
Having tags to group that determine conditions like what type of weather or block is required can easily cause crashable conflicts. If one says spawn in the air and the other says spawn underwater, one will destroy the other depending on which order they are run and any multiple conditions can crash the game.

Of course, we need not mention that the skeleton belonging to multiple groups not only affects its spawning but despawning. ANY condition, requirement or rule set by the group affects all entities named by the group. 

Since JAS offers such control over spawning, as you learn how to use tags, create custom groups, use weights, etc. there is no known reason to put an entity in multiple groups. EVER :)

In [[JAS 102 | JAS 102]], we show you how to take a creature from MOC and change its name so it can belong to multiple groups but JAS treats each one as a different entity... Yeah, you can do that with JAS.

### Fields

Most of these fields are absent if empty and must be added by the user and populated with data to use.
```
"Creeper": {
  "Type-Enabled": "MONSTER-false",
  "Contents": [ 
	"Creeper"  
	           
  ],
  "Spawn Operand": "OR", 
  "Spawn Tag": "",
  "Despawn Tags": "",
  "PostSpawn Tags": "",
  "Entity Cap": "", 
  "Min Despawn Range": 60, 
  "Max Despawn Range": 60,
  "Despawn Age": 600, 
  "Despawn Rate": 30, 
  "Entity Cap": 20,
},
```
**"Creeper"**  <--the name of the entity we are working with

"Type-**Enabled**": "**MONSTER**-**false**",<--- enabled means JAS WILL take control. MONSTER is the group and false says don't spawn it so don't add it to spawn list for MONSTER

**Spawn Operand**   **OR** <---- Whether LH Spawn Tag is && (AND) or ||(OR) with SpawnListEntry.

**Spawn Tag** <---Sets conditions for spawning the entity (more in JAS 102)

**Despawn Tags** <---Sets conditions for despawning (more in JAS 102)

**PostSpawn Tags**<---Some entities can't be controlled until after they spawn (more in JAS 102)

**Entity Cap** <---Max number of this entity PERIOD, no matter how many chunks are spawned (more in JAS 102)

**Min Despawn Range** <--- Minimum range before being eligible for despawning.(more in JAS 102)

**Max Despawn Range** <--- Range this entity should instantly despawn at. (more in JAS 102)

**Despawn Age**<--- Minimum age before being eligible for despawning. (more in JAS 102)

**Despawn Rate**<---- Rate at which this entity should despawn once eligible. (more in JAS 102)

## SpawnListEntry
They control the biome speciifc spawnlist settings such as spawn weight, and min and max chunks spawns. The configuration files are found under `JustAnotherSpawner\WorldSettings\<saveName>\SpawnListEntries\` usually divided by modID.

### Fields
```
"SPAWN_LIST_ENTRIES": {
  "Aether": {
    "AMBIENT": {
      "Bat": {
	    "Weight-PassivePackMax-ChunkPackMin-ChunkPackMax":0-4-0-4", (see below)
 		"Spawn Operand": "OR", // Whether SpawnListEntry SpawnTags is && or || with EntityHandler SpawnTags.
		"Spawn Tag": "",  <---Sets conditions for spawning the entity (more in JAS 102)
		"PostSpawn Tags": "" <---Some entities can't be controlled until after they spawn (more in JAS 102)
	  }
    },
  }
}
```

## Structure Spawns
Structure spawns are configured via the StructureSpawns.cfg configuration file. Each structure has its own spawnlist of entities. They are edited in the same manner as biome spawn list entries. If a structure spawnlist is empty it defaults to the biome spawn list.


##BIOME Groups

We will give this particular file special attention in later sections. For here, we need only focus on how it relates to our friends' spawning locations.

Every Biome is listed here, or it should be anyway. Any mod that has a Biome will have that Biome listed here.  There are three sections to this which we cover in detail in [[JAS 103 | JAS-103#biome-groups]], they are the Biome Mappings which is the list of all biomes currently recognized by Minecraft given the mods you are running. This will show the entire biome as recognized by Minecraft.

"biomesoplenty.common.biome.overridden.BiomeGenBOPForest.ForestHills": "ForestHills",

Reads as ForestHills from the Biomes O Plenty mod. 

The second section is "Attribute Groups": and the third is "Biome Groups": and both can contain groups of biomes you can use to reference multiple biomes at one time (a.k.a. groups).  There are differences between the two sections and only Attribute Groups is prepopulated with groups. for now, we need understand that using groups to reference multiple biomes and work with groups of entities will be essential to creating a solid Minecraft experience. As such, it gets lots of detail later. Marvin for one is happy to know he can create a group of places where cows will spawn into a nice warm climate.

##LIVING Groups

Much like BIOME Groups, LIVING Groups is a list of every entity recognized by JAS. This can be an essential list to understand as it should be one of the first places to look if an entity is spawning when you think it should not. Does JAS even have control ? I know Marvin is excited to know this.

It also reads like the BIOME Groups section Biome Mappings. i.e.  "CreeperDespair": "MonsterGirlMod.CreeperDespair"

is the MonsterGirl mod for creeper called CreeperDespair.

There is also a little known section at the very end called "AttributeGroups" and it has similiar usage as the Biome Attribute groups. It allows you to group entities and set attributes for them, even if those entities belong to different "spawning" groups. In this fashion, Marvin and a Creeper can share similar attributes, even though the Creeper is hostile and clearly not EDIBLE. This also will be delved into in JAS 103

##World Global Properties

Our dear friend Marvin has come to the last piece of the puzzle in JAS. Not to say the other sections are not to be dissected even more, which they will be, but this is the last piece of the intoduction to JAS.

Fitting that we should end with a simple one, only 3 lines but they are very critical, especially if you run lots of mobs as it can be the difference between smooth running or lag that locks your computer up!

```
  "Min_Despawn_Distance": 24,
  "Instant_Despawn_Distance": 64,
  "Min_Despawn_Time": 300
```
  "Min_Despawn_Distance": 24, <----Just as it reads, what is the minimum distance from the player an entity can be 
                              before it is eligible to be despawned? 
                              Remember, between 16 - 32 blocks away mobs spawn randomly and from 32 - 128 they spawn
                              but don't move yet they still take up space on the spawn list and consume resources.

  "Instant_Despawn_Distance": 64, <-----What is the distance at which an entity can despawn INSTANTLY ? yeah, there
                              is a tag for instant despawn, but it is only effective if the entity also has a 
                              regular despawn tag as well. don't worry we will see all this in action.
  "Min_Despawn_Time": 300 <----Finally, what is the minimum amount of time before an entity is able to get on the 
                              despawn list?  There are factors to this as well, the entity or group can have 
                              separate despawn times, or there can be other settings or factors that can be set
                              to alter or negate this. 

Now....on to [[JAS 102 | JAS-102#jas-102]]

