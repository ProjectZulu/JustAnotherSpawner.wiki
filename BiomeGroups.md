`This page describes features as of JASv0.4.0. It may not be available yet.`

Biome Groups are defined in the World Specific BiomeGroups.cfg. A Biome Group is defined by a name and a list of biomes that correspond to it. 

## Default Implementation
The default BiomeGroups created correspond to a 1:1 to spawnable biomes. Thus a BiomeGroup "Forest" will be created for the biome "Forest" containing the Biome "Forest" as its biome list.

## SpawnListEntries

### Defaults
SpawnListEntries for entities are done on a per biome group basis. To import default entity properties, a biome group will scan through each of its declared biomes and select the first entry of that entity it comes across. The order it scans is not guaranteed behavior.

### Colliding SpawnLists
When spawning is done in a biome, the spawnlist of every BiomeGroup containing aforementioned biome is joined without removing duplicates. If an entity is in multiple groups, then the resulting list will contain both entries. As a practical advantage, this would allow multiple configurations per entity: large packs with low chance spawning with small packs with high chance.

### Inheritance
BiomeGroup Inheritance is not supported at this time. A Group's biome list is solely defined in terms of Biome package names.

## Configuration
BiomeGroups.cfgcontains three categories: referenceBiomes, allGroups, and biomelists.

### Reference Biomes
This is simply a list of all valid biome names in the game that can be used as arguments for BiomeGroup lists. Biome names are in package + BiomeName to avoid conflicts between biomeNames.

### All Groups
This is a simple string that is parsed for all biome groups. Each biome group name is seperated by a comma. Any valid java string can be a group, but they are not case sensitive, and duplicates will override themselves.

### BiomeList
Each Biome group has an entry in which biome names can be added (see [[Reference Biomes Above | BiomeGroups#reference-biomes]]). Names need to be in package form and should be separated by commas. No spacing or special characters should be inserted unless it part of the biome name.



