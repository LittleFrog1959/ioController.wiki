Here's a really rough parts list.  I've done my best to remember what I used but lord knows, there's gonna be a load of errors in this...

|Qty|Description|Supplier|P/N|Notes|
|---|-----------|--------|---|-----|
|   |General||||
|1  |Matt Red hook up wire|RS|872-5280||
|1  |Matt Black hook up wire|RS|872-5274||
|-  |Single boot lace ferrules|RS||||
|-  |Double boot lace ferrules|RS||||
||Enclosure||||
|   |    ||||
|1  |4U 19" rack mounting enclosure|RS| |1|
|1  |Base Plate.  3mm Aluminium 500mm * 500mm Cut to size on Allan's bandsaw|eBay|  |2|
||Front Panel||||
|1  |Touch Screen |Pi Hut |MMP-1442 |   |
|4  |2.5mm screws with pairs of nuts |||3 |
|1  |Flexiable HDMI cable|Pi Hut |ADA3561 | |
|1  |Micro HDMI connector|Pi Hut|ADA3557 | |
|1  |Full size HDMI connector|Pi Hut|ADA3549 ||
|1  |USB A-Type to micro USB cable||||
||Internals - PSU and distribution||||
|   |Fuse Terminal |RS|823-9540||  
||Internals - RPi, PIO Boards and directly connected cables||||
||Internals - AB Electronics Input Boards (4 off)||||
||Internals - AB Electronics Output Boards (4 off)||||
||Back Panel||||

1. The enclosure is just about good enough.  The assembly drawings give you a clue but are really poor.  You've got to get all the bits out and figure it out before doing anything.  Not sure why you get an extra back panel.
1. I bought 500mm square sheet and cut it down with a band saw; worked OK for me.  Finished dimensions about 390mm * 360mm.
1. There are no instructions supplied with the Touch Panel so I just bodged together a mounting using some screws and a pair of nuts on each.  It looks terrible but it works OK.  Be careful that the screw locations on each side of the unit are not the same...  Take a look and you'll see what I mean :)

All of the I/O wiring is made up from stripped back multi-core cable.  The core-order is as per the data sheet you can get from RS on the cable.  Although the inputs are wired to a male connected, and the outputs to a female connector, both use the same pinning (e.g. Pin 1 is always red).  There is a table [here](https://github.com/LittleFrog1959/ioController/blob/master/photos/cableCores.png) that shows what colour goes to what pin.  Also both inputs and outputs are volt-free so really I should have used males for both.