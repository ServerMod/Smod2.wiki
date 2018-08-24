# Description
Called when a player attempts to access a door that requires perms.

# Handler
IEventHandlerDoorAccess

# Inputs/Outputs
* `Player` Player { get; }

The Player who attempts to access the door

* `Door` Door { get; }

The Door that is accessed

* `bool` Allow { get; set; }

Whether allow the player to access

* `bool` Destroy { get; set; }

Whether destroy the door

# Examples
Need to be added