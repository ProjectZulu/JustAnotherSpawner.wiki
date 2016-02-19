Living Groups are, by definition, simply a list of entities. The user is allowed to define this list using a combination three constructs; mappings and/or attributes and/or groups. All of these are defined in the World Specific LivingGroups.cfg.

* [Composition Rules](#rules)
* [Living Mappings](#mapping)
* [Living Groups (via Living Handler)](#group)
* [Attribute Groups](#group)

<a name="rules"></a>
## Beginner Composition Guidelines

There are two guidelines

1. An Entity should belong to only a single group (a group can contain any number of entities)
2. If an Entity that belongs to multiple groups:
	a. each group should have the same entity type (i.e. CREATURE, MONSTER, etc.)
	b. tags should only be applied to one of group

### Clarification
These are not hard rules recommended only to those wishing not to concern themselved with particular details. Technically it is possible to have the same entity in multiple groups. This is a valid and supported operation. There are some quirks that should be noted, noteably when counting entity caps. An entity will only count towards a given cap once, but can count towards multiple caps at the same time. Consider if Skeleton belongs to three groups GroupA(MONSTER), GroupB(MONSTER), and GroupC(AMBIENT). When counting creature caps, if there are only 50 skeletons in the worlds, there would be 50 monsters and 50 ambient.

This could cause complications if the different types have different caps. Consider if GroupA=Skeleton and GroupC=Skeleton,Bat. Monster has a cap of 70, Ambient a cap of 10. Initially some skeletons and bats would spawn, filling the ambient cap and then skeletons would continue to spawn filling the monster cap. Afterwards the bats would despawn but never be able to respawn as Skeletons are filling the cap.

There are also issues with despawning. An entity in the world has no knowleadge of what group it was spawned by. Thus the despawning of every group is applied to each
entity, leading to odd results. Consider if GroupA has {do not despawn if on a grassBlock} and GroupC has {despawn if the sky is visible} and the entity is on grass that
can see the sky. Every despawn tick the despawn age would tick up due to GroupC and be set to 0 by GroupA resulting in the entity not despawning. If the player went far enough away to trigger instant despawn GroupA would usually cause the entity not despawn, but since GroupC is saying its okay to despawn the entity would immediately despawn.

Thus it is recommended to only have one entity belong to a single group. A group can contain an unlimited number of entities without any ill effect. It is fairly safe once the specifics of how they are handled are understood.

<a name="mapping"></a>
## Living Mappings
Defined in LivingGroups.cfg under the CustomEntityNames{} bracket. For every valid entity in minecraft, their exists a mapping from the unique package name to a user defined string which is by default the entity name. Each name must be unique. The first '.' in the name represents the modID.

<a name="group"></a>
# Living Groups
Unlike BiomeGroups, LivingGroups exist as part of the LivingHandler construct. A LivingHandler is created every time a new Living Mapping is created. A new mapping of "Zombie" will create a LivingHandler of "Zombie". See the [[ page on the JAS-Spawner | JAS-Spawner#livinghandler]] for more information specific to LivingHandlers. Deleting a mapping and allowing it to regenerate will cause that particular living handler to be regenerated, if it is absent. The list of entities in LivingHandler, the contents field, may utilize mapping or attribute (if prefixed by an A|). They cannot reference other livinghandlers.

There are three valid operators which can be used to alter how the groups are combines: Addition ('+'), Subtraction ('-'), and Intersection('&'). If no operator is present addition is assumed. Addition and Subtraction are obvious. Intersection is the common elements contained in both sets being evaluated (See http://en.wikipedia.org/wiki/Intersection_%28set_theory%29). It should be noted that entities cannot "go negative", but it is not an error to try: attempting to remove a entity not in the list simply has no effect and will not throw an error.

<a name="group"></a>
## Attribute Groups
Attribute groups, perform identically to their equivalent in biome groups counterparts. By default living groups do not have any attributes but they may be creates by users if desired.