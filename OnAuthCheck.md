# Description
Called when authentication is checked for.

# Handler
IEventHandlerAuthCheck

# Inputs/Outputs
* `Player` requester { get; set; }

The player that requested authentication

* `AuthType` authType { get; set; }

The type of authentication

* `bool` allow { get; set; }

Was the authentication allowed?

* `string` deniedMessage { get; set; }

The message given if authentication was denied

# Examples
Need to be added