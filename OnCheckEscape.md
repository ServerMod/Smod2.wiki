# Description
Called when a player is checking if they should escape (this is regardless of class).

# Handler
IEventHandlerCheckEscape

# Inputs/Outputs
* `Player` Player { get; }

The Player who attempts to escape

* `bool` AllowEscape { get; set; }

Whether allow the player to escape

* `Role` ChangeRole { get; set; }

The Role that the player will be changed to

# Examples
Need to be added