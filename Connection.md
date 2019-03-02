#### Connection.IpAddress `string`
Gets the address associated with this Connection object. Cannot be set.

#### Connection.Disconnect() `void`
Disconnects the connection. This disconnects the underlying `NetworkConnection` object represented by the Connection object.

#### `static` Connection.GetConnections(`string` filter = "") `List<Connection>`
Gets all the connections connected to the server.