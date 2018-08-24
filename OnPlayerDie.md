# Description
Called before a player is about to die.

In case the killer can't be passed, Killer will be null, so check for that before doing something.

# Handler
IEventHandlerPlayerDie

# Inputs/Outputs
* [`Player`](https://github.com/Grover-c13/Smod2/wiki/Player) Player { get; }

The player who gets killed

* [`Player`](https://github.com/Grover-c13/Smod2/wiki/Player) Killer { get; }

The killer who kills the player

* `bool` SpawnRagdoll { get; set; }

Whether the ragdoll of the dead will spawn

* [`DamageType`](https://github.com/Grover-c13/Smod2/wiki/Enum-Lists#damagetype) DamageTypeVar { get; set; }

The type of damage taken

# Examples
Need to be added