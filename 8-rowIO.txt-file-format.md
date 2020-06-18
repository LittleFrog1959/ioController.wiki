This file must be in the same directory as the ioController.py program and it is a list describing grouping and order of presentation of I/O points.

One thing worth pointing out is that the IO Controller is intended to be hooked up to a Device Under Test.  If that device has an input then we need an _output_ to drive it.  Similarly if the Device Under Test has an output then we can monitor it using an input.

Here's a very simple example;
```
# Comments start with a hash and are ignored

# Blank lines are ignored too

# Here's a pump which features an output and an input.
The output might be used to indicate that the pump is running
# while the input might be a signal from the Device Under Test
# that it should be running.
+Discharge pump
O0,0
I0,0

# Here's an example of a high level switch.  The IO Controller uses an output
# to drive a signal into the Device Under Test to indicate when there's a
# high level
+High level detector
O0,1

# The following line will stop processing of the file;
abort
```
Because this page is created as the program starts, it can grow in an unpredictable way (!) and some practice might be needed to get the best from it.  Or just don't bother with it at all; it's up to you.