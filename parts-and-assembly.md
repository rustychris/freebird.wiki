### Prep your work area

You'll need

 * soldering iron & solder,
 * multimeter for testing along the way,
 * and a way to ground yourself to dissipate.

any static electricity.  So far I've had good enough luck just touching a pipe
or the ground terminal on my bench power supply.

### Prep the Teensy 3.1

Required: cut the trace between the USB and external power.  Flip the Teensy over.
Next to the Vin through-hole, there are three rectangular pads, connected by
two very small traces.  The pads to separate are the one closest to Vin and the 
middle one (i.e. the two smaller pads).  Just for sanity checks, measure the resistance
between these pads before doing anything.  Using a sharp knife, cut through the trace between the 
pad closest to Vin and the middle pad.  Check the resistance and make sure that it has gone
from 0.1&Omega; to something more like 10M&Omega; (I measure 16M&Omega;)

Optional: solder in a serial number.  If you'd like to be able to distinguish boards
from software, you can solder in a serial number using the digital inputs on the bottom
of the board, pins 24-28.  Pin 24 is the LSB (least significant bit).  So to mark a board
as serial number 3, you'd connect pins 24,25 to 3.3V, and 26,27,28 to ground.  *Actually, 
this is probably not worth the effort.  There appears to be a unique-ID register in the
Teensy CPU.*

Add the header pins all the way around.  It's nice to leave the extra header pin sticking
out the top, so that later on you have access to those pins.

Don't solder into the freebird board, yet.  Better to start with the power components
and make sure that power is working first.

### Power on the board




