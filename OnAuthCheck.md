# Description
Called when authentication is checked for.

# Handler
IEventHandlerAuthCheck

# Inputs/Outputs
* `Player` requester { get; set; }

The [Player](https://github.com/Grover-c13/Smod2/wiki/Player) that requested authentication

* `AuthType` authType { get; set; }

The type of authentication.

Check [AuthType](https://github.com/Grover-c13/Smod2/wiki/Enum-Lists#authtype)

* `bool` allow { get; set; }

Was the authentication allowed?

* `string` deniedMessage { get; set; }

The message given if authentication was denied

# Examples
Need to be added