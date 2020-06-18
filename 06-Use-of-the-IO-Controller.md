# Introduction
The IO Controller is designed to run unattended without any need for configuration.  That said, there are several simple activities you might want to undertake to make the UI work a little better.

# Connecting the IO Controller to the outside world
The whole point of the IO Controller is that it's going to be connected to a Device Under Test.  An output from the DUT would be connected to an input on the IO Controller and an input to the DUT would be connected to an output on the IO Controller.

All the outputs are volt free contacts able to withstand the following;
* < 240VAC 50Hz
* < 50VDC
There is no transient suppression and so if you're going to drive inductive loads, you'd better fit some externally.

All inputs are rated as follows;
* >3VDC and
* <24VDC

Please don't try to use AC.  All of the inputs are fully floating so don't worry if you need to pick signals from odd ball places in field wiring.

# Typical application
If you make a TCP/IP connection to the IO Controller through the Data Port (port 10001), you will start to receive a snapshot of the state of the IO every second.  If an input or output changes state then an additional snapshot will be send.

If you want to change the state of an output then connect to the Control Port (port 10000) and issue the appropriate command.  For example;
```
exec g.oState[0][9] = 'on'
```
Will turn on the 10th output on the first output connector (Output pins numbered from zero).  There are more examples of commands that you might want to issue .

# Making life a little bit easier

