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
|canspawnhere      | Sends chat messege to player with whether chosen entity could spawn at players location (neglecting players collision box)
|                  | `/jas canspawnhere <targetPlayer> <EntityName>`
|                  | `/jas canspawnhere <EntityName> [1]`
|composition      | Sends chat messege to player number of loaded entities of specified type as well as percentage that will despawn
|                  | `/jas composition <targetPlayer> <EntityName>`
|                  | `/jas composition <EntityName> [1]`
|                  | `/jas composition [1][2]`
|locate            | Sends message to player stating location of entities with the provided name or in the provided group. Displayed name is green if it can despawn, red if it cannot in its current state / location.
|                  | `/jas locate <targetPlayer> <EntityName / Entity Tyep>`
|                  | `/jas locate <EntityName / Entity Tyep> [1]`
|                  | `/jas locate [1][2]`


[1]: Command sender is target player
<br>[2]: Entity type is wildcard '*' meaning all.
<br>[3]: Biome name must be package name
