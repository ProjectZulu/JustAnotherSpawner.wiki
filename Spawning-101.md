This section outlines the basic principles of spawning. Users should be aware of the following to successfully understand and use JAS, they include **EntityTypes**, **Passive Spawning**, **Chunk Spawning**, **despawning**, and **persistence**. For those that understand these concepts skip to the JAS specific spawning system.[[the page on the JAS spawner | JAS-Spawner]].


"Spawning refers to players and mobs being created and placed in the game world." - Minecraft Forum Wiki

When talking about spawning, we need to be clear what spawning we are talking about. Spawning can refer to a wide variety of vanilla activity i.e. spawn eggs, item drops, slimes splitting, etc. What we refer to as the spawn system is that part of Minecraft that spawns entities without interaction; not through blocks, items, players, or other entities.

The spawning system has two modes: Passive spawning and Chunk Spawning. Passive spawning occurs every so many ticks; this is what is responsible for the majority of spawning in Minecraft. For example, this is responsible for spawning zombies at night or bats underground. Chunk spawning is only done when the first time a chunk is generated.

The spawning system works by creating a list in each biome for every spawn category. Then placed entities into each of these lists with their relative spawn rates (chance to spawn). For each category spawn cycle, the biome at the location is called and an entity chosen from the list for that category is attempted to be spawned.
* [Spawning Categories](#categories)
* [Passive Spawning](#passive)
* [Chunk Spawning](#chunk)
* [Despawning](#despawning)
* [Structure Spawning](#structure)

<a name="categories"></a>
## Entity Types
The vanilla spawning system has 4 types; Monster, Creature, Ambient, and WaterCreature. It is possible for entities to not belong to any creature category. JAS comes preprogrammed with the 4 vanilla types as well as Underground and OpenSky.

###Properties
#### Spawn Cap
<br>The Spawn cap controls the maximum number mobs of a type that are allowed to spawn. Whether more entities will be spawned is determined by the expression:
<br>`NumberOfEntity <= CategorySpawnFactor * #LoadedChunks / 256`
<br> On a multiplayer server, it counts all chunks loaded within a certain distance of all players. Each chunk, however, is only counted once. If mulitple players are standing within the same area there are fewer loaded chunks than if the players are standing far apart.
#### Spawn Rate
<br>The Spawn rate sets how often the spawn cycle is processed for the given category.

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
Passive Spawning, as noted above, accounts for almost all mobs you encounter on a regular basis. The flow during a passive spawning spawning is:

```
  For each ServerTick
    Exit loop if no EntityTypes are ready to go (X ticks based on CreatureType.CFG)
	Count Entities in World & Determine chunks for spawning; noting number of each EntityType and # of each EntityClass
	For each EntityType
	  If #EntityType < Type Cap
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

### Properties
* Max Pack Size
<br> As hinted at above, this property sets the maximum amount of entity that will spawn in a single passive spawn pass. This effectively means that it controls the density of the spawned entities.

<a name="chunk"></a>
## Chunk Spawning
Less prevalent than Passive Spawning as they only generate with a new chunk. In vanilla these only occur for the Creature Spawn type (though these can occur for any EntityType if configured via CreatureType.CFG). The idea is that Creatures are persistent (never despawn) with a very slow respawn cycle (~20sec) so to create a world that is not empty some creatures are placed into the world on creation.

### Properties
* Min and Max Chunk Pack Size
<br> As with Passive spawning, this pair of properties sets the minimum and maximum amount of the entity that will spawn in a single chunk spawn pass. This effectively means that it controls the density of the spawned entities. The number to be spawned is a random number between the min and max. Note that the minimum is not a hard guarantee, as it is subject to being able to find a suitable location inside the chunk. Though since a fair number of iterations are performed it is not unlikely.

<a name="despawning"></a>
## Persistence & Despawning
Most Entities in Minecraft after a certain period of time, have a chance to cease to exist: despawn. This allows for a variety of entities to spawn while not overwhelming the users computer and world with an infinite amount of entities.

### Persistence
There are a few entities that do not despawn. There are two traditinal ways this is achieved. The first is using an NBTag "persistenceRequried" which can be set via an NBT editor. The second is through the entity itself by the modder via the canDespawn() method. JAS utilizing a [[ tag system | Tags-(Old-System,-Before-1.7.10)]] to allow users to overwrite the modder specified despawn method.

### Despawning
Assuming an Entity is allowed to despawn at all, its ability to do so is based on each age and distance to any player. Essentially, when an entity gets old (age > 600 ticks), and is farther than 32 blocks away, there is a 1 in 800 chance it will despawn. If the entity is within 32 blocks of a player, its age is set to 0. Most of these values can be configured via configuration files.
```
if (this.entityAge > 600 && this.rand.nextInt(800) == 0 && distanceSQ > 1024.0D && this.canDespawn()) {
   this.setDead();
} else if (distanceSQ < 1024.0D) {
   this.entityAge = 0;
}
```

<a name="structure"></a>
## Structure Spawning
Structure spawning is a special form of [[Passive Spawning | Spawning-101#passive-spawning]] that occurs when the location an entity is spawning is a structure. At this special locations the default biome spawnlist is overridden and replaced with the structure spawnlist. Not all world gen features in the world are valid for this type of spawning and must be specifically designed for it.

This is normally used to place special entities unique to world or biome at parts of the world that are unique, i.e. Structures. The most obvious example, is in the nether. Nether fortresses have their own monster spawn list independent of the rest of the nether consisting of Blaze, Zombie Pigman, Skeleton, and Magma cubes.
