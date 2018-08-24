# Description
Called when a player picks up an item.

# Handler
IEventHandlerPlayerPickupItem

# Inputs/Outputs
* [`Player`](https://github.com/Grover-c13/Smod2/wiki/Player) Player { get; }

The player who picks up the item

* [`Item`](https://github.com/Grover-c13/Smod2/wiki/Item) Item { get; set; }

The item that is picked up

* [`ItemType`](https://github.com/Grover-c13/Smod2/wiki/Enum-Lists#itemtype) ChangeTo { get; set; }

Change the item to other ItemType

* `bool` Allow { get; set; }

Whether allow the player to pick it up

# Examples
Need to be added