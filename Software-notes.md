# Introduction
These are some notes about how the code works.

# Variable names

I like camel case.  That's all I have to say about that.

# Constants
In Python there are not really what I call "constants" (global scope and immutable) but you can get fairly close.  I like to define constants in a separate file containing only one class.  This file is then imported into the main program (and any other programs that might need them).  Once imported I define an object called "c".  Then every time I want to refer to the constant, I do so using c.variableName.  I just like doing it, can't explain why.

# Globals
As above but I put everything in here that has to be global....  These values to get written to while the program us running.  variable are referred to like g.variableName.

# Logging
This is a separate file containing a single class that handles logging.  A new log file is started every time the program starts.  Name is basically the date/ytime.  Old log files are deleted and a symbolic link is made to the current log file just so the current one is always at a consistent place.  You can get a real time output of this using
```
tail -F log.log
```

# Credits
As you might have worked out, I don't actually know what I'm doing.  All the good ideas I got from the Internet (mostly stackOverflow).  You can see the ones I remember / liked [here](https://github.com/LittleFrog1959/ioController/wiki/Credits)