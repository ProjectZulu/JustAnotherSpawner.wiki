Just a few more elements and we will be off and running like super chickens. speaking of chickens I know one called Chuck the Chicken, and yeah he is super. Not a very smart fella but thankfully we can take care of some of his problems.

##CHUCKENATOR

Chuck has some issues about what biomes he can and should be spawning in. Also, the materials he spawns on are not behaving right so we need to fix that as well.

BiomeGroups.cfg contains 3 sections. This config simply put, is a list of all biomes used to spawn entities. Every mod that ads biomes will have that biome listed here in the biomegroups.cfg.  

The first section is called **Biome Mappings** The second section in the list is called **Attribute Groups** and the third is called **Biome Groups**. Chuck is also be part of the EDIBLE group, but the issues he has arise from some other mods installed as you will see.  As we endeavor to create the best Minecraft experience possible, so much has to do with the mobs being able to spawn in the right places. As simple a statement as that just was, it hinges on the mods that create the mobs and biomes. while JAS does not alter biomes, JAS can control which biomes a mob spawns in and how much.

We need to make it so chuck spawns in the right amounts and in the right places. Whoever heard of a chicken spawning in an ice forest? It's a good thing we are using JAS, otherwise we would be at the mercy of the mods that control the biome spawns causing us frustration and thinking we would be better off without those mods. Well, fear not. JAS is here to save the day and make Chuck the hero we know he was meant to be.

* [Biome Mappings](#biomemapping)
* [Biome Groups](#biomegroup)
* [Attribute Groups](#attributegroup)

<a name="biomemapping"></a>
## Biome Mappings
For every valid biome in minecraft, their exists a mapping for that biome, which needs to be unique as we will soon see. Lets take a look at the following.


"biomesoplenty.common.biome.end.BiomeGenSpectralGarden.Spectral Garden": "Spectral Garden",


That seemingly chaotic line is BOP's line for "Spectral Garden" as we can see by the quoted part at the very end.

### Conflict
Each mapping must be unique. In the event of a conflict (most commonly beach or glacier) one of the mappings need to be changed. By default, JAS has conflict resolution which attempts to append the a part of the package name to the name when a conflict is detected. This should prevent mappings from conflicting by default generation. It is still possible for user specified mappings to conflict.

<a name="biomegroup"></a>
# Biome Groups
Biome Groups are, in their simplest form, simply a list of biomes used to spawn entities. Specifying each biome specifically can be tedious, so BiomeGroups can be specified using a combination of BiomeMappings, AttributeGroups, and other BiomeGroups. Note that when specifying AttributeGroup or BiomeGroup names as part of the list of biomes they will need to be prefixed by an A| or B| respectively. BiomeMappings, AttributeGroups, and BiomeGroups are allowed to have the same name.

Chuck belongs to quite a few biomes, he was wanting to cut back but man is that a tedious job.

By default a new BiomeGroup is generated every time a new BiomeMapping is added. The BiomeGroup will have the same name as the mapping and the only biome in its list will that mapping. Consider if a new biome called 'Forest' is added. The mapping may by default be 'net.minecraft.Forest=Forest'. Auto-magically, a BiomeGroup called 'Forest' will be created. Its biomelist will contain the biomemapping 'Forest'. Deleting a mapping and allowing it to regenerate will cause that particular biome group to be regenerated, if it is absent.

To determine the biomes that are applicable for a biome a string is parsed for each group. These can be biomemappings or attribute names or biome groups separated by commas. Attribute group names must be prefixed by `A|` to be parsed appropriately. Biome group names must be prefixed by `G|` to be parsed appropriately. 

There are three valid operators which can be used to alter how the groups are combined: Addition ('+'), Subtraction ('-'), and Intersection('&'). If no operator is present, addition is assumed. Addition and Subtraction are obvious. Intersection is the common elements contained in both sets being evaluated (See http://en.wikipedia.org/wiki/Intersection_%28set_theory%29). It should be noted that biomes cannot "go negative", but it is not an error to try: attempting to remove a biome not in the list simply has no effect and will not throw an error.

A simple example of an edited BiomeGroup.cfg file for 1.7.2 can be found [here](https://github.com/Crudedragos/JustAnotherSpawner/wiki/Example-Configuration-Files)

### Config Generation
Biome groups are generated under the biomegroups.biomelists category. Default generation only occurs when the biomegroups.attributebiomelists is empty or absent. Individual groups will also be generated when new mappings are created. That is to say that every time a new biome is added, a new biome group will also be added that contains that biome only. 

### SpawnListEntries
Each biome group appears in the entity cfgs allowing for entities to be added. This combination of biomegroup and entity is referred to as a spawnlistentry. The properties of the various spawnlistentries defines the spawning behavior in the biome group biomes. SpawnListEntries for entities are done on a per biome group basis. To import default entity properties, a biome group will scan through each of its declared biomes and select the first entry of that entity it comes across. The order it scans is not guaranteed behavior.

#### Colliding SpawnLists
When spawning is done in a biome, the spawnlist of every BiomeGroup containing aforementioned biome is joined without removing duplicates. If an entity is in multiple groups, then the resulting list will contain both entries. As a practical advantage, this would allow multiple configurations per entity: large packs with low chance spawning with small packs with high chance.

<a name="attributegroup"></a>
## Attribute Groups
Attribute groups are fundamentally the same as biome groups with two important differences. First, they do not appear in the entity.cfg. This allows certain groups of biomes to made, such as ALL_BIOMES that one wouldn't want to clutter up the entity cfgs, but would be useful to put into other groups (such as ALL_BIOMES - ALL_FORESTS + Taiga). Second, they are declared and processed before biome groups; meaning attribute groups can only contain mapping and attributes.

Custom groups can be added by using the property "Custom Group Names" under the category biomegroups.customattributes. To determine the biomes that are applicable for a attribute group a string is parsed for each group. These can only be biomemappings, separated by commas.

### Config Generation
Attribute groups are generated under the biomegroups.attributebiomelists category. Regeneration only occurs when the biomegroups.attributebiomelists is empty or absent.

### Default Implementation
The default attribute groups that are generated are based on the Forge BiomeDictionary. Each of the groups in the biome dictionary (FOREST, PLAINS, MOUNTAIN, HILLS, SWAMP, WATER, DESERT, FROZEN, JUNGLE, WASTELAND, BEACH, NETHER, END, MUSHROOM, MAGICAL) are represented by an attribute group with the same name.