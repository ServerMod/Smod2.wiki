# Description
Called when a player's ragdoll is spawned

# Handler
IEventHandlerSpawnRagdoll

# Inputs/Outputs
* `Player` Player { get; }

The Player who owns the ragdoll

* `Role` Role { get; set; }

The Role of the ragdoll

* `Vector` Position { get; set; }

The position of the ragdoll

* `Vector` Rotation { get; set; }

The rotation of the ragdoll

* `Player` Attacker { get; }

The Player who kills the player

* `DamageType` DamageType { get; set; }

The death cause of the ragdoll

* `bool` AllowRecall { get; set; }

Whether allow SCP-049 to convert the body

_**To allow SCP-049 to convert, DamageType must be SCP-049 and AllowRecall must be true.**_

# Examples
Need to be added