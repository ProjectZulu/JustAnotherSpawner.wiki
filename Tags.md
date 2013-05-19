`This Article is Written to be compliant with JAS 0.7.0.`

JAS uses a Tag system to allow end users to customize their spawns. There are two types of tags: parent and property. A property tag is always attached to a single parent tag which interprets how its to be used.

Each parent tag is alone enclosed by `{spawn}` on either side. Property tags are added by suffixing them to the parent tag and prefixing the property tag with a `:`. This can be done indefinitely. Though needlessly large checks will impact performance. Each property tag has its own format, but each starts with a `:tagName` where additional values are provided as necessary such as a minHeight tag providing the value `:minSpawnHeight,61`. Certain tags can be prefixed with `&`, `|`, or `!` to specify additional interpretations (such as inverting). These should be done after the `:` (or `{` in case or parent tags) but before the tag name. They are discussed in detail below.

There are only two JAS entries that accept tags; entity Categories (such as ambient or Monster) and entity Living Handlers (such as Bat or Zombie).

## Valid Tags
Not all tags are valid for all combinations of category and parent tags. For example, entity categories do not accept the `{despawn}` tag. Also, while it accepts the `{spawn}` tag it does not accept `:cap` while living handler `{spawn}` would.

### Entity Category
{Spawn} Tag | Description   |
------------|---------------|
light       | Restricts the valid spawning location to be between min and max light level, inclusively
block       | Restricts the Blocks that the entity is allowed to spawn on.

### Living Handler

Valid Parent:

Valid Parent Tags | Valid Property |
------------------|----------------|
Spawn             | spawn, light, block, blockFoot, spawnRange, sky, minSpawnHeight, maxSpawnHeight, liquid, opaque, normal, solidSide, difficulty, torchLight, ground, top, fill |

### Property Tags
Property tag formats and descriptions. Chaninable tags are appended with a `[&]` and invertible with a `[!]`.

Tag           | Modifiers |Format & Description                    |
--------------|-----------|----------------------------------------|
sky           |`[&]``[!]` | Uses the height map to check if the current entity height is greater than the top block
              |           | `:sky` or `:!sky`
block         |`[&]`      | Searches nearby area for block, default range is 3. Can be customized with blockRange tag
              |           |  `-` separates blockID from Meta. `>` separates min and max range of ids. `,` separates multiple entries.
              |           | Block with Meta `:1-2`
              |           | Block Without Meta (assumes 0) `:block,1`
              |           | Range of BlockIDS (inclusive) (every block meta is 0) `:block,1>20`           
              |           | Range of BlockIDS (inclusive) (every block meta is 2) `:block,1>20-2`
              |           | Range of BlockIDS (inclusive) (every block meta is 2 and 3) `:block,1>20-2>3`
              |           | Multiple Block-Meta Range `:block,1>20-2>4,30-1,30-3>4,25`
blockFoot     |`[&]`      | Checks the block the entity is standing on
              |           | Identical to block tag, substituting blockfoot for block
light         |`[&]`      | Checks the current light level
              |           | `{:light,minLightLevel,maxLightLevel}`
entityCap     |`[&]`      | Restricts the maximum number of the entity that can exist. Zero is interpreted as no cap.
              |           | `{entitycap,maxNumber}`
maxSpawnRange |           | Restricts the maximum number of the entity that can exist. Zero is interpreted as no cap.
              |           | `{entitycap,maxNumber}`