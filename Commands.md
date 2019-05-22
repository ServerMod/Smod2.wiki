Commands that's Smod adds.

**Args**: The command argument is in brackets `[]`, `/` - indicates the possibility of using one or other of the variants of the nearby arguments.

If `None` is specified in the argument table, it means that there is no argument.

### Commands
Command | Arguments | Description
--- | :----: | :------:
BROADCAST/BC/ALERT | [Seconds] [Message] | Broadcasts a message to all players.
BROADCASTMONO/BCMONO/ALERTMONO | [Seconds] [Message] | Broadcasts a monospaced message to all players.
CENTRAL | [-R]/[-T]/[-S {SERVERNAME}] | Changes the central server.
CLASSLIST | [Page] | Prints a list of classes and their IDs.
CLEAN | [Item ID] | Removes all found instances of specified items (Supports multiple separated by spaces or no args for all items).
CLEARBROADCASTS/BCCLEAR/CLEARBC/CLEARALERT/ALERTCLEAR | None | Clears the queue of messages to broadcast to players.
CLS|CLEAR | None | Clears the console screen.
DOORS | [OPEN/CLOSE]/[OPENSECURE]/[CLOSESECURE] | Opens/closes all doors.
DROPALL | [Player(s)] | Force all player/players to drop their items.
ENDROUND | None | End the round as if the match was done.
FLASH | [Player(s)/All] | Throws a flash-bang at specified player/players.
GIVEALL | [Item ID] | Gives all players an item, or if their inventory is full, drop it on the ground.
GIVEPLAYER | [Player(s)] [Item ID] | Gives a player/players an item, or if their inventory is full, drop it on the ground.
GIVETEAM | [Team ID] [Item ID] | Gives all players in a team an item, or if their inventory is full, drop it on the ground.
GRENADE | [Player(s)/All] | Throws a grenade at specified player/players.
ITEMLIST | [Page] | Displays a list of all items and their IDs.
ITEMPOS | None | Prints a list of item ids and positions.
LIFT | None | Prints a list of lifts.
NUKE | [ON/OFF]/[START/STOP]/[LOCK/UNLOCK] | Remotely controls the alpha warhead.
PARROT|PAR | [Input] | Prints the input.
PBROADCAST/PBC/PALERT | [Player(s)] [Seconds] [Message] | Broadcasts a message to specific player(s).
PBROADCASTMONO/PBCMONO/PALERTMONO | [Player(s)] [Seconds] [Message] | Broadcasts a monospaced message to specific player(s).
PLAYERSTATUS | [Player(s) name]/[player(s) ip] | Prints status for player/players.
PM/PLUGINMANAGER | [(Enable/Disable/Commands) (Plugin(s))]/[List (All/Enabled/Disabled)] | SMOD2 Plugin Management.
POSITION | [Player(s) name]/[Player(s) ip] | Prints position for player/players.
RECIPE | None | Prints a list of 914 recipes.
RECONNECTRS | None | Tells all players to reconnect then quits the game.
REFRESHFIX | None | Something to do with fixing refreshing of the console.
ROOMPOS | None | Prints a list room ids and positions.
SETSPEAKER | [Player/Null] | Allow a specified player to use intercom.
STEAMID | [Player(s) name]/[Player(s) ip] | Prints SteamID for player/players.
TEAMLIST | None | Displays a list of all teams and their IDs.
TP | [(Player(s) to be Teleported) (Target Player)]/[Target Player] | Teleports a player/s to another target player.
TPALL | [Target Player] | Teleports all players to a specific player.
TPPOS | [Player(s) to be Teleported] [X] [Y] [Z] | Teleports a player/s to a specified coordinate.
TPROOM | [Player(s) to be Teleported] [Target Room id] | Teleports a player/s to a room.
TPX | [Player] [Player2] | Teleports Player to Player2.
WEAPONLIST | [Page] | Displays a list of all weapons and their IDs.
WEIGHTS | [Player(s)] | Lists player weights from Smart Class Picker.