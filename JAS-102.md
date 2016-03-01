## Welcome to Planet MAD COW
Since we are going to start breaking the cfg files down with examples, we figured it only proper that we start by picking on our vanilla friend the Cow, but don't worry we got special plans for the pig, skeleton and zombie too.

We are going to start by breaking down three files. The first is the **CreatureType.cfg**, then we will work with files inside the **EntityHandlers** and finally **SpawnListEntries** folders. Once we got a clear picture of the elements involved we can start breaking down methods and events that make JAS so much fun.

Before we begin however we need to keep one rule ever present. Any Mod can cause issues or otherwise create obstacles, so understanding how the parts work helps you overcome the obstacles. So don't panic (think we said this before). The best way to experiment is by saving your config and mod folders then wipe them out, then add a few mods to work with. This will help you understand the possible obstacles as you add one entity at a time and see how it reacts to what you already have.

Of course, this rarely happens. What we usually do is load 75 mods, slap in JAS and expect the results we see others have. depending on the mods and how they modified the cfg's we could end up with different results, buy hey, That's why we also have premade config files. We mention this here so as not to cause alarm if you try our samples and they don't work for you, in such a case you clearly have a mod causing a conflict. All the examples here have been tested and work as stated.

We will be working with a single CreatureType we have made up. The point here is that as you understand the parts, it will not matter that they do not look like the default values, which is the point. We want you to understand not cut & paste :)

