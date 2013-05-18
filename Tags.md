`This Article is Written with JAS 0.7.0 in mind.`

JAS uses a Tag system to allow end users to customize their spawns. There are two types of tags: parent and property. A property tag is always attached to a single parent tag which interprets how its to be used.

Each parent tag is alone enclosed by `{spawn}` on either side. Property tags are added by suffixing them to the parent tag and prefixing the property tag with a `:`. This can be done indefinitely. Though needlessly large checks will impact performance. Each property tag has its own format, but each starts with a `:tagName` where additional values are provided as necessary such as a minHeight tag providing the value `:minSpawnHeight,61`. Certain tags can be prefixed with `&`, `|`, or `!` to specify additional interpretations (such as inverting). These should be done after the `:` (or `{` in case or parent tags) but before the tag name. They are discussed in detail below.

There are only two JAS entries that accept tags; entity Categories (such as ambient or Monster) and entity Living Handlers (such as Bat or Zombie).

Entity Category
Valid Parent:
Valid Parent Tags | Valid Property |
------------------|----------------|
Spawn             | spawn, light, block, blockFoot, spawnRange, sky, minSpawnHeight, maxSpawnHeight, liquid, opaque, normal, solidSide, difficulty, torchLight, ground, top, fill

