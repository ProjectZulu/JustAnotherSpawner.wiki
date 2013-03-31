`This page is a WIP.`

"Spawning refers to players and mobs being created and placed in the game world." - Minecraft Forum Wiki

When talking about spawning, we need to be clear what spawning we are talking about. Spawning can refer to a wide variety of vanilla activity i.e. spawn eggs, item drops, slime's splitting, etc. What we refer to as the spawn system is that part of Minecraft that spawns entities without interaction; not through blocks, items, players, or other entities.

The spawning system has two modes: Passive spawning and Chunk Spawning. Passive spawning occurs every so many ticks; this is what is responsible for the majority of spawning in Minecraft. For example, this is responsible for spawning zombies at night or bats underground. Chunk spawning is only done when the first time a chunk is generated.

The spawning system works by dividing entities into categories with their own spawn cap and spawn rate. Then each attempt to spawn creatures within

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

## Passive Spawning
Passive Spawning, as noted above, accounts for almost all mobs you encounter on a regular basis. The flow during a passive spawning spawning is:

1. Random location in chunk is selected
2. Check if creature type allows / considers location valid
3. Random creature to spawn
4. Check if creature thinks location is valid
5. If Number of This creature that have been spawned in this cycle are less than max pack size, try to spawn another of this creature.

###Properties
* Max Pack Size
<br> As hinted at above, this property sets the maximum amount of entity that will spawn in a single passive spawn pass. This effectively means that it controls the density of the spawned entities.


## Persistence & Despawning
In order to allow for a 