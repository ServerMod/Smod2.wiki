# Description
Called before the player is going to take damage.

In case the attacker can't be passed, attacker will be null (fall damage etc), so check for that before doing something.

# Handler
IEventHandlerPlayerHurt

# Inputs/Outputs
* [`Player`](https://github.com/Grover-c13/Smod2/wiki/Player) Player { get; }

The player who takes damage

* [`Player`](https://github.com/Grover-c13/Smod2/wiki/Player) Attacker { get; }

The attacker who damages the player

* `float` Damage { get; set; }

The amount of damage the player takes

* [`DamageType`](https://github.com/Grover-c13/Smod2/wiki/Enum-Lists#damagetype) DamageType { get; set; }

The type of damage taken

# Examples
Need to be added