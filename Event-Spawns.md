`Enabled as of Just Another Spawner v0.17.0`

Event spawns are MVEL expressions capable of spawning entities that are triggered at particular occasions that occur while playing Minecraft. Similar to how Chunk spawning occurs whenever a new chunk generates, users may cause special spawns to occur at specific events. Chunk spawning is not considered an event spawn.

Each event spawn entry consists of a TRIGGER and an EXPRESSION. The expression is an MVEL expression with different functions depending on which trigger is being called.

* [[Trigger | Event-Spawns#triggers]]
* [[File Format | Event-Spawns#file-format]]
* [[Living Death Functions | Event-Spawns#living-death-functions]]
* [[Crop & Tree Break Functions | Event-Spawns#break-crop-and-break-tree-functions]]
* [[Sleep Functions | Event-Spawns#player-sleep-functions]]
* [[Event-Spawns#spawnbuilder-functions]]

# Triggers

Triggers are what causes an action to occur, JAS recognizes a variety of triggers.

Trigger Value 	| Called When													|
---------------:|--------------------------------------------------------------:|
 LIVING_DEATH	| any entity dies												| 
 SLEEP			| a players click on a bed to attempt sleep 					| 
 BREAK_CROP		| a block is broken that is an instance of the IGrowable 		| 
 BREAK_TREE		| a block is broken that is a BlockLog or wood		 			| 

Event Spawns. Ability to spawn entity upon certain conditions being triggered. Currently 'LIVING_DEATH', 'SLEEP', 'BREAK_CROP', and 'BREAK_TREE'.

# File Format
Configured under folder EventSpawns in WorldSettings. Any fileaname with a .CFG extention will work. File consists of array of elements each containing two fields TRIGGER and EXPRESSION. Trigger is when the expression will be evaluated. Expression determines what, if anything, will spawn.

i.e. 'Sleep' Trigger spawns Zombie within 5 blocks of player when he attempts to sleep. 'Living_Death' trigger spawns 2 zombies whenever one zombie dies.
```
[
  {
    "trigger": "SLEEP",
    "expression": "spawn('Zombie').offset(5)"
  },
  {
    "trigger": "LIVING_DEATH",
    "expression": "spawn('Zombie').offset(5).alsoSpawn('Zombie',0,0,0)"
  }
]
```

# Functions

## Living Death Functions
Access to common functions under the 'obj', 'lgct', 'util', 'wrld', and 'time' categories.

Return Value | Function Call and Arguments           	    | Purpose
------------:|---------------------------------------------:|-------------------:|
 boolean    | isPlayer() 									| Returns whether the Dead entity was a Player
 String 	| livingName()									| Returns whether the name of the dead entity
 boolean 	| isDamageSource(String desiredDamageSource)	| Checks if the damage source was the one provided: i.e. inFire, onFire, lava, inWall, drown, starve, cactus, fall, outOfWorld, generic, magic, wither, anvil, fallingBlock, mob, player, arrow, thrown, indirectMagic, thorns
 boolean 	| isProjectile()								| Checks if the damage source was a projectile
 boolean 	| isExplosion()									| Checks if the damage source was is explosive
 boolean 	| isFireDamage()								| Checks if the damage source was fire
 boolean 	| isMagicDamage()								| Checks if the damage source was magic
 SpawnBuilder| spawn(String entityMapping)					| Create a Spawn object that JAS uses to spawn an entity must be on the last line or call 'return spawn(...'

## Break Crop and Break Tree Functions
Access to common functions under the 'obj', 'lgct', 'util', 'wrld', and 'time' categories.

Return Value | Function Call and Arguments           	    | Purpose
------------:|---------------------------------------------:|-------------------:|
 String      | blockName() 									| Name of block
 boolean 	 | blockMeta()									| Meta value of block
 int 	 	 | isMaterial(String materialName) 				| If Block is specified material
 String	 	 | material()									| Name of current material
 boolean 	 | isBlock(String blockName)					| if Block is provided name
 boolean 	 | isBlock(String blockName, int blockMeta)		| if Block is provided name and meta
 SpawnBuilder| spawn(String entityMapping)					| Create a Spawn object that JAS uses to spawn an entity must be on the last line or call 'return spawn(...'

## Player Sleep Functions
Access to common functions under the 'obj', 'lgct', 'util', 'wrld', and 'time' categories.

Return Value | Function Call and Arguments           	    | Purpose
------------:|---------------------------------------------:|-------------------:|
 boolean     | sleepResultOk() 								| If sleep attempt result is OK
 boolean 	 | sleepResultNotSafe()							| If sleep attempt result is NOT_SAFE
 boolean  	 | sleepResult(String result)					| Check if sleep attempt result matches provided string
 EnumStatus  | getResult()									| Sleep attempt result OK, NOT_POSSIBLE_HERE, NOT_POSSIBLE_NOW, TOO_FAR_AWAY, OTHER_PROBLEM, NOT_SAFE;
 SpawnBuilder| spawn(String entityMapping)					| Create a Spawn object that JAS uses to spawn an entity must be on the last line or call 'return spawn(...'

## SpawnBuilder Functions
The object returned by the spawn(...) function is a special class that allows multiple functions to be called on it in a row. i.e. in the expression spawn('Zombie').offset(5).alsoSpawn('Zombie',0,0,0) both functions offset and alsoSpawn are functions of SpawnBuilder.

Return Value | Function Call and Arguments           										    | Purpose
------------:|---------------------------------------------------------------------------------:|-------------------:|
 SpawnBuilder| offset(int radius)																| Randomly moves the spawn point within the XZ within a radius of 5 blocks
 SpawnBuilder| offset(double spawnPosX, double spawnPosY, double spawnPosZ)						| Moves the spawn point by the values provided
 SpawnBuilder| alsoSpawn(String entityMapping, double offsetX, double offsetY, double offsetZ)	| Spawn an additional entity at an offset of the original