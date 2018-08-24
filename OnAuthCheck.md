# Description
Called when authentication is checked for.

# Handler
IEventHandlerAuthCheck

# Inputs/Outputs
* [`Player`](https://github.com/Grover-c13/Smod2/wiki/Player) requester { get; set; }

The player who requests authentication

* [`AuthType`](https://github.com/Grover-c13/Smod2/wiki/Enum-Lists#authtype) authType { get; set; }

The type of authentication.

* `bool` allow { get; set; }

Was the authentication allowed?

* `string` deniedMessage { get; set; }

The message given if authentication was denied

# Examples
Need to be added