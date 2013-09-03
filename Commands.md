JAS commands are triggered via a single command: /jas. Each individual command is called by providing the command name as the second argument in the form /jas <commandName>; i.e. /jas killall.

|General Commands  | Use             |
|:----------------:|-----------------|
|saveconfig        | Saves the currently loaded world settings to the configuration files overwriting any data present. If the files were deleted, they will be created
|loadconfig        | Loads the world settigns from the configuration files disregarding the currently loaded world settings.

## Analytics Commands
There are several commands with the express purposes of providing information useful for debugging. 

|Analytics Commands| Use / Notes     |
|:----------------:|-----------------|
|countcap          | Sends chat message to player with count relative to entity cap of EntityType requested
|                  | `/jas countcap <targetPlayer / DimensionID> <EntityType>`
|                  | `/jas countcap <EntityType> [1]`
|                  | `/jas countcap [1][2]`
|listspawns        | Sends chat message to player with spawnlists of EntityType requested
|                  | `/jas listspawns <targetPlayer / biome / structure> <EntityType> [3]`
|                  | `/jas listspawns <EntityType> [1]`
|                  | `/jas listspawns [1][2]`


[1]: Command sender is target player
<br>[2]: Entity type is wildcard '*' meaning all.
<br>[3]: Biome name must be package name
