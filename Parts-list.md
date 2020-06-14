Here's a really rough parts list.  I've done my best to remember what I used but lord knows, there's gonna be a load of errors in this...

|Qty|Description|Supplier|P/N|Notes|
|---|-----------|--------|---|-----|
-|||||-
<td colspan=5>Enclosure
|1  |4U 19" rack mounting enclosure|RS|1 |
|1  |Base Plate.  3mm Aluminium 500mm * 500mm Cut to size on Allan's bandsaw|eBay|  |2|
<td colspan=5>Front Panel 
|1  |Touch Screen|Pi Hut|   |   |

1. The enclosure is just about good enough.  The assembly drawings give you a clue but are really poor.  You've got to get all the bits out and figure it out before doing anything.  Not sure why you get an extra back panel.
1. I bought 500mm square sheet and cut it down with a band saw; worked OK for me.  Finished dimensions about 390mm * 360mm.

All of the I/O wiring is made up from stripped back multi-core cable.  The core-order is as per the data sheet you can get from RS on the cable.  Although the inputs are wired to a male connected, and the outputs to a female connector, both use the same pinning (e.g. Pin 1 is always red).  There is a table [here](https://github.com/LittleFrog1959/ioController/blob/master/photos/cableCores.png) that shows what colour goes to what pin.  Also both inputs and outputs are volt-free so really I should have used males for both.