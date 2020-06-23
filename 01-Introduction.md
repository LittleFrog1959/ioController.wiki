This repo holds the code and development notes for an I/O controller I'm building.  It's based on
* RPi 4
* Touch screen
* AB Electronics 32 point PIO board
* 16 point relay output board
* 16 point opto isolator board

# Basic idea
The basic idea behind the I/O Controller is that you use this device (or a number of these devices) to act as an interface to the real world from a single Test Controller.  The Test Controller connects as a TCP/IP client to two separate ports on the IO Controller;

* Control port.  This send commands; Test Controller -> IO Controller
* Data port.  This sends information (like IO states) IO Controller -> Test Controller

There are a total of 64 inputs and 64 outputs in each IO Controller.  Each pin can be in a state of "on" or "off".  You can force I/O to be "Force on", "Force off" or "Live" from either the Data Port or the Touch Screen.  The rules around this are simple but slightly different for inputs and outputs.

The Test Controller (not part of this repo) implements a mimic of the real-world and can be made to enact different scenarios thereby testing system functionality.  The Test Controller itself is directed to carry out these different scenarios under the direction of an automated test program called "Robot Framework".
 
## Live ( = No force)
Without a force being in place on a pin you see "live" on the main display page for each pin.  The state of that pin is simply reflected as being on/off on the main display page.  If it's on then the pin is red.  Outputs can be changed state using the Data Port using a simple command.

## Outputs
If you "force on" an output then it will be turned on _no matter what the state is set to_.  Similarly if you "force off" an output then it will be off no matter what the state is set to.

## Inputs
Forcing a pin on or off will alter the information sent through the Data Port but otherwise, there is no actual overriding of anything in the IO Controller.  It's up to the Test Controller if it uses the force information to affect test operation.

