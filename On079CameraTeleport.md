# Description 
When SCP 079 switch camera
# Handler 
IEventHandler079CameraTeleport
# Inputs/Outputs
* [Player](https://github.com/Grover-c13/Smod2/wiki/Player) Player { get; } <br>
The player plays SCP 079
* bool Allow { get; set; } <br>
Did the player switched camere
* int APDrain { get; set; } <br>
The cost of switching camera
* [Vector](https://github.com/Grover-c13/Smod2/wiki/Vector) Camera { get; set; }
The camera wich the player teleported
# Examples
Need to add