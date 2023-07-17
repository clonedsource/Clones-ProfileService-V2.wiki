# Documentation

## Profile
* Data: table
* Signals: table
  - *Really just signals for the profile, they don't have to be used.
  - ``` .Loaded.Succeeded(Data: table) ``` [NOT SET, USE REQUIRES SET]
      - Example: ```Profile.Loaded.Succeeded:Once(function(...) print(...) end)```
  - ``` .Loaded.Failed() ``` [NOT SET, USE REQUIRES SET]
      - Example: ```Profile.Loaded.Failed:Once(function() print("Failed to load data!") end)```
  - ``` .Corruption() ``` [NOT SET, USE REQUIRES SET]
      - Example: ```Profile.Corruption:Once(function() end) ```
  - ``` .ListenToRelease() ``` [NOT SET, USE REQUIRES SET] 
      - Example: ```Profile.ListenToRelease:Once(function() end) ```
  - ``` .Purged() ``` [NOT SET, USE REQUIRES SET] 
      - Example: ```Profile.Purged:Once(function() end) ```
* Metadata: Metadata
  - *Documentation below.
## Metadata
* SessionCount: int
  - Increments by one everytime the player joins.
* LastLoaded: float
  - Was the last time the player loaded data.
* LastUnloaded: float
  - Was the last time the player unloaded data.
* LastServer: int
  - Last Server the player was in, uses JobId.
* LastPlaceId: int
  - Last Place the player was in under this experience, uses PlaceId.
* LastStoreName: string
  - Last StoreName the player loaded under.
* LastVersion: int/float
  - Last Version the player loaded under.
* Purged: boolean
  - Boolean telling if the players data has been purged.
## Settings [PLEASE READ]
* Template: table [MUST USE]
  - This is what the reconciler uses to fix data.
  - Example: ```{Cars = {"Prius"}; Money = 100;} ```
* StoreName: string [MUST USE]
  - This is the base Key that is used for making the main datastore.
* Version: int/float [MUST USE]
  - This is the base Suffix to the StoreName used for Versioning.
* DebugPriority: number [OPTIONAL]
  - By default this is based off of if the current client is in the studio instance of this place or robloxplayer instance, this can be changed, is x >= DebugPriority then it'll print.
* ReadDataAccess: Instance [OPTIONAL]
  - is nil by default, use this for when you want general things to be able to read data, recommend this to be ReplicatedStorage.
* CacheFrequency: number [OPTIONAL]
  - is 30 seconds by default, changes how often autosaving happens.
optional.
* MergeOld: boolean/string [OPTIONAL]
  - By default this is false, if you want to merge with an old datastore, set this to true when initializing, and if you want it to merge with a specific datastore, set MergeOld to the old datastores storename.

***



### Initialize
``` ProfileService.Initialize(Settings: Settings) [MUST USE] ``` <-- Please read the documentation for settings, 

Example: ``` ProfileService:Initialize({StoreName = "ExampleStore", Version = 0, Template = {TestNest = {}, TestCurrency = 100}}) ```

### New
``` ProfileService.New(Player: Player) -> Profile: *Profile* ```


### Purge
``` ProfileService:Purge(Player: Player/string [Username]/number [UserId]) -> success: boolean ```
  - Method allows for the Purging of offline players through Username or UserId.
  - Method fires a signal within the profile of the player if it exists, this signal is known as ``` .ListenToPurge() ```, look at documentation under 'Profile' class.

Example: ``` ProfileService:Purge(Player) ```



### TryLoad
``` ProfileService.TryLoad(Player: Player) ```
  - If data doesn't load the first time around.


***
## Manipulating Data when ReadDataAccess is not null.

### When creating new indexes
you can do the following: ``` Profile.Data[Index] = Data ```
this will still make a new object of the data type given when possible.
### When editing indexes
you can do the following: 

```Profile.Data("Set", Index, Data)```

* This will set the value of the index.

```Profile.Data("Set", Index, "__REMOVE__")```

* This will destroy the index from the read folder and set the index in data to nil.

```Profile.Data("Increment", Index, Data)```

* This will increment the value of the index.

### NOTES
* You can still edit Data the normal way.
* You can edit the read directory externally from the profileservice script, no scripts will break, but whatever you do MIGHT mess with the datastores and may caused undesirable results, beware.
