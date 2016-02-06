This section outlines the basic principles of spawning, mostly vanilla but some terms and properties of JAS thrown in. Users should be aware of the following to successfully understand and use JAS: they include **EntityTypes**, **Passive Spawning**, **Chunk Spawning**, **despawning**, and **persistence**. For those that understand these concepts, you may wish to skip to [[JAS 101 | JAS-101]].

For those wanting to really understand the spawning system that JAS works with, reading the [[Minecraft Wiki Spawning Article| http://www.minecraftwiki.net/wiki/Spawn]] will provide an additional base for learning and give you more knowledge to work from. It is alswo good reading :)

Minecraft refers to spawning as placing both players and mobs into the game world. When JAS talks about spawning, it refers specifically to the part of Minecraft responsible for "Spawning" entities **WITHOUT** interaction. This means no spawners, blocks, mod items or from players or even other entities.

The spawning system has two modes: **Passive spawning** and **Chunk Spawning**. 

**Passive spawning.** First, this occurs every so many **Game Ticks**, which is a measurement of time (.o5 seconds) and the number of Game Ticks is determined by the group an entity belongs to, which we will cover in detail in [[JAS 101 | JAS-101]].  Second, and most importantly; for understanding what spawning we are talking about, is that Passive Spawning is responsible for the majority of spawning in Minecraft. It is Passive Spawning that is responsible for spawning zombies at night or bats underground. 

**Chunk spawning.** Is only done the first time a chunk is generated, not to be confused with reloaded. So when you FIRST enter a new area and cause chunks to be generated for the FIRST time, entities are "chunk spawned". When you leave the area and return, causing Minecraft to **reload** those chunks again, NO "chunk spawning" occurs because the chunk is only reloading not **regenerating**. Passive spawning still occurs as the game ticks match the rates set to the groups or individual entities (which we also cover under [[JAS 101 | JAS-101]]).

Also, as you move back to an area once occupied and the chunks are reloaded, you are also moving away from other chunks, causing entities to also despawn. This in turn frees up space on a given spawn list, other mobs can now spawn. This is still not chunk spawning though spawning is taking place in this reloading chunk(s).

The spawning system works by first creating a "spawn list"; which is a list of entities allowed to spawn based on the group the entity belongs to, the biomes it can spawn in and its own spawn "weight" (how likely it will be chosen to spawn over other entities in the same group, etc). Then the spawning system checks the maximum number of allowable entities allowed based on the groups spawn cap and how many already exist. Lastly, the chosen entity is attempted to be spawned, and if a suitable block or set of blocks are found it will be spawned. If failed, the process is repeated the next time the Game Tick matches the group tick count, called a Spawn Cycle.

* [Types of Entities](#categories)
* [Passive Spawning](#passive)
* [Chunk Spawning](#chunk)
* [Despawning](#despawning)
* [Structure Spawning](#structure)

<a name="categories"></a>
### Creature Types (or groups)
The vanilla spawning system has 4 groups every entity belongs to in order to be able to spawn; **MONSTER**, **CREATURE**, **AMBIENT**, and **WATERCREATURE**. When adding mods it is possible for entities to not belong to any creature category, which would cause the entity to either not spawn or the mod to which it belongs to take over the spawning of the entity which can cause **mob spamming** (covered in JAS spawning). JAS has 2 additional groups, **UNDERGROUND** and **OPENSKY**. Users can also create their own groups as well.

####Properties
##### Spawn Cap
The Spawn cap controls the maximum number of mobs allowed from any given group. For example, the MONSTER group has a max cap of 70 (which can be changed). Minecraft does not use a straight forward formula for entity spawning, meaning a spawn cap of 25 for AMBIENT is more of a close proximate. there could be 22 or 28. This is party due to the way mobs spawn in, different tick counts and other variants covered in JAS 101 and JAS 102.

What this means in the real world is that using JAS allows any extra entity spawns to be negligible, so setting MOC sharks to 3 might yield 4 and if your then also causing more chunks to be GENERATED then chunk spawning will occur as well, and you MAY get the chunk spawns added to your total until the despawn cycle occurs at which point all loaded entities will be counted and excess mobs removed as long as they are at a "despawn" range (this also covered under JAS 101).
<br> On a multiplayer server, it counts all chunks loaded within a certain distance of all players. Each chunk, however, is only counted once. If multiple players are standing within the same area there are fewer loaded chunks than if the players are standing far apart.

#### Spawn Rate
The Spawn rate sets how often the spawn cycle is processed for the given group.

#### Default Values

Categories   | Spawn Cap   | Spawn Rate [Every X Ticks] | Special Condition       |
-------------|-------------|----------------------------|-------------------------|
Monster      | 70          | 20 Ticks per Second        | Regular
Creature     | 10          | Every 400 Ticks            | Regular
Ambient      | 15          | 20 Ticks per Second        | Regular
WaterCreature| 5           | ?                          | Spawn block: at and below is liquid and above is not normal
Underground  | 10          | 1 Ticker per Second        | Regular && Cannot See Sky
OpenSky      | 10          | 1 Ticker per Second        | Regular && Can See Sky

Regular = Spawn block: below is solid on top and opaque; block at spawn is non liquid or normal; and block above is normal;

<a name="passive"></a>
## Passive Spawning
Passive Spawning, as noted above, accounts for almost all mobs you encounter on a regular basis. The flow during a passive spawn cycle is:

```
  For each **GameTick**
    Exit loop if no EntityTypes are ready to go (X ticks based on CreatureType.CFG)
      Count Entities in World & Determine chunks for spawning; noting number of each EntityType and # of each EntityClass
	For each EntityType
	  If #EntityType < Group Cap
	    For each Spawnable Chunk
		  Select Starting Position for spawning
		  Exit loop if EntityType spawn rules cannot spawn at position
		  For iterationsPerChunk
		    Select position randomly near Start Position
			Exit loop if biome is blacklisted
			Exit loop if within 24 blocks of server spawn or near player
			Select entity to spawn from spawnlistentry for the current Biome and EntityType
			If Entity LivingHandler and SpawnListEntry can spawn at location
			  Spawn Entity in world
			  Trigger post spawn tags
			  Iterate entity counter
			  GoTo next eligible chunk if Number of this entity spawned this loop greater than maxPackSize
```

#### Properties
* Max Pack Size
This property sets the maximum amount of entities that will spawn in a single passive spawn pass in groups called "Packs". Think of a pack of wolves, which is a certain number of wolves standing close together (a group).  This effectively controls the density of the spawned entities.

<a name="chunk"></a>
## Chunk Spawning
When a new chunk is generated, chunk spawning occurs. As stated earlier, this ONLY occurs upon a chunk being generated, not reloaded. In vanilla these only occur for the Creature Spawn Group (though these can occur for any EntityType if configured via JAS CreatureType.CFG). The idea is that Creatures are persistent (never despawn) with a very slow respawn cycle (~20 sec) so to create a world that is not empty some creatures are placed into the world on creation.
What is a chunk. A "Chunk" consists of an area 16 blocks wide, 16 blocks long and 128 blocks deep for a total of 32,768 total blocks. This is important when determining mob spawning as mobs and their respective caps are affected by how many chunks are allowed to have spawns. 
The JAS 101 section explains its affects in greater detail, for now just remember that if you were to allow entities to spawn 8 chunks away, that would be 128 blocks away in every directions (still only 128 blocks deep).

#### Properties
* Min and Max Chunk Pack Size

This pair of properties sets the minimum and maximum amount of the entity that will spawn in a single **CHUNK** spawn pass. In other words, this determines the minimum and maximum size of the PACK when a chunk is created, not to be confused with the MAX PACK SIZE from above which also spawns packs. This does the same thing but ONLY when the CHUNK is CREATED. The number to be spawned is a random number between the min and max. Note that the minimum is not a hard guarantee, as it is subject to being able to find a suitable location inside the chunk. Though since a fair number of attempts are performed it is not unlikely.

<a name="despawning"></a>
## Persistence & Despawning
Most Entities in Minecraft after a certain period of time, have a **chance** to despawn (cease to exist, poof). This allows for a variety of entities to spawn while not overwhelming the users computer and world with an infinite amount of entities.
Spawning Ranges are covered under JAS 101 as they tie directly into one of the many features of JAS. Control.

### Persistence
There are a few entities that do not despawn. There are two traditinal ways this is achieved. The first is using an NBTag "persistenceRequried" which can be set via an NBT editor. The second is through the entity itself by the modder via the canDespawn() method. JAS utilizing a [[ tag system | Tags-(Old-System,-Before-1.7.10)]] to allow users to overwrite the modder specified despawn method.

### Despawning
Assuming an Entity is allowed to despawn at all, its ability to do so is based on each age and distance to any player. Essentially, when an entity gets old (age > 600 ticks), and is farther than 32 blocks away, there is a 1 in 800 chance it will despawn. If the entity is within 32 blocks of a player, its age is set to 0. Most of these values can be configured via the WolrdGlobalProperties.cfg found.
.minecraft>config>JustAnotherSpawner>WorldSettings>BASIC>DEFAULT.
```
{
  "FILE_VERSION": "1.0",
  "Min_Despawn_Distance": 32,  <---Min distance before entity is eligible for regular despawn*.
  "Instant_Despawn_Distance": 128,  <---Min distance before entity is eligible for instant despawn*.
  "Min_Despawn_Time": 600 <-----Time entity must be in despawn range before being eligible.
}
```

##### *unless entity is tamed or other special reason.

<a name="structure"></a>
## Structure Spawning
Structure spawning is a special form of [[Passive Spawning | Spawning-101#passive-spawning]] that occurs when the location an entity is spawning is a structure. At this special locations the default biome spawnlist is overridden and replaced with the structure spawnlist. Not all world gen features in the world are valid for this type of spawning and must be specifically designed for it. It is considered a SPECIAL SPAWN.

This is normally used to place special entities unique to world or biome at parts of the world that are unique, i.e. Structures. The most obvious example, is in the nether. Nether fortresses have their own monster spawn list independent of the rest of the nether consisting of Blaze, Zombie Pigman, Skeleton, and Magma cubes.
