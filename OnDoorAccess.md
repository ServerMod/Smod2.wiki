# Description
Called when a player attempts to access a door that requires perms.

# Handler
IEventHandlerDoorAccess

# Inputs/Outputs
* [`Player`](https://github.com/Grover-c13/Smod2/wiki/Player) Player { get; }

The player who attempts to access the door

* [`Door`](https://github.com/Grover-c13/Smod2/wiki/Door) Door { get; }

The door that is accessed

* `bool` Allow { get; set; }

Whether allow the player to access

* `bool` Destroy { get; set; }

Whether destroy the door

# Examples
Need to be added