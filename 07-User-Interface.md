These units only do anything useful as part of a larger scheme involving a Test Controller which runs Robot Framework.  Indeed, the IO Controller is really expected to operate unattended.  That said, there are 3 User Interface pages to help with setting up and debugging;

|Name | Notes|
|-----|------|
|Main Page| A tabular grid of each input and output point|
|Row I/O Page| A grouping of input and output pins arranged to represent the real world (e.g. Pump control and status)|
|Message Page| Alarms, debug messages and other information that might be of use to the user|

# Main Page
![main Page](https://github.com/LittleFrog1959/ioController/blob/master/photos/mainPage.png)
I/O is shown as an array of tkInter buttons.  Outputs at the top, Inputs at the bottom.  Each row has 16 points, up to 4 rows of each type.

Each button has a 3 row title comprising;
* State (on or off)
* Any forces (live, force on or force off)
* Name (free text but defaults to something sensible; e.g. "O1,1" is output on board one, pin one)

If you click on an I/O pin then a little popup menu appears so you can change the "force" as shown in the photo below;

![forcing a pin](https://github.com/LittleFrog1959/ioController/blob/master/photos/Forcing.png)

At the bottom of the page you can see a couple of buttons.  Click on "Messages" or "Row I/O" to take you to other pages that might be of use.

Bottom left of the display you can see 4 labels that change background colour as follows;
* Command.  Turns green when the Command Port is connected to a client
* Data.  Turns green when the Data Port is connected to a client
* I/O.  Toggles state every time the PIO boards are scanned.  This is a bit of a silly comfort thing that I think I'll remove as the boards are really being scanned 10 times faster than this would indicate!
* Test.  Turns green when a test is running.

# Row I/O page
![row IO page](https://github.com/LittleFrog1959/ioController/blob/master/photos/rowIO.png)
Although the grid IO page might be good enough for your needs, sometimes (especially if you're using a couple of these units and/or you find remembering even the most simple level of indirection difficult) you might appreciate this page. 
Without configuration, this page does not do anything.  You need to set up a file on the RPi4 called "rowIO.txt".  This file contains a list which sets the order in which the I/O points are presented.  In addition you can have a title to name the group.

The format of the rowIO.txt file is described [here](https://github.com/LittleFrog1959/ioController/wiki/8-rowIO.txt-file-format).

# Message Page
I've not bothered to supply a screen shot of this page....  All that happens is that if there's an error in the program, you get a message here.