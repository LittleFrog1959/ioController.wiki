I've not bothered with a wiring diagram or even a block diagram...  There's a simple parts list [here](https://github.com/LittleFrog1959/ioController/wiki/Parts-list)

# Front panel
Here's a rather dull picture the front panel which is 4U high, 19" rack mounting.

![Front Panel General](https://github.com/LittleFrog1959/ioController/blob/master/photos/IMG_2977.JPG)

The front panel only features a single item; a touch screen.  Here's a display showing (what I regard as being) the main screen.

![Front panel](https://github.com/LittleFrog1959/ioController/blob/master/photos/IMG_2964.JPG)

The Touch Screen mounting is a bit of a problem.  I used 2.5mm screws as shown on the photo below;

![Touch Screen mounting](https://github.com/LittleFrog1959/ioController/blob/master/photos/IMG_2973.JPG)

# Back panel
![Back panel](https://github.com/LittleFrog1959/ioController/blob/master/photos/IMG_2965.JPG)

The top row of connectors receive inputs.  The bottom row, outputs.  Only the first 4 columns from the left are used; the 5th being spare.  Here's a sketch of the back panel just making clear connector numbering.

![Rear panel](https://github.com/LittleFrog1959/ioController/blob/master/photos/RearEle.png)

Mains in top right, to the left of that we have Ethernet....  Then 4 off USB connections below.  These are simply presenting the ports on the RPi 4.  Actually only 3 of these are connected as the 4th USB connection on the RPi4 is used internally for the touch screen.

You might notice that there's a little keyboard dongle connected to one of the USB sockets.  This is for development only; it won't be needed in normal operation.

# Inside
![Inside from the left](https://github.com/LittleFrog1959/ioController/blob/master/photos/IMG_2962.JPG)

Underneath all the gubbins is a 3mm Aluminimum mounting plate.  And here's a terrible drilling sheet I did for the holes required to mount everything.  Sorry about the quality....  There's a lock down on don't you know! (Which is lame but not as bad as the one about driving a car to test your eye sight).

![Drill sheet for base plate](https://github.com/LittleFrog1959/ioController/blob/master/photos/IMG_2978.JPG)
 
Can you make head or tail of that?  Me neither.

## PSU and power distribution

You can see the PSU which provides +5VDC, +12VDC and -12VDC (not used).  One thing to watch out for is that the PSU is supplied without connectors/cables, these have to be ordered separately.  I found the pre-made assemblies just the right length.  The PSU outputs feed to rows of fuse terminals which then give power to the RPi4, PIO boards, relay boards and the I/O connectors (the opto isolator boards get power from the 20 way ribbon cable that connects to the PIO boards).

Here's a table of fuse duty and rating.  I used Anti-surge type T fuses; no reason for this selection to be honest, just seemed reasonable.

![Fuses](https://github.com/LittleFrog1959/ioController/blob/master/photos/fuses.png)

Each SAK series fused terminal carries both the supply and 0V.  The supply side is bussed together using comb.

## Raspberry Pi4 and PIO boards
As you can see, there is a single RPi4 with 4M RAM.  This is connected to a separate stack of 4 off AB Electronics PIO Boards using a 40 way ribbon cable.  The ribbon cable connector at the PIO board end gets in the way of the mounting which means that all those boards are only supported by 2 off 2.5mm hex spacers (also from AB Electronics).  The other three boards use all 4 mounting points.

You will have to set the address of each of the PIO boards using solder links.  The lowest address is at the bottom and the highest address is at the top of the stack of boards.

## Relay Output boards and Opto Isolator input boards
Both types of boards are stacked 4 high with hex section spacers between each.  there are no address settings on each of the interface boards; their duty is set purely by the ribbon cable connection to a port on the PIO boards.  As stated earlier, the address of the PIO Boards is "bottom up" (lowest address at the bottom of the stack).  The Opto Isolator boards are in a similar stack with the 4th board being on the top of the stack.  _However_ this does not hold true for the Relay Boards.  These are stacked with the first board on top and the 4th board at the bottom....  The reason for this is that the ribbon cables from each PIO board go under the stack and pop out "reverse order" on the other side.  Hard to explain but simple when you try to fold them!

Here's a sketch showing the cable colours going to each of the Relay / Opto boards.

![Plan and cable allocation](https://github.com/LittleFrog1959/ioController/blob/master/photos/Plan.png)

The cable colours used by the back panel mounting 38 way connectors are shown on this table
![Cable cores](https://github.com/LittleFrog1959/ioController/blob/master/photos/cableCores.png)

As you can see, each output and each input are taken separately to the connector.  This might be a waste of pins but it gives maximum flexibility in the way that they're hooked up to the Device Unit Test.  You migth also notice that I've brought out 12VDC power and Protective Earth.  Not sure if I'll use these, but they use up spare pins.

### Other connections to the RPi 4
You can see just about every part from here... Note the flexiable HDMI cable...  It's made from parts produced by AdaFruit (I think) and sold in the UK but PiHut.

Three of the four USB ports on the RPi4 are carried to the back panel using A-B USB cables.  The back panel connectors themselves are B-A types so you end up with just the same connector on the back panel as you get on the RPi4 itself.

Similarly, the Ethernet connection is passed to the back panel using a short RJ45 - RJ45 cable.

The Power Connector is a bit of a problem...  It has to be inserted and then rotated...  It's working loose already and I don't think there is any mechanical keying on the socket body to help stop this...  Not sure I like these types but we'll see.

![Inside from the right](https://github.com/LittleFrog1959/ioController/blob/master/photos/IMG_2963.JPG)

Oh there's a plastic bag in the foreground and an EPROM eraser in the background...  Sorry about that :).  And while we're having a little confessional, I need to tell you that I hate the way that I can't get at the SD-Card on the RPi4.  This is going to be a problem one day.  I tried to bodge my way out of this using [these](https://thepihut.com/products/micro-sd-to-sd-extension-cable) but the RPi4 would not boot when it's connected.
