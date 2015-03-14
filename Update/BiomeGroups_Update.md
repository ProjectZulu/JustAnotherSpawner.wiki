`2: This page was updated for changes made in JASv0.12.0`

Biome Groups are, by definition, simply a list of biomes used to spawn entities. The user is allowed to define this list using a combination three constructs; biome mappings and/or biome attributes and/or biome groups. All of these are defined in the World Specific BiomeGroups.cfg.

* [Biome Mappings](#biomemapping)
* [Biome Groups](#biomegroup)
* [Attribute Groups](#attributegroup)

<a name="biomemapping"></a>
## Biome Mappings
Defined in the biomegroups.packagenamemappings category. For every valid biome in minecraft, their exists a mapping from the unique package name to a user defined string which is by default the biome name. Each must be unique.

### Conflict
Each mapping must be unique. In the event of a conflict (most commonly beach or glacier) one of the mappings need to be changed. By default, JAS has conflict resolution which attemps to append the a part of the package name to the name when a conflict is detected. This should prevent mappings from conlficting by default generation. It is still possible for user specified mappings to conflict.

<a name="biomegroup"></a>
# Biome Groups
Biome Groups are, in their simplest form, simply a list of biomes used to spawn entities. Specifying each biome specifically can be tedious, so BiomeGroups can be specified using a combination of BiomeMappings, AttributeGroups, and other BiomeGroups. Note that when specifying AttributeGroup or BiomeGroup names as part of the list of biomes they will need to be prefixed by an A| or B| respectively. BiomeMappings, AttributeGroups, and BiomeGroups are allowed to have the same name.

By default a new BiomeGroup is generated every time a new BiomeMapping is added. The BiomeGroup will have the same name as the mapping and the only biome in its list will that mapping. Consider if a new biome called 'Forest' is added. The mapping may by default be 'net.minecraft.Forest=Forest'. Auto-magically, a BiomeGroup called 'Forest' will be created. Its biomelist will contain the biomemapping 'Forest'. Deleting a mapping and allowing it to regenerate will cause that particular biome group to be regenerated, if it is absent.

To determine the biomes that are applicable for a biome a string is parsed for each group. These can be biomemappings or attribute names or biome groups seperated by commas. Attribute group names must be prexied by `A|` to be parsed apprriately. Biome group names must be prexied by `G|` to be parsed apprriately. 

There are three valid operators which can be used to alter how the groups are combined: Addition ('+'), Subtraction ('-'), and Intersection('&'). If no operator is present, addition is assumed. Addition and Subtraction are obvious. Intersection is the common elements contained in both sets being evaluated (See http://en.wikipedia.org/wiki/Intersection_%28set_theory%29). It should be noted that biomes cannot "go negative", but it is not an error to try: attempting to remove a biome not in the list simply has no effect and will not throw an error.

A simple example of an edited BiomeGroup.cfg file for 1.7.2 can be found [here](https://github.com/Crudedragos/JustAnotherSpawner/wiki/Example-Configuration-Files)

### Config Generation
Biome groups are generated under the biomegroups.biomelists category. Default generation only occurs when the biomegroups.attributebiomelists is empty or absent. Individual groups will also be generated when new mappings are created. That is to say that every time a new biome is added, a new biome group will also be added that contains that biome only. 

### SpawnListEntries
Each biome group appears in the entity cfgs allowing for entities to be added. This combination of biomegroup and entity is referred to as a spawnlistentry. The properties of the various spawnlistentries defines the spawning behaviour in the biome group biomes. SpawnListEntries for entities are done on a per biome group basis. To import default entity properties, a biome group will scan through each of its declared biomes and select the first entry of that entity it comes across. The order it scans is not guaranteed behavior.

#### Colliding SpawnLists
When spawning is done in a biome, the spawnlist of every BiomeGroup containing aforementioned biome is joined without removing duplicates. If an entity is in multiple groups, then the resulting list will contain both entries. As a practical advantage, this would allow multiple configurations per entity: large packs with low chance spawning with small packs with high chance.

<a name="attributegroup"></a>
## Attribute Groups
Attribute groups are fundamentally the same as biome groups with two important differences. First, they do not appear in the entity.cfg. This allows certain groups of biomes to made, such as ALL_BIOMES that one wouldn't want to clutter up the entity cfgs, but would be useful to put into other groups (such as ALL_BIOMES - ALL_FORESTS + Taiga). Second, they are decalred and processed before biome groups; meaning attribute groups can only contain mapping and attributes.

Custom groups can be added by using the property "Custom Group Names" under the category biomegroups.customattributes. To determine the biomes that are applicable for a attribute group a string is parsed for each group. These can only be biomemappings, seperated by commas.

### Config Generation
Attribute groups are generated under the biomegroups.attributebiomelists category. Regeneration only occurs when the biomegroups.attributebiomelists is empty or absent.

### Default Implementation
The default atribute groups that are generated are based on the Forge BiomeDictionary. Each of the groups in the biome dictionary (FOREST, PLAINS, MOUNTAIN, HILLS, SWAMP, WATER, DESERT, FROZEN, JUNGLE, WASTELAND, BEACH, NETHER, END, MUSHROOM, MAGICAL) are represented by an attribute group with the same name.