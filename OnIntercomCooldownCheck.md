# Description
Called when a player attempts to use intercom. This happens before the cooldown check.

# Handler
IEventHandlerIntercomCooldownCheck

# Inputs/Outputs
* [`Player`](https://github.com/Grover-c13/Smod2/wiki/Player) Player { get; }

The player who attempts to use the intercom

* `float` CurrentCooldown { get; set; }

The current cooldown time. 

If it's more than zero, then the player can't use the intercom.

# Examples
Need to be added