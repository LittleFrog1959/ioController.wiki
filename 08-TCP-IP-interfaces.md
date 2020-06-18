There are two TCP/IP socket based interfaces, both described below;

# Control interface (TCP/IP port 10000)
Allows entry of a command...  Most don't produce a response.

## test [on/off]
Starts and stops a simple rotating test.  Toggles each pin between "force on" and "live".

## exec (you're going to hate this)
You can write to the Python program directly using this command...  Here are some examples;
```
exec g.oState[0][15] = 'on'
```
Turns on the last pin on the first board.
```
exec g.oForce[0][0] = 'force on'
```
Forces on the first pin on the first board.
```
exec g.iName[0][0] = "High level"
```
Sets a new name for the first input pin on the first board.
```
exec g.iName[0] = ["name0", "name1",........"name15]
```
Sets a name for the whole row of 16 inputs.

Clearly you can do a lot of damage if you screw this up.  The program rejects syntactically incorrect commands but will accept any valid python command...  Here's some that would really mess the program up;
```
# Bad commands
# Redefine a list used in the program completely screws it up
exec g.iName[0]='dog'
# Declaring a variable for no reason
exec thisDoesNotExist = '13'
# Deleting the contents of your working directory (I've not actually tried this; does it work?)
exec os.system ('rm *')
```
# Data interface (TCP/IP port 10001)

As soon as the client connects, the IO Controller starts outputting information.  The information is sent every second but also when ever an input changes state.  The inputs are read roughly 10 times a second.

The information contains;
* Input boards connected (1 -4)
* Output boards connected (1 -4)
* Output states
* Output forces
* Output names
* Input states
* Input forces
* Input names

Here's an example of Data Port output;
```
iBoards = 4
oBoards = 4
oState [0] = ['off', 'off', 'off', 'off', 'off', 'off', 'off', 'off', 'off', 'off', 'off', 'off', 'off', 'off', 'off', 'off']
oState [1] = ['off', 'off', 'off', 'off', 'off', 'off', 'off', 'off', 'off', 'off', 'off', 'off', 'off', 'off', 'off', 'off']
oState [2] = ['off', 'off', 'off', 'off', 'off', 'off', 'off', 'off', 'off', 'off', 'off', 'off', 'off', 'off', 'off', 'off']
oState [3] = ['off', 'off', 'off', 'off', 'off', 'off', 'off', 'off', 'off', 'off', 'off', 'off', 'off', 'off', 'off', 'off']
oForce [0] = ['live', 'live', 'live', 'live', 'live', 'live', 'live', 'live', 'live', 'live', 'live', 'live', 'live', 'live', 'live', 'live']
oForce [1] = ['live', 'live', 'live', 'live', 'live', 'live', 'live', 'live', 'live', 'live', 'live', 'live', 'live', 'live', 'live', 'live']
oForce [2] = ['live', 'live', 'live', 'live', 'live', 'live', 'live', 'live', 'live', 'live', 'live', 'live', 'live', 'live', 'live', 'live']
oForce [3] = ['live', 'live', 'live', 'live', 'live', 'live', 'live', 'live', 'live', 'live', 'live', 'live', 'live', 'live', 'live', 'live']
oName [0] = ['O0,0', 'O0,1', 'O0,2', 'O0,3', 'O0,4', 'O0,5', 'O0,6', 'O0,7', 'O0,8', 'O0,9', 'O0,10', 'O0,11', 'O0,12', 'O0,13', 'O0,14', 'O0,15']
oName [1] = ['O1,0', 'O1,1', 'O1,2', 'O1,3', 'O1,4', 'O1,5', 'O1,6', 'O1,7', 'O1,8', 'O1,9', 'O1,10', 'O1,11', 'O1,12', 'O1,13', 'O1,14', 'O1,15']
oName [2] = ['O2,0', 'O2,1', 'O2,2', 'O2,3', 'O2,4', 'O2,5', 'O2,6', 'O2,7', 'O2,8', 'O2,9', 'O2,10', 'O2,11', 'O2,12', 'O2,13', 'O2,14', 'O2,15']
oName [3] = ['O3,0', 'O3,1', 'O3,2', 'O3,3', 'O3,4', 'O3,5', 'O3,6', 'O3,7', 'O3,8', 'O3,9', 'O3,10', 'O3,11', 'O3,12', 'O3,13', 'O3,14', 'O3,15']
iState [0] = ['off', 'off', 'off', 'off', 'off', 'off', 'off', 'off', 'off', 'off', 'off', 'off', 'off', 'off', 'off', 'off']
iState [1] = ['off', 'off', 'off', 'off', 'off', 'off', 'off', 'off', 'off', 'off', 'off', 'off', 'off', 'off', 'off', 'off']
iState [2] = ['off', 'off', 'off', 'off', 'off', 'off', 'off', 'off', 'off', 'off', 'off', 'off', 'off', 'off', 'off', 'off']
iState [3] = ['off', 'off', 'off', 'off', 'off', 'off', 'off', 'off', 'off', 'off', 'off', 'off', 'off', 'off', 'off', 'off']
iForce [0] = ['live', 'live', 'live', 'live', 'live', 'live', 'live', 'live', 'live', 'live', 'live', 'live', 'live', 'live', 'live', 'live']
iForce [1] = ['live', 'live', 'live', 'live', 'live', 'live', 'live', 'live', 'live', 'live', 'live', 'live', 'live', 'live', 'live', 'live']
iForce [2] = ['live', 'live', 'live', 'live', 'live', 'live', 'live', 'live', 'live', 'live', 'live', 'live', 'live', 'live', 'live', 'live']
iForce [3] = ['live', 'live', 'live', 'live', 'live', 'live', 'live', 'live', 'live', 'live', 'live', 'live', 'live', 'live', 'live', 'live']
iName [0] = ['I0,0', 'I0,1', 'I0,2', 'I0,3', 'I0,4', 'I0,5', 'I0,6', 'I0,7', 'I0,8', 'I0,9', 'I0,10', 'I0,11', 'I0,12', 'I0,13', 'I0,14', 'I0,15']
iName [1] = ['I1,0', 'I1,1', 'I1,2', 'I1,3', 'I1,4', 'I1,5', 'I1,6', 'I1,7', 'I1,8', 'I1,9', 'I1,10', 'I1,11', 'I1,12', 'I1,13', 'I1,14', 'I1,15']
iName [2] = ['I2,0', 'I2,1', 'I2,2', 'I2,3', 'I2,4', 'I2,5', 'I2,6', 'I2,7', 'I2,8', 'I2,9', 'I2,10', 'I2,11', 'I2,12', 'I2,13', 'I2,14', 'I2,15']
iName [3] = ['I3,0', 'I3,1', 'I3,2', 'I3,3', 'I3,4', 'I3,5', 'I3,6', 'I3,7', 'I3,8', 'I3,9', 'I3,10', 'I3,11', 'I3,12', 'I3,13', 'I3,14', 'I3,15']
```