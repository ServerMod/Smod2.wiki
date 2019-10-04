# Description 
When SCP 079 call elevator
# Handler 
IEventHandler079Elevator
# Inputs/Outputs
* [Player](https://github.com/Grover-c13/Smod2/wiki/Player) Player { get; } <br>
The player plays SCP 079
* bool Allow { get; set; } <br>
Did the player run elevator
* int APDrain { get; set; } <br>
The cost of run elevator
* [Vector](https://github.com/Grover-c13/Smod2/wiki/Vector) Elevator { get; set; }
The elevator wich the player teleported
# Examples
Need to add