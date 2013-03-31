`This page is a WIP.`

"Spawning refers to players and mobs being created and placed in the game world." - Minecraft Forum Wiki

When talking about spawning, we need to be clear what spawning we are talking about. Spawning can refer to a wide variety of vanilla activity i.e. spawn eggs, item drops, slime's splitting, etc. What we refer to as the spawn system is that part of Minecraft that spawns entities without interaction; not through blocks, items, players, or other entities.

The spawning system has two modes: Passive spawning and Chunk Spawning. Passive spawning occurs every so many ticks; this is what is responsible for the majority of spawning in Minecraft. For example, this is responsible for spawning zombies at night or bats underground. Chunk spawning is only done when the first time a chunk is generated.

The spawning system works by creating a list in each biome for every spawn category. Then placed entities into each of these lists with their relative spawn rates (chance to spawn). For each category spawn cycle, the biome at the location is called and an entity chosen from the list for that category is attempted to be spawned.
* [Spawning Categories](#categories)
* [Passive Spawning](#passive)
* [Chunk Spawning](#chunk)
* [Despawning](#despawning)

<a name="categories"></a>
## Creature Categories
The vanilla spawning system has 4 categories; Monster, Creature, Ambient, and waterCreature. It is possible for entities to not belong to any creature category.
###Properties
* Spawn Cap
<br>The Spawn cap sets, obviously, the maximum number a particular amount of mobs are allowed. Whether more entities will be spawned is determined by the expression:
<br>`NumberOfEntity <= CategorySpawnFactor * #LoadedChunks / 256`
<br> On a multiplayer server, it counts all chunks loaded by all players. Each chunk, however, is only counted once. If mulitple players are standing within the same area there are fewer loaded chunks than if the players are standing far apart.
* Spawn Rate
<br>The Spawn rate sets how often the spawn cycle is processed for the given category.

Categories   | Spawn Factor| Spawn Rate [Every X Ticks] |
-------------|-------------|----------------------------|
Monster      | 70          | 20 Ticks per Second        |
Creature     | 10          | Every 400 Ticks            |
Ambient      | 15          | 20 Ticks per Second        |
waterCreatrue| 5           | ?                          |

<a name="passive"></a>
## Passive Spawning
Passive Spawning, as noted above, accounts for almost all mobs you encounter on a regular basis. The flow during a passive spawning spawning is:

1. Random location in chunk is selected
2. Check if creature type allows / considers location valid
3. Random creature to spawn
4. Check if creature thinks location is valid
5. If Number of This creature that have been spawned in this cycle are less than max pack size, try to spawn another of this creature.

### Properties
* Max Pack Size
<br> As hinted at above, this property sets the maximum amount of entity that will spawn in a single passive spawn pass. This effectively means that it controls the density of the spawned entities.

<a name="chunk"></a>
## Chunk Spawning
Less prevalent that Passive Spawning and not to be ignored are spawns that are generated along with a new chunk. In vanilla these only occur for the Creature Spawn type. The idea is that Creatures are persistant (never despawn) with a very slow respawn cycle (~20sec) so to create a world that is not emtpy some creatures are placed into the world on creation. 

### Properties
* Min and Max Chunk Pack Size
<br> As with Passive spawning, this pair of properties sets the minimum and maximum amount of the entity that will spawn in a single chunk spawn pass. This effectively means that it controls the density of the spawned entities. The number to be spawned is a random number between the min and max. Note that the minimum is not a hard guarantee, as it is subject to being able to find a suitable location inside the chunk. Though since a fair number of iterations are performed it is not unlikely.

<a name="despawning"></a>
## Persistence & Despawning
Most Entities in Minecraft after a certain period of time, have a chance to cease to exist: despawn. This allows for a variety of entities to spawn while not overwhelming the users computer and world with an infinite amount of entities.

### Persistence
There are a few entities that do not despawn. There are two traditinal ways this is achieved. The first is using an NBTag "persistenceRequried" which can be set via an NBT editor. The second is through the entity itself by the modder via the canDespawn() method.

### Despawning
Assuming an Entity is allowed to despawn at all, its ability to do so is based on each age and distance to any player. Essentially, when an entity gets old (age > 600 ticks), and is farther than 32 blocks away, there is a 1 in 800 chance it will despawn. If the entity is within 32 blocks of a player, its age is set to 0.
```
if (this.entityAge > 600 && this.rand.nextInt(800) == 0 && distanceSQ > 1024.0D && this.canDespawn()) {
   this.setDead();
} else if (distanceSQ < 1024.0D) {
   this.entityAge = 0;
}
```