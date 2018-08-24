# Description
Called after a player throws a grenade. 

# Handler
IEventHandlerThrowGrenade

# Inputs/Outputs
* [`Player`](https://github.com/Grover-c13/Smod2/wiki/Player) Player { get; }

The Player who throws a grenade

* [`ItemType`](https://github.com/Grover-c13/Smod2/wiki/Enum-Lists#itemtype) GrenadeType { get; }

The type of the grenade.

* [`Vector`](https://github.com/Grover-c13/Smod2/wiki/Vector) Direction { get; }

The direction the player throws it

* `bool` SlowThrow { get; }

Whether the grenade is thrown slowly

# Examples
Need to be added