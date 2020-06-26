# Introduction
These are some notes about how the code works.  The main emphisis is around a program called ioController.py but there is another test program called testController.py which has been developed simply to check out the Control and Data TCP ports.

# Variable names

I like camel case.  That's all I have to say about that.

# Constants
In Python there are not really what I call "constants" (global scope and immutable) but you can get fairly close.  I like to define constants in a separate file containing only one class.  This file is then imported into the main program (and any other programs that might need them).  Once imported I define an object called "c".  Then every time I want to refer to the constant, I do so using c.variableName.  I just like doing it, can't explain why.

# Globals
As above but I put everything in here that has to be global....  These values to get written to while the program is running.  Variables are referred to like g.variableName.

Although these notes are mostly about ioController.py, there is another program called testController.py (developed to test the other end of the TCP port link).  This program has a separate globals object contained within the one globals.py file.  This separate class calls a routine which produces quite a complex list containing a list for each "d" device on the system.  Each of these lists contains a tuple of values.  These values are a copy of the state of the I/O in the IO Controller.  The way in which they get populated is described below.

# Logging
This is a separate file containing a single class that handles logging.  A new log file is started every time the program starts.  Name is basically the date/time.  Old log files are deleted and a symbolic link is made to the current log file just so the current one is always at a consistent place.  You can get a real time output of this using
```
tail -F log.log
```

# Credits
As you might have worked out, I don't actually know what I'm doing.  All the good ideas I got from the Internet (mostly stackOverflow).  You can see the ones I remember / liked [here](https://github.com/LittleFrog1959/ioController/wiki/Credits).

# Main themes
The following section describes some of the main themes used while developing the software;

## Prestart checks

## Use of a Touch Screen

## 3 tkInter pages

### Grid I/O Page

### Device I/O Page

### Message page

## TCP comms and timers

## Use of exec

## The AB Electronics PIO board driver

## Test sequence

# Test Controller utility
This program had to be developed so that the TCP comms could be tested.  Being very much simpler than ioController.py, it only uses Curses for screen and keyboard interaction. This provides a simple text-based interface with no need for a directly connected display/keyboard/mouse etc...  (i.e. It will work using a puTTY session).