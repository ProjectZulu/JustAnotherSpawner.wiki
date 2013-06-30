`This page was updated for changes made in JASv0.9.0.`

Biome Groups are, by definition, simply a list of biomes used to spawn entities. The user is allowed to define this list using a combination two constructs; biome mappings and/or biome attributes. All of these are defined in the World Specific BiomeGroups.cfg.

* [Biome Groups](#biomegroup)
* [Attribute Groups](#attributegroup)
* [Biome Mappings](#biomemapping)

<a name="biomegroup"></a>
# Biome Groups
The default BiomeGroups created correspond to a 1:1 to spawnable biomes. Thus a BiomeGroup "Forest" will be created for the biome "Forest" containing the Biome "Forest" as its biome list.

To determine the biomes that are applicable for a biome a string is parsed for each group. These can be biomemappings or attribute names, seperated by commas. Attribute names must be prexied by `A|` to be parsed apprriately. By default, each entry is added to the list. By prefixing the entry by a negative sign ('-') the entry will instead be subtracted. The addition operator ('+') is also supported if desired. Processing proceds from left to right and biomes are not able to "go negative": attempting to remove a biome not in the list simply has no effect and will not throw an error.

### SpawnListEntries
Each biome group appears in the entity cfgs allowing for entities to be added. This combination of biomegroup and entity is referred to as a spawnlistentry. The properties of the various spawnlistentries defines the spawning behaviour in the biome group biomes. SpawnListEntries for entities are done on a per biome group basis. To import default entity properties, a biome group will scan through each of its declared biomes and select the first entry of that entity it comes across. The order it scans is not guaranteed behavior.

#### Colliding SpawnLists
When spawning is done in a biome, the spawnlist of every BiomeGroup containing aforementioned biome is joined without removing duplicates. If an entity is in multiple groups, then the resulting list will contain both entries. As a practical advantage, this would allow multiple configurations per entity: large packs with low chance spawning with small packs with high chance.

<a name="attributegroup"></a>
## Attribute Groups
Attribute groups are fundamentally the same as biome groups with two important differences. First, they do not appear in the entity.cfg. This allows certain groups of biomes to made, such as ALL_BIOMES that one wouldn't want to clutter up the entity cfgs, but would be useful to put into other groups (such as ALL_BIOMES - ALL_FORESTS + Taiga). Second, they are decalred and processed before biome groups; meaning they can be used in biome-group biome-arithmetic.

Custom groups can be added by using the property "Custom Group Names" under the category biomegroups.customattributes. To determine the biomes that are applicable for a attribute group a string is parsed for each group. These can only be biomemappings, seperated by commas.

### Default Implementation
The default atribute groups that are generated are based on the Forge BiomeDictionary. Each of the groups in the biome dictionary (FOREST, PLAINS, MOUNTAIN, HILLS, SWAMP, WATER, DESERT, FROZEN, JUNGLE, WASTELAND, BEACH, NETHER, END, MUSHROOM, MAGICAL) are represented by an attribute group with the same name.

<a name="biomemapping"></a>
## Biome Mappings
Defined in the biomegroups.packagenamemappings category. For every valid biome in minecraft, their exists a mapping from the unique package name to a user defined string which is by default the biome name. Each must be unique.

### Conflict
Each mapping must be unique. In the event of a conflict (most commonly beach or glacier) one of the mappings need to be changed.