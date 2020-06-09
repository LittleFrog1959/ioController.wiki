This repo holds the code and development notes for an I/O controller I'm building.  It's based on
* RPi 4
* Touch screen
* AB Electronics 32 point PIO board
* 16 point relay output board
* 16 point opto isolator board

# Hardware
I've not bothered with a wiring diagram or even a block diagram...  Here are some photos of what it looks like together with some notes.  

## Front panel
![Front panel](https://github.com/LittleFrog1959/ioController/blob/master/photos/IMG_2964.JPG)

The front panel only features a single item; a touch screen.  Here's a display showing (what I regard as being) the main screen.  I/O is shown as an array of tkInter buttons.  Outputs at the top, Inputs at the bottom.  Each row has 16 points, up to 4 rows of each type.

Each button has a 3 row title comprising;
* State (on or off)
* Any forces (live, force on or force off)
* Name (free text but defaults to something sensible; e.g. "O1,1" is output on board one, pin one)

If you click on an I/O pin then a little popup menu appears so you can change the "force".  You can click on "Messages" or "Row I/O" to take you to other screens that might be of use.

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