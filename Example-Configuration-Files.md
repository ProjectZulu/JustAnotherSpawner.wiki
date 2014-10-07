Setting up configuration files for JAS can be time consuming and confusing for those who are new to the process. For many people, the first place they will want to start when setting up JAS is with BiomeGroups.cfg.  This is particularly true if using a mod that adds many biomes. Editing your BiomeGroups.cfg will allow you to group biomes together, drastically reducing the number of entries in each of your SpawnListEntries configuration files. 

### Config file Downloads

Examples of working, edited configuration files have been provided by the community to help make it easier to set up your spawns. You may wish to study the configs for a visual example of how to set up your own JAS configuration, or you may just want to replace your own JustAnotherSpawner config folder entirely with these. 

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
 

For those who prefer to edit their own configs, an example of an edited BiomeGroups configuration file is included below. Note that the section to edit is the section below "Biome Groups". In this example, groups have been roughly based off the Attribute Groups, with a SAVANNA group added but there are many ways of arranging biomes into groups.  

# BiomeGroups.cfg

### For Just Another Spawner 0.14.5 for Minecraft 1.7.2

**Featuring** 
* Biomes O Plenty
* Twilight Forest
* Thaumcraft
* and others

```
{
  "FILE_VERSION": "1.0",
  "Biome Mappings": {
    "appeng.spatial.BiomeGenStorage.Storage Cell": "Storage Cell",
    "biomesoplenty.common.biome.nether.BiomeGenBoneyard.Boneyard": "Boneyard",
    "biomesoplenty.common.biome.nether.BiomeGenCorruptedSands.Corrupted Sands": "Corrupted Sands",
    "biomesoplenty.common.biome.nether.BiomeGenPhantasmagoricInferno.Phantasmagoric Inferno": "Phantasmagoric Inferno",
    "biomesoplenty.common.biome.nether.BiomeGenUndergarden.Undergarden": "Undergarden",
    "biomesoplenty.common.biome.nether.BiomeGenVisceralHeap.Visceral Heap": "Visceral Heap",
    "biomesoplenty.common.biome.overridden.BiomeGenBOPBirchForest.Birch Forest": "Birch Forest",
    "biomesoplenty.common.biome.overridden.BiomeGenBOPBirchForest.Birch Forest Hills": "Birch Forest Hills",
    "biomesoplenty.common.biome.overridden.BiomeGenBOPDesert.Desert": "Desert",
    "biomesoplenty.common.biome.overridden.BiomeGenBOPDesert.DesertHills": "DesertHills",
    "biomesoplenty.common.biome.overridden.BiomeGenBOPExtremeHills.Extreme Hills": "Extreme Hills",
    "biomesoplenty.common.biome.overridden.BiomeGenBOPExtremeHills.Extreme Hills Edge": "Extreme Hills Edge",
    "biomesoplenty.common.biome.overridden.BiomeGenBOPForest.Forest": "Forest",
    "biomesoplenty.common.biome.overridden.BiomeGenBOPForest.ForestHills": "ForestHills",
    "biomesoplenty.common.biome.overridden.BiomeGenBOPHell.Hell": "Hell",
    "biomesoplenty.common.biome.overridden.BiomeGenBOPIcePlains.Ice Plains": "Ice Plains",
    "biomesoplenty.common.biome.overridden.BiomeGenBOPJungle.Jungle": "Jungle",
    "biomesoplenty.common.biome.overridden.BiomeGenBOPJungle.JungleEdge": "JungleEdge",
    "biomesoplenty.common.biome.overridden.BiomeGenBOPJungle.JungleHills": "JungleHills",
    "biomesoplenty.common.biome.overridden.BiomeGenBOPMesa.Mesa": "Mesa",
    "biomesoplenty.common.biome.overridden.BiomeGenBOPMesa.Mesa Plateau": "Mesa Plateau",
    "biomesoplenty.common.biome.overridden.BiomeGenBOPMesa.Mesa Plateau F": "Mesa Plateau F",
    "biomesoplenty.common.biome.overridden.BiomeGenBOPMushroomIsland.MushroomIsland": "MushroomIsland",
    "biomesoplenty.common.biome.overridden.BiomeGenBOPMushroomIsland.MushroomIslandShore": "MushroomIslandShore",
    "biomesoplenty.common.biome.overridden.BiomeGenBOPPlains.Plains": "Plains",
    "biomesoplenty.common.biome.overridden.BiomeGenBOPRoofedForest.Roofed Forest": "Roofed Forest",
    "biomesoplenty.common.biome.overridden.BiomeGenBOPSavanna.Savanna": "Savanna",
    "biomesoplenty.common.biome.overridden.BiomeGenBOPSavanna.Savanna Plateau": "Savanna Plateau",
    "biomesoplenty.common.biome.overridden.BiomeGenBOPSwamp.Swampland": "Swampland",
    "biomesoplenty.common.biome.overridden.BiomeGenBOPTaiga.Cold Taiga": "Cold Taiga",
    "biomesoplenty.common.biome.overridden.BiomeGenBOPTaiga.Cold Taiga Hills": "Cold Taiga Hills",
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
    "chylex.hee.world.biome.BiomeGenHardcoreEnd.Sky": "Sky",
    "com.jared.mysticaltrinkets.world.dimension.BiomeGenMysticalTrinkets.Mystical Plains": "Mystical Plains",
    "drzhark.mocreatures.dimension.BiomeGenWyvernLair.WyvernBiome": "WyvernBiome",
    "mariculture.world.terrain.BiomeGenSandyBeach.Beach": "Beach",
    "mariculture.world.terrain.BiomeGenSandyBeach.Cold Beach": "Cold Beach",
    "mariculture.world.terrain.BiomeGenSandyOcean.Deep Ocean": "Deep Ocean",
    "mariculture.world.terrain.BiomeGenSandyOcean.Ocean": "Ocean",
    "mariculture.world.terrain.BiomeGenSandyRiver.FrozenRiver": "FrozenRiver",
    "mariculture.world.terrain.BiomeGenSandyRiver.River": "River",
    "net.minecraft.world.biome.BiomeGenForest$1.Roofed Forest M": "Roofed Forest M",
    "net.minecraft.world.biome.BiomeGenForest$2.Birch Forest Hills M": "Birch Forest Hills M",
    "net.minecraft.world.biome.BiomeGenForest$2.Birch Forest M": "Birch Forest M",
    "net.minecraft.world.biome.BiomeGenForest.Flower Forest": "Flower Forest",
    "net.minecraft.world.biome.BiomeGenHills.Extreme Hills M": "Extreme Hills M",
    "net.minecraft.world.biome.BiomeGenHills.Extreme Hills+": "Extreme Hills+",
    "net.minecraft.world.biome.BiomeGenHills.Extreme Hills+ M": "Extreme Hills+ M",
    "net.minecraft.world.biome.BiomeGenMesa.Mesa (Bryce)": "Mesa (Bryce)",
    "net.minecraft.world.biome.BiomeGenMesa.Mesa Plateau F M": "Mesa Plateau F M",
    "net.minecraft.world.biome.BiomeGenMesa.Mesa Plateau M": "Mesa Plateau M",
    "net.minecraft.world.biome.BiomeGenMutated.Cold Taiga M": "Cold Taiga M",
    "net.minecraft.world.biome.BiomeGenMutated.Desert M": "Desert M",
    "net.minecraft.world.biome.BiomeGenMutated.Jungle M": "Jungle M",
    "net.minecraft.world.biome.BiomeGenMutated.Swampland M": "Swampland M",
    "net.minecraft.world.biome.BiomeGenMutated.Taiga M": "Taiga M",
    "net.minecraft.world.biome.BiomeGenOcean.FrozenOcean": "FrozenOcean",
    "net.minecraft.world.biome.BiomeGenPlains.Sunflower Plains": "Sunflower Plains",
    "net.minecraft.world.biome.BiomeGenSavanna$Mutated.Savanna M": "Savanna M",
    "net.minecraft.world.biome.BiomeGenSavanna$Mutated.Savanna Plateau M": "Savanna Plateau M",
    "net.minecraft.world.biome.BiomeGenSnow.Ice Mountains": "Ice Mountains",
    "net.minecraft.world.biome.BiomeGenSnow.Ice Plains Spikes": "Ice Plains Spikes",
    "net.minecraft.world.biome.BiomeGenStoneBeach.Stone Beach": "Stone Beach",
    "net.minecraft.world.biome.BiomeGenTaiga.Mega Spruce Taiga": "Mega Spruce Taiga",
    "net.minecraft.world.biome.BiomeGenTaiga.Mega Taiga": "Mega Taiga",
    "net.minecraft.world.biome.BiomeGenTaiga.Mega Taiga Hills": "Mega Taiga Hills",
    "thaumcraft.common.lib.world.biomes.BiomeGenEerie.Eerie": "Eerie",
    "thaumcraft.common.lib.world.biomes.BiomeGenMagicalForest.Magical Forest": "Magical Forest",
    "thaumcraft.common.lib.world.biomes.BiomeGenTaint.Tainted Land": "Tainted Land",
    "twilightforest.biomes.TFBiomeClearing.Twilight Clearing": "Twilight Clearing",
    "twilightforest.biomes.TFBiomeDarkForest.Dark Forest": "Dark Forest",
    "twilightforest.biomes.TFBiomeDarkForestCenter.Dark Forest Center": "Dark Forest Center",
    "twilightforest.biomes.TFBiomeDeepMushrooms.Deep Mushroom Forest": "Deep Mushroom Forest",
    "twilightforest.biomes.TFBiomeEnchantedForest.Enchanted Forest": "Enchanted Forest",
    "twilightforest.biomes.TFBiomeFireSwamp.Fire Swamp": "Fire Swamp",
    "twilightforest.biomes.TFBiomeGlacier.Twilight Glacier": "Twilight Glacier",
    "twilightforest.biomes.TFBiomeHighlands.Highlands": "Highlands",
    "twilightforest.biomes.TFBiomeHighlandsCenter.Highlands Center": "Highlands Center",
    "twilightforest.biomes.TFBiomeLightedForest.Lighted Forest": "Lighted Forest",
    "twilightforest.biomes.TFBiomeMushrooms.Mushroom Forest": "Mushroom Forest",
    "twilightforest.biomes.TFBiomeOakSavanna.Oak Savanna": "Oak Savanna",
    "twilightforest.biomes.TFBiomeSnow.Snowy Forest": "Snowy Forest",
    "twilightforest.biomes.TFBiomeStream.Twilight Stream": "Twilight Stream",
    "twilightforest.biomes.TFBiomeSwamp.Twilight Swamp": "Twilight Swamp",
    "twilightforest.biomes.TFBiomeThornlands.Thornlands": "Thornlands",
    "twilightforest.biomes.TFBiomeTwilightForest.Twilight Forest": "Twilight Forest",
    "twilightforest.biomes.TFBiomeTwilightForestVariant.Dense Twilight Forest": "Dense Twilight Forest",
    "twilightforest.biomes.TFBiomeTwilightLake.Twilight Lake": "Twilight Lake"
  },
  "Attribute Groups": {
    "": {
      "BEACH": {
        "contents": [
          "Beach",
          "MushroomIslandShore",
          "Tropics"
        ]
      },
      "DESERT": {
        "contents": [
          "Desert",
          "DesertHills",
          "Brushland",
          "Canyon",
          "Canyon Ravine",
          "Corrupted Sands",
          "Lush Desert",
          "Oasis",
          "Outback",
          "Scrubland",
          "Steppe",
          "Desert Oil Field",
          "Savanna",
          "Savanna Plateau",
          "Mesa",
          "Mesa Plateau F",
          "Mesa Plateau",
          "Dry River",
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
          "Sky"
        ]
      },
      "FOREST": {
        "contents": [
          "Forest",
          "Taiga",
          "TaigaHills",
          "ForestHills",
          "Alps Forest",
          "Bamboo Forest",
          "Bog",
          "Boreal Forest",
          "Brushland",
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
          "Lush Desert",
          "Mangrove",
          "Maple Woods",
          "Meadow",
          "Meadow Forest",
          "Mystic Grove",
          "Kelp Forest",
          "Orchard",
          "Rainforest",
          "Redwood Forest",
          "Sacred Springs",
          "Seasonal Forest",
          "Shield",
          "Silkglades",
          "Sludgepit",
          "Spruce Woods",
          "Temperate Rainforest",
          "Thicket",
          "Wetland",
          "Woodland",
          "Mega Taiga",
          "Mega Taiga Hills",
          "Extreme Hills+",
          "Flower Forest",
          "Mega Spruce Taiga",
          "Mesa Plateau F M",
          "Magical Forest",
          "Twilight Lake",
          "Twilight Forest",
          "Dense Twilight Forest",
          "Highlands",
          "Mushroom Forest",
          "Twilight Swamp",
          "Twilight Stream",
          "Snowy Forest",
          "Oak Savanna",
          "Lighted Forest",
          "Deep Mushroom Forest",
          "Dark Forest",
          "Enchanted Forest",
          "Fire Swamp"
        ]
      },
      "FROZEN": {
        "contents": [
          "Taiga",
          "TaigaHills",
          "FrozenOcean",
          "FrozenRiver",
          "Ice Plains",
          "Ice Mountains",
          "Alps",
          "Alps Forest",
          "Arctic",
          "Snowy Coniferous Forest",
          "Frost Forest",
          "Glacier",
          "Tundra",
          "Cold Beach",
          "Cold Taiga",
          "Cold Taiga Hills",
          "Ice Plains Spikes",
          "Cold Taiga M",
          "Snowy Forest",
          "Twilight Glacier"
        ]
      },
      "HILLS": {
        "contents": [
          "Canyon",
          "Canyon Ravine",
          "Coniferous Forest",
          "Snowy Coniferous Forest",
          "Glacier",
          "Grassland",
          "Highland",
          "Moor",
          "Rainforest",
          "Temperate Rainforest"
        ]
      },
      "JUNGLE": {
        "contents": [
          "Jungle",
          "JungleHills",
          "Bamboo Forest",
          "Oasis",
          "Rainforest",
          "Tropical Rainforest",
          "Tropics",
          "Undergarden"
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
          "Alps",
          "Alps Forest",
          "Canyon",
          "Crag",
          "Highland",
          "Jade Cliffs",
          "Mountain",
          "Sacred Springs",
          "Volcano",
          "Highlands"
        ]
      },
      "MUSHROOM": {
        "contents": [
          "MushroomIsland",
          "MushroomIslandShore",
          "Fungi Forest",
          "Mushroom Forest",
          "Deep Mushroom Forest"
        ]
      },
      "NETHER": {
        "contents": [
          "Hell",
          "Boneyard",
          "Corrupted Sands",
          "Phantasmagoric Inferno",
          "Undergarden",
          "Visceral Heap"
        ]
      },
      "PLAINS": {
        "contents": [
          "Plains",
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
          "JungleEdge",
          "Deep Ocean",
          "Cold Beach",
          "Birch Forest",
          "Birch Forest Hills",
          "Roofed Forest",
          "Cold Taiga",
          "Cold Taiga Hills",
          "Savanna",
          "Savanna Plateau",
          "Mesa",
          "Mesa Plateau F",
          "Mesa Plateau",
          "Origin Valley",
          "Lush River",
          "Dry River",
          "Sunflower Plains",
          "Desert M",
          "Mesa (Bryce)",
          "Mesa Plateau M",
          "Tainted Land",
          "Magical Forest",
          "Eerie",
          "Twilight Clearing",
          "Mystical Plains",
          "Highlands Center",
          "Thornlands"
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
          "Quagmire",
          "Silkglades",
          "Sludgepit",
          "Wetland",
          "Swampland M",
          "Twilight Swamp",
          "Fire Swamp"
        ]
      },
      "WASTELAND": {
        "contents": [
          "Arctic",
          "Boneyard",
          "Crag",
          "Quagmire",
          "Sludgepit",
          "Tundra",
          "Volcano",
          "Wasteland",
          "Tainted Land",
          "Fire Swamp"
        ]
      },
      "WATER": {
        "contents": [
          "Ocean",
          "River",
          "FrozenOcean",
          "FrozenRiver",
          "Bayou",
          "Lush Swamp",
          "Mangrove",
          "Marsh",
          "Coral Reef",
          "Kelp Forest",
          "Shield",
          "Tropics",
          "Ocean Oil Field",
          "Deep Ocean",
          "Lush River",
          "Twilight Lake",
          "Twilight Stream"
        ]
      }
    }
  },
  "Biome Groups": {
    "": {
      "BEACH": {
        "contents": [
          "Beach",
          "Tropics"
        ]
      },
      "DESERT": {
        "contents": [
          "Desert",
          "DesertHills",
          "Canyon",
          "Canyon Ravine",
          "Corrupted Sands",
          "Lush Desert",
          "Oasis",
          "Desert Oil Field",
          "Mesa",
          "Mesa Plateau F",
          "Mesa Plateau",
          "Dry River",
          "Desert M",
          "Mesa (Bryce)",
          "Mesa Plateau F M",
          "Mesa Plateau M"
        ]
      },
      "END": {
        "contents": [
          "Sky"
        ]
      },
      "FOREST": {
        "contents": [
          "Forest",
          "Taiga",
          "TaigaHills",
          "ForestHills",
          "Alps Forest",
          "Boreal Forest",
          "Cherry Blossom Grove",
          "Coniferous Forest",
          "Snowy Coniferous Forest",
          "Dead Forest",
          "Deciduous Forest",
          "Grove",
          "Maple Woods",
          "Meadow Forest",
          "Mystic Grove",
          "Orchard",
          "Redwood Forest",
          "Sacred Springs",
          "Seasonal Forest",
          "Shield",
          "Spruce Woods",
          "Temperate Rainforest",
          "Thicket",
          "Woodland",
          "Mega Taiga",
          "Mega Taiga Hills",
          "Extreme Hills+",
          "Flower Forest",
          "Mega Spruce Taiga",
          "Mesa Plateau F M",
          "Twilight Lake",
          "Twilight Forest",
          "Dense Twilight Forest",
          "Twilight Swamp",
          "Twilight Stream",
          "Snowy Forest",
          "Lighted Forest",
          "Deep Mushroom Forest",
          "Dark Forest",
          "Enchanted Forest"
        ]
      },
      "FROZEN": {
        "contents": [
          "FrozenOcean",
          "FrozenRiver",
          "Ice Plains",
          "Ice Mountains",
          "Alps",
          "Alps Forest",
          "Arctic",
          "Snowy Coniferous Forest",
          "Frost Forest",
          "Glacier",
          "Cold Taiga",
          "Cold Taiga Hills",
          "Ice Plains Spikes",
          "Cold Taiga M",
          "Snowy Forest",
          "Twilight Glacier"
        ]
      },
      "HILLS": {
        "contents": [
          "Extreme Hills",
          "Extreme Hills Edge",
          "Highland",
          "Sacred Springs",
          "Highlands"
        ]
      },
      "JUNGLE": {
        "contents": [
          "Bamboo Forest",
          "Jade Cliffs",
          "Jungle",
          "JungleHills",
          "Oasis",
          "Rainforest",
          "Tropical Rainforest",
          "Tropics"
        ]
      },
      "MAGICAL": {
        "contents": [
          "Cherry Blossom Grove",
          "Garden",
          "Mystic Grove",
          "Sacred Springs",
          "Tainted Land",
          "Eerie",
          "Magical Forest",
          "Enchanted Forest"
        ]
      },
      "MOUNTAIN": {
        "contents": [
          "Alps",
          "Alps Forest",
          "Canyon",
          "Crag",
          "Mountain"
        ]
      },
      "MUSHROOM": {
        "contents": [
          "MushroomIsland",
          "MushroomIslandShore",
          "Fungi Forest",
          "Mushroom Forest",
          "Deep Mushroom Forest"
        ]
      },
      "NETHER": {
        "contents": [
          "Hell",
          "Boneyard",
          "Corrupted Sands",
          "Phantasmagoric Inferno",
          "Undergarden",
          "Visceral Heap"
        ]
      },
      "PLAINS": {
        "contents": [
          "Plains",
          "Chaparral",
          "Flower Field",
          "Grassland",
          "Grove",
          "Heathland",
          "Lavender Fields",
          "Meadow",
          "Meadow Forest",
          "Orchard",
          "Prairie",
          "Steppe",
          "Thicket",
          "JungleEdge",
          "Origin Valley",
          "Sunflower Plains",
          "Tundra",
          "Twilight Clearing",
          "Mystical Plains",
          "Highlands Center"
        ]
      },
      "SAVANNA": {
        "contents": [
          "Brushland",
          "Savanna",
          "Savanna Plateau",
          "Mesa (Bryce)",
          "Mesa Plateau M",
          "Mesa Plateau F",
          "Mesa Plateau",
          "Oak Savanna",
          "Outback",
          "Scrubland",
          "Shrubland",
          "Thornlands"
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
          "Lush Swamp",
          "Marsh",
          "Moor",
          "Quagmire",
          "Silkglades",
          "Sludgepit",
          "Wetland",
          "Swampland M",
          "Twilight Swamp"
        ]
      },
      "WASTELAND": {
        "contents": [
          "Boneyard",
          "Crag",
          "Volcano",
          "Wasteland",
          "Fire Swamp"
        ]
      },
      "WATER": {
        "contents": [
          "Ocean",
          "River",
          "FrozenOcean",
          "FrozenRiver",
          "Mangrove",
          "Coral Reef",
          "Kelp Forest",
          "Ocean Oil Field",
          "Deep Ocean",
          "Lush River",
          "Twilight Lake",
          "Twilight Stream"
        ]
      }
    }
  }
}
```