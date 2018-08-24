# Description
Called before the player is going to take damage.

In case the attacker can't be passed, attacker will be null (fall damage etc), so check for that before doing something.

# Handler
IEventHandlerPlayerHurt

# Inputs/Outputs
* `Player` Player { get; }

The Player who takes damage

* `Player` Attacker { get; }

The Player who deals damage

* `float` Damage { get; set; }

The amount of damage the player takes

* `DamageType` DamageType { get; set; }

The type of damage taken

# Examples
Need to be added