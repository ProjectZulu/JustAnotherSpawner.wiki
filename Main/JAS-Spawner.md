This assumes you are vanilla familiar with the Vanilla Spawn system. If you are not please read [[Spawning 101]] and/or the [[Minecraft Wiki Spawning Article| http://www.minecraftwiki.net/wiki/Spawn]].

The system _works_ fundamentally the same as the one mentioned in [[Spawning 101]] with the primary difference  being the behind the scenes implementation. JAS is designed to be significantly more configurable with an emphasis on end users configuration.

Also see: [[Strucure Spawns | Structure-Spawns]], [[Biome Groups | BiomeGroups]], [[Configuration Breakdown | Configuration-Breakdown]]

## Categories
The four vanilla categories are recreated under JAS with identical naming; Monster, Ambient, Creature, and WaterCreature. It additionally adds two categories: Underground and Opensky. Spawncaps for each category are counted identically to the vanilla system with the exception that they are also counted as each entity is spawned; preventing runaway entity spawns. They will not stop an entire pack from spawning, as they are only checked at the beginning of the cycle and after an entity has been selected for spawning. Chunk spawned entities as normal do not check the caps ever.

Categories   | Spawn Cap   | Spawn Rate [Every X Ticks] | Special Condition          |
-------------|-------------|----------------------------|----------------------------|
Monster      | 70          | 20 Ticks per Second        |                            |
Creature     | 10          | Every 400 Ticks            | Fails without LOS with Sky |
Ambient      | 15          | 20 Ticks per Second        |                            |
waterCreature| 5           | ?                          |                            |
Underground  | 10          | 20 Ticks per Second        | Fail with LOS with Sky     |
Opensky      | 10          | 20 Ticks per Second        | Fails without LOS with Sky |

### Customizing Categories 
Living Categories can be customized via the CreatureType CFG located in `JustAnotherSpawner\WorldSettings\<saveName>\`. Each propery (spawn cap, chunk spoawning, and spawnrate) has its own line under the category name, as below. There is also the option to add [[tags | Tags]] to customize the experience further. See the [[Tags| Tags#entity-category]] page for a list of valid tags and how to use them.

```
####################
# opensky
####################

opensky {
    I:"Creature Spawn Cap"=10
    B:"Do Chunk Spawning"=false
    S:"Optional Tags"={spawn:!solidside,1,0,[0/-1/0]:liquid,0:normal,0:normal,0,[0/1/0]:!opaque,0,[0/-1/0]:!sky}
    I:"Spawn Rate"=1
}
```

### Adding Extra Categories
Extra categories are added by simply concating names, seperated by commas, together on the addition line. Upon config regeneration any groups not made will be added to the config.

```
####################
# extra categories
####################

"extra categories" {
    # Format: category name seperated by commas i.e. <CategoryName1>,<CategoryName2>
    S:Additions=
}
```

## LivingHandler
The living handler is an internal concept for the properties that are typically the responsibility of the entity to be spawned. LivingHandler entries have 2 default values: entity category and should spawn. Entity category controls the living category the entity will belong to (see above). Should spawns functions as a global toggle for spawning. To be eligible for spawning, the entity category must set to anything but NONE and should spawn set to true. Living handler also supports adding additional tags. See the [[Tags| Tags#living-handler]] page for a list of valid tags and how to use them.

### Entity Spawn Caps
`This Feature is Present as of JASv0.5.0`
<br>Entity Spawn Caps are fundamentally the same as the Category Spawn caps. When comparing the two caps, Category or Entity, the lowest is respected and represents the limiting reagent. The default cap, 0, means there is no cap and will spawn until the category cap is reached. 

Entity caps are checked during a spawn cycle after an entity is selected but before the pack is attempted to spawn. They are counted identically to Category caps by periodically counting all loaded entities, and then incrementing whenever an entity is spawned.

Entity Caps can be set as a world specified global property via the WorldGlobalProperties.cfg or may be set on the entity level by attaching the "entityCap" property to the spawn tag.

## SpawnListEntry
The JAS SpawnListEntry is the equivalent of the Minecraft SpawnListEntry. Their names are as identical as their functionality; they control the biome speciifc spawn list settings such as spawn weight min and max chunks spawns. The only difference the two is that the JAS SpawnListEntry also contains the passive pack size which in vanilla is hidden inside the entity itself. SpawnListEntries also support tags in the same manner as living handlers and categories. See [[Tags| Tags#valid-tags]].