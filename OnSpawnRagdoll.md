# Description
Called when a player's ragdoll is spawned

# Handler
IEventHandlerSpawnRagdoll

# Inputs/Outputs
* [`Player`](https://github.com/Grover-c13/Smod2/wiki/Player) Player { get; }

The player who owns the ragdoll

* [`Role`](https://github.com/Grover-c13/Smod2/wiki/Enum-Lists#role) Role { get; set; }

The role of the ragdoll

* [`Vector`](https://github.com/Grover-c13/Smod2/wiki/Vector) Position { get; set; }

The position of the ragdoll

* [`Vector`](https://github.com/Grover-c13/Smod2/wiki/Vector) Rotation { get; set; }

The rotation of the ragdoll

* [`Player`](https://github.com/Grover-c13/Smod2/wiki/Player) Attacker { get; }

The attacker who kills the player

* [`DamageType`](https://github.com/Grover-c13/Smod2/wiki/Enum-Lists#damagetype) DamageType { get; set; }

The death cause of the ragdoll

* `bool` AllowRecall { get; set; }

Whether allow SCP-049 to convert the body

_**To allow SCP-049 to convert, DamageType must be SCP-049 and AllowRecall must be true.**_

# Examples
Need to be added