* [[Creature Type | JAS-102#creature-type ]]
* [[MAD COW MARVIN | JAS-102#mad-cow-marvin ]]
* [[Entity Handler for Pistol pig Pete | JAS-102#pistol-pig-pete ]]
* [[Spawn List Entries | JAS-102#spawn-list-entries ]]
* [[What is Mob Spamming? | JAS-102#mob-spamming ]]

## Creature Type

First order of business is understanding the parts of syntax. Too often we miss a coma, bracket or colon and go crazy with crash reports or worse, it simply doesn't load.

When in doubt use [Json Checker](http://jsonlint.com/).
Next.

The comma in JAS lists is to say that there is "more coming". So, in a list of attributes as we will see, each attribute is followed by a comma to signify that there is another attribute coming. The last item will NOT have a comma to signify that it is the last attribute in the list.

The following is for the group "AMBIENT". The lines that follow it are attributes for the group. Every entity in that groups may be different (a bat is not slug), but if they belong to the group "AMBIENT" they would all share whatever attributes are listed. 

* "AMBIENT": { <---open bracket signifies the beginning so no comma after it is needed
* "Spawn Rate": 1,  <---There is a comma here because there is another element after it
* "Spawn Cap": 10,  <---the same is true here
* "Chunk Spawn Chance": 0.0,  <-----and here
* "Spawn Medium": "air", <----yup more to come
* "Iterations Per Chunk": 0, <------no end in sight
* "Iterations Per Pack": 0, <-----and more
* "Default Biome Cap": -1,  <-----and more
* "Biome Caps": {} <---and none here

},  <----this is the closing bracket which means the code is done, the coma means there should be another creature group in this case coming. if this were real it would give an error because there isn't one. the comma in this case would be wrong.  If another creature group followed, then it would be good.

**NOTE:** The group AMBIENT can only have 10 entities spawned into the world, so if the bat and slug are in that group there can only be a total of 10, not 10 each.


## MAD COW MARVIN

While our friend Marvin might be crazy mad, he is also angry mad. why, well it just so happens that our good friend Marvin belongs to a creature group called EDIBLE. Not surprising since he is steak waiting to happen, but we got some really fun things planned for Marvin.

A creature group as we will see is a like a club someone might belong to, in this case we have only one member so far and that is cow. I use this group name for a few reasons, its funny of course but it also reminds me to be careful about setting spawn caps to specific creatures I would want to farm as the cap can cause farm animals to despawn unwillingly as we will see later.

The opening bracket tells JAS that everything that follows are properties (or rules) about our group and any creature part of this group will have to obey all the rules for this group. 

So here is a fully loaded creature type called EDIBLE.

```
 "EDIBLE": {
      "Spawn Rate": 60,
      "Spawn Cap": 45,
      "Chunk Spawn Chance": 0.01,
      "Spawn Medium": "water",
      "Iterations Per Chunk": 3,
      "Iterations Per Pack": 3,
      "Spawn Tag": "!liquid({0,0,0},{0,0,0})||!liquid({0,0,0},{0,-1,0})||normal({0,0,0},{0,1,0})",
      "Default Biome Cap": -1,
      "Biome Caps": {}
    },
```

Jump to

* [[ Spawn Rate | JAS-102#spawn-rate]]
* [[ Spawn Cap | JAS-102#spawn-cap]]
* [[ Chunk Spawn Chance | JAS-102#chunk-spawn-chance]]
* [[ Spawn Medium | JAS-102#spawn-medium]]
* [[ Iterations per Chunk | JAS-102#iterations-per-chunk ]]
* [[ Iterations per Pack | JAS-102#iterations-per-pack ]]
* [[ Spawn Tag | Jas-102#spawn tag]]
* [[ Default Biome Cap | JAS-102#default-biome-cap ]]

### Spawn Rate

Simply put, its the rate (or speed) at which entities (or mobs as they are also called) spawn into the world. There are other parameters and requirements but this element only cares about how quickly we want an entity to be considered for spawning. Note we use the word "considered", based on certain factors an entity might not be able to spawn in the random location selected. For example, there might be water and they need land, or deeper water. Maybe they cannot see to sky and need to. All this and many more possible factors into whether an entity actually spawns. 

Keep in mind we are using what is called Game Ticks or simply Ticks. These are 1/20th of a second or .05 seconds long. so 100 would be 5 seconds, 600 would be 30 seconds. There are many reasons you would want to set a particular timing for a group which we will get into later, for now we need only know that this will affect all mobs in the group.

### Spawn Cap

How many of this group are we allowing to exist at one time ? simple, yet this is very different in setting a spawn cap to a specific entity. Here, the spawn cap is not shall we say "aggressive" like one for a specific entity. Here it has two pointed features

1. Its a "roughly this much" cap, so our cap of 45 here might yield 50 or 40 or somewhere in between but still close
2. Because it is more like and estimate, it does not force extras to be despawned. something a specific entity cap would do 

### Chunk Spawn Chance

Chunk Spawning is once again, the spawning that takes place when a chunk first comes into existence.  When you move away and it unloads from memory and then you return and it reloads into memory that does not constitute coming into existence again. you can only do that once. It can be a big deal as we adventure and are spawning new chunks constantly, but when we move away and return, we can't confuse the pack spawning and other regular spawning with chunk spawning.

A value of one means the EDIBLE group has a 100% chance of chunk spawning. 0 of course would be a "don't ever chunk spawn" value. we have .01, which would be a 1% chance.  Depending on your caps and the entities that make up that cap, chunk spawning can be a hindrance or just a plain waste of spawning entities into a cap and filling it up.

As stated, you still have regular spawning from our spawn rate, any special spawning you may have set (we will cover that later as well), and whatever a particular mod might be inducing that we can't or don't wish to stop like all the fun from Lycancite's mobs for example.

### Spawn Medium

This one might be the easiest. what medium (type of block) should the mobs that belong to this group spawn IN.

Don't confuse this with ON...you are not checking to see what they are on, etc. a small little factoid is that Minecraft is 100% blocks. Meaning AIR IS A BLOCK. One issue some mods have when it comes to spawning to little, too much or not at all is spawning in water. Water biomes like ocean have so much space to spawn in with no obstacles and not the same conditions. for example, while we check to see if the blocks above the ground are air so our friend Marvin can spawn IN them, we are using the ground as a point of reference because that is what he is spawning in. We might be making sure he can also see sky so he doesn't spawn underground, or buried in the leaves of a tree, etc. With water creature there is a simple requirement of needing a water block to spawn IN.

There are some issues with spawn medium like spawning in Lava, having something to do with some lava mod. This is a point made to encourage going to the forums and getting help and reporting bot bugs and issues as things like this become items the author will work to resolve in up coming updates at which point this will read "there used to be an issue with lava." 

### Iterations per Chunk

First we notice this has to do with the infamous "CHUNK" spawning, so it only occurs when a chunk comes into existence. While this word vaguely translates into "attempts", it is important enough in its purpose to warrant an actual definition. 

* Iteration is defined as **:repetition of a mathematical or computational procedure applied to the result of a previous application, typically as a means of obtaining successively closer approximations to the solution of a problem.**

Putting that right back into simple terms, it says that while our friend Marvin is mad on many levels he is glad to know there is a system to ensure more cows are spawned. He is glad he isn't the only cow to escape an otherwise undesirable fate (for him anyway).  As we mentioned in an earlier section, when spawning occurs; both chunk and passive spawning. The mobs needs are placed along with the groups requirements to find a suitable and acceptable spawn location. e.g. When Marvin came into existence in the wide world of Minecraft his spawn went something like...

1. According to the EDIBLE group there can only be 45 and I'm number 22 so the group is giving me permission to join
2. According to the rules of Minecraft's [Spawning Conditions](http://minecraft.gamepedia.com/Spawn) I have the right spawn medium, players are far enough away, etc. So I get a green light there.
3. According to the SpawnListEntry I'm in the right biome and the weights here are set to let me spawn as well.
4. I got all green lights, time to make and attempt to come into existence.

Now an ATTEMPT is made to spawn our friend Marvin. What all those steps really amount to is in meeting the right conditions so our soon-to-be friend does not spawn 50 blocks in the air and fall to his death, spawn inside a wall and die, spawn in Lava and still die, or even under water and possible die before he gets to the surface. We also don't want him to spawn inside a bunch of leaf blocks if possible, in a cave, and a bunch of other places we think are right for a cow or under conditions that we find to be a bad fit for a quality entity like Marvin to spawn under.

A "pass" is made to spawn Marvin, using you as the center starting point. If it doesn't find a suitable location it makes another attempt. This is where the meaning of iteration would hit home. It isn't just another attempt to spawn, its about making mathematical adjustments in computations to SUCCEED. So whatever it did the first time in trying to select a suitable spawn location, it makes adjustments the second time, and if that fails it recomputes again and with each iteration after that based on the number of iterations it is allowed to have.

Personally I think this is how a cow can actually spawn trapped in a bunch of leaf blocks. somewhere buried in Minecraft's code is a "need" formula, so an entity needs to spawn bad enough that after enough iterations it starts to compute spawning in a bunch of leaf blocks. It is as sound a theory as any of the theories Hawking's has on black holes. Or not.

### Iterations per Pack

Ok, given we understand Iterations per chunk, this might be easier to get than Spawn Medium.

Pack spawning involves the number of an entity that spawns in a cluster, or group. According to [Minecraft Pack Spawning](http://minecraft.gamepedia.com/Spawn) the requirements are the same as a chunk pack. The difference is of course a Pack can occur at regular intervals. Also, because JAS gives us control over properties and methods found in Minecraft, the "one Attempt" stated in the Minecraft wiki is only accurate if you have your iterations per pack set to one. In our example we are making 3.

### Spawn Tag

As you grow in your understanding of how JAS really puts you in control of mobs, the Spawn Tag will be one of those tools in your arsenal you call upon frequently.  As a result, it have it's own section in [[ JAS 201 | JAS-201]] when we get into some of the methods, behaviors and properties like lgcy, solidside, and more. 

For our purposes here, we are defining what Spawn Tag is not the myriad of commands that can be used within it.

That being said, Spawn Tag is a command that tells Minecraft the Mobs belonging to the group EDIBLE will have conditions to them spawning. So "Spawn Tag": is the command we care about here and all the stuff between the " " are the elements we will discuss in a later section, but they are the "modifications" we would make to the mobs spawning under the EDIBLE group. This is one of the ways JAS allows us to really get under the "hood" of Minecraft when it comes to mobs and making it behave in a way we find fun/or useful.

### Default Biome Cap

This allows us to set caps for or EDIBLE group based on Biomes.  Of course the line after it "Biome Caps": {} would be the list of biomes with cap amounts were any set.


## Pistol Pig Pete

Pistol Pete also belongs to the same EDIBLE group as Marvin, but he has some personal settings for pigs that our friend Marvin cow does not have. It isn't because he's a pig, it's because we made changes to pigs.

First, EntityHandler (EH for short) is not a file, its a folder full of files (cfg files of course). Each mod that has mobs gets to have space in the EH folder.  As we have discussed already, there is a file called SaveConfigGson.cfg located in .minecraft>config>JustAnotherSpawner>WorldSettings>BASIC which defines whether or not there is a separate cfg file for each and every mob mod or just one cfg file with all the mobs in one place.  

The line "Use_Universal_Entity_CFG": false....asks "should we use a single file for all mobs ?" false of course means no, use one for each mod (or in the case of Lycancites, use like 20). If set to true, it will create a file called Universal.cfg with all mobs in that single cfg. It will also create a Universal.cfg file in the SpawnListEntries Folder for the SLE's as well.

LH fields in JAS's configuration files are ways to complement, or override default mob spawning behavior and introduce your own behavior. Some mods give more controls than others.

While the folder is called EntityHandler, the files themselves and the data contained therein is referred to the entities LivingHandler's (or LH for short). An entity's default behavior (its LivingHandler) is basically: _whatever the original author decided_. Most of the vanilla Minecraft entity spawning behaviors are documented in the Minecraft wiki (check individual mob pages), but if you're dealing with mods you will need to refer to that mods forums/documentation to determine behaviors. You can also ask questions and use Google to figure out how the author intended their creatures to behave.

Trying to figure out a mobs behavior can be frustrating at times as the behavior doesn't always follow an obvious logic pattern; in some cases, no one really knows how a mob is supposed to spawn or behave. That information is no longer necessary as JAS lets us bypass existing LivingHandlers completely and make needed or desired adjustments.

Newly-generated configurations have no LivingHandler overrides, and each mob's definition will contain the following basic properties (albeit with different values):

```
    "arcticmobs.reiver": {
      "Type-Enabled": "MONSTER-true",
      "Contents": [
        "arcticmobs.reiver"
      ]
    }
```

In addition to the "Type-Enabled" and "Contents", which must always be present, JAS lets us define additional properties for an entity's spawning behavior.

Each LivingHandler property is a string containing an MVEL expression. See examples further below, or check the [MVEL](https://en.wikisource.org/wiki/MVEL_Language_Guide) reference for more info. By default, JAS operates on the principle that **events are allowed to happen unless certain restrictions apply**. Each condition can be negated by using the not operator: !  

Well, our newest buddy Pistol Pete need not be too worried as he is the only type of Pigboy pig out there. The word Pig after "contents" is what actually calls the pig entity. The first one "Pigboy" which was simply "pig" before is what we decided it should be called. This is an easy way to create multiple instances of pig that can belong to other groups so JAS can treat multiple groups of pigs differently.

```
    "Pigboy": {
      "Type-Enabled": "EDIBLE-true",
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

* **"Pigboy"** we created a new pig entity called pigboy (more on this in [[ JAS Advanced | JAS-Advanced ]].
* **Type-Enabled** adds this entity to the EDIBLE group (the 'true' is necessary to let JAS control it).
* Using "OR" as a spawn operand means "Tell JAS to override all of Minecraft's default spawning behavior regarding pigs."
* Here, the Spawn Tag indicates pigs should spawn whenever they can, _except_ when the light level is below 7 (vanilla Minecraft usually spawns pigs at level 9 or above).  
* The Despawn Tags specify that all pigs should despawn whenever they're checked for it, **unless** a wooden fence/nether block fence is located within 8 blocks of their front/back/sides. Also checks if there's a fence 1 block above/below it: helps prevent pigs from despawning when they jump around or climb/descend a level.
* The InstantDespawn condition will only be checked if the pig is away from a fence, in the wild for example. It lets the pig despawn immediately when checked, _unless_ the ambient light level (outdoors) is above 7, or unless torchlight is above 6 (useful for indoor farms), or unless there's a player within 1-6 blocks (useful when leading a pig back home at night).
* The EntityCap means no more than ~20 pigs total will be allowed within all chunks loaded in memory. (The actual number can be slightly more or less depending on other game variables.)


##Spawn List Entries

Now we get our buddies together and we slide into the SpawnListEntries folder. Once again we either have a bunch of individual cfg files or one called Universal.cfg.

These files contain data on what biomes an entity can spawn in, the weighting and certain tags that can be added.

```
 "BEACH": {  <---the biome is BEACH
 "EDIBLE": {  <----our group called EDIBLE
"COW": {   <-----mob cow
 "Weight-PassivePackMax-ChunkPackMin-ChunkPackMax": "30-4-1-1"
 },
 "Pigboy": {  <-----mob pigboy
 "Weight-PassivePackMax-ChunkPackMin-ChunkPackMax": "70-4-1-1"
}
```
We should have no trouble identifying the biome, creaturetype, or the mobs. the long line might have a few odd things in it.

Weight - This corresponds to the first number set in each series. e.g. for cow it would be the 30, for pigboy it would be 70.  This number is added for each and every member of the group, which is only two mobs and so convenient the total come to exactly 100. these numbers are added and each number is divided against the grand total to come up with a percent.  For cow 30/100 =.3 or 30%, while pigboy would come out to 70%. this is a rough estimate that translates to. the cow will be ABOUT 30% of the spawns and pigboy ABOUT 70%. they are not exact but rough so cow could be 25 to 35 % for example.

PassivePackMax - Just like it sounds the Max a Pack can be under Passive spawning

ChunkPackMin - The Minimum Pack size during CHUNK spawning

ChunkPackMax - The Maximum Pack Size during CHUNK spawning

and now we can slide our buddies over to [[ JAS Advanced | JAS-Advanced ]] and really start showing some command elements and how much they can do.

##Mob Spamming



