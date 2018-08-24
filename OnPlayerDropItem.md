# Description
Called when a player drops an item.

# Handler
IEventHandlerPlayerDropItem

# Inputs/Outputs
* [`Player`](https://github.com/Grover-c13/Smod2/wiki/Player) Player { get; }

The player who drops the item

* [`Item`](https://github.com/Grover-c13/Smod2/wiki/Item) Item { get; set; }

The item that is dropped

* [`ItemType`](https://github.com/Grover-c13/Smod2/wiki/Enum-Lists#itemtype) ChangeTo { get; set; }

Change the item to other ItemType

* `bool` Allow { get; set; }

Whether allow the player to drop it

# Examples
Need to be added