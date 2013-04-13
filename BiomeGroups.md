`This page describes features as of JASv0.4.0. It may not be available yet.`

Biome Groups are defined in the World Specific BiomeGroups.cfg. A Biome Group is defined by a name and a list of biomes that correspond to it. 

## Configuration
BiomeGroups.cfgcontains three categories: referenceBiomes, allGroups, and biomelists.

### Reference Biomes
This is simply a list of all valid biome names in the game that can be used as arguments for BiomeGroup lists. Biome names are in package + BiomeName to avoid conflicts between biomeNames.

### All Groups
This is a simple string that is parsed for all biome groups. Each biome group name is seperated by a comma. Any valid java string can be a group, but they are not case sensitive, and duplicates will override themselves.

### BiomeList
Each Biome group has an entry in which biome names can be added (see )



