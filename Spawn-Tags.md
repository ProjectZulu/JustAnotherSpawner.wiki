##Marvin and Pete escape the Chuckenator

Like any good cow and pig, our friends don't want to be food for a Zombie, or spawned inside a wall, or even in the wrong biome. Really, spawn tags can make or break a Minecraft experience. Anyone that has had high hopes for a server and found only shame and ruin can understand.

Spawn Tags are just that "tags" about "spawning". how, where, why, when, how often, etc. You can set conditions for spawning, conditions for despawning and together they make an entire life cycle of fun or chaos.

One of the most common themes in the forum revolves around using spawn tags, specifically the solidside as it looks like an alien transmission to the untrained eye. Just look.

"Spawn Tag": "!solidside(1,{0,0,0},{0,-1,0})||liquid({0,0,0},{0,0,0})||normal({0,0,0},{0,0,0})||normal({0,0,0},{0,1,0})||!opaque({0,0,0},{0,-1,0})"

It might be alien code, really! of course, anyone that understands that line might actually be wondering why CD let this idiot mess with the wiki ;)

We need to first understand the commands used, those lines, ampersands, exclamations and so on have meaning, and we want to understand how JAS interprets them.

* [[Spawn Tag Elements | Editingspawntags#spawn-tag-elements ]]
* [[Behaviors | JAS-201#behaviours ]]
* [[Blocks are Real | JAS-201#blocks-are-real ]]
* [[BlockFoot | JAS-201#blockfoot ]]
* [[Solidside or soggyside | JAS-201#solidside-or-soggyside ]]
* [[Liquid, Normal, Opaque | JAS-201#liquid-normal-opaque ]]

###Spawn Tag Elements
**Spawn Tag.**  Well, we pretty much got this from previous sections, or do we ? 

REMEMBER: JAS's mentality when interpreting instructions is....


####Common Elements used in tag lines

0 = DOWN  
1 = UP  
2 = NORTH  
3 = SOUTH  
4 = WEST  
5 = EAST 

**INTEGER** elements are simply a number i.e. 1

**BOOLEAN** True and False are reserved keywords **true** and **false** respectively

**==** Equality operator, to compare if two numbers are equal i.e. sky()==true

**Not** operator, to reverse a boolean value is ! i.e. !sky()

**OR** operator is simply || i.e. solidside(1,{0,0,0},{0,-1,0})||liquid({0,0,0},{0,0,0}).

**AND** operator is simply && i.e. solidside(1,{0,0,0},{0,-1,0})&&liquid({0,0,0},{0,0,0}).

Strings are marked using Single quotation marks '' i.e. 'Skeleton'.

Arrays are marked using by curly opening and closing braces and a comment between each element i.e. Three integer elements would be {1,2,3}


Access to the following methods are provided and accessed in the form "Spawn Tag": "sky()". If a specific size array is marked with the form [N] where N is the number of values required. If unlimited it will say N. Typically 3 and that means X,Y,Z coords/range/offsets. If 2 it would mean min/max or X/Z (i.e. biomes which are same no matter Y).


### Behaviours
Tags can be attached to [[Creature Types | JAS-101#creature-types]], [[Living Handlers | JAS-101#entityhandler]], and [[Spawn List entries | JAS-101#spawnlistentry]]. The behaviour effected depends on the field the tag is attached to. Each entry type does not support all of the aforementioned behaviours.

The following is an overview of the tags. Beginners will want to start at the [Example configuration files](https://github.com/ProjectZulu/JustAnotherSpawner/wiki/Example-Configuration-Files) for in-depth explanations with examples.

|Entry Type        | Field                   | Rtn Value     | Effect                                                                 |
|:----------------:|------------------------:|--------------:|--------------------------------------------------------------------------------------------|
|CreatureType      | "Spawn Tag"             | Boolean [***] | Whether Entity of the TYPE's spawning should be interrupted. i.e SPAWN entity unless EXPRESSION is TRUE
|LivingHandler     | "Spawn Tag"             | Boolean [***] | Whether Entity's spawning should be interrupted. i.e SPAWN entity unless EXPRESSION is TRUE [**]
|                  | "Despawn Tags"          | Boolean [***] | Whether Entity's despawning should be interrupted. i.e DESPAWN entity unless EXPRESSION is TRUE
|                  | "PostSpawn Tags"       | Boolean [***] | Used to writeNBT data after immediately after an entity is spawned [*].
|                  | "Entity Tags"           | Boolean [***] | Used to writeNBT data after immediately after an entity is spawned [*].
|                  | "Entity Tags"           | String  [***] | Overrides what Entity this LH should spawn. Expects a String value, a JAS entity mapping.
|SpawnListEntry    | "Spawn Tag"             | Boolean [***] | Whether Entity of the this BIOMEGROUP's spawning should be interrupted. i.e SPAWN entity unless EXPRESSION is TRUE [**]
|                  | "PostSpawn Tags"       | Boolean [***] | Used to writeNBT data after immediately after an entity is spawned [*].

`[*]`  : Note that writeNBT can be done during the Spawn Tag for MOST entities. MoCreatures entities were the reason this capability was added.

`[**]` : LivingHandler and SpawnListEntry conditions are combined with either OR or AND depending on the value of the LivingHandler "Spawn Operand"

`[***]`: Absent if empty

### Behaviour examples

| # | Example Tag             | Interpretation  |
|:-:|------------------------:|----------------:|
| 1 | "Spawn Tag": "true"     | Entity should spawn
| 2 | "Spawn Tag": "false"    | Entity should not spawn
| 3 | "Spawn Tag": "sky()"    | Entity should spawn unless it can see sky
| 4 | "Spawn Tag": "!sky()"   | Entity should spawn unless it can see not sky


###Blocks are Real

####Definition

''boolean block(String[N] blockKeys, Integer[3] searchRange, Integer[3] searchOffsets)''<br />
''boolean block(String[N] blockKeys, Integer[N] metas, Integer[3] searchRange, Integer[3] searchOffsets)''

* '''String[N]''' means JAS expects to receive N names (no limit, you decide) specified in an array: surround your list of block names with {}, enclose each separate name within single quotes and separate with commas. The last item should not have a comma after it. See examples below.

* '''Integer[3]''' means JAS expects to receive exactly 3 numbers (your search ranges, on the X, Y and Z axes) in an array. Do not enclose numbers in quotes.

* '''blockKeys''' refers to the name of any Minecraft blocks. For vanilla block names, check the Minecraft wiki  [Blocks page](http://minecraft.gamepedia.com/Blocks).
** Modded blocks are also accepted in the usual format ''modname:blockname''.

* '''metas[N]''': optional. If you need to refer to a specific block value via its metadata, specify it in an array; put down 1 value required per block name, in the same order.

* '''searchRange''' is how far away you want to check ''both in forward and reverse direction''. For example, specifying {1,2,3} here means JAS will check 1 blocks in front and behind = total 2 on the X axis, 2 blocks up and down = 4 blocks on the Y axis, 3 blocks left and right, total 6 on the Z axis.
** searchRange can be 0 for all 3 axes, which tells JAS to only check the single block in which a mob is located.
* '''searchOffsets''' moves the search sphere defined above by a number of blocks in the direction specified. This can be useful to avoid checking belowground or aboveground, for a surface-dwelling mob.
** searchOffsets can be 0 for all 3 axes, which tells JAS to center the check on the mob itself.

####Examples

* block({'glass'},{8,8,8},{0,0,0})
** Search for glass within in a sphere 8 blocks wide (in each direction) centered on the mob.
* block({'fence','nether_brick_fence'},{8,1,8},{0,0,0})
** Search for those 2 types of fence up to 8 blocks away front/behind, left/right (X and Z axes), and 1 block up/down (Y axis), again starting centered on the mob.
* block({'leaves','leaves2'},{0,3,0},{0,3,0})
** Search for leaves up to 6 blocks ''above'' the mob: the search will occur for 3 blocks up/down as specified in searchRange (6 blocks total), but the zone being checked starts 3 blocks above the mob.

###BlockFoot

####Definition

''boolean blockFoot(String[N] blockKeys)''<br />
''boolean blockFoot(String[N] blockKeys, Integer[N] metas)''

* See [[Blocks are Real | JAS-201#blocks-are-real ]] for an explanation of expected parameters and types.

####Examples

* blockFoot({'dirt','BiomesOPlenty:driedDirt','grass','sand','stone','cobblestone'})
** Checks that the mob is, or would be standing on any of these blocks.

* !blockFoot({'dirt'},{2})
** Checks that the mob is/would '''not''' be standing on podzol.



###Solidside or Soggyside
That sounded so much better in my head!  
Marvin is a cow of course and certainly wants to make sure the 2 blocks he needs to spawn on are solid and he is not 100 blocks in the air above them.

There are many other commands as we will soon discover, but solidside is the most commonly used, asked about in the forum. Remember, this is in reference to spawn tag so we are creating a condition in reference to what would be the spawn point. As such all the results are in reference to that spawn point. Don't worry if that is confusing, how do you think Marvin went mad ?

The format for solidside is as follows.

* boolean solidside(Integer side, Integer[3] searchRange, Integer[3] searchOffsets). 

-----Boolean solidside(--------1-------,-----------{2,3,4}-------------,----------{0,-3,0}-------------)

We break the line down as follows.

**boolean** - result type being looked for (true or false)

**solidside** - look for a solid side of a block

**Integer side**, - Which side of the block are we checking to see if it's solid (1 = up, or top)

**{x,y,z} searchrange** - … How far on each axis to search (from the **spawnpoint*). 2 on the x axis, which
                          is in both directions so a total of 4 (2 in front and 2 behind)
                          3 on the y axis for a total of 6 (3 up and 3 down)
                          4 on the z axis for a total of 8 (4 left and 4 right)      

**{x,y,z} searchOffsets** - The offset location of the **spawnpoint** This is essentially moving the spawnpoint
                            so the searchrange would actually be moved (not to spawnpoint, remember we are 
                            looking for a block with a solid top) so the spawnpoint remains the same, but
                            we are adjusting the ranged that it will be looked for by...
                            0 blocks on the x 
                            -3 blocks on the y (3 blocks down)
                            0 blocks on the z 

So the above example would encompass 18 blocks in its search for this block with a solid top and it would not use the spawnpoint as its center but 3 blocks below the spawnpoint. 







###Liquid - Normal - Opaque

####Definition

''boolean normal(Integer[3] searchRange, Integer[3] searchOffsets)''<br />
''boolean liquid(Integer[3] searchRange, Integer[3] searchOffsets)''<br />
''boolean opaque(Integer[3] searchRange, Integer[3] searchOffsets)''<br />


* '''Normal''' is one of several block properties. By default, normal means the block is opaque, is rendered visually as a standard block, and does not supply power. This property can be changed by modders however, and its value for modded blocks may not be coherent with what it means for vanilla Minecraft.

* '''Opaque''' checks whether a block is defined as completely opaque or not internally, rather than visually. For example, while texture packs can change a block's appearance, they cannot alter properties defined by a mod author; the authors decide if their blocks are truly opaque or not. Refer to your mod documentation/forums for more info on modded block properties.  

* '''Liquid''' checks if a block is actually a liquid: water, lava, Buildcraft oil/fuel, any other modded liquids are probably included (check with your mod documentation in case of doubt.) 

* See [[Blocks are Real | Jas-201#blocks-are-real ]] for an explanation of expected parameters and types.

####Examples

* normal({0,0,0},{0,1,0})
** Checks if the single block above the mob's location is a normal cube.

* liquid({0,0,0},{0,0,0})
** Checks if the mob is currently standing in 1 block of liquid.

* opaque({0,0,0},{0,-1,0})
** Checks if the block located 1 below the mob is completely opaque.


