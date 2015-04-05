# Definition
boolean block(String[N] blockKeys, Integer[3] searchRange, Integer[3] searchOffsets)
boolean block(String[N] blockKeys, Integer[N] metas, Integer[3] searchRange, Integer[3] searchOffsets)

# Examples
* block({'glass'},{8,8,8},{0,0,0})
** Search for glass up to 8 blocks away in a sphere (every direction) centered on the mob.
* block({'fence','nether_brick_fence'},{8,1,8},{0,0,0})
** Search for 2 types of fence up to 8 blocks away on the X and Z axes, and 1 block up/down (Y axis), again starting centered on the mob