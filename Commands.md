JAS commands are triggered via a single command: /jas. Each individual command is called by providing the command name as the second argument in the form /jas <commandName>; i.e. /jas killall.

|General Commands  | Use             |
|:----------------:|-----------------|
|saveconfig        | Saves the currently loaded world settings to the configuration files overwriting any data present. If the files were deleted, they will be created
|loadconfig        | Loads the world settigns from the configuration files disregarding the currently loaded world settings.


|Analytics Commands| Use             |
|:----------------:|-----------------|
|countcap          | Sends chat message to player with count relative to entity cap of EntityType requested
|                  | jas countcap <targetPlayer  DimensionID> <EntityType>
|                  | jas countcap <EntityType>
|                  | jas countcap