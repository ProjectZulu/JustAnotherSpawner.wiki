Be sure to check the [[Changelog]].
* [Download Page](http://projectzulu.blogspot.ca/p/downloads.html)

Feel free to Donate:
<br> [![Alt Description][logo]][link]
[logo]: http://www.timbertrailparents.org/files/42/images/paypal-donate-button1.jpg
[link]: https://www.paypal.com/cgi-bin/webscr?cmd=_donations&business=casey%2ebiggs%40hotmail%2ecom&lc=CA&item_name=Project%20Zulu%20Develoment&currency_code=CAD&bn=PP%2dDonationsBF%3abtn_donateCC_LG%2egif%3aNonHosted


[33mcb92367[m[33m ([1;36mHEAD[m[33m, [1;33mtag: 0.16.18[m[33m, [1;31morigin/master[m[33m, [1;32mmaster[m[33m)[m obj.countEntitiesInRange and obj.countJASEntitiesInRange accept wildcard (*) as an entity name indicating any entity Revision++
[33m1e68b76[m[33m ([1;33mtag: 0.16.17[m[33m)[m Revision++
[33mecf1d7f[m Fix command in the form of /jas killall TYPE Should fix #120
[33m8130fa4[m Tweak interaction with Forge ShouldSpawn event. If JAS livinghandler OR spawnlistentry is overriden; ignore spawn event result. Should Fix #116
[33m1a46bc4[m[33m ([1;33mtag: 0.16.16[m[33m)[m Revision++
[33m8c31277[m For the Air spawn medium, include implicitly a check for Material that is nonliquid and does not obstruct movements. Allows for partial blocks such as snow and tallgrass to allow entities to spawn on them. #112 and #102
[33mf507ca7[m[33m ([1;33mtag: 0.16.15[m[33m)[m Merge branch 'dev'
[33m48d8897[m Revision++
[33m6faf9ab[m Fix issue with writeNBT tag not writing over values that already exist. Should Fix #111
[33mce249d1[m[33m ([1;33mtag: 0.16.14[m[33m)[m Merge branch 'dev'
[33mfc5bf73[m Revision++
[33m6902bd9[m Ensure entityPersistance Event is only processed ServerSide, should fix #107
[33m3ae8ecc[m Fix issue with writeNBT not parsing value arguments properly; resulting in NPE. Fix #109
[33ma4265db[m Fix issue with not extracting the proper tags from the Optional class for SpawnListEntry Fixes #108 - com.google.common.base.Present cannot be cast to org.mvel2.compiler.ExecutableStatement
[33mcf5db5a[m[33m ([1;33mtag: 0.16.13[m[33m)[m Merge branch 'dev'
[33m4246ecf[m Revision++
[33m992cc12[m Merge branch 'oldSpawnLoop' into dev
[33mcf32f4b[m Tweak effectivespawnlist to reflect new spawn loop.
[33m5692b2c[m Revert spawnloop to resemble Prev0.15, primary difference is moving getSpawnListEntry below CreatureType.canSpawnHere.
[33m6101a05[m Tweak CreatureType fallback when tags are absent to use .isNormalCube() instead of .isBlockNormalCube() as per vanilla.
[33mffa4132[m Fix potential off-by-one error in Command CanSpawnHere due to rounding errors when converting position from double to int
[33mc49f328[m[33m ([1;33mtag: 0.16.12[m[33m)[m Merge branch 'dev'
[33mae087b9[m Revision++
[33m17fc72e[m Abstract entity counting in the spawner, no longer check chunks.
[33mb6074e0[m[33m ([1;33mtag: 0.16.11[m[33m)[m Merge branch 'dev'
[33mb98cbc0[m Export ImportedSpawnlist to "ImportedSpawnlists.cfg". Revision++
[33m71dbb51[m[33m ([1;33mtag: 0.16.10[m[33m)[m Merge branch 'dev'
[33m22e9edc[m Make use of Forge AT making ChunkProviderServer.innerChunkProvider public to not use reflection
[33mf031f75[m 0.16.10 0 candidate. Disable alternative profiles; not ready yet. Includes Reflection optimization and KillAll arg fix Revison++
[33m7474269[m Merge branch 'feature/toggleableSpawner' into dev
[33m40f9390[m Cache reflection calls insteaf of Access Transformer.
[33m29dcb60[m Add AccessTransformer to expose StructureInterpreeter fields so reflection isn't needed
[33m45c3ce8[m Fix proxy package
[33m1d1d04a[m Fix off by one argument bug in full version of killall command
[33maf709ef[m Add AccessTransformer to expose StructureInterpreeter fields so reflection isn't needed
[33m5d13f23[m Rename TAGS to BASIC
[33m22462a9[m Rearrange the packages so they make some sense
[33mef2a0ed[m Throw exception when spawningProfile  doesn't match a known profile instead of defailting to MVEL
[33m1c2f45c[m Fix proxy package name
[33m5dd4dde[m Move GLOBAL SETTINGS category of entries to top of GlobalSettings file
[33m54e070b[m Prune useless legacy files
[33m8e5cb46[m Profile setting in GlobalProperties.CFG that allows toggling between MVEL and TAGS
[33m9f99d82[m Bring in 0.14.13 source to become the 'Tags' spawner.
[33m30018cb[m[33m ([1;33mtag: 0.16.9[m[33m)[m Forbid monster spawns in Peaceful
[33m8c66eea[m Merge branch 'dev'
[33m844b72a[m Revision++
[33mdefb529[m Fix Monster and Ambient using && instead of || during spawn conditiosn. Will fix the raining Zombies and Creeper issue.
[33m6dbfa01[m Reinstate cap check both at beggining and during spawn. i.e. Fix runaway vanilla squid spawns do to check only at begining of spawn cycle.
[33mf44e59a[m Merge branch 'feature/ASMMVEL' into dev
[33m88ad0c4[m Enable MVEL default ASM optimizer now that integer bug in MVEL is fixed
[33m14a31e6[m Update MVEL2 to 2.2.2 Final
[33ma5c4fce[m[33m ([1;33mtag: 0.16.8[m[33m)[m Add quickexit such that entities are not counted if there are no CreatureTypes ready to process it.
[33m809b0cd[m Move CreatrueType max spawn check outside spawn loop. Should reduce unnecssary checks once caps are filled.
[33m19224b5[m Revision++
[33m9c5aa19[m Merge branch 'dev'
[33m29656d2[m Fix LivingHandler parsing issue where despawnrate value was assigned to entity cap. despawnAge and despawnRate are now correctly set. Closes #100
[33m09acf6b[m Fix biome expression issue where A| B| were being backed by the wrong map. Closes #99
[33m8be9b2d[m[33m ([1;33mtag: 0.16.7[m[33m)[m Merge branch 'dev'
[33m836e5bc[m Fix issue with spawnlists not regenerating under all conditions
[33mcf5150a[m[33m ([1;33mtag: 0.16.6[m[33m)[m Merge branch 'dev'
[33m2b8b70d[m Fix entity duplication logic as well as logging format Fix shouldspawn log printing for adding to the invalid spawnlist
[33m027718b[m Change Json Error logging. Chain exceptions instead of logging error to ensure they are printed together
[33m348ab3a[m[33m ([1;33mtag: 0.16.5[m[33m)[m Merge branch 'dev'
[33m151a7d9[m Fix bug where BiomeGroups were being built without proper Attribute Map
[33m8828602[m Add toggle to determine if SpawnListEntries with a weight of zero are removed. True by default. Global such that it can be toggled before spawnlistentries are generated.
[33md4b7ecc[m[33m ([1;33mtag: 0.16.4[m[33m)[m Fix default Creature spawn conditions: were supposed to be || but we &&.
[33m1ced2c9[m[33m ([1;33mtag: 0.16.3[m[33m)[m Fix issue with BiomeSpawnList entries regenerating when they are set to not spawn (i.e. weight == 0)
[33m3a0bc47[m[33m ([1;33mtag: 0.16.2[m[33m, [1;33mtag: 0.16.1[m[33m)[m Merge branch 'dev'
[33m4b66b0a[m Revision++
[33m7f3f47d[m Be more explicit defining Srings for Block, BlockFoot, Entities, and WriteNBT Tag conversion. Use ' instead of " to keep GSON happy and avoid clunky escaping (\").
[33m8cb2a25[m Add Expression to MVEL crash reporting.
[33mdd03c59[m[33m ([1;33mtag: 0.16.0[m[33m, [1;32mfeature/modifications[m[33m)[m Merge branch 'dev16' into dev
[33m85585b5[m[33m ([1;31morigin/dev16[m[33m)[m Version++
[33me6cd9c5[m Include provider name with dimension ID for Dimension Command
[33m9b1e514[m Add 2 WorldAccessor tags. long totalTime - Total time for the world long timeofDay - The current world time in ticks, ranging from 0 to 23999. Closes #33
[33mcb9efd7[m Command CanSpawnHere now reports the probability success / # of trials of an entity to spawn in a given location, if at all. Ommitted if 100% Closes #76
[33m16aa529[m Actually register CommandDimension so it will work.
[33m28582a2[m Add Command entitystats to calculate mean/median/mode for entity density and entity distance to player Closes #70
[33m586c5d2[m Add command to determine the current dimension the player is in Closes #91
[33m9a161c3[m Merge branch 'feature/MVELErrorCatching' into dev16
[33m52a6f2c[m Add Better, though not great, error messages to MVEL execution blocks to better assist debugging Close #89
[33m00aba41[m Merge branch 'feature/errorspammingconsole' into dev16
[33m0557cc7[m Fix duplicate entity class / mappings detection. Close #86
[33mf814da0[m Merge branch 'feature/instantdespawn' into dev16
[33m71c56e8[m Remove unneccesary calcs in desawn determination method
[33m2e6b396[m Switch from PersistenceRequired hackery to using AllowDespawn forge event. Should provide better compatability, also allow entities to despawn normally once JAS is uninstalled or despawn tags are no longer used by user.
[33m2663125[m Add InstanctDespawn Tag. For compatability, only works if a despawn tag is present. Value key is "InstantDespawns Tags" to livinghandler as you would despawn tags. Closes #53
[33m7015be8[m[33m ([1;33mtag: 0.15.2[m[33m)[m Fix issue where despawn field for saving was reading from the spawn expression field. Should fix #90
[33m12f8703[m[33m ([1;33mtag: 0.15.1[m[33m)[m Fix issue where converter was not convtering maxspawnheigtht and minspawnheight tags properly,
[33m50cfc39[m[33m ([1;33mtag: 0.15.0[m[33m)[m Merge branch 'dev'
[33m1fc33c3[m[33m ([1;31morigin/dev15[m[33m)[m Merge branch 'feature/effectivespawnlist' into dev15
[33m5bd94e4[m Add Command effectivespawnlist generates a 'spawnlist' for the area surrounding the player based on simulating the spawning process Format: /jas effectivespawnlist <Player=CommanderSender> <CreatureType=*> <cycles=3> <ChunkDistance=8> /jas effectivespawnlist <CreatureType> <cycles> <ChunkDistance> /jas effectivespawnlist <CreatureType> <cycles> /jas effectivespawnlist <CreatureType>
[33mdf75fce[m temp Commit... working on spawn bug come back to this
[33m8c4c608[m Fix issue with entities spawning uncontrollable as they were not counting towards their caps
[33mec0f36b[m Fix issue default spawnlistentries 0-0-0-0
[33m5363351[m CreatureType CREATURE default expression to MVEL
[33m209ca94[m Create spawnlistentries for any newly added biome or entity mapping
[33m987ccf8[m[33m ([1;33mtag: 0.14.13[m[33m)[m Revision++
[33m84c5248[m 'Fix' issue with entities that use client side classes. They will now print an error log when accessed. Closes #84
[33m2396f5f[m[33m ([1;33mtag: 0.14.12[m[33m)[m Fix issue with CanSpawnHere never finding match for structures
[33mb5213b3[m Misc changes to Tags
[33m4c80db9[m Methods need not accept locations
[33m45afdb3[m Update readme to include info on MVEL being included. Could not find standalone copyrigth statement other than it is under Apache 2.0 and was developed primarily Mike Brock
[33m4c47af5[m Include MVEL source in the project as FML doesn't have an easy way to add a lib dependency. If more projects need it, MVEL could be extracted to a coremod/FMLmod so that projects could properly depend on it.
[33me7fca7f[m version to 15.DEV1 for initial trial
[33m7577b35[m remove Jeval lib
[33me14a01f[m Merge branch 'dev' into dev15
[33m604281e[m[33m ([1;31morigin/tagsToExpressionParsing[m[33m)[m Add entity tag. Expects the return of a JAS entity name to spawn.
[33m02fb2d1[m Add Log utility tag prepends [TAG_LOG] to message.
[33m578bdec[m Allow customization of loop iterations.
[33m5dd83b9[m Have a second local entity count, 'pack' to counteract the spawnInThisLoop (previously using the packsize count) Provides more options for expressions.
[33m72a09ef[m pack spawn loop coord randomization should be done primarily horizontally
[33m1003e03[m Add CountInfo to Tags to allow logic based on number of entities loaded or recently spawned.
[33m5dcb127[m Convert SpawnListEntry tags to the expression format
[33m0a50b65[m OR == || and AND == &&
[33m528d6bf[m Fix any tags relying on searchAndEvaluate. It was completely wrong, in so many ways.
[33mfb21540[m Fix handler new group setup using creaturetype as handlerId
[33m72b0227[m[33m ([1;33mtag: 0.14.11[m[33m)[m EmptyVanillaSpawnlists also clears nether structure spawnlist. Closes #83 Revision++
[33mb390f99[m Fix spawn crash caused by LivingHandlers without any valid entries
[33m0d2667f[m Fix creaturetype canspawn always return false
[33mef41229[m Fix importing issues and config formating
[33mcd578b6[m Add expression support for CreatureType. Attempts to convert old tags to expressions. Converter still doesn't convert properly,thuogh save/load of 2.0 settings seems to function Note OptimizerFactory.setDefaultOptimizer("reflective") is needed to function "ASM" doesn't work with all tags. Untested theory is that it has to do with the anonymous classes used in methods i.e. solidside.
[33mf58a604[m Add expression support for CreatureType. Convert old tags to expressions. Add toExpression method to KeyParsers.
[33m571e64b[m Create Tag Object to allow MVEL to call methods representing tags KeyParserWriteNBT no longer functions
[33mb19ede2[m Throw error exception to indicate to user the entity doesn't belong to any groups
[33m830184e[m[33m ([1;33mtag: 0.14.10[m[33m)[m Fix issue with spawnrange and despawnage not being called properly
[33md9b0e93[m Add MVEL depency and lib for dev
[33m1a15dad[m[33m ([1;33mtag: 0.14.9[m[33m)[m Revision++
[33m9644e74[m Fix issue with SpawnRange tag crash caused to accessing objects before construction
[33mc948b9d[m Fix issue with SpawnRange tag crash caused to accessing objects before construction
[33m0ca1471[m Consolidate some methods in spawn loop such as several CreatureType CanSpawn CountInfo tracks packsize
[33m551a7d9[m Remove old spawn loop
[33me3089cb[m[33m ([1;33mtag: 0.14.8[m[33m)[m Fix issue with CommandCanSpawnHere using FML instead of JAS mapping. Closes#82
[33m4df1924[m Reorganize SpawnLoop. Consolidate counting information into single object. Change order checks are done in preparation of them being consolidated to allow tags/parsing to fulfill their functions.
[33mba60772[m Merge LivinGroup into LivingHandler. This consolidates the 'livingID' into a single object. The ability to have groups within groups is no longer valid. Each LivingHandler can be parsed independently. Atributes are still available for grouping. Loss of feature is balanced by ease of use.
[33mfa15146[m Add SideEffect to Add/update/remvoe LivingGroup. LivingHandlers are added/removed as well as updating spawnlists for biomes and structures
[33ma3b3bea[m BoimeSpawnlist only adds spawns to valid or invalid if creaturetype != NONE
[33ma64904b[m Add add/remove mod methods to StructureHandler
[33m34275c2[m Formatting to biomeGroupRegistry
[33maea2d4f[m Add Sideeffect handing for UpdateBiomeGroup Modification: if group has changed or is empty empty spawnlists and generate new ones Add modification method to spawnlistregistry to add multiple spawnlistentries
[33mf0c8223[m When updating biomegroup the new BiomeGroupId may not be identical to the old BiomeGroupId
[33m929e16b[m Add Side effects handling to ModRemoveBiomeGroup: Remove spawnlists associated with the biomegroup.
[33mec03f9d[m Expose inner spawn data structures as public final. The reference shouldn't change so this should be acceptable. Makes mods function in a cleaner manner as well. Method calls for Modifications interface order still matters.
[33m095b5d9[m Fix ChunkSpawnChance being read as an integer. closes #79
[33m3ee1487[m[33m ([1;33mtag: 0.14.7[m[33m)[m Revision++
[33mcaa7d2c[m Fix ChunkSpawnChance being read as an integer. closes #79
[33me40780d[m Document requirement for modification call declaration. Was required anyway to ensure modifications leave database valid, doubly so now that references are being used (i.e. ModAddBiomeGroup).
[33m30e77f4[m Add SideEffect handling for ModAddBiomeGroup. Generate a spawnlist for the newly created group
[33m37d96d7[m Shouldn't be clearable. Cannot recreate anyway.
[33me36e1ca[m Might as well document that it needs to be done eventually
[33mde69537[m Obvious mistake
[33me0d0a53[m Add Command to add/remove/update BiomeSpawnList. Update currently functions as replace.
[33m4d5d366[m Add Command to add/remove/update LivingHandler. Update currently functions as replace.
[33ma30ea25[m remove useless comment
[33m4b47bfa[m Forgot to register commands
[33me1bcdb3[m Add commands to add/remove/update CreatureTypes Currently Update functions as replace.
[33md17f27e[m Add commands to add/remove/update LivingGroups. Currently Update functions as replace.
[33m02069d3[m Add appropriate autocompletes to CommandModBiomeGroup
[33m7d974a3[m Commands Need to be registered
[33m917e482[m Case None should throw format exception
[33mbd2b3d8[m Add BiomeGroup mod support for add/remove/update biome groups. Update is currently functions as a replace, though more atomic support may be supported in the future.
[33mceb471e[m Enable modifications to be processed n SpawnerTicker loop. Move Command Load/Save over to new system
[33m92d74d5[m Move spawn logic to within own event such that changes to spawn data can be changed without risking spawning reading invalid data
[33m5c2bdd0[m[33m ([1;33mtag: 0.14.6[m[33m)[m Merge branch 'dev'
[33m40de224[m revision++
[33mb68a44c[m Files with invalid JSON now also print the file name and path to the log along with the exception.
[33m7b06d12[m Fixed a bug where newly deleted spawnlistentry files did not re-populate themselves when removed entirely
[33m70b126d[m Recommiting gradlew because git struggled with binaries that change
[33m7afd124[m Update to MC-Forge v1.7.10
[33m48a8f39[m[33m ([1;33mtag: 0.14.5[m[33m)[m Revision++
[33ma6a9553[m Use isNormalCube() and not isBlockNormalCube() as one is randomly client side only for no raisin.
[33mc5f6fd1[m[33m ([1;33mtag: 0.14.4[m[33m)[m Attempt to handle null biome names #1
[33md5157c6[m Revision++
[33m77c4cec[m Fix saveworld error trying to delete already deleted files
[33m4182a1e[m Fix livingroup parsing issue with multiple entity modids
[33m707f440[m[33m ([1;33mtag: 0.14.3[m[33m)[m Revision++
[33md907c59[m Only Cancel chunkspawning for non-blacklisted biomes. Also, create a toggle in global properties.
[33m74c63be[m[33m ([1;33mtag: 0.14.2[m[33m)[m Revision++
[33m527985b[m PopulateChunkEvent.Populate event should set result not be cancelled
[33mab5c685[m[33m ([1;33mtag: 0.14.1[m[33m)[m Switch chunk spawn event to occur at PopulateChunkEvent.Populate.EventType.ANIMALS which custom dimensions should call for compatability
[33me2425c8[m Merge branch 'dev'
[33m48b8dc9[m Revision++
[33m7682d85[m Field should be private as its only use is internal
[33m245e46b[m Add FILE_VERSION to temporarySaveSettings.cfg
[33mf0aade9[m Fix LivingGroup parseer not handling the case where mappings are absent
[33mc4650cb[m BiomeSpawnList JSON should not save empty Tag strings to save space
[33m44cd31c[m Change biomegroups CFG to regenerate attribute and biomegroups when those json entries are deleted
[33mb3fbd0b[m Fixes for issues related to missing entities/groups. Enforeces 1 group == 1 handler contract.
[33md7ab9cc[m[33m ([1;33mtag: 0.14.0[m[33m)[m Merge branch 'dev' for v0.14 release
[33m1187c00[m Search through spawnlist when entity does not have a type
[33mec88ae8[m Merge branch 'dev14' into dev
[33m9829402[m[33m ([1;31morigin/origin/dev14[m[33m, [1;31morigin/mc17[m[33m, [1;31morigin/dev14[m[33m)[m Added errorhandling to generating Fml->Jas name mappings. Conflicting mappigns will not be added, but are documented with either A or B depending on if it occurs during reading config or generating entries not in the config. A: 'Duplicate entity class detected. Ignoring FML,JasName pair [{FmlName},{JasName}] for class, class {JavaClass}' or B: 'Duplicate entity mapping generating new entities. Entity-FML mapping Mapping [{JasName}] already exists. Iggnoring: [FMLname:class]=[{FmlName}:{javaClass}]'
[33m67314e6[m Fix off by one error when selecting entities to spawn.
[33mce4aa39[m Fix biomegroups not sorting groups with operators properly.
[33m07f6278[m Add FILE_VERSION to structure cfg
[33m2ddfce0[m Add FILE_VERSION to WorldGlobalSettings
[33m74a2223[m Allow readFromGson to be able to provide constructor arguments (which also select constructor) BiomeSpawnlist includes a fileVersion
[33m2dc0bc2[m getConstructor(...) only fetches public, getDeclaredConstructor(...) will fetch the desired private constructors
[33mbc31a50[m Add FILE_VERSION to LivingHandlers
[33m8d91116[m Handler builder should implement builder pattern
[33m72c5298[m Update ForgeGradle and Forge. Apparently I forgot to do this earlier.
[33m2a7b6b8[m Add CreatureType version along with Serializer and Deserializer
[33m94f1a65[m GsonHelper add getAsOrDefault line of helpers. As well, throw IllegalArgumentException when serialized class cannot be instantiated from no arg constructor
[33m9c97010[m Add GSON unwrapping helpers from MOSI
[33mf41b48e[m Add Jeval, update to latest Forge version, and update ForgeGradle to 1.2
[33m6e6e2c7[m Properyl setup SpawnerTicker so it ticks on an integrated server
[33m3864337[m Switch logging to Log4j
[33m6072c4c[m Tweak SaveConfig. Each world does not, by default, gets it Configuration setting: they all use the default one. World specific configuration can be added to the WorldProfiles array.
[33mb69d83b[m Add a FILE_VESION property to BiomeBlacklist.
[33mb122b17[m GsonHelper can create a new isntance even if the constructor is private, allowing serialization classes to keep serialize-only constructors while not exposing them to everyone
[33m1fc74cc[m LivingGroupSaveObject should use optionals instead of null to indicate absence
[33m1dea7cb[m Fix 1.7 compile errors
[33m23d6c3d[m Port to gradle setup for mc17. JAS compatability will be spun off to its own project
[33ma64880e[m[33m ([1;33mtag: 0.13.6[m[33m)[m Fix creature type spawn medium being incorrectly set
[33m4f3f809[m[33m ([1;33mtag: 0.13.5[m[33m)[m Fix off by one error when selecting entities to spawn.
[33m9ef9bf1[m Added errorhandling to generating Fml->Jas name mappings. Conflicting mappigns will not be added, but are documented with either A or B depending on if it occurs during reading config or generating entries not in the config. A: 'Duplicate entity class detected. Ignoring FML,JasName pair [{FmlName},{JasName}] for class, class {JavaClass}' or B: 'Duplicate entity mapping generating new entities. Entity-FML mapping Mapping [{JasName}] already exists. Iggnoring: [FMLname:class]=[{FmlName}:{javaClass}]'
[33m2bb5579[m[33m ([1;33mtag: 0.13.4[m[33m)[m Added errorhandling to generating Fml->Jas name mappings. Conflicting mappigns will not be added, but are documented with either A or B depending on if it occurs during reading config or generating entries not in the config. A: 'Duplicate entity class detected. Ignoring FML,JasName pair [{FmlName},{JasName}] for class, class {JavaClass}' or B: 'Duplicate entity mapping generating new entities. Entity-FML mapping Mapping [{JasName}] already exists. Iggnoring: [FMLname:class]=[{FmlName}:{javaClass}]'
[33m095d99c[m LivingGroup Gson in the same for as biome group using cateogires instead of fields and also add file version.
[33m5002381[m Add FileVersion to SaveConfig
[33m250950f[m Fix NPE when reading BiomeGroup Gson
[33m78cad77[m Tweak BiomeGroup save format. Category and GroupId inferred from category entry is in. Remove explicit fields.
[33mddbcbcc[m Gsonify global settings. Logging settings get their own file.
[33m57a169b[m Gsonify biomeblacklist. It now has its own file.
[33m640b92d[m Purge old Configuration setup, only GlobaProperties to go.
[33m4687fe0[m Move tempSaveSettings into general world directory. Set universal cleanse to affect entity handler and spawnlist folder.
[33m16517f1[m Gsonify biome SpawnListEntries. Remove structure handler old config loading. Fix "Use_Universal_Entity_CFG" and "Sort_Creature_By_Biome" being switched when serializing.
[33m2801310[m Create option for whether chunks are loaded or created for counting. Default is disabled.
[33m6aea1a6[m Search through spawnlist when entity does not have a type
[33m605d835[m StructureHandlerRegistry instance persists. Tweak accesors now that it contains immutable lists.
[33m297b2f9[m Gsonify StructureSpawnlists
[33me170188[m Gsonify LivingHandlers. Split handlers from spawnlistentries. They are not under savename/EntityHandlers instead of ModEntitySettings
[33mae7ea79[m "LivingGroups.cfg" not "LivingGroupsGSON.cfg"
[33mc61fba6[m CreatureTypeRegistry does't need to create a new instance every time WorldSettings reloads.
[33m8aca12e[m Fix biomegroups not sorting groups with operators properly.
[33m5be05ae[m[33m ([1;33mtag: 0.13.3[m[33m)[m Fix biomegroups not sorting groups with operators properly.
[33m583c49d[m Gsonify CreatureType
[33m88dab86[m Gsonify LivingGroups
[33m2ccd831[m Use Treemaps instead of hashmaps so that configs are sorted lexicographically (alphabetically) Also, found generic sort by value. Could be useful.
[33mf3d4622[m Gsonify BiomeGroupRegistry
[33mc1eb16f[m[33m ([1;33mtag: 0.13.2[m[33m)[m Merge branch 'dev'
[33m044034c[m Extend BiomeTag functionality to allow BiomeAttributes or BiomeGroups by prefixing with A| or G| repsectively.
[33m87565c7[m Gsonify SaveConfig, WorldProperties, and TempEntitySettings. Part II.
[33m3544a81[m Fix build error in BiomeGroupRegistry when creating fresh configs.
[33m342beb4[m Gsonify SAveConfig, WorldProperties, and TempEntitySettings.
[33m5a96150[m Minor Formatting
[33m3107d41[m Fix issue with Custom Entity Categories not saving
[33mf2ca136[m[33m ([1;33mtag: 0.13.1[m[33m)[m Fix issue with Custom Entity Categories not saving
[33mfd05002[m BiomeGroupRegistry Immutable-ify
[33m7f0b294[m[33m ([1;33mtag: 0.13.0[m[33m)[m Merge branch 'dev'
[33m7a7be4d[m Merge branch 'dev13' into dev
[33m4157321[m[33m ([1;31morigin/dev13[m[33m)[m Add Biome Tag. Format is similar to liquid. :Biome,Range,Offset,BiomeMapping :Biome,Range,BiomeMapping (Offset is assumed 0) :Biome,BiomeMapping (Range & Offset are assumed 0) Range can be singular value for isometric range, can specify x/y/z. Y is optional. Values cannot be negative. Offset can be specified by x/y/z. Y is optional. Values can be negative.
[33mb474619[m Version++
[33m509bb85[m Add 'postspawn' parent tag. Called after entity intialization during spawning. Identical to 'spawn' parent tag in terms of valid child tags. Can be attached to LivingHandler or SpawnListEntry As it occurs after the entity has spawned, 'restricting' or not has no effect on the entity. Pretty much only useful for NBT writing. Closes #69
[33m9b0266b[m Expose the default/global instant despawn distance via configuration. Closes #68
[33mb7bc087[m Add JAS command CanDespawnHere. Format identical to CanSpawnHere. Closes #65
[33mbc7c47c[m Increase Clod size to 2. Include proper calculations for edges. Closes #62
[33m100fab9[m Tweak ChunkStats to count entities per creatureType. Chunk Entity totals are current chunk + all neighbouring cells totalling a 3*3 chunk localized area.
[33m39dd766[m[33m ([1;33mtag: 0.12.9[m[33m)[m Merge branch 'dev'
[33m0f9e555[m Fix spawnlistentries not saving optional parameters.
[33mafaa300[m Rework BiomeCaps to be per CreatureType.
[33mf57dca4[m[33m ([1;33mtag: 0.12.8[m[33m)[m Merge branch 'dev'
[33m3a32315[m Fixup Package Name lookup to cache by BiomeID. Should incompatability issue with WrapperBiomes in Mystcraft et al.
[33m314e0cc[m Biome Chunk Caps. See BiomeCaps.cfg. Enabled/Disabled via config toggle. Default cap is 20 entities per chunk. If chunk containing multiple biomes they are averaged.
[33m08e8326[m Fix KillAll command filter not filtering.
[33m78c5027[m[33m ([1;33mtag: 0.12.7[m[33m)[m Fix KillAll command filter not filtering.
[33m03b2deb[m Add Chunk Spawn Chance variable to each creature type. Controls how oftren this entity will chunks spawn, if at all. 0 == never, 1.0 == always.
[33m068bb22[m[33m ([1;33mtag: 0.12.6[m[33m)[m Add Chunk Spawn Chance variable to each creature type. Controls how oftren this entity will chunks spawn, if at all. 0 == never, 1.0 == always.
[33m41245c7[m Expose Entity chunk spawn distance in GlobalProperties. Must be >= 1. Create Entity chunk count distance parameter which limits the number of chunks away from a player entities must be within to be counted. Setting to <=0 will impose no limit and use all currently loaded chunks. Exposed via GlobalProperties. Default is 8 chunks. Commands Composition, Locate and CountCap are all determined within the bound of EntityChunkCountDistance.
[33m6fc4f96[m Expose Entity chunk spawn distance in GlobalProperties. Must be >= 1. Create Entity chunk count distance parameter which limits the number of chunks away from a player entities must be within to be counted. Setting to <=0 will impose no limit and use all currently loaded chunks. Exposed via GlobalProperties. Default is 8 chunks. Commands Composition, Locate and CountCap are all determined within the bound of EntityChunkCountDistance.
[33mcfe1d67[m Fix bug in despawning where non-despawning entities were still eligable for instant-despawning.
[33m0ae2275[m[33m ([1;33mtag: 0.12.4[m[33m)[m Fix bug in despawning where non-despawning entities were still eligable for instant-despawning.
[33m9372857[m Corrent issue in random selection of entities from groups being off by one
[33m6794c61[m[33m ([1;33mtag: 0.12.3[m[33m)[m Corrent issue in random selection of entities from groups being off by one
[33md817204[m Fix biome groups being composed incorrectly
[33m7707516[m[33m ([1;33mtag: 0.12.2[m[33m)[m Fix biome groups being composed incorrectly
[33m85e8a6e[m Fix biome not regenerating when empty. Tweak entity to generate groups for new entity mapping identical to biomes.
[33m67bc176[m[33m ([1;33mtag: 0.12.1[m[33m)[m Fix biome not regenerating when empty. Tweak entity to generate groups for new entity mapping identical to biomes.
[33mf408786[m[33m ([1;33mtag: 0.12.0[m[33m)[m Merge branch 'dev' for 0.12.0
[33ma65316d[m Merge branch 'dev12' into dev
[33m4387d02[m Version++
[33m073139c[m Fixup some livingroup errors where . period was not \\ escaped
[33m4ff4ca7[m Detect when new mappings are added and create a group from them even if groups have already been created.
[33m636fbaf[m Replace reverse mapping looking with bimap. Process mappings twice, once look loading already saved values. Then values not already created. New mappings are gauranteed to be unique, even if only by prefixing with a number.
[33mac3fbe6[m Clearup some logging.
[33m594bd38[m Add set algebra operations to entity groups. Union(+), Complement(-), and Intersection(&).
[33mf53b6dd[m Readd set algebra operations to biome groups. Union(+), Complement(-), and Intersection(&).
[33m0c1480e[m Convert biomegroup parsing to the dynamic style used by entity groups. Still lacks group arithmatic.
[33ma1e743b[m Fix composition to count entities with multiple types only once for each type. Fix canSpawnHere to deal with entities that have a random chance to spawn by making multiple attempts.
[33m3365ec9[m Update environment and mappings for recent forge version on 1.6.4
[33ma33a000[m Add Dim tag. Accepts a single integer value and compares it to current dimension ID. Is invertible and chainable.
[33mb4aafef[m[33m ([1;33mtag: 0.11.9[m[33m)[m Add Dim tag. Accepts a single integer value and compares it to current dimension ID. Is invertible and chainable.
[33m59b77a8[m Revision++
[33m406792c[m Fix killall command error when specifying TYPE without player. Change chunk spawner random from world random() to the chunk random() instance.
[33mb380821[m[33m ([1;33mtag: 0.11.8[m[33m)[m Revision++
[33m527a02a[m Fix killall command error when specifying TYPE without player. Change chunk spawner random from world random() to the chunk random() instance.
[33m139009e[m Fixup some runtime errors. Seems to work. Still need to revisit commands.
[33m5fd4d4a[m First pass at integrating EntityGroups. Compiles, likely doesn't actually work. Commands need tweaking.
[33mcbf91b5[m Include both AtrributeList and BiomeList for old style group configuration where groupID is derived from Configuration Category name.
[33mc9722dc[m Segregate the default entity groups by modID.
[33mf2821c6[m Disallow abstract classes from being mapped entities.
[33ma5ab6c9[m Add Attribute support for LivingGroups
[33me7e8b6b[m Revision++
[33m5c6d6e8[m[33m ([1;33mtag: 0.11.7[m[33m)[m Revision++
[33m32508c0[m Fix location bug conditioning to be validX && validY && validZ. Tweak /canspawnhere color codes for absnet biome tags and absent spawnlist. Fix sneaky logger lieing about spawning biome.
[33mffb45fc[m Fix location bug conditioning to be validX && validY && validZ. Tweak /canspawnhere color codes for absnet biome tags and absent spawnlist. Fix sneaky logger lieing about spawning biome.
[33m0622c13[m Include topological sorting for entity groups. Allowing entity groups to contain other entity groups.
[33me8338e3[m Initial setup of functional entity group registry
[33mcc5d5a4[m Cleanup SaveConfig Prop calls in WorldProperties
[33m6ab84dd[m Merge branch 'refactor/spawnlistregistry' into dev12
[33ma4d0bf7[m Remove disabled spawn logging spam
[33m89f1435[m Remove disabled spawn logging spam
[33m9d05af7[m Revision++
[33m4ca30ed[m[33m ([1;33mtag: 0.11.6[m[33m)[m Revision++
[33m085d7de[m Additional Spawn logging options. SPAWNING, as it has before, controls whether a spawn message is logged. SPAWNING_NAME toggles appending the entity name SPAWNING_TYPE toggles appending the creature type SPAWNING_POS toggles appending the entity position SPAWNING_BIOME toggles appending the biome at position
[33m246c170[m Additional Spawn logging options. SPAWNING, as it has before, controls whether a spawn message is logged. SPAWNING_NAME toggles appending the entity name SPAWNING_TYPE toggles appending the creature type SPAWNING_POS toggles appending the entity position SPAWNING_BIOME toggles appending the biome at position
[33m84c8900[m Revision++
[33ma8e3e78[m Fix location tag parsing being off by 1.
[33m530af58[m[33m ([1;33mtag: 0.11.5[m[33m)[m Revision++
[33m19835ba[m Fix location tag parsing being off by 1.
[33m97112f8[m Revision++
[33m737a39c[m Fixed crash when saving after changing save configuration SaveConfig sortByBiome correctly inherits from GlobalProperties. Fix bug in maxHeight and minHeight tag where they were evaluated backwards. They are now also invertible.
[33m9bdbada[m[33m ([1;33mtag: 0.11.4[m[33m)[m Revision++
[33mbc05e89[m Fixed crash when saving after changing save configuration SaveConfig sortByBiome correctly inherits from GlobalProperties. Fix bug in maxHeight and minHeight tag where they were evaluated backwards. They are now also invertible.
[33m046c928[m Rename Biome interpreters, handlers and registry to Structure. For clarity. Clear up some javadoc.
[33mcc3a050[m Cleanup CreatureHandlerRegistry. Rename LivingHandlerRegistry.
[33m730ffe0[m Revision++
[33m54ee4d7[m Fix NPE when creating accessing world settings when creating new worlds.
[33m92d4c2b[m[33m ([1;33mtag: 0.11.3[m[33m)[m Revision++
[33m63facd5[m Fix NPE when creating accessing world settings when creating new worlds.
[33m40633d4[m Create and refactor in biome SpawnListRegistry.
[33m708d3df[m Revision++
[33mad0783a[m[33m ([1;33mtag: 0.11.2[m[33m)[m Revision++
[33m295f7e4[m Fix critical error in determining entity age. 1.6 causes persistenceRequired to set age to 0. Circumvented by using seperate entity age counter.
[33m5fb9702[m Fix critical error in determining entity age. 1.6 causes persistenceRequired to set age to 0. Circumvented by using seperate entity age counter.
[33mba75fb1[m Revision++
[33meee36af[m Fix buildscript not including Compatability module. Fix ClassNotFoundException when using KillAll and Locate on a dedicated server. Closes #61 Fix bug with Entities Tag which consulted the localized name. It instead uses the registration name. It is not case sensitive.
[33m24d603e[m[33m ([1;33mtag: 0.11.1[m[33m)[m Revision++
[33m5a9b885[m Fix buildscript not including Compatability module. Fix ClassNotFoundException when using KillAll and Locate on a dedicated server. Closes #61 Fix bug with Entities Tag which consulted the localized name. It instead uses the registration name. It is not case sensitive.
[33m5657209[m Fix inconvertible type error
[33m96406c6[m[33m ([1;33mtag: 0.11.0[m[33m)[m Fix inconvertible type error
[33m2e29ed9[m Merge branch 'dev'
[33m1466983[m Version++
[33m3b2658d[m Add Location tag. Evaluates if current location is within a target cube specified by midPopint (X,Y,Z) and a variance in each direction. Format :location,targetX,targetY,targetZ,varX,varY,varZ. Note that the range in along a coordinate specifiecd by a target and variance is from (targetX - varX -> targetX + varX)
[33m2e46dce[m Merge branch 'primaryRefactor' into dev
[33mb4a02c5[m Remove depreciated annotations
[33mccbe8fc[m Properties renamed appropriately to GlobalSettings to better contrast with WorldSettings
[33m8c17e70[m Enabled WorldProperties to save to config after loading. Fix structure config saving. Command save config works.
[33m8327d36[m Initial refactor. Registry enums reduced to classes and contained in static WorldSettings. Reading from configuration files works. LoadConfig command works.
[33m535fcfc[m Refactor KeyParserGround and KeyParserSky to extend KeyParserBoolean. Should be easier to maintain.
[33m495fa15[m Add IsTamed and IsTameable tags. Chainable and invertible. All entities that extend EntityTameable are compatible. Entities with non-standard hierarchy may have there entity implement the jas.api.ITameable interface.
[33m90f78e2[m Fixup critical error in /jas canspawnhere
[33m77604ed[m Cleanup CommandJasBase.
[33m202e06e[m Condense various /jascommands into a single /jas commandname
[33m27f2331[m JAS CommandCanSpawnHere is Structure aware. Supports diaplying multiple spawnlist entries.
[33m316d36f[m Improve jaslistspawns. Player will target structure instead of biome if present. Biome package name or structure name can be supplied instead of player. When player or target is not supplied command sender player is used. If entity type is not supplied wildcard '*' is used.
[33mda6550a[m Fix inconvertible types error
[33m7c03631[m Add error handling to compatability module loader
[33m8e23d30[m Merge branch 'feature/CapCommand' into dev
[33m76b6425[m[33m ([1;31morigin/feature/CapCommand[m[33m)[m Locate Command should not accept 3 arguments.
[33m3fb81d9[m Cleanup JasCanSpawnHere, If <targetPlayer> is ommitted. Command Sender is assumed target player.
[33ma6b8ade[m Add JasListSpawns 0 argument parsing, sending player, * entity
[33mb50c929[m Cleanup JasCountCap. With no args, target player is sender and wildcard '*' is assumed for entity target.
[33ma07d330[m Add third parameter to KillAll for filtering entity name. Performs contains check with entity name using provided string.
[33m510854e[m Merge branch 'compatability/tfsupport' into dev
[33m32d531b[m Build script to create a standalone compatability module.
[33m87d5c95[m Multiple Eclipse environments. One for developing the compatibility module and another to use the compiled compat module loaded via the mods folder.
[33md79ccf4[m Seperate Compatability code into its own mod. Create CompatabilityRegistrationEvent for registering objects outside JAS. Create logicless classes representing TF forest for compiling. Proper JAS development should be done with the obfuscated compatability module alongside obfiscated TF (and etc.).
[33m8b52b71[m Fix command compatability with entries with spaces. Entries with spaces must be surrounded by quotations.
[33m96865e9[m Add JAS command /jasentitypackage. Sends message to player stating the package name of the class registered to the provided entity name. Format "/jasentitypackage <EntityName>". Target entity to get package name of.
[33mccccf93[m Add JAS command /jaslocate. Sends message to player stating location of entities with the provided name or in the provided group. Displayed name is green if it can despawn, red if it cannot in its current state / location. Format "/jaslocate <targetPlayer> <EntityTarget>". Target Player is used for dimension to scan. EntityTarget can be creature type or entity name. '*' is used for all. Format "/jaslocate <EntityCategory>". Uses calling player as target player. EntityTarget can be creature type or entity name. '*' is used for all. Format "/jaslocate ". Uses calling player as target player. Assumes wildcard '*' for entity type. Note that due to the possibly large chat messages, an enhanced chat client (primarily one with a scrollbar) is recommended to be able to see them locations.
[33ma64d26f[m Add JAS command /jaskillall. Kills all entities of the target type in the dimension of the player. Also number of despawnable entities of each type and specific entity. Format "/jaskillall <targetPlayer> <EntityCategory>". Target Player is used for dimension to scan. EntityCategory is type to kill. '*' is used for all. Format "/jaskillall <EntityCategory>". Uses calling player as target player. EntityCategory is type to kill. '*' is used for all. Format "/jaskillall ". Uses calling player as target player. Assumes wildcard '*' for entity type. Note when using "*" entities of type NONE will be killed, bu only those that extend EntityLiving.
[33mca82ae0[m Add JAS command /jascomposition. Sends chat messege to player number of loaded entities of specified type. Also number of despawnable entities of each type and specific entity. Format "/jascomposition <targetPlayer> <EntityCategory>". Target Player is used for dimension to scan. EntityCategory is type to tally. '*' is used for all. Format "/jascomposition <EntityCategory>". Uses calling player as target player. EntityCategory is type to tally. '*' is used for all. Format "/jascomposition ". Uses calling player as target player. Assumes wildcard '*' for entity type.
[33me719482[m Fix errors in CountCap when providing player
[33mddfeaca[m Fix compile error Section character must be expressed at utf \ u00A76
[33m9a1b4be[m Add JAS command /jascanspawnhere. Sends chat messege to player with whether chosen entity could spawn at players location (neglecting players collision box). Format "/jascanspawnhere. <targetPlayer> <EntityName>".
[33md7bf155[m Add JAS command /jaslistspawns. Sends chat messege to player with valid spawn list entries contained in the biome the target player is in of the specified type Format "/jascommandcap <targetPlayer> <EntityCategory>". Entity Category is not case sensitive and * will do all.
[33md5cf452[m Add JAS command /jascountcap. Sends chat messege to player comparing current entity category numbers compared against their respective cap. Format "/jascommandcap <target Dim> <EntityCategory>". targetDim can be int or player. Entity Category is not case sensitive and * will do all.
[33mc1726f7[m[33m ([1;33mtag: 0.9.7[m[33m, [1;33mtag: 0.10.0[m[33m)[m Revision++
[33m99038be[m Add Biome blacklist to GlobalProperties.cfg. Setting any biome to true will disable JAS's ability to spawn entities in those biomes. Any Biome in the blacklist will not be cleared by the "Empty Vanilla SpawnLists on Start" setting.
[33mc14bf6a[m Update Eclipse Classpaths
[33me330850[m Revision++
[33m959bef6[m Fix issue with tempSaveSettings not saving actual setup.
[33m8cbdb89[m Update eclipse for 1.6.2
[33m9f0940b[m Fix issue in structure spawn list logic when accessing reflected fields from child.
[33m83f2640[m Initial port to 1.6. Everything should work. Entities extended EntityLivingBase instead of EntityLiving will not have support yet.
[33ma30ef7d[m Update Eclipse for 1.6 Workspace. Server still not working, but is broken in Forge eclipse as well.
[33m3939c9e[m[33m ([1;33mtag: 0.9.4[m[33m)[m Merge branch 'dev'
[33mcf7a701[m Revision++
[33m0c17f97[m Gamerule doCustomMobSpawning is added to all worlds on WorldLoad for MCPC compatability. Should Close #57
[33md9d7e65[m Gamerule doCustomMobSpawning is added to all worlds on WorldLoad for MCPC compatability. Should Close #57
[33m5aec21f[m[33m ([1;33mtag: 0.9.3[m[33m)[m Merge branch 'dev'
[33m5528ad4[m Remove log spam caused by replaced Nether Biome
[33m72e1d7d[m[33m ([1;33mtag: 0.9.2[m[33m)[m Merge branch 'dev'
[33m12041c9[m Fix bug in import caused premature file-creation
[33m7462b8e[m[33m ([1;33mtag: 0.9.1[m[33m)[m Merge branch 'dev'
[33m905c854[m Fix magic NPE bug when group contains invalid biome. Prints Warning Message. Revision++
[33m7770569[m[33m ([1;33mtag: 0.9.0[m[33m)[m Merge branch 'dev'
[33m94cf260[m MinorVersion++
[33mbd7e287[m Merge branch 'dev0.9' into dev
[33mee6247d[m[33m ([1;31morigin/dev0.9[m[33m)[m Merge branch 'feature/writeNBTtag' into dev0.9 Closes #48
[33m84a948e[m Add writeNBT tag. Valid for SpawnList and LivingHandler {spawn} tags.
[33m1f9114d[m Create class to wright nbt data to NBTTagCompound from a string format. Format essentially functions as "tagetTag,TargetTagID,value". Container tags do not, obviously, have a value. Add some parsing options to ParsingHelper for additional data types.
[33m6bf19e6[m Fix spawning bug when spawnlistentry spawn is not enabled.
[33m97d4e31[m Add Random Tag. Evaluates to the format of randomIntBetween(0->RandomRange) + RandomOffset <= maximum. Format `:random,RandomRange,RandomOffset,maximum`
[33m1182fdb[m Add Entities tag. Search for entity by name within range. Identical to player tag, with an added name parameter. Format :entities,searchName,minSearch,maxSearch,min#,max# Closes #49
[33mdb1da5b[m Fix allbiomes null biomes bug
[33ma2458de[m Merge branch 'feature/biomeAttribute' into dev0.9 Closes #51
[33m2f7a6f5[m Remove old unused method to clear vanilla spawnlist
[33mcaee4f7[m Call BiomeDictionary registerall() to ensure all biomes are registered in post-init.
[33mc95e270[m Add 'allbiomes' attribute.
[33mebce8ff[m Attributes and Mappings can be added or subtracted when resolving biomegroups by adding a '+' or '-' in front of their names. '+' is the default operator.
[33maa16c97[m BiomeGroups should store their content strings used to determine applicable biomes and attributes
[33m454afdf[m Attributes can be added to BiomeGroups by adding their name prefixed with 'A|'
[33me42ae72[m Each BiomeDictionary Type is represented by an attribute. Custom attributes can be added similarly to custom biome groups. Neither Attribute IDs, BiomeGroups, or BiomeMappings are not allowed to be the same. BiomeMappings overwrite Attribute IDs overwrite BiomeGroups.
[33me0850e9[m Fix issue with alternating shared save configurations from different worlds
[33m102086f[m Merge branch 'feature/useability' into dev0.9 Closes #52
[33m2096b55[m All Entities shouldSpawn properties default to true. Spawning still does not occur if the entity type is NONE or wieght <= 0.
[33md315a83[m Clear vanilla spawnlists is enabled by default, still toggleable by configuration.
[33m440aabd[m When EmptyVanillaSpawnlist is enabled, vanilla spawn list entries are still imported. JAS now searches all vanilla entry types irrelevent to the type of Entity JAS detects.
[33maa327d3[m Cleanup some commented out crap
[33m552423c[m Fix bug when switching between Universal and modConfig directory styles where all entities would be printed into all mod configs.
[33mc1b16cb[m Merge branch 'feature/spawnListOptionals' into dev0.9 Closes #30
[33mf08d925[m Tweak parsing property tag failure message to better indicate which parent tag is failing
[33m88e03bf[m Setup SpawnList optional with valid property keys
[33mf72d36b[m LivingHandler and SpawnList optional can be chained together by prefixing either or both with the AND '&' symbol. Spawn parent tag now considers the operands '&' or '|' as valid prefixes.
[33mb729049[m SpawnListEntry Configured to read and save optional parameters
[33mbdeda32[m Merge branch 'feature/parserUpgrade' into dev0.9
[33m65ad37c[m Add Toggle for Universal Entity CFGs instead of modSpecific. Improve toggling to remeber previous saved sorting. Applies to sortByBiome as well. Closes #47
[33m5540285[m Add SaveCurrent loaded to configuration for StructureHandler
[33mc5fdd8c[m Add SaveCurrent loaded to configuration for LivingHandler and SpawnListEntries
[33m6c85d2b[m Add SaveCurrent loaded to configuration for Entity Categories
[33m4dbba90[m[33m ([1;33mtag: 0.8.4[m[33m)[m Merge branch 'dev'
[33m1a56dcb[m Fully fix the NPE when accessing entity name for logging after spawning.
[33ma121353[m Refactor configuration proerty getters into cutom Configuration class
[33m2d36371[m Add SaveCurrent loaded to configuration for BiomeGroups
[33m6a893a5[m Revision++
[33mfc5cb82[m[33m ([1;33mtag: 0.8.3[m[33m)[m Merge branch 'dev'
[33mbd1579f[m Adds ability to set default save_name Closes #50
[33m57106ce[m RevisionNumber++
[33m5a9bc91[m[33m ([1;33mtag: 0.8.2[m[33m)[m Merge branch 'dev'
[33m0c0b1e6[m Should fix issue reading an entities name before its initialized
[33m5ef5e90[m[33m ([1;33mtag: 0.8.1[m[33m)[m Merge branch 'dev'
[33m9a0d387[m Fix infinite folder issue.
[33me2b8c3a[m[33m ([1;33mtag: 0.8.0[m[33m)[m Merge branch 'dev' for 0.8.0
[33medf9e9c[m MinorVersion++
[33m54f32ab[m Add nearby player tag. Format :player,minSearch,maxSearch,min#,max#. Chainable, invertible. Closes #34 Fix KeyParserRange error: bounds should be inclusive.
[33md8d95e2[m Fixed issue in range Calculation for cases where min>max. When max>min, range is min->max When min>max, range is max->+INF & -INF->min
[33ma29988e[m Light and Torchlight tags are now invertable.
[33m8c08602[m Add Origin Range Tag. Invertable and chainable. Checks if distance to spawn is within range. Format identical to light or torchlight. Limited to integers. Valid for category and livinghandler and for spawn and despawn. Closes #42.
[33mb538464[m Fix issue where blockRange was not considered valid tag for spawning. Closes #45.
[33m1122906[m Add ModSpawn Tag; calls default getCanSpawnHere. Invertable and Chainable. Closes #39
[33m4c82e6e[m Refactor isValidLocation KeyParser evaluate to accept Entity if applicable
[33mf7dee6f[m Set JAS to load after everything. Closes #44
[33m87dede8[m Clarifying Config Comments about OS case-sensitivity / invalid characters.
[33m267ea4b[m Merge branch 'refactor/worldselect' into dev
[33m80e893a[m Configuration importing on world creation can be setup via SaveConfig.cfg
[33m7c9441b[m SaveName, while defaulting to worldname, can now be configured via SaveConfig.cfg Closes #32
[33m8abafd6[m Merge branch 'refactor/biomegroup' into dev
[33m7318455[m[33m ([1;31morigin/refactor/biomegroup[m[33m)[m BiomeGroups with 0 entries should be declared.
[33m3b3ee61[m Default BiomeGroups Immutable. Use/allow custom mappings for simpler package names. Closes #43
[33m3c0371b[m Minor Version++
[33m1b263f1[m[33m ([1;33mtag: 0.7.2[m[33m)[m Merge branch 'dev'
[33m0eb8b40[m Fix bug in handling MaxSpawnRange tag
[33m5426625[m[33m ([1;33mtag: 0.7.1[m[33m)[m Merge branch 'dev'
[33meda0557[m Remove forced living handler isInLiquid check for all entities using {spawn}
[33mb992ba8[m Default BiomeGroups Immutable
[33m5eca203[m[33m ([1;33mtag: 0.7.0[m[33m)[m Merge branch 'dev'
[33m9a06287[m Major Version++
[33m3e9481a[m Allow toggling Spawn logging independent of debug logging. Debug logging still functions as master switch. Closes #41
[33m5b5d8cf[m Custom Entity Categories can be added by entering their names in the extra categories section of CreatureType.cfg Closes #40
[33m567bc6b[m Tags to check if entity is on the "top block" or "filler block" of the biome it is standing in.
[33m951cb7e[m Change Sky tag to strict can see sky check. Introduce ground as sky loose sky check.
[33m9d47cef[m Merge branch 'configCategory' into dev
[33m27c5e2c[m Torch Light Tag
[33mc8311ee[m Change format of rotation-potion tags. Rotation-Position seperated by commas, internal delimeter / seperating x/y/z Change integer parsing to remove non-numeric characters. Allowing commenting, brackets.
[33mf232115[m Fix isInverted checks to consider that ! may be second character
[33mb159722[m Fix parsing of special operators !|& such that order does not matter
[33m13d116d[m Change proprety tag delimter parsing to be done by KeyParser. Tag is still assumed seperated by comma {tag,valueToBeParsed}
[33m12d4318[m Add Difficulty Tag
[33m23c2e0b[m Implement tags for each category to mirror default behaviour. Remove unneeded type classes.
[33m41221b5[m Category Tag support. "" Will use default pre-programmed logic. Adding {spawn} will function as regular.
[33m8cc2e93[m Add additional Tags Liquid, Normal, Opawu, Sky, and SolidSide
[33ma8763cf[m Refactor Keys to call KeyParser Class. Delegates parsing through enum. Generalizing all parsing.
[33mfb2db07[m[33m ([1;33mtag: 0.6.1[m[33m)[m Merge branch 'dev'
[33m1218e96[m Minor Version++
[33m5c5beae[m Remove data dependency of static spawner classes. Hypotehtically this reduced any chance of concurrency issues if multiple world update loops are called in different threads. Not convinced this is neccesarily a problem, but was poor practice non the less.
[33m07e4491[m Fix obfuscated name issue. Entityliving age name is incorrect.
[33m4e8b078[m Rework ClassPath to UserLibrary. Easy to add extra mods without specific lined dependencies for each.
[33m9308d69[m Update Mappings for 152
[33me4d2a8a[m[33m ([1;33mtag: 0.6.0[m[33m)[m Merge branch 'dev'
[33m903aacf[m Major Version++
[33m63c10aa[m Remove deprecianted methods
[33m9d6b438[m Change can seeSkyCheck to check if higher than highest non-opaque block
[33m8b5b84c[m Improve spawn messages to include creature type, register name, and localized name.
[33m08964ef[m Add minSpawnHeight and maxSpawnHeight chainable tags.
[33m054c691[m Merge branch 'logicalParsing' into dev
[33m4c97e22[m Applying improved tag parsing with & and | operators to despawning.
[33mc73b7cb[m Change Parsing of Spawn tag to include & and | operations.
[33m5823f37[m[33m ([1;33mtag: 0.5.2[m[33m)[m Merge branch 'dev'
[33m340c45a[m MinorVersion++
[33m268a9c2[m Actually Fixes issue with null spawnlists
[33m79cef5c[m[33m ([1;33mtag: 0.5.1[m[33m)[m Merge branch 'dev' for 0.5.1
[33m31a38b1[m MinorVersion++
[33me7592b3[m Clear spawnlist twice to catch everything. Closes #25
[33m4e2a00b[m Fix up debug logging messages. Closes #24
[33mab334a0[m Added a null check when emptying spawnlists to catch when other mods null them. Closes #26
[33mfa3e9a9[m Add and Cleanup some log messages.
[33m900c7f3[m[33m ([1;33mtag: 0.5.0[m[33m)[m Merge branch 'dev'
[33m5e0934a[m MajorVersion++
[33m11ae606[m MajorVersion++
[33mbbcd124[m Merge branch 'dev'
[33m4297be6[m Add MaxDespawnDist and minDespawnAge as global paramaters with respective tags; maxSpawnRange and despawnAge Closes #17 Closes #21
[33ma6b14fa[m Tweak extended Entity Coutning to be done at the pack level. Closes #20
[33mde8fc69[m Refactor passive Spawning loop to use for loops instead of while loops. MUCH cleaner.
[33md36a629[m Fix issue with Monster spawnlist triggering during "Peaceful". Closes #19.
[33me1f0e88[m Fixup creature cap not counting correctly.
[33ma292539[m Setup Creature Cap tag "cap" Spawning tag.
[33m0d1aca3[m Tweak naming scheme of counter for clarity
[33m6749d56[m Creature Specific Caps. Closes #7
[33mdeb1b12[m Implement Entity Count Cache. Counts every 60 ticks. Closes #18
[33m27abf22[m Creating counting hashmaps for creature type and quantity.
[33m1afbc93[m Enfore 1 CreatureType to 1 in CreatureType
[33m28ddc7f[m[33m ([1;33mtag: 0.4.1[m[33m)[m Merge branch 'dev'
[33maf8e46e[m Fix issue with !Despawn and !Spawning tags not being read. Minor Version++
[33md1c62a2[m[33m ([1;33mtag: 0.4.0[m[33m)[m Merge branch 'dev'
[33m43ffc46[m Include Fix for null spawnlists
[33mdd62795[m Merge branch 'dev'
[33m144278e[m Fix issue Master Config not transfering OptionalSettings to World Config
[33m4435208[m Merge branch 'dev'
[33m08d5050[m Major Version++
[33m150dfe2[m OptionalSettings that set behaviour should use isInverted instead of flipping boolean
[33mb9fa62c[m Add inverted !spawn and !despawn tags. Closes #15
[33ma0cffc5[m Refaction OptionalSettings to CommonBase
[33m2beaaac[m Make Min range for entity despawn a world specific proeprty.
[33m451a602[m Add Sky and NotSky tags for spawning and despawning. Closes #16
[33m60c58b7[m Refactor Optional Parsing into its own helper class to reduce redundency
[33m41402ad[m Add Global DespawnDistance property and spawnRange tag. Closes #12
[33m09d4468[m Check Entitycap after every spawn. Should close #13
[33m26a3f9b[m Entity despawn at sq. distance greater than 16384. Closes #14
[33m2774128[m Merge branch 'biomeGroups' into dev Closes #5
[33mdcd7429[m Add a ReferenceBiome category for easy adding biomes to lists.
[33m798ab09[m Convert entries of biomeName to pckgName and BiomeGroup
[33m6d26a87[m Create BiomeGroup Registry. Read - Load from BiomeGroups.cfg. Refactor Some packaging to fit biomegroup classes in.
[33m217f905[m[33m ([1;33mtag: 0.3.0[m[33m)[m Merge branch 'dev'
[33ma9ec7d2[m Major Version++
[33m9403639[m Spawnlist entries generated independently of shouldSpawn toggle. Still won't be added to spawnList if false. Closes #11
[33m1ea1197[m Fix default min/max light range for spawning/despawning
[33md960b1c[m Stop error reporting on empty optional parameters
[33m5bad415[m Remove hard dependency on TwilightForest such that the compatability package is only added when TF is present
[33mf57d5d9[m Merge branch 'dev' of https://github.com/Crudedragos/JustAnotherSpawner into dev
[33m672bdf1[m Add Config options to disable doMobSpawning gamerule on server start. Add Config options to empty vanilla spawnLists on server start.
[33m5aecb81[m Fixup refactored Helper class references
[33m55ffb44[m Merge branch 'optionalOptions' into dev
[33mb0fc872[m Add Twilight Forest Interpreter
[33m3c668b9[m Remove unused useModLocationCheck and Forcedespawn variables.
[33m8b35957[m Auto-Convert Old-format to new tag format. Change category comment to reflect new format.
[33mbbb8de9[m Give both OptionalSettings a common base. Create Enum for common strings.
[33m27d3972[m Add String parsing for despawning properties, replaces forceDespawn.
[33m1cb0ef2[m Implement Optional String Parsing for Spawning Restrictions. UseModLocation no longer used internally.
[33m2f25165[m Fix some annoying Obfuscation Check Issues
[33m36ecbba[m Fixup some build errors. This is a major, not minor version.
[33m4b4c6ef[m[33m ([1;33mtag: 0.2.0[m[33m)[m Merge branch 'dev' for version 0.2.0: BiomeHandlers
[33md952444[m Fix some annoying Obfuscation Check Issues
[33m306d1cf[m Fixup some build errors. This is a major, not minor version.
[33m6d8cb25[m Version++
[33mb63ef21[m Cleanup some Code to reduce Log Spawm
[33me3fa77c[m Merge branch 'biomeHandler' into dev
[33ma7c705d[m[33m ([1;31morigin/biomeHandler[m[33m)[m Add StructureSpawners to Mineshaft and Stronghold. Fix bug, custom getCanSpawnHere was never being called
[33m0bf9213[m Add Call to BiomeHandler from Creature getSpawnListEntry. Will only spawn the structure Spawn entity if it is the same creature type that is being processed. If an empty structure spawn list if returned, spawning continues as normal from biome spawn lists. Finished Swamp BiomeInterpretors. Created Nether interpretor for Nether Fortresses. Strucure spawns occur for both passive and chunk spawning.
[33m77dc2a9[m BiomeInterpreter Interface to handle each specicif biome requried. Gets structures and spawnlists. Generic BiomeHandler to read the different interpreters and read/write them to Coniguration.
[33m81d84d5[m Merge branch 'gui' into dev with GUI with GUI disabled to get refactored of base code requried Other features should be able to be developed with those changes
[33m1c0052d[m[33m ([1;31morigin/gui[m[33m)[m Fix bug in creatureType where spawn rate is not used in constructInstance
[33m110a176[m Tweak LivingHandler immutable methods to be single paramter and call local instanceConstructor
[33me92b09c[m Tweak CreatureType immutable methods to be single paramter and call local instanceConstructor
[33m84f7930[m Servers do not have keyboards.
[33mff4148e[m Create packets to sync server state to client on gui open. SpawnListEntry implements equals && hashcode; defined by biome and entityclass.
[33mfdf7363[m Refactor CreatureHandlerREgistry methods such that the functionality needed can be Called Client Side. It should also be more maintanable.
[33m673a132[m Create Spawner Main Menu.
[33m5ccf51d[m Gui initialised with background textures stolen from Project Zulu Limited Spawner
[33mecaaa22[m Create OpenGUI Keybinding
[33mb6419a7[m Basic Gui infastructure; GuiHandler, GuiID
[33m31066be[m Basic Network infastructure. PacketHandler, PacketManger, PacketID.
[33m378f607[m Refactored LivingHandler and SpawnListEntry configuration out of HandlerRegistry
[33ma8c5157[m Move Creature Type Config generation into CreatureType Class from CreatureRegistry
[33m0df199d[m Version++
[33m86472ca[m JAS should not need client to run
[33mf16b5e7[m[33m ([1;33mtag: 0.1.1[m[33m)[m Version++
[33mfe3a1e1[m Fix for Server Crash by Calling incorrect getWorldName()
[33mada127d[m[33m ([1;33mtag: 0.1.0[m[33m)[m Implement importing creature settings from vanilla system.
[33m5fcbe92[m Removed OpenSky as Config Option. For relevent categories CreatureCategoryOpensky is used. Created CreatureTypeOpensky and CreatureTypeUnderground for categories Opensky and Underground respectively.
[33m3edc6a9[m Add create method to CreatureType which is used to return an instance of the current type with new values. Used by subclasses to return proper class.
[33mbc40240[m Fix Bug with modded entities not creating their own folder. Perform regex on ModID to remove invalid characters.
[33m8730153[m Add GameRule "doCustomMobSpawning" equivalent to "doMobSpawning" for the vanilla spawn system.
[33m3639698[m Implement ForceDespawn option and expose to Configuration.
[33ma3800c0[m Implement Chunk Spawning. Along With appropriate min/max in chunk and chunkSpawning Config Options. Creature Type Configs need not have the worldName as part of FileName.
[33mb4a515b[m Add Default CreatureType Check that maps Vanilla Type to JAS Types. Entities that are abstract classes should not be considered valid
[33mbecd80c[m Rearrange Config Directory. Creature and LivingHandler settings should both be under same world
[33m67185d1[m Change delimeter to "-".
[33m6411bc1[m Package Refactor.
[33m81c8bf8[m Package Refactor.
[33madd9f22[m Added sortCreatureByBiome Property Option.
[33m97ffdc4[m Add global properties and exposed to config. debugMode option defaults to off. Implemented IScheduledTickHandler and exposed tick spacing as Config option.
[33m3e04713[m Expose Creature Type to World Specific Config
[33mef464c6[m CreatureHandler Error Reporting Should be Debug Type
[33m577832d[m Introduce some logger debug mode printing
[33m5c37b10[m Implemented Populating CreatureType Biome Spawn list. Added addSpawn and ClearAllSpawns methods to CreatureType.
[33mccfd411[m Implement SpawnListEntry generation from Config files. SpawnListEntry should contain biomeName used to signify the SpawnList it needs to belong to. CreatureType spawnlists are mappings biomeName to List<SpawnListEntries>
[33m8b4cf12[m LivingHandlers are processed at on ServerStartingEvent. Implemented Master - World Specific For LivingHandler Config Generation
[33m96d993f[m Reverse Lookup of Instance does not make sense.
[33m2867997[m Readme should not be yelling.
[33m5016c55[m Intial LivingHandler Config code complete. LivingHandler registry hashmap now uses EntityLivingClass instead of String. This Change propogates through to other relevent classes such as SpawnListEntry. All CreatureType stringKeys are UPPERCASE. The category NONE corresponds to a Null CreatureType. Though String is what is passes around, which is "NONE" and has a Static reference is CreatureTypeRegistry.
[33m379ace2[m Add Default Config Directories
[33ma5846a2[m Create SpawnListentry which is the biome specific version of LivingHandler. CreatureHandleRegistry flow changed to a single method which calls methods to find and then process and can be run multiple times. Warning will be printed if Exteral LivingHandler is added before the naturally generated handlers are created.
[33m130991a[m Added CreatureHandlerRegistry which will be responsible for finding entities and generating handlers for them from configuration files.
[33m91f0074[m Creat SpawnTicker that uses a CustomSpawner with Basic CreatureType and Type Registry
[33m9e36385[m Setup Logger
[33m2aea65d[m Initial Commit. Mod Shell: Build script, Eclipse folder, mod file.
