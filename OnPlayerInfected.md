# Description
Called when a player is cured by SCP-049. 

# Handler
IEventHandlerInfected

# Inputs/Outputs
* [`Player`](https://github.com/Grover-c13/Smod2/wiki/Player) Player { get; }

The player who is infected

* `float` Damage { get; set; }

The damage dealed to the player

* [`Player`](https://github.com/Grover-c13/Smod2/wiki/Player) Attacker { get; }

The player of SCP-049

* `float` InfectTime { get; set; }

The time before SCP-049 can't convert the player

# Examples
Need to be added