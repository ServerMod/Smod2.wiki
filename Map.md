*The Map singleton can be accessed from the Server. `Server.Map`*
## Methods
#### Map.DetonateWarhead() `void`
Instantly detonates the alpha warhead.

#### Map.StartWarhead() `void`
Starts detonation of the alpha warhead as if a player activated it.

#### Map.StopWarhead() `void`
Stops detonation of the alpha warhead as if a player deactivated it.

#### Map.Shake() `void`
Shakes the screen of all clients. This is the same effect when the alpha warhead detonates.

#### Map.SpawnItem(`ItemType` type, `Vector` pos, `Vector` rotation = null) `void`
Spawns an item in the world of [ItemType](https://github.com/Grover-c13/Smod2/wiki/Enum-Lists#itemtype) `type` and at the position `pos`.

#### Map.FemurBreaker(`bool` enable) `void`
Activates the Femur Breaker / 106 Recontainment Procedures. It can also deactivate it, but don't count on it.

#### Map.AnnounceNtfEntrance(`int` scpsLeft, `int` mtfNumber, `char` mtfLetter) `void`
Makes a NTF announcement, like one you'd hear when MTF spawns.

#### Map.AnnounceScpKill(`string` scpNumber, `Player` killer = null) `void`
Makes a SCP re-contained announcement, like one you'd hear when a SCP is killed.

#### Map.AnnounceCustomMessage(`string` words) `void`
Makes a CASSIE custom announcement. CASSIE can only pronounce a set list of phrases found [here](https://github.com/Cyanox62/CustomAnnouncements/wiki/CASSIE-Phrases), and when a phrase cannot be pronounced, it is not said in the announcement.

#### Map.Broadcast(`uint` duration, `string` message, `bool` isMonoSpaced) `void`
Broadcasts a message. This message is printed to the screen for every client. `isMonoSpaced` decides if the message is [monospaced](https://en.wikipedia.org/wiki/Monospaced_font).

#### Map.ClearBroadcasts() `void`
Clears the broadcasts of each client.

## Getting
#### Map.GetItems(`ItemType` type, `bool` world_only) `List<Item>`
Gets **all** of the items in the world. If world_only is false, will also search through player inventories to find items. The type parameter can be used to filter the type of item to find. Also, see the static method [Item.GetItems()](https://github.com/Grover-c13/Smod2/wiki/Item#static-itemgetitemsitemtype-type--itemtypenull-bool-world_only--false-listitem)

#### Map.GetElevatorTeleportPoints() `Dictionary<Vector, Vector>`
Returns each pair of elevator teleport points in the world. Each individual elevator has two points that players teleport between when using elevators.

#### Map.GetElevators() `List<Elevator>`
Returns all elevators in the world.

#### Map.GetGenerators() `Generator[]`
Gets all of the generators in the world.

#### Map.Get079InteractionRooms(`Scp079InteractionType` type) `Room[]`
Returns all the rooms that support the [Scp079InteractionType](https://github.com/Grover-c13/Smod2/wiki/Enum-Lists#scp079interactiontype) type passed in the function.

#### Map.GetRandomSpawnPoint(`Role` role) `Vector`
Returns a Vector of a random spawn point according to the [Role](https://github.com/Grover-c13/Smod2/wiki/Enum-Lists#role) passed. EG: A role of `Role.CLASSD` will return a random D-Class cell. A role of `Role.SCP_173` will return 173's chamber.

#### Map.GetSpawnPoints(`Role` role) `List<Vector>`
Returns a list of positions that represent all possible spawn points for that role.

#### Map.GetBlastDoorPoints() `List<Vector>`
Returns the positions of all blast doors in the world.

#### Map.GetDoors() `List<Door>`
Returns a list of all doors in the world.

#### Map.GetTeslaGates() `List<TeslaGate>`
Returns a list of all the tesla gates in the world.

#### Map.GetPocketDimensionExits() `List<PocketDimensionExit>`
Returns a list of all pocket dimension exits in the world.

#### Map.GetIntercomSpeaker() `Player`
Gets the current intercom speaker. The value returned is null most of the time, so don't forget null checks before doing anything important!

#### Map.GetIntercomContent(`IntercomStatus` intercomStatus) `string`
Gets the content of the intercom status message.

## Setting
#### Map.SetIntercomSpeaker(`Player` player) `void`
Sets the intercom speaker. This method is affected by cooldown.

#### Map.SetIntercomContent(`IntercomStatus` intercomStatus, `string` content) `void`
Sets the content of the intercom status message. Keep in mind that this will only set the intercom status message of the intercom status you passed in `intercomStatus`. Which means after setting the intercom content of IntercomStatus.READY, it will only display when READY. *Further testing required*

## Properties
#### Map.WarheadDetonated `bool`
Has the warhead been detonated? Cannot be set.

#### Map.LCZDecontaminated `bool`
Has Lower Containment been decontaminated? Cannot be set.