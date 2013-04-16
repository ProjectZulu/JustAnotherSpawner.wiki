This assumes you are vanilla familiar with the Vanilla Spawn system. If you are not please read [[Spawning 101]] and/or the [[Minecraft Wiki Spawning Article| http://www.minecraftwiki.net/wiki/Spawn]].

The system _works_ fundamentally the same as the one mentioned in [[Spawning 101]] with the primary difference  being the behind the scenes implementation. JAS is designed to be significantly more configurable with an emphasis on end users configuration.

Also see: [[Strucure Spawns | Structure-Spawns]], [[Biome Groups | BiomeGroups]], [[Configuration Breakdown | Configuration-Breakdown]]

## Categories
The four vanilla categories are recreated under JAS with identical naming; Monster, Ambien, Creature, and WaterCreature. It additionally adds two categories: Underground and Opensky. Spawncaps for each category are counted identically to the vanilla system with the exception that they are also counted as each entity is spawned; preventing runaway entity spawns. They will not stop an entire pack from spawning, as they are only checked at the beginning of the cycle and after an entity has been selected for spawning. Chunk spawned entities as normal do not check the caps ever.

Categories   | Spawn Cap   | Spawn Rate [Every X Ticks] | Special Condition          |
-------------|-------------|----------------------------|----------------------------|
Monster      | 70          | 20 Ticks per Second        |                            |
Creature     | 10          | Every 400 Ticks            | Fails without LOS with Sky |
Ambient      | 15          | 20 Ticks per Second        |                            |
waterCreature| 5           | ?                          |                            |
Underground  | 10          | 20 Ticks per Second        | Fail with LOS with Sky     |
Opensky      | 10          | 20 Ticks per Second        | Fails without LOS with Sky |

##LivingHandler
The living handler is an internal concept for the properties that are typically the responsibility of the entity to be spawned; such as despawning and the location check.

###ForceDespawn
Some entities by modders are designed not to despawn, whether maybe they are used as bosses or as persistence animals. If the user places the non-despawning entity on a spawning list that involves creatures that do despawn, undesirable effects occur: eventually the only entity to be found will be the non-despawning entities. Some modders expose this as a configuration option for their own and if so that option should be used. If the modder does not provide such a toggle a manual forcedespawn loop then the JAS force despawn option can perform a periodic check to manually despawn the entity in the same manner mentioned in [[Spawning 101]].

###Use Mod Location Check
The UseModLocationCheck config option enables the overriding of the default creature location check. Typically such a check includes whether the light levle is valid, or if the entity can see the sky. This defaults to true for compatability. If it is determined that the mod config is using undesirable conditions it can be overrided to use a minimal location check which essentially makes sure the entity bounding box is clear (that it is not colliding with anything).

```
    public final boolean getCanSpawnHere(EntityLiving entity, CreatureType spawnType) {
        if (useModLocationCheck) {
            return isValidLocation(entity, spawnType);
        } else {
            return isValidLocation(entity);
        }
    }
```

##SpawnListEntry
The JAS SpawnListEntry is the equivalent of the Minecraft SpawnListEntry. Their names are identical as their functionality; they control the biome speciifc spawn list settings such as spawn weight min and max chunks spawns. The only difference the two is that the JAS SpawnListEntry also contains the passive pack size which in vanilla is only hidden inside the entity itself.

##Entity Spawn Caps
`This Feature is Present as of JASv0.5.0`
<br>Entity Spawn Caps are fundamentally the same as the Category Spawn caps. When comparing the two caps, Category or Entity, the lowest is respected and represents the limiting reagent. The default cap, 0, means there is no cap and will spawn until the category cap is reached. 

Entity caps are checked during a spawn cycle after an entity is selected but before the pack is attempted to spawn. They are counted identically to Category caps by periodically counting all loaded entities, and then incrementing whenever an entity is spawned.

Entity Caps can be set as a world specified global property via the WorldGlobalProperties.cfg or may be set on the entity level by attaching the "entityCap" property to the spawn tag.