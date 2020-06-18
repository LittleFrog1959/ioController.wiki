These units only do anything useful as part of a large scheme involving a Test Controller which runs Robot Framework.  Indeed, the IO Controller is really expected to operate unattended.  There are 3 User Interface pages;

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

If you click on an I/O pin then a little popup menu appears so you can change the "force".  You can click on "Messages" or "Row I/O" to take you to other screens that might be of use.

Bottom left of the display you can see 4 labels that change background colour as follows;
* Command.  Turns green when the Command Port is connected to a client
* Data.  Turns green when the Data Port is connected to a client
* I/O.  Toggles state every time the PIO boards are scanned.  This is a bit of a silly comfort thing that I think I'll remove as the boards are really being scanned 10 times faster than this would indicate!
* Test.  Turns green when a test is running.

# Row I/O page

# Message Page