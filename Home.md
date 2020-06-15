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

## No force
Without a force being in place on a pin you see "live" on the main display page for each pin.  The state of that pin is simply reflected as being on/off on the main display page.  If it's on then the pin is red.  Outputs can be changed state using the Data Port using a simple command.

## Outputs
If you "force on" an output then it will be turned on _no matter what the state is set to_.  Similarly if you "force off" an output then it will be off no matter what the state is set to.

## Inputs
Forcing a pin on or off will alter the information sent through the Data Port but otherwise, there is no actual overriding of anything in the IO Controller.  It's up to the Test Controller if it uses the force information to affect test operation.

# Hardware
I've not bothered with a wiring diagram or even a block diagram...  Here are some photos of what it looks like together with some notes.  There's a simple parts list [here](https://github.com/LittleFrog1959/ioController/wiki/Parts-list)

## Front panel
![Front panel](https://github.com/LittleFrog1959/ioController/blob/master/photos/IMG_2964.JPG)

The front panel only features a single item; a touch screen.  Here's a display showing (what I regard as being) the main screen.  I/O is shown as an array of tkInter buttons.  Outputs at the top, Inputs at the bottom.  Each row has 16 points, up to 4 rows of each type.

Each button has a 3 row title comprising;
* State (on or off)
* Any forces (live, force on or force off)
* Name (free text but defaults to something sensible; e.g. "O1,1" is output on board one, pin one)

If you click on an I/O pin then a little popup menu appears so you can change the "force".  You can click on "Messages" or "Row I/O" to take you to other screens that might be of use.

Bottom left of the display you can see 4 labels that change background colour as follows;
* Command.  Turns green when the Command Port is connected to a client
* Data.  Turns green when the Data Port is connected to a client
* I/O.  Toggles state every time the PIO boards are scanned.  This is a bit of a silly comfort thing that I think I'll remove as the boards are really being scanned 10 times faster than this would indicate!
* Test.  Turns green when a test is running.

The Touch Screen mounting is a bit of a problem.  I used 2.5mm screws as shown on the photo below;

![Touch Screen mounting](https://github.com/LittleFrog1959/ioController/blob/master/photos/IMG_2973.JPG)

## Back panel
![Back panel](https://github.com/LittleFrog1959/ioController/blob/master/photos/IMG_2965.JPG)

The top row of connectors receive inputs.  The bottom row, outputs.  Only the first 4 columns from the left are used; the 5th being spare.

Mains in top right, to the left of that we have Ethernet....  Then 4 off USB connections below.  Only 3 of these are actually connected as the 4th USB connection on the Pi is used internally for the touch screen.
 
## Inside
![Inside from the left](https://github.com/LittleFrog1959/ioController/blob/master/photos/IMG_2962.JPG)

You can see the PSU which provides +5VDC, +12VDC and -12VDC (not used).  These supplies feed to rows of fuse terminals which then give power to the RPi, PIO boards, relay boards and the I/O connectors.

You can see just about every part from here... Note the flexiable HDMI cable...
![Inside from the right](https://github.com/LittleFrog1959/ioController/blob/master/photos/IMG_2963.JPG)

Just another view....  Oh there's a plastic bag in the foreground and an EPROM eraser in the background...  Sorry about that :).