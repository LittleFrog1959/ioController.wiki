There are two TCP/IP socket based interfaces, both described below;

# Command interface (port 10000)
Allows entry of a command...  Most don't produce a response.

## test [on/off]
Starts and stops a simple rotating test.  Toggles each pin between "force on" and "live".

## exec (you're going to hate this)
You can write to the Python program directly using this command...  Here are some examples;

```
exec oState[0][15] = 'on'
```
Turns on the last pin on the first board.

```
exec oForce[0][0] = 'force on'
```
Forces on the first pin on the first board.

```
exec iName[0][0] = "High level"
```

Sets a new name for the first input pin on the first board.

# Data interface (port (10001)

