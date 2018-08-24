# Description
Called when the Warhead starts or is resumed.

# Handler
IEventHandlerWarheadStartCountdown

# Inputs/Outputs
* [`Player`](https://github.com/Grover-c13/Smod2/wiki/Player) activator { get; }

The player that activated the warhead

* `float` timeLeft { get; set; }

The time left until the warhead detonates

* `bool` Cancel { get; set; }

Whether cancel the warhead countdown

* `bool` isResumed { get; set; }

Whether resume the warhead countdown

* `bool` OpenDoorsAfter { get; set; }

Whether open the doors after starting countdown

# Examples
Need to be added