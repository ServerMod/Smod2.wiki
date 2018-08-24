# Description
Called when an admin queries the server.

# Handler
IEventHandlerAdminQuery

# Inputs/Outputs
* `Player` admin { get; set; }

The [Player](https://github.com/Grover-c13/Smod2/wiki/Player) that queried the server

* `string` query { get; set; }

The query

* `string` output { get; set; }

The output of the query

* `bool` handled { get; set; }

Was the query handled?

* `bool` successful { get; set; }

Was the query successful?
# Examples
Need to be added