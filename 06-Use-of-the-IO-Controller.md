# Introduction
The IO Controller is designed to run unattended without any need for configuration.  That said, there are several simple activities you might want to undertake to make the UI work a little better.

# Connecting the IO Controller to the outside world
The whole point of the IO Controller is that it's going to be connected to a Device Under Test.  An output from the DUT would be connected to an input on the IO Controller and an input to the DUT would be connected to an output on the IO Controller.

All the outputs are volt free contacts able to withstand the following;
* &lt; 240VAC 50Hz
* < 50VDC
There is no transient suppression and so if you're going to drive inductive loads, you'd better fit some externally.

All inputs are rated as follows;
* >> 3VDC (eee, how do you do "greater than" in markdown?) and
* < 24VDC

Please don't try to use AC.  All of the inputs are fully floating so don't worry if you need to pick signals from odd ball places in field wiring.

# Typical application
If you make a TCP/IP connection to the IO Controller through the Data Port (port 10001), you will start to receive a snapshot of the state of the IO every second.  If an input or output changes state then an additional snapshot will be send.

If you want to change the state of an output then connect to the Control Port (port 10000) and issue the appropriate command.  For example;
```
exec g.oState[0][9] = 'on'
```
Will turn on the 10th output on the first output connector (Output pins numbered from zero).  There are more examples of commands that you might want to issue [here](https://github.com/LittleFrog1959/ioController/wiki/08-TCP-IP-interfaces).

# Making life a little bit easier

It could be that you want to force an output on or off no matter what the current live state.  To do this either use the UI or send a command through the Control Port.  Similarly you can force the state of an input.

By default I/O has a simple name like "O0,0" (for the first output on the first board).  You can change this to something more meaningful by issuing a command from the Control Port.

It might be useful to group inputs and/or outputs together to represent a particular field device.   This is possible using the row IO page, see details [here](https://github.com/LittleFrog1959/ioController/wiki/07-User-Interface)

