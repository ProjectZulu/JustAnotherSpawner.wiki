==Definition==
''boolean normal(Integer[3] searchRange, Integer[3] searchOffsets)''<br />

* Normal is a property of a block that can be changed by modders. By default, for unmodded blocks, this means the block is opaque, is rendered visually as a normal block, and does not supply power.

* See [https://github.com/ProjectZulu/JustAnotherSpawner/wiki/block#definition block] for an explanation of expected parameters and types.

==Examples==

* normal({0,0,0},{0,1,0})
** Checks if the single block above the mob's location is a normal cube.