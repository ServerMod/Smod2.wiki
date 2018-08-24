# Description
Called when the Warhead starts or is resumed.

# Inputs/Outputs
* `Player` activator { get; }

The player that activated the warhead

* `float` timeLeft { get; set; }

The time left until the warhead detonates

* `bool` Cancel { get; set; }

Whether cancel the warhead countdown

* `bool` isResumed { get; set; }

Was the warhead countdown was resumed?

* `bool` OpenDoorsAfter { get; set; }

Whether open the doors after starting countdown

# Examples
Need to be added