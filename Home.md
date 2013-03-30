Just Another Spawner (JAS) is a Minecraft Mod aimed at providing an alternative entity spawning system for Minecraft. 

JAS adds an entity spawning system that runs in parallel with the vanilla system. By design, it fundamentally works the same as its vanilla counterpart, but allows for greater customization by exposing and consolidating many of the properties that are involved.

Since it runs in parallel, by default, JAS will not do anything. It will import settings from entities that are declared in minecraft, including those added by mods, but by default will not set any of them to spawn within JAS spawner. 

The way JAS works is by assigning a _LivingHandler_ to every type of entity in minecraft. This controls what creature type it belonds to, if it should use the default mod location check, if it should spawn at all, or even if it should be forced to despawn. For each LivingHandler their are multiple _SpawnListEntries_ which controls biome specific settings: which biomes to spawn in, the relative spawn chance, spawn pack size, and chunk pack size.

Most of these settings are world specific and are stored under the WorldSettings directory in the JAS forge config folder. There is a Master directory within which is used to generate default value on every world load to the world specific configs.

### How do I add Spawns?
You'll need at the look into the <modID> Config files under `WorldSettings/<WorldName>/ModEntitySettings/`. Remember that the configuration files that hold world generation files only generate when you join a world.

### Where are What do each of these Config Files do?
Looking into the Config directory you'll three 'types' of file: GlobalProperties.cfg, CreatureType.cfg, and [modID].cfg. GlobalProperties does, as its name implies, 

### How do I stop Vanilla From Spawning?