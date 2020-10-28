# The Player Registry (A.K.A how QSB handles players)
When a player joins the server, 4 network prefabs are spawned. The **Player Prefab**, the **Ship Prefab**, the **Camera Prefab** and the **Probe Prefab**. For the host, all of these are spawned plus an instance of the **Orb Prefab** for every `NomaiInterfaceOrb`. As all of these prefabs have NetworkBehaviours attached, they all have different `NetworkInstanceIds` (called netids henceforth). 

Thus for every player 4 netids are used. This means that player 1 uses netids (1, 2, 3, 4), player 2 uses netids (5, 6, 7, 8) and so on.

When writing code that deals with players, we need to send events and data that include what player the event/data is about. For QSB, we have set a standard of using the netid of the **PlayerPrefab**, or more precisely, the netid of the `PlayerTransformSync` attached to the player. We use "player id" or "player netid" interchangeably to mean this.

Players are stored in the static class `PlayerRegistry`. This class contains many helper methods for finding, removing, and performing actions on specific players. Players are represented in QSB by the class of `PlayerInfo`, which has contains variables referencing the gameobjects and states of the player.

## Fields

### LocalPlayerId
The player id of the local player. Returns uint.MaxValue if there is no local instance of PlayerTransformSync.
### LocalPlayer
The PlayerInfo connected to the local player.
### PlayerList
The list of PlayerInfos. Only public get.
### PlayerSyncObjects
The list of PlayerSyncObjects. Only public get.

## Methods

### GetPlayer(uint id)
Returns the PlayerInfo with the id given. Returns a default value if the id is uint.MaxValue or 0.
If no player is found, a new PlayerInfo is created with the given id.

### RemovePlayer(uint id)
Removes the corresponding PlayerInfo from the player registry. This method first uses `GetPlayer()` to find the PlayerInfo, so the same rules apply about the netid.

### RemoveAllPlayers()
Removes every player from the registry. This _should not_ be used by anything other than `QSBNetworkManager`.

### PlayerExists(uint id)
Returns true if the registry contains a PlayerInfo with the given netid.

### HandleFullStateMessage(PlayerStateMessage message)
Used to update the states of players from a `PlayerStateMessage`.

### GetSyncObjects<T>()
Returns an IEnumerable<T> of all the synced objects from all players of type T.

### GetSyncObject<T>(uint id)
Returns syncobject T connected to the player with the given netid.

### IsBelongingToLocalPlayer(uint id)
Given any **syncobject netid**, returns true or false if it belongs to the local player. This will also work for player netids, but is pointless.

### GetPlayerOfObject(this PlayerSyncObject syncObject)
Returns the player id of the player that owns the given syncobject. This method is complex, fragile and very important so **do not touch unless you really know what you're doing!**

### GetPlayerNetIds(PlayerInfo player)
Given a PlayerInfo, returns all the netids that the player uses.