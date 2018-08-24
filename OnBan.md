# Description
Called when a player is banned

# Handler
IEventHandlerBan

# Inputs/Outputs
* [`Player`](https://github.com/Grover-c13/Smod2/wiki/Player) player { get; set; }

The player who is banned

* [`Player`](https://github.com/Grover-c13/Smod2/wiki/Player) admin { get; set; }

The admin who bans the player

* `int` duration { get; set; }

The duration of the ban

* `string` reason { get; set; }

The reason of the ban

* `string` result { get; set; }

The result of the ban

* `bool` allowBan { get; set; }

Was the ban allowed?

# Examples
Need to be added