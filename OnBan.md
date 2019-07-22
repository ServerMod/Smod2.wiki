# Description
Called when a player is banned

# Handler
IEventHandlerBan

# Inputs/Outputs
* [`Player`](https://github.com/Grover-c13/Smod2/wiki/Player) Player { get; set; }

The player who is banned

* [`Player`](https://github.com/Grover-c13/Smod2/wiki/Player) Admin { get; set; }

The admin who bans the player

**The object can be `null` if the event is not raised from the player, but from a plugin or console**

* `int` Duration { get; set; }

The duration of the ban

* `string` Reason { get; set; }

The reason of the ban

* `string` Result { get; set; }

The result of the ban

* `bool` allowBan { get; set; }

Was the ban allowed?

# Examples
Need to be added