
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



