# Description
Called when a player is cured by SCP-049. 

# Handler
IEventHandlerInfected

# Inputs/Outputs
* `Player` Player { get; }

The Player who is infected

* `float` Damage { get; set; }

The damage dealed to the player

* `Player` Attacker { get; }

The Player of SCP-049

* `float` InfectTime { get; set; }

The time before SCP-049 can't convert the player

# Examples
Need to be added