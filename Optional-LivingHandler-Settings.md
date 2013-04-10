```
This page describes features added in JASv0.3.0. They may not be available yet.
```
As noted the [[Living Handler | JAS-Spawner#livinghandler]] is an internal concept that represents properties unique to a given entity. By default the only options in the configuration file are the entity [[Category | JAS-Spawner#categories]] and a global toggle for whether the entity should spawn.

There are additional properties that can be toggled. These can be used to control the spawning and despawning behavior.

## Adding Extra Parameters
The typical format for livingHandlers is: `CreatureType-shouldSpawn` additional properties are added using a 
"tag" system. Simply add `{tagName}` to the end of the regular format string to enable the property. Additional properties unique to the tag are added by placing `:` after the tag name. For Example
```
CreatureType-shouldSpawn{tagName:tagProp,propVal0:tagProp,propVal1,propVal2}
```
For the a given tag format the "tagName" must come first. The order of the property tags, on the other hand, doesn't matter. For example, the two below spawn strings are equivalent.
<br>`(1)  {spawn:light,0,2:block,2>4-4}`
<br>`(2)  {spawn:block,2>4-4:light,0,2}`

## Tag
There are currently two tags. Spawn controls the spawn condition of the entity. While despawn specifies the despawn conditions.

### Spawn Tag
If this tag is present the default getCanSpawnHere Check for the entity will be skipped. In its place simple bounding box check will be performed. There are two property tags to further restrict the desired spawning location: Light, and Block.

**Light**
<br>Restricts the valid spawning location to be between min and max light level, inclusively.
<br>The Format requries two values in the simple form of `{:minLightLevel,maxLightLevel}`.

**Block**
<br>Restricts the Blocks that the entity is allowed to spawn on.
<br>The format is variable. `-`
<br>Block with Meta `:1-2`
<br>Block Without Meta (assumes 0) `:1`
<br>Range of BlockIDS (inclusive) (every block meta 2) `:1>20`
<br>Range of BlockIDS (inclusive) (every block meta 2) `:1>20-2`
<br>Range of BlockIDS (inclusive) (every block meta 2-4) `:1>20-2>4`
<br>Multiple Block-Meta Range `:1>20-2>4,30-1,30-3>4,25`

### Despawn Tag