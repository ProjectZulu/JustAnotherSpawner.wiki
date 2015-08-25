Setting up configuration files for JAS can be time consuming and confusing for those who are new to the process. For many people, the first place they will want to start when setting up JAS is with BiomeGroups.cfg.  This is particularly true if using a mod that adds many biomes. Editing your BiomeGroups.cfg will allow you to group biomes together, drastically reducing the number of entries in each of your SpawnListEntries configuration files. 

Keep reading for suggested configuration file downloads.

* Skip to the [CreatureType.cfg](https://github.com/ProjectZulu/JustAnotherSpawner/wiki/Example-Configuration-Files#creaturetypecfg-examples) file.

* Skip to the [EntityHandlers](https://github.com/ProjectZulu/JustAnotherSpawner/wiki/Example-Configuration-Files#entityhandler-folder) folder.

* Skip to the [SpawnListEntries](https://github.com/ProjectZulu/JustAnotherSpawner/wiki/Example-Configuration-Files#spawnlistentries-folder) folder.

* Skip to solutions and examples for [specific problems](https://github.com/ProjectZulu/JustAnotherSpawner/wiki/Example-Configuration-Files#solutions-to-specific-problems).

### Config fileset Downloads

Examples of working, edited configuration files have been provided by the community to help make it easier to set up your spawns. You may wish to study the configs for a visual example of how to set up your own JAS configuration, or you may just want to replace your own JustAnotherSpawner config folder entirely with these. 

_Please note some of these filesets are for previous versions of JAS and are best used to learn from and create your own. More recent sets will be provided when possible._

[Dulciphi's](https://www.dropbox.com/s/uyag0m7kvyg7yy1/1.7.10%20new.zip?dl=0) -for Just Another Spawner 0.14.12 for Minecraft 1.7.10. Featuring BoP, Highlands, TwilightForest, Thaumcraft, ProjectZulu, MoCreatures, Animals+, Lycanites mobs and others. With a very reduced list of BiomeGroups divided very roughly along natural habitat lines. 

[Corvias' configs](https://dl.dropboxusercontent.com/u/71268652/Corvias-JAS-Configs-v.3.zip) -for Just Another Spawner 0.14.12 for Minecraft 1.7.10. Configs for MoCreatures, Twilight Forest, Thaumacraft, and of course, vanilla. Couple other mods, too.
* Fixes spawning of squids and water mobs from MoC. Vanilla squids heavily nerfed. They no longer appear EVERYWHERE.
* TF mobs only show up in the TF dimension (with the exception of penguins. I wanted penguins in my overworld glaciers. And a couple squirrels here and there, too.)
* Vanilla and BoP Biomes grouped into temperature/humidity groups with a few "special" categories (Thaumacraft Taint, Nether, End, etc).
* MoC mobs appear roughly in the places you would expect to see them in the real world. Sorta.
* These configs come with no promise of quality or support. Use them at your own risk, edit them as you see fit, distribute them while crediting me (I don't know who'd want to, though. They aren't that good)
* Hopefully they'll save someone a weekend or two.

[Dulciphi's old configs](https://www.dropbox.com/sh/8bk8at9vtrxn5so/AAAMFRXn3TsVxhKuh35iVTe-a)-for JAS 1.7.2. Should be roughly similar to the 1.7.10 version.

If you would like to contribute your edited configs please do so on [JAS's MCForums topic](http://www.minecraftforum.net/forums/mapping-and-modding/minecraft-mods/1288431-just-another-spawner-jas-v0-14). All contributions are welcomed and appreciated by the community.
 

For those who prefer to edit their own configs, an example of an edited BiomeGroups configuration file is included below. 
**Note that the section to edit is the section below "Biome Groups". Do not try to edit the Attribute Groups section. Changes to the Attribute Groups will be overwritten.

In the below example, groups have been roughly based off the Attribute Groups, with a SAVANNA group added but there are many ways of arranging biomes into groups.

Spawnlist entries will, for the most part, not automatically update to reflect changes to the Biomes Groups section. For this reason, I start with the BiomeGroups.cfg. Once the BiomeGroups.cfg is edited and saved, I delete any existing Spawnlist Entries and load my world to let them regenerate. This results in far fewer Spawnlist Entries to edit.


# BiomeGroups.cfg

### For Just Another Spawner versions from 0.14.5 to 0.16.13

**Featuring** 
* Biomes O Plenty
* Highlands
* Thaumcraft
* and others

```
{
  "FILE_VERSION": "1.0",
  "Biome Mappings": {
    "biomesoplenty.common.biome.nether.BiomeGenBoneyard.Boneyard": "Boneyard",
    "biomesoplenty.common.biome.nether.BiomeGenCorruptedSands.Corrupted Sands": "Corrupted Sands",
    "biomesoplenty.common.biome.nether.BiomeGenPhantasmagoricInferno.Phantasmagoric Inferno": "Phantasmagoric Inferno",
    "biomesoplenty.common.biome.nether.BiomeGenUndergarden.Undergarden": "Undergarden",
    "biomesoplenty.common.biome.nether.BiomeGenVisceralHeap.Visceral Heap": "Visceral Heap",
    "biomesoplenty.common.biome.overridden.BiomeGenBOPBirchForest.Birch Forest": "biomesoplenty.Birch Forest",
    "biomesoplenty.common.biome.overridden.BiomeGenBOPBirchForest.Birch Forest Hills": "biomesoplenty.Birch Forest Hills",
    "biomesoplenty.common.biome.overridden.BiomeGenBOPDesert.Desert": "biomesoplenty.Desert",
    "biomesoplenty.common.biome.overridden.BiomeGenBOPDesert.DesertHills": "biomesoplenty.DesertHills",
    "biomesoplenty.common.biome.overridden.BiomeGenBOPExtremeHills.Extreme Hills": "biomesoplenty.Extreme Hills",
    "biomesoplenty.common.biome.overridden.BiomeGenBOPExtremeHills.Extreme Hills Edge": "biomesoplenty.Extreme Hills Edge",
    "biomesoplenty.common.biome.overridden.BiomeGenBOPForest.Forest": "biomesoplenty.Forest",
    "biomesoplenty.common.biome.overridden.BiomeGenBOPForest.ForestHills": "biomesoplenty.ForestHills",
    "biomesoplenty.common.biome.overridden.BiomeGenBOPHell.Hell": "biomesoplenty.Hell",
    "biomesoplenty.common.biome.overridden.BiomeGenBOPIcePlains.Ice Plains": "biomesoplenty.Ice Plains",
    "biomesoplenty.common.biome.overridden.BiomeGenBOPJungle.Jungle": "biomesoplenty.Jungle",
    "biomesoplenty.common.biome.overridden.BiomeGenBOPJungle.JungleEdge": "biomesoplenty.JungleEdge",
    "biomesoplenty.common.biome.overridden.BiomeGenBOPJungle.JungleHills": "biomesoplenty.JungleHills",
    "biomesoplenty.common.biome.overridden.BiomeGenBOPMesa.Mesa": "biomesoplenty.Mesa",
    "biomesoplenty.common.biome.overridden.BiomeGenBOPMesa.Mesa Plateau": "biomesoplenty.Mesa Plateau",
    "biomesoplenty.common.biome.overridden.BiomeGenBOPMesa.Mesa Plateau F": "biomesoplenty.Mesa Plateau F",
    "biomesoplenty.common.biome.overridden.BiomeGenBOPMushroomIsland.MushroomIsland": "biomesoplenty.MushroomIsland",
    "biomesoplenty.common.biome.overridden.BiomeGenBOPMushroomIsland.MushroomIslandShore": "biomesoplenty.MushroomIslandShore",
    "biomesoplenty.common.biome.overridden.BiomeGenBOPOcean.Ocean": "Ocean",
    "biomesoplenty.common.biome.overridden.BiomeGenBOPPlains.Plains": "biomesoplenty.Plains",
    "biomesoplenty.common.biome.overridden.BiomeGenBOPRiver.River": "River",
    "biomesoplenty.common.biome.overridden.BiomeGenBOPRoofedForest.Roofed Forest": "Roofed Forest",
    "biomesoplenty.common.biome.overridden.BiomeGenBOPSavanna.Savanna": "Savanna",
    "biomesoplenty.common.biome.overridden.BiomeGenBOPSavanna.Savanna Plateau": "Savanna Plateau",
    "biomesoplenty.common.biome.overridden.BiomeGenBOPSwamp.Swampland": "Swampland",
    "biomesoplenty.common.biome.overridden.BiomeGenBOPTaiga.Cold Taiga": "biomesoplenty.Cold Taiga",
    "biomesoplenty.common.biome.overridden.BiomeGenBOPTaiga.Cold Taiga Hills": "biomesoplenty.Cold Taiga Hills",
    "biomesoplenty.common.biome.overridden.BiomeGenBOPTaiga.Taiga": "Taiga",
    "biomesoplenty.common.biome.overridden.BiomeGenBOPTaiga.TaigaHills": "TaigaHills",
    "biomesoplenty.common.biome.overworld.BiomeGenAlps.Alps": "Alps",
    "biomesoplenty.common.biome.overworld.BiomeGenArctic.Arctic": "Arctic",
    "biomesoplenty.common.biome.overworld.BiomeGenBambooForest.Bamboo Forest": "Bamboo Forest",
    "biomesoplenty.common.biome.overworld.BiomeGenBayou.Bayou": "Bayou",
    "biomesoplenty.common.biome.overworld.BiomeGenBog.Bog": "Bog",
    "biomesoplenty.common.biome.overworld.BiomeGenBorealForest.Boreal Forest": "Boreal Forest",
    "biomesoplenty.common.biome.overworld.BiomeGenBrushland.Brushland": "Brushland",
    "biomesoplenty.common.biome.overworld.BiomeGenCanyon.Canyon": "Canyon",
    "biomesoplenty.common.biome.overworld.BiomeGenChaparral.Chaparral": "Chaparral",
    "biomesoplenty.common.biome.overworld.BiomeGenCherryBlossomGrove.Cherry Blossom Grove": "Cherry Blossom Grove",
    "biomesoplenty.common.biome.overworld.BiomeGenConiferousForest.Coniferous Forest": "Coniferous Forest",
    "biomesoplenty.common.biome.overworld.BiomeGenConiferousForestSnow.Snowy Coniferous Forest": "Snowy Coniferous Forest",
    "biomesoplenty.common.biome.overworld.BiomeGenCrag.Crag": "Crag",
    "biomesoplenty.common.biome.overworld.BiomeGenDeadForest.Dead Forest": "Dead Forest",
    "biomesoplenty.common.biome.overworld.BiomeGenDeadSwamp.Dead Swamp": "Dead Swamp",
    "biomesoplenty.common.biome.overworld.BiomeGenDeciduousForest.Deciduous Forest": "Deciduous Forest",
    "biomesoplenty.common.biome.overworld.BiomeGenFen.Fen": "Fen",
    "biomesoplenty.common.biome.overworld.BiomeGenFlowerField.Flower Field": "Flower Field",
    "biomesoplenty.common.biome.overworld.BiomeGenFrostForest.Frost Forest": "Frost Forest",
    "biomesoplenty.common.biome.overworld.BiomeGenFungiForest.Fungi Forest": "Fungi Forest",
    "biomesoplenty.common.biome.overworld.BiomeGenGarden.Garden": "Garden",
    "biomesoplenty.common.biome.overworld.BiomeGenGrassland.Grassland": "Grassland",
    "biomesoplenty.common.biome.overworld.BiomeGenGrove.Grove": "Grove",
    "biomesoplenty.common.biome.overworld.BiomeGenHeathland.Heathland": "Heathland",
    "biomesoplenty.common.biome.overworld.BiomeGenHighland.Highland": "Highland",
    "biomesoplenty.common.biome.overworld.BiomeGenJadeCliffs.Jade Cliffs": "Jade Cliffs",
    "biomesoplenty.common.biome.overworld.BiomeGenLavenderFields.Lavender Fields": "Lavender Fields",
    "biomesoplenty.common.biome.overworld.BiomeGenLushDesert.Lush Desert": "Lush Desert",
    "biomesoplenty.common.biome.overworld.BiomeGenLushSwamp.Lush Swamp": "Lush Swamp",
    "biomesoplenty.common.biome.overworld.BiomeGenMapleWoods.Maple Woods": "Maple Woods",
    "biomesoplenty.common.biome.overworld.BiomeGenMarsh.Marsh": "Marsh",
    "biomesoplenty.common.biome.overworld.BiomeGenMeadow.Meadow": "Meadow",
    "biomesoplenty.common.biome.overworld.BiomeGenMoor.Moor": "Moor",
    "biomesoplenty.common.biome.overworld.BiomeGenMountain.Mountain": "Mountain",
    "biomesoplenty.common.biome.overworld.BiomeGenMysticGrove.Mystic Grove": "Mystic Grove",
    "biomesoplenty.common.biome.overworld.BiomeGenOminousWoods.Ominous Woods": "Ominous Woods",
    "biomesoplenty.common.biome.overworld.BiomeGenOriginValley.Origin Valley": "Origin Valley",
    "biomesoplenty.common.biome.overworld.BiomeGenOutback.Outback": "Outback",
    "biomesoplenty.common.biome.overworld.BiomeGenPrairie.Prairie": "Prairie",
    "biomesoplenty.common.biome.overworld.BiomeGenRainforest.Rainforest": "Rainforest",
    "biomesoplenty.common.biome.overworld.BiomeGenRedwoodForest.Redwood Forest": "Redwood Forest",
    "biomesoplenty.common.biome.overworld.BiomeGenSacredSprings.Sacred Springs": "Sacred Springs",
    "biomesoplenty.common.biome.overworld.BiomeGenSeasonalForest.Seasonal Forest": "Seasonal Forest",
    "biomesoplenty.common.biome.overworld.BiomeGenShield.Shield": "Shield",
    "biomesoplenty.common.biome.overworld.BiomeGenShrubland.Shrubland": "Shrubland",
    "biomesoplenty.common.biome.overworld.BiomeGenSludgepit.Sludgepit": "Sludgepit",
    "biomesoplenty.common.biome.overworld.BiomeGenSteppe.Steppe": "Steppe",
    "biomesoplenty.common.biome.overworld.BiomeGenTemperateRainforest.Temperate Rainforest": "Temperate Rainforest",
    "biomesoplenty.common.biome.overworld.BiomeGenThicket.Thicket": "Thicket",
    "biomesoplenty.common.biome.overworld.BiomeGenTropicalRainforest.Tropical Rainforest": "Tropical Rainforest",
    "biomesoplenty.common.biome.overworld.BiomeGenTundra.Tundra": "Tundra",
    "biomesoplenty.common.biome.overworld.BiomeGenWasteland.Wasteland": "Wasteland",
    "biomesoplenty.common.biome.overworld.BiomeGenWetland.Wetland": "Wetland",
    "biomesoplenty.common.biome.overworld.BiomeGenWoodland.Woodland": "Woodland",
    "biomesoplenty.common.biome.overworld.ocean.BiomeGenCoralReef.Coral Reef": "Coral Reef",
    "biomesoplenty.common.biome.overworld.ocean.BiomeGenKelpForest.Kelp Forest": "Kelp Forest",
    "biomesoplenty.common.biome.overworld.sub.BiomeGenAlpsForest.Alps Forest": "Alps Forest",
    "biomesoplenty.common.biome.overworld.sub.BiomeGenCanyonRavine.Canyon Ravine": "Canyon Ravine",
    "biomesoplenty.common.biome.overworld.sub.BiomeGenGlacier.Glacier": "Glacier",
    "biomesoplenty.common.biome.overworld.sub.BiomeGenMangrove.Mangrove": "Mangrove",
    "biomesoplenty.common.biome.overworld.sub.BiomeGenMeadowForest.Meadow Forest": "Meadow Forest",
    "biomesoplenty.common.biome.overworld.sub.BiomeGenOasis.Oasis": "Oasis",
    "biomesoplenty.common.biome.overworld.sub.BiomeGenOrchard.Orchard": "Orchard",
    "biomesoplenty.common.biome.overworld.sub.BiomeGenQuagmire.Quagmire": "Quagmire",
    "biomesoplenty.common.biome.overworld.sub.BiomeGenScrubland.Scrubland": "Scrubland",
    "biomesoplenty.common.biome.overworld.sub.BiomeGenSilkglades.Silkglades": "Silkglades",
    "biomesoplenty.common.biome.overworld.sub.BiomeGenSpruceWoods.Spruce Woods": "Spruce Woods",
    "biomesoplenty.common.biome.overworld.sub.BiomeGenTropics.Tropics": "Tropics",
    "biomesoplenty.common.biome.overworld.sub.BiomeGenVolcano.Volcano": "Volcano",
    "biomesoplenty.common.biome.overworld.tech.BiomeGenDryRiver.Dry River": "Dry River",
    "biomesoplenty.common.biome.overworld.tech.BiomeGenLushRiver.Lush River": "Lush River",
    "buildcraft.energy.worldgen.BiomeGenOilDesert.Desert Oil Field": "Desert Oil Field",
    "buildcraft.energy.worldgen.BiomeGenOilOcean.Ocean Oil Field": "Ocean Oil Field",
    "drzhark.mocreatures.dimension.BiomeGenWyvernLair.WyvernBiome": "WyvernBiome",
    "highlands.biome.BiomeGenAlps.Highlands_Alps": "Highlands_Alps",
    "highlands.biome.BiomeGenAutumnForest.Highlands_Autumn Forest": "Highlands_Autumn Forest",
    "highlands.biome.BiomeGenBadlands.Highlands_Badlands": "Highlands_Badlands",
    "highlands.biome.BiomeGenBaldHill.Highlands_Bald Hill": "Highlands_Bald Hill",
    "highlands.biome.BiomeGenBirchHills.Highlands_Birch Hills": "Highlands_Birch Hills",
    "highlands.biome.BiomeGenBog.Highlands_Bog": "Highlands_Bog",
    "highlands.biome.BiomeGenCliffs.Highlands_Cliffs": "Highlands_Cliffs",
    "highlands.biome.BiomeGenDesertIsland.Highlands_Desert Island": "Highlands_Desert Island",
    "highlands.biome.BiomeGenDesertMountains.Highlands_Desert Mountains": "Highlands_Desert Mountains",
    "highlands.biome.BiomeGenDunes.Highlands_Dunes": "Highlands_Dunes",
    "highlands.biome.BiomeGenEstuary.Highlands_Estuary": "Highlands_Estuary",
    "highlands.biome.BiomeGenFlyingMountains.Highlands_Flying Mountains": "Highlands_Flying Mountains",
    "highlands.biome.BiomeGenGlacier.Highlands_Glacier": "Highlands_Glacier",
    "highlands.biome.BiomeGenHighlands.Highlands_Highlands": "Highlands_Highlands",
    "highlands.biome.BiomeGenLake.Highlands_Lake": "Highlands_Lake",
    "highlands.biome.BiomeGenLowlands.Highlands_Lowlands": "Highlands_Lowlands",
    "highlands.biome.BiomeGenMeadow.Highlands_Meadow": "Highlands_Meadow",
    "highlands.biome.BiomeGenMesa.Highlands_Mesa": "Highlands_Mesa",
    "highlands.biome.BiomeGenOasis.Highlands_Oasis": "Highlands_Oasis",
    "highlands.biome.BiomeGenOutback.Highlands_Canyon": "Highlands_Canyon",
    "highlands.biome.BiomeGenOutback.Highlands_Outback": "Highlands_Outback",
    "highlands.biome.BiomeGenPinelands.Highlands_Pinelands": "Highlands_Pinelands",
    "highlands.biome.BiomeGenRainforest.Highlands_Rainforest": "Highlands_Rainforest",
    "highlands.biome.BiomeGenRedwoodForest.Highlands_Redwood Forest": "Highlands_Redwood Forest",
    "highlands.biome.BiomeGenRockIsland.Highlands_Rock Island": "Highlands_Rock Island",
    "highlands.biome.BiomeGenRockMountains.Highlands_Rock Mountains": "Highlands_Rock Mountains",
    "highlands.biome.BiomeGenSahel.Highlands_Sahel": "Highlands_Sahel",
    "highlands.biome.BiomeGenSavannah.Highlands_Savannah": "Highlands_Savannah",
    "highlands.biome.BiomeGenShrubland.Highlands_Shrubland": "Highlands_Shrubland",
    "highlands.biome.BiomeGenSnowMountains.Highlands_Snow Mountains": "Highlands_Snow Mountains",
    "highlands.biome.BiomeGenSteppe.Highlands_Steppe": "Highlands_Steppe",
    "highlands.biome.BiomeGenTallPineForest.Highlands_Tall Pine Forest": "Highlands_Tall Pine Forest",
    "highlands.biome.BiomeGenTropicalIslands.Highlands_Tropical Islands": "Highlands_Tropical Islands",
    "highlands.biome.BiomeGenTropics.Highlands_Tropics": "Highlands_Tropics",
    "highlands.biome.BiomeGenTundra.Highlands_Tundra": "Highlands_Tundra",
    "highlands.biome.BiomeGenVolcanoIsland.Highlands_Volcano Island": "Highlands_Volcano Island",
    "highlands.biome.BiomeGenWoodlands.Highlands_Forest Island": "Highlands_Forest Island",
    "highlands.biome.BiomeGenWoodlands.Highlands_Woodlands": "Highlands_Woodlands",
    "highlands.biome.BiomeGenWoodsMountains.Highlands_Woodland Mountains": "Highlands_Woodland Mountains",
    "net.minecraft.world.biome.BiomeGenBeach.Beach": "Beach",
    "net.minecraft.world.biome.BiomeGenBeach.Cold Beach": "Cold Beach",
    "net.minecraft.world.biome.BiomeGenDesert.Desert": "Desert",
    "net.minecraft.world.biome.BiomeGenDesert.DesertHills": "DesertHills",
    "net.minecraft.world.biome.BiomeGenEnd.Sky": "Sky",
    "net.minecraft.world.biome.BiomeGenForest$1.Roofed Forest M": "Roofed Forest M",
    "net.minecraft.world.biome.BiomeGenForest$2.Birch Forest Hills M": "Birch Forest Hills M",
    "net.minecraft.world.biome.BiomeGenForest$2.Birch Forest M": "Birch Forest M",
    "net.minecraft.world.biome.BiomeGenForest.Birch Forest": "Birch Forest",
    "net.minecraft.world.biome.BiomeGenForest.Birch Forest Hills": "Birch Forest Hills",
    "net.minecraft.world.biome.BiomeGenForest.Flower Forest": "Flower Forest",
    "net.minecraft.world.biome.BiomeGenForest.Forest": "Forest",
    "net.minecraft.world.biome.BiomeGenForest.ForestHills": "ForestHills",
    "net.minecraft.world.biome.BiomeGenForest.Highlands_Valley": "Highlands_Valley",
    "net.minecraft.world.biome.BiomeGenHell.Hell": "Hell",
    "net.minecraft.world.biome.BiomeGenHills.Extreme Hills": "Extreme Hills",
    "net.minecraft.world.biome.BiomeGenHills.Extreme Hills Edge": "Extreme Hills Edge",
    "net.minecraft.world.biome.BiomeGenHills.Extreme Hills M": "Extreme Hills M",
    "net.minecraft.world.biome.BiomeGenHills.Extreme Hills+": "Extreme Hills+",
    "net.minecraft.world.biome.BiomeGenHills.Extreme Hills+ M": "Extreme Hills+ M",
    "net.minecraft.world.biome.BiomeGenJungle.Highlands_Jungle Island": "Highlands_Jungle Island",
    "net.minecraft.world.biome.BiomeGenJungle.Jungle": "Jungle",
    "net.minecraft.world.biome.BiomeGenJungle.JungleEdge": "JungleEdge",
    "net.minecraft.world.biome.BiomeGenJungle.JungleHills": "JungleHills",
    "net.minecraft.world.biome.BiomeGenMesa.Mesa": "Mesa",
    "net.minecraft.world.biome.BiomeGenMesa.Mesa (Bryce)": "Mesa (Bryce)",
    "net.minecraft.world.biome.BiomeGenMesa.Mesa Plateau": "Mesa Plateau",
    "net.minecraft.world.biome.BiomeGenMesa.Mesa Plateau F": "Mesa Plateau F",
    "net.minecraft.world.biome.BiomeGenMesa.Mesa Plateau F M": "Mesa Plateau F M",
    "net.minecraft.world.biome.BiomeGenMesa.Mesa Plateau M": "Mesa Plateau M",
    "net.minecraft.world.biome.BiomeGenMushroomIsland.MushroomIsland": "MushroomIsland",
    "net.minecraft.world.biome.BiomeGenMushroomIsland.MushroomIslandShore": "MushroomIslandShore",
    "net.minecraft.world.biome.BiomeGenMutated.Cold Taiga M": "Cold Taiga M",
    "net.minecraft.world.biome.BiomeGenMutated.Desert M": "Desert M",
    "net.minecraft.world.biome.BiomeGenMutated.Jungle M": "Jungle M",
    "net.minecraft.world.biome.BiomeGenMutated.JungleEdge M": "JungleEdge M",
    "net.minecraft.world.biome.BiomeGenMutated.Swampland M": "Swampland M",
    "net.minecraft.world.biome.BiomeGenMutated.Taiga M": "Taiga M",
    "net.minecraft.world.biome.BiomeGenOcean.Deep Ocean": "Deep Ocean",
    "net.minecraft.world.biome.BiomeGenOcean.FrozenOcean": "FrozenOcean",
    "net.minecraft.world.biome.BiomeGenOcean.Highlands_Windy Island": "Highlands_Windy Island",
    "net.minecraft.world.biome.BiomeGenPlains.Plains": "Plains",
    "net.minecraft.world.biome.BiomeGenPlains.Sunflower Plains": "Sunflower Plains",
    "net.minecraft.world.biome.BiomeGenRiver.FrozenRiver": "FrozenRiver",
    "net.minecraft.world.biome.BiomeGenSavanna$Mutated.Savanna M": "Savanna M",
    "net.minecraft.world.biome.BiomeGenSavanna$Mutated.Savanna Plateau M": "Savanna Plateau M",
    "net.minecraft.world.biome.BiomeGenSnow.Ice Mountains": "Ice Mountains",
    "net.minecraft.world.biome.BiomeGenSnow.Ice Plains": "Ice Plains",
    "net.minecraft.world.biome.BiomeGenSnow.Ice Plains Spikes": "Ice Plains Spikes",
    "net.minecraft.world.biome.BiomeGenStoneBeach.Stone Beach": "Stone Beach",
    "net.minecraft.world.biome.BiomeGenTaiga.Cold Taiga": "Cold Taiga",
    "net.minecraft.world.biome.BiomeGenTaiga.Cold Taiga Hills": "Cold Taiga Hills",
    "net.minecraft.world.biome.BiomeGenTaiga.Highlands_Snow Island": "Highlands_Snow Island",
    "net.minecraft.world.biome.BiomeGenTaiga.Mega Spruce Taiga": "Mega Spruce Taiga",
    "net.minecraft.world.biome.BiomeGenTaiga.Mega Taiga": "Mega Taiga",
    "net.minecraft.world.biome.BiomeGenTaiga.Mega Taiga Hills": "Mega Taiga Hills",
    "thaumcraft.common.lib.world.biomes.BiomeGenEerie.Eerie": "Eerie",
    "thaumcraft.common.lib.world.biomes.BiomeGenEldritch.Eldritch": "thaumcraft.Eldritch",
    "thaumcraft.common.lib.world.biomes.BiomeGenEldritchLands.Eldritch": "Eldritch",
    "thaumcraft.common.lib.world.biomes.BiomeGenMagicalForest.Magical Forest": "Magical Forest",
    "thaumcraft.common.lib.world.biomes.BiomeGenTaint.Tainted Land": "Tainted Land",
  },
  "Attribute Groups": {
    "": {
      "BEACH": {
        "contents": [
          "Beach",
          "MushroomIslandShore",
          "Stone Beach",
          "Cold Beach",
          "Tropics"
        ]
      },
      "COLD": {
        "contents": [
          "Taiga",
          "TaigaHills",
          "FrozenOcean",
          "FrozenRiver",
          "Ice Plains",
          "Ice Mountains",
          "Sky",
          "Cold Beach",
          "Cold Taiga",
          "Cold Taiga Hills",
          "Mega Taiga",
          "Mega Taiga Hills",
          "Alps",
          "Alps Forest",
          "Arctic",
          "Snowy Coniferous Forest",
          "Frost Forest",
          "Glacier",
          "Maple Woods",
          "Lush River",
          "Tundra",
          "Ice Plains Spikes",
          "Cold Taiga M"
        ]
      },
      "CONIFEROUS": {
        "contents": [
          "Taiga",
          "TaigaHills",
          "Cold Taiga",
          "Cold Taiga Hills",
          "Mega Taiga",
          "Mega Taiga Hills",
          "Boreal Forest",
          "Coniferous Forest",
          "Snowy Coniferous Forest",
          "Redwood Forest",
          "Shield",
          "Spruce Woods",
          "Temperate Rainforest"
        ]
      },
      "DEAD": {
        "contents": [
          "Arctic",
          "Bog",
          "Crag",
          "Dead Forest",
          "Dead Swamp",
          "Fen",
          "Glacier",
          "Ominous Woods",
          "Quagmire",
          "Silkglades",
          "Sludgepit",
          "Steppe",
          "Thicket",
          "Tundra",
          "Wasteland"
        ]
      },
      "DENSE": {
        "contents": [
          "Jungle",
          "JungleHills",
          "Roofed Forest",
          "Bamboo Forest",
          "Boreal Forest",
          "Coniferous Forest",
          "Snowy Coniferous Forest",
          "Deciduous Forest",
          "Grove",
          "Jade Cliffs",
          "Rainforest",
          "Redwood Forest",
          "Sacred Springs",
          "Seasonal Forest",
          "Spruce Woods",
          "Thicket",
          "Tropical Rainforest",
          "Wetland",
          "Woodland",
          "Mega Spruce Taiga"
        ]
      },
      "DESERT": {
        "contents": []
      },
      "DRY": {
        "contents": [
          "Desert",
          "DesertHills",
          "Sky",
          "Hell",
          "Brushland",
          "Canyon",
          "Canyon Ravine",
          "Crag",
          "Deciduous Forest",
          "Heathland",
          "Lush Desert",
          "Mountain",
          "Oasis",
          "Outback",
          "Prairie",
          "Scrubland",
          "Shrubland",
          "Steppe",
          "Thicket",
          "Tundra",
          "Volcano",
          "Woodland",
          "Desert M",
          "Savanna M",
          "Savanna Plateau M",
          "Mesa (Bryce)",
          "Mesa Plateau F M",
          "Mesa Plateau M"
        ]
      },
      "END": {
        "contents": [
          "Sky",
          "Dry River"
        ]
      },
      "FOREST": {
        "contents": [
          "Forest",
          "Taiga",
          "TaigaHills",
          "ForestHills",
          "JungleEdge",
          "Birch Forest",
          "Birch Forest Hills",
          "Roofed Forest",
          "Cold Taiga",
          "Cold Taiga Hills",
          "Mega Taiga",
          "Mega Taiga Hills",
          "Extreme Hills+",
          "Alps Forest",
          "Bamboo Forest",
          "Bog",
          "Boreal Forest",
          "Cherry Blossom Grove",
          "Coniferous Forest",
          "Snowy Coniferous Forest",
          "Dead Forest",
          "Deciduous Forest",
          "Fen",
          "Frost Forest",
          "Fungi Forest",
          "Grove",
          "Jade Cliffs",
          "Mangrove",
          "Maple Woods",
          "Meadow",
          "Meadow Forest",
          "Mountain",
          "Mystic Grove",
          "Kelp Forest",
          "Ominous Woods",
          "Orchard",
          "Rainforest",
          "Redwood Forest",
          "Sacred Springs",
          "Seasonal Forest",
          "Shield",
          "Silkglades",
          "Sludgepit",
          "Dry River",
          "Spruce Woods",
          "Temperate Rainforest",
          "Thicket",
          "Wetland",
          "Woodland",
          "Flower Forest",
          "Mega Spruce Taiga",
          "Mesa Plateau F M"
        ]
      },
      "FROZEN": {
        "contents": []
      },
      "HILLS": {
        "contents": [
          "Extreme Hills",
          "TaigaHills",
          "DesertHills",
          "JungleHills",
          "ForestHills",
          "Birch Forest Hills",
          "Cold Taiga Hills",
          "Mega Taiga Hills",
          "Canyon",
          "Canyon Ravine",
          "Coniferous Forest",
          "Snowy Coniferous Forest",
          "Glacier",
          "Grassland",
          "Highland",
          "Moor",
          "Rainforest",
          "Temperate Rainforest",
          "Extreme Hills M",
          "Flower Forest",
          "Taiga M",
          "Ice Plains Spikes",
          "Jungle M",
          "JungleEdge M",
          "Birch Forest M",
          "Birch Forest Hills M",
          "Roofed Forest M",
          "Cold Taiga M",
          "Extreme Hills+ M",
          "Savanna M",
          "Savanna Plateau M"
        ]
      },
      "HOT": {
        "contents": [
          "Desert",
          "DesertHills",
          "Jungle",
          "JungleHills",
          "Hell",
          "JungleEdge",
          "Savanna",
          "Savanna Plateau",
          "Brushland",
          "Canyon",
          "Canyon Ravine",
          "Lush Desert",
          "Oasis",
          "Outback",
          "Scrubland",
          "Steppe",
          "Tropical Rainforest",
          "Volcano",
          "Desert M",
          "Jungle M",
          "JungleEdge M",
          "Savanna M",
          "Savanna Plateau M",
          "Mesa (Bryce)",
          "Mesa Plateau F M",
          "Mesa Plateau M"
        ]
      },
      "JUNGLE": {
        "contents": [
          "Jungle",
          "JungleHills",
          "JungleEdge",
          "Bamboo Forest",
          "Oasis",
          "Rainforest",
          "Tropical Rainforest",
          "Tropics",
          "Undergarden"
        ]
      },
      "LUSH": {
        "contents": [
          "Bamboo Forest",
          "Bayou",
          "Boreal Forest",
          "Cherry Blossom Grove",
          "Flower Field",
          "Fungi Forest",
          "Garden",
          "Grassland",
          "Grove",
          "Lavender Fields",
          "Lush Desert",
          "Lush Swamp",
          "Mangrove",
          "Marsh",
          "Meadow",
          "Meadow Forest",
          "Mystic Grove",
          "Oasis",
          "Orchard",
          "Rainforest",
          "Sacred Springs",
          "Seasonal Forest",
          "Dry River",
          "Spruce Woods",
          "Temperate Rainforest",
          "Tropical Rainforest",
          "Tropics",
          "Wetland"
        ]
      },
      "MAGICAL": {
        "contents": [
          "Cherry Blossom Grove",
          "Fungi Forest",
          "Garden",
          "Mystic Grove",
          "Ominous Woods",
          "Sacred Springs"
        ]
      },
      "MESA": {
        "contents": [
          "Mesa",
          "Mesa Plateau F",
          "Mesa Plateau"
        ]
      },
      "MOUNTAIN": {
        "contents": [
          "Extreme Hills",
          "Ice Mountains",
          "Extreme Hills Edge",
          "Extreme Hills+",
          "Alps",
          "Alps Forest",
          "Canyon",
          "Crag",
          "Highland",
          "Jade Cliffs",
          "Mountain",
          "Sacred Springs",
          "Volcano"
        ]
      },
      "MUSHROOM": {
        "contents": [
          "MushroomIsland",
          "MushroomIslandShore",
          "Fungi Forest"
        ]
      },
      "NETHER": {
        "contents": [
          "Hell",
          "Boneyard",
          "Corrupted Sands",
          "Phantasmagoric Inferno",
          "Lush River",
          "Undergarden",
          "Visceral Heap"
        ]
      },
      "OCEAN": {
        "contents": [
          "Ocean",
          "FrozenOcean",
          "Deep Ocean",
          "Bayou",
          "Lush Swamp",
          "Mangrove",
          "Marsh",
          "Coral Reef",
          "Kelp Forest",
          "Shield",
          "Tropics",
          "Ocean Oil Field"
        ]
      },
      "PLAINS": {
        "contents": [
          "Plains",
          "Savanna",
          "Savanna Plateau",
          "Brushland",
          "Chaparral",
          "Flower Field",
          "Garden",
          "Grassland",
          "Grove",
          "Heathland",
          "Lavender Fields",
          "Meadow",
          "Meadow Forest",
          "Orchard",
          "Outback",
          "Prairie",
          "Scrubland",
          "Shrubland",
          "Steppe",
          "Thicket",
          "Origin Valley",
          "Sunflower Plains",
          "Desert M",
          "Mesa (Bryce)",
          "Mesa Plateau M"
        ]
      },
      "RIVER": {
        "contents": [
          "River",
          "FrozenRiver",
          "Bayou",
          "Lush Swamp",
          "Mangrove",
          "Marsh",
          "Coral Reef",
          "Kelp Forest",
          "Shield",
          "Tropics",
          "Ocean Oil Field"
        ]
      },
      "SANDY": {
        "contents": [
          "Desert",
          "DesertHills",
          "Mesa",
          "Mesa Plateau F",
          "Mesa Plateau",
          "Canyon",
          "Canyon Ravine",
          "Corrupted Sands",
          "Lush Desert",
          "Oasis",
          "Outback",
          "Steppe",
          "Desert Oil Field",
          "Desert M",
          "Mesa (Bryce)",
          "Mesa Plateau F M",
          "Mesa Plateau M"
        ]
      },
      "SAVANNA": {
        "contents": [
          "Savanna",
          "Savanna Plateau",
          "Brushland",
          "Heathland",
          "Lush Desert",
          "Outback",
          "Scrubland",
          "Steppe",
          "Savanna M",
          "Savanna Plateau M"
        ]
      },
      "SNOWY": {
        "contents": [
          "FrozenOcean",
          "FrozenRiver",
          "Ice Plains",
          "Ice Mountains",
          "Cold Beach",
          "Cold Taiga",
          "Cold Taiga Hills",
          "Alps",
          "Alps Forest",
          "Arctic",
          "Snowy Coniferous Forest",
          "Frost Forest",
          "Glacier",
          "Lush River",
          "Ice Plains Spikes",
          "Cold Taiga M"
        ]
      },
      "SPARSE": {
        "contents": [
          "Extreme Hills+",
          "Savanna",
          "Savanna Plateau",
          "Mesa Plateau F",
          "Canyon",
          "Chaparral",
          "Dead Forest",
          "Dead Swamp",
          "Frost Forest",
          "Grassland",
          "Highland",
          "Lavender Fields",
          "Marsh",
          "Moor",
          "Orchard",
          "Prairie",
          "Scrubland",
          "Shrubland",
          "Steppe",
          "Tundra",
          "Wasteland",
          "Savanna M",
          "Savanna Plateau M"
        ]
      },
      "SPOOKY": {
        "contents": [
          "Roofed Forest",
          "Boneyard",
          "Corrupted Sands",
          "Crag",
          "Dead Forest",
          "Dead Swamp",
          "Ominous Woods",
          "Phantasmagoric Inferno",
          "Quagmire",
          "Silkglades",
          "Sludgepit",
          "Dry River",
          "Undergarden",
          "Visceral Heap",
          "Wasteland"
        ]
      },
      "SWAMP": {
        "contents": [
          "Swampland",
          "Bayou",
          "Bog",
          "Dead Swamp",
          "Fen",
          "Fungi Forest",
          "Grassland",
          "Lush Swamp",
          "Marsh",
          "Moor",
          "Ominous Woods",
          "Quagmire",
          "Silkglades",
          "Sludgepit",
          "Wetland",
          "Swampland M"
        ]
      },
      "WASTELAND": {
        "contents": [
          "Ice Plains",
          "Arctic",
          "Boneyard",
          "Crag",
          "Quagmire",
          "Sludgepit",
          "Tundra",
          "Volcano",
          "Wasteland"
        ]
      },
      "WATER": {
        "contents": []
      },
      "WET": {
        "contents": [
          "Swampland",
          "Jungle",
          "JungleHills",
          "JungleEdge",
          "Bayou",
          "Bog",
          "Fen",
          "Fungi Forest",
          "Lush Swamp",
          "Mangrove",
          "Marsh",
          "Moor",
          "Mystic Grove",
          "Quagmire",
          "Rainforest",
          "Sacred Springs",
          "Shield",
          "Sludgepit",
          "Temperate Rainforest",
          "Tropical Rainforest",
          "Tropics",
          "Wetland",
          "Swampland M",
          "Jungle M"
        ]
      }
    }
  },
  "Biome Groups": {
    "": {
      "BEACH": {
        "contents": [
          "Beach",
          "Stone Beach"
        ]
      },
      "COLD": {
        "contents": [
          "FrozenOcean",
          "FrozenRiver",
          "Ice Plains",
          "Cold Beach",
          "Arctic",
          "Frost Forest",
          "Glacier",
          "biomesoplenty.Ice Plains",
          "Highlands_Glacier",
          "Highlands_Tundra"
        ]
      },
      "CONIFEROUS": {
        "contents": [
          "Taiga",
          "TaigaHills",
          "Cold Taiga",
          "Cold Taiga Hills",
          "Mega Taiga",
          "Mega Taiga Hills",
          "Boreal Forest",
          "Coniferous Forest",
          "Redwood Forest",
          "Shield",
          "Spruce Woods",
          "Highlands_Pinelands",
          "Highlands_Redwood Forest"
        ]
      },
      "DESERT": {
        "contents": [
          "Desert",
          "DesertHills",
          "Canyon Ravine",
          "Lush Desert",
          "Oasis",
          "Desert Oil Field",
          "Dry River",
          "Desert M",
          "biomesoplenty.DesertHills",
          "biomesoplenty.Desert",
          "Highlands_Oasis",
          "Highlands_Outback"
        ]
      },
      "DESOLATE": {
        "contents": [
          "Steppe",
          "Tundra",
          "Highlands_Steppe"
        ]
      },
      "DRY MOUNTAIN": {
        "contents": [
          "Canyon",
          "Canyon Ravine",
          "Mesa",
          "Mesa Plateau F",
          "Mesa Plateau",
          "Volcano",
          "biomesoplenty.Mesa Plateau F",
          "biomesoplenty.Mesa Plateau",
          "biomesoplenty.Mesa",
          "Mesa Plateau M",
          "Mesa Plateau F M",
          "Mesa (Bryce)",
          "Highlands_Canyon",
          "Highlands_Desert Mountains",
          "Highlands_Dunes",
          "Highlands_Mesa"
        ]
      },
      "END": {
        "contents": [
          "Sky"
        ]
      },
      "Eerie": {
        "contents": [
          "Eerie"
        ]
      },
      "Eldritch": {
        "contents": [
          "Eldritch"
        ]
      },
      "FOREST": {
        "contents": [
          "Forest",
          "ForestHills",
          "biomesoplenty.Birch Forest",
          "Birch Forest",
          "Birch Forest Hills",
          "Roofed Forest",
          "Boreal Forest",
          "Cherry Blossom Grove",
          "Deciduous Forest",
          "Maple Woods",
          "Meadow Forest",
          "Mystic Grove",
          "Redwood Forest",
          "Seasonal Forest",
          "Temperate Rainforest",
          "Thicket",
          "Woodland",
          "Flower Forest",
          "biomesoplenty.ForestHills",
          "biomesoplenty.Forest",
          "biomesoplenty.Birch Forest Hills",
          "Highlands_Autumn Forest",
          "Highlands_Birch Hills",
          "Highlands_Forest Island",
          "Highlands_Woodlands"
        ]
      },
      "ICE MOUNTAIN": {
        "contents": [
          "Ice Mountains",
          "Ice Plains Spikes",
          "Alps",
          "Highlands_Alps",
          "Highlands_Snow Mountains"
        ]
      },
      "JUNGLE": {
        "contents": [
          "Jungle",
          "JungleHills",
          "JungleEdge",
          "Bamboo Forest",
          "Oasis",
          "Rainforest",
          "Tropical Rainforest",
          "Tropics",
          "biomesoplenty.JungleHills",
          "biomesoplenty.JungleEdge",
          "biomesoplenty.Jungle",
          "Highlands_Desert Island",
          "Highlands_Jungle Island",
          "Highlands_Rainforest",
          "Highlands_Tropical Islands",
          "Highlands_Tropics"
        ]
      },
      "LUSH MOUNTAIN": {
        "contents": [
          "Jade Cliffs",
          "Sacred Springs",
          "Highlands_Flying Mountains",
          "Highlands_Valley",
          "Highlands_Woodland Mountains"
        ]
      },
      "MAGICAL": {
        "contents": [
          "Cherry Blossom Grove",
          "Fungi Forest",
          "Garden",
          "Mystic Grove",
          "Ominous Woods",
          "Sacred Springs",
          "Tainted Land",
          "Eerie",
          "Magical Forest",
          "Enchanted Forest"
        ]
      },
      "MOUNTAIN": {
        "contents": [
          "Extreme Hills",
          "Extreme Hills Edge",
          "Extreme Hills+",
          "Mountain",
          "biomesoplenty.Extreme Hills Edge",
          "biomesoplenty.Extreme Hills",
          "Highlands_Cliffs",
          "Highlands_Highlands"
        ]
      },
      "MUSHROOM": {
        "contents": [
          "MushroomIsland",
          "MushroomIslandShore",
          "Fungi Forest",
          "Mushroom Forest",
          "Deep Mushroom Forest",
          "biomesoplenty.MushroomIslandShore",
          "biomesoplenty.MushroomIsland"
        ]
      },
      "NETHER": {
        "contents": [
          "Hell",
          "Boneyard",
          "Corrupted Sands",
          "Phantasmagoric Inferno",
          "Undergarden",
          "Visceral Heap",
          "biomesoplenty.Hell"
        ]
      },
      "OCEAN": {
        "contents": [
          "Ocean",
          "FrozenOcean",
          "Deep Ocean",
          "Coral Reef",
          "Kelp Forest",
          "Ocean Oil Field"
        ]
      },
      "PLAINS": {
        "contents": [
          "Plains",
          "Chaparral",
          "Flower Field",
          "Garden",
          "Grassland",
          "Grove",
          "Lavender Fields",
          "Meadow",
          "Meadow Forest",
          "Mystical Plains",
          "Orchard",
          "Prairie",
          "Shrubland",
          "Origin Valley",
          "Sunflower Plains",
          "biomesoplenty.Plains",
          "Highlands_Bald Hill",
          "Highlands_Lowlands",
          "Highlands_Meadow",
          "Highlands_Shrubland",
          "Highlands_Windy Island"
        ]
      },
      "RIVER": {
        "contents": [
          "River",
          "FrozenRiver",
          "Mangrove",
          "Marsh",
          "Coral Reef",
          "Kelp Forest",
          "Highlands_Estuary",
          "Highlands_Lake"
        ]
      },
      "SAVANNA": {
        "contents": [
          "Savanna",
          "Savanna Plateau",
          "Brushland",
          "Heathland",
          "Outback",
          "Scrubland",
          "Savanna M",
          "Savanna Plateau M",
          "Highlands_Sahel",
          "Highlands_Savannah"
        ]
      },
      "SNOWY": {
        "contents": [
          "Cold Beach",
          "Cold Taiga",
          "Cold Taiga Hills",
          "Alps Forest",
          "Snowy Coniferous Forest",
          "Frost Forest",
          "Cold Taiga M",
          "biomesoplenty.Cold Taiga",
          "Highlands_Snow Island",
          "Highlands_Tall Pine Forest"
        ]
      },
      "SPOOKY": {
        "contents": [
          "Roofed Forest",
          "Dead Forest",
          "Dead Swamp",
          "Ominous Woods",
          "Silkglades"
        ]
      },
      "SWAMP": {
        "contents": [
          "Dead Swamp",
          "Silkglades",
          "Swampland M",
          "Swampland",
          "Highlands_Bog"
        ]
      },
      "WASTELAND": {
        "contents": [
          "Crag",
          "Volcano",
          "Wasteland",
          "Highlands_Badlands",
          "Highlands_Rock Island",
          "Highlands_Rock Mountains",
          "Highlands_Volcano Island"
        ]
      },
      "WET": {
        "contents": [
          "Bayou",
          "Bog",
          "Fen",
          "Fungi Forest",
          "Lush Swamp",
          "Mangrove",
          "Marsh",
          "Moor",
          "Mystic Grove",
          "Quagmire",
          "Sludgepit",
          "Wetland"
        ]
      },
      "WyvernBiome": {
        "contents": [
          "WyvernBiome"
        ]
      }
    }
  }
}
```

## CreatureType.cfg examples

## EntityHandler folder

Depending on the value of "Use_Universal_Entity_CFG" in SaveConfigGson.cfg, this folder will either contain 1 .cfg file per mob-adding mod ("Use_Universal_Entity_CFG": false), or a single file Universal.cfg with all mobs (true).

### Structure (LivingHandler Fields)

LivingHandler fields in JAS's configuration files are ways to complement, or override default mob spawning behavior.

An entity's default behavior (its LivingHandler) is basically: _whatever the original author decided_. Most vanilla Minecraft entity spawning behaviors are documented in the Minecraft wiki (check individual mob pages), but if you're dealing with mods you will need to refer to the mod forums/documentation, ask questions and use Google to figure out how the author intended their creatures to behave.

This can get complicated really quickly as sometimes behavior doesn't follow an obvious logic; in some cases, no one really knows how a mob is supposed to spawn. That information is no longer necessary as JAS lets us bypass existing LivingHandlers completely if needed.

Newly-generated configurations have no LivingHandler overrides, and each mob's definition will contain the following basic properties (albeit with different values):

```
    "arcticmobs.reiver": {
      "Type-Enabled": "MONSTER-true",
      "Contents": [
        "arcticmobs.reiver"
      ]
    },
```

(The comma at the end will not be present for the last entity in the list.)

In addition to the "Type-Enabled" and "Contents", which must always be present, JAS lets us define additional properties for an entity's spawning behavior.

Each LivingHandler property is a string containing an MVEL expression. See examples further below, or check the MVEL reference for more info. By default, JAS operates on the principle that **events are allowed to happen unless certain restrictions apply**. To simplify, each condition can be negated by using the not operator: !  

_**Note:**_ Please make sure you copy the names of each bolded property exactly as indicated below, with spaces and plural S as shown. JAS will simply ignore, and delete any lines containing properties it does not recognize.
Also note that property names should be enclosed in double quotes, the same with their values. See examples further below.

* **Spawn Tag** defines exceptions that influence when a mob is allowed to spawn or not.
** By default, those conditions will **prevent** a mob from spawning, the logic being: spawn is allowed _unless_ the mob is in a situation that meets my criteria for an exception. 
** Another way of putting it: "spawn when these conditions are **not** met".
* **Despawn Tags** defines when an entity is not eligible to despawn, following the logic above. By default, entities will despawn as soon as their cycle runs.
* **InstantDespawn Tags** is checked only if an entity is eligible to despawn in the first place, via normal LivingHandlers or the Despawn Tags above. Influences conditions leading to entities quickly being wiped out, see the Pig example below. Again, follows the rule "instantly despawn _unless_" described above.
* **PostSpawn Tags** are useful for working with the entities in certain mobs like Mo'Creatures, which only allow certain events/conditions to be checked _after_ the mob is created (other mobs usually allow checking before creation).
* **Despawn Age** specifies a minimum age after which the entity becomes eligible to despawn. Useful to override the  _Min_Despawn_Time_ option in WorldGlobalProperties.cfg.
* **Despawn Rate** defines the speed, in ticks, at which this entity should despawn once eligible.
* **Entity Cap** is the maximum number of this entity that should be allowed to spawn in loaded chunks.

### Actual examples of LivingHandlers

Here's a live example for the vanilla Pig.

```
    "Pig": {
      "Type-Enabled": "CREATURE-true",
      "Spawn Operand": "OR",
      "Spawn Tag": "obj.light<7",
      "Despawn Tags": "block({'fence','nether_brick_fence'},{8,1,8},{0,0,0})",
      "InstantDespawn Tags": "(obj.light>7)||(obj.torchlight>6)||(obj.playersInRange(1,6)>0)",
      "Entity Cap": 20,
      "Contents": [
        "Pig"
      ]
    }
```

* **Type-Enabled** adds this entity to the CREATURE group (the 'true' is necessary).
* Using "OR" as a spawn operand means "Tell JAS to override all of Minecraft's default spawning behavior regarding pigs."
* Here, the Spawn Tag indicates pigs should spawn whenever they can, _except_ when the light level is below 7 (vanilla Minecraft usually spawns pigs at level 9 or above).  
* The Despawn Tags specify that all pigs should despawn whenever they're checked for it, **unless** a wooden fence/nether block fence is located within 8 blocks of their front/back/sides. Also checks if there's a fence 1 block above/below it: helps prevent pigs from despawning when they jump around or climb/descend a level.
* The InstantDespawn condition will only be checked if the pig is away from a fence, in the wild for example. It lets the pig despawn immediately when checked, _unless_ the ambient light level (outdoors) is above 7, or unless torchlight is above 6 (useful for indoor farms), or unless there's a player within 1-6 blocks (useful when leading a pig back home at night).
* The EntityCap means no more than ~20 pigs total will be allowed within all chunks loaded in memory. (The actual number can be slightly more or less depending on other game variables.)

Here's another example that changes the behavior and color of a Mo'Creatures bird.
```
    "MoCreatures.Bird": {
      "Type-Enabled": "OPENSKY-true",
      "Spawn Operand": "OR",
      "Spawn Tag": "!sky()||(obj.light<6)",
      "Despawn Tags": "isTamed()||block({'iron_bars'},{8,8,8},{0,0,0})",
      "PostSpawn Tags": "writenbt({'TypeInt/3/1'})",
      "Contents": [
        "MoCreatures.Bird"
    }
```

* **Type-Enabled** adds this entity to the OPENSKY group (one of JAS's custom groups).
* Like with the pig, the spawn operand indicates JAS must override Mo'Creatures default spawning behavior.
* The spawn tag indicates the bird should spawn everywhere, unless it can see something else than sky, or the ambient light level is below 6.
* The despawn tag prevents the bird from disappearing if it's tamed, or if it's caged within iron bars.
* The PostSpawn Tags write an attribute to the bird after it's spawned, in this case changing its color to white. This forces all MoCreatures birds spawned in the game to be white. (There are ways to specify attributes per biome by changing the PostSpawn tags in SpawnListEntries, see the specific example below.)

### SpawnListEntries folder


### Solutions to specific problems

Scenario: **Is there at tag that will make creatures such as crocodiles, alligators and beavers only spawn in water?**

In EntityHandlers, ensure the Spawn tag contains these conditions:
"Spawn Tag" : "!solidside(1,{0,0,0},{0,-1,0})||!liquid({0,0,0},{0,0,0})||liquid({0,0,0},{0,1,0})||normal({0,0,0},{0,1,0})||!opaque({0,0,0},{0,-1,0})"

This reads as: spawn unless the single block below spawn point is not solid on the top side, the single block at spawn point is not liquid, the single block above the spawn point is liquid, the single block above the spawn point is a normal cube, or the single block below the spawn point is not opaque.

Which means spawn in liquid, water in this case, with a solid, non-opaque block below it and not a normal block or liquid above it. Even though I didn't test this, it should force these spawns to be in water that is a single cube deep. I'm not sure how air() or ground() will work with the spawn point in water so these guys will spawn underground without one of those tags. A light level tag or height tag may help.
_Provided by AnvilPuncher_

### Event Spawns ###

Inside the EventSpawns folder (located under config\JustAnotherSpawner\WorldSettings\BASIC\DEFAULT\EventSpawns) there is a file named "default". By default this file will not do anything because it has no file extension, however we can use this file as a template by renaming it to "default.cfg" or some other name of your choosing. 

**Sleep:**  
The following example will spawn a Zombie and a Skeleton nearby if a player tries to sleep when it is already not safe to sleep, unless there is another player close by. In other words, if clicking on the bed would return the message "You may not sleep now. There are monsters nearby." AND no other player is within 15 blocks on the x,z axes, the spawn event will be triggered. The Zombie will be spawned 2 blocks away in a random horizontal direction, and the Skeleton will spawn 5 blocks above the Zombie. It won't be so bad if you have a roof but it's best to check for lurking creepers before you attempt to sleep.
```
[
  {
    "trigger": "SLEEP",
    "expression": "if(sleepResultNotSafe()&&obj.playersInRange(0,15)<=1){ spawn('Zombie').offset(2).alsoSpawn('Skeleton',0,5,0) }"
  }
]
```  
  
This next example will spawn a Zombie and a Phantom nearby if a player tries to sleep prior to 8pm Minecraft time, EVEN IF it's otherwise safe to sleep, unless that player is within 200 blocks of original spawn. Note: must have Lycanite's Mobs installed in order to spawn Phantom. Also note that Lycanite's Phantoms can pass through roofs and walls.
```
[
  {
    "trigger": "SLEEP",
    "expression": "if(sleepResultOk()&&obj.origin>200&&time.timeOfDay<14000){ spawn('Zombie').offset(2).alsoSpawn('shadowmobs.phantom',0,5,0) }"

  }
]
```
Be aware that [Minecraft's day/night cycle](http://minecraft.gamepedia.com/File:Day_Night_Clock_24h.png) begins and ends at sunrise (0-24000). 
***