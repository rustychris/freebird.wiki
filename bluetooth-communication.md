Bluetooth communication is evolving, but currently handled by an HC-06 BT2S-slave module, from virtuabotix.com.  It appears to be made by JY-MCU.

The default settings for a new BT2S are 9600 baud, and the name might be linvor or HC-06.  Pincode is
1234.

The freebird configuration, handled by a separate script, initializes the default baud to 115200,
the pincode to 0000, and the name to freebird.

Getting the BT2S module into AT mode is tricky.  It
appears that there are two tricks to using AT command mode.  First is
to avoid sending any non-AT traffic beforehand.  Power up, set the
baud rate on the teensy side, and send some AT commands.  The other
trick is that there are no line endings for the commands, so they 
are terminated by time.  That means the entire command has to be sent
in less than a second, and you have to wait a second to get the
response.

The BT2S module is somewhat power hungry when not connected - oscillating between 5-25mA current draw.
Once connected (i.e. both bluetooth is connected *and* an application on the host machine has opened the serial port), the current draw is a constant 5mA or so.  When not connected, the red LED blinks,
and goes solid when it is connected.

It appears that if the bluetooth goes out of range while connected, it will internally remain in
the connected state (solid red light), and is not receptive to reconnection attempts.

For realistic usage, the Teensy needs to be able to power down the bluetooth.  The current
draw of the BT2S is too large to run off of a digital output. 

Options:

* P-channel MOSFET - with MOSFETS it might need an extra transistor or resistor on the gate to avoid high current due to gate capacitance.  Also, the average MOSFET needs more than 3.3V gate-source to fully turn on.
* SW suggested a IRLML5103, a P-channel MOSFET.  Rds(on)=1ohm at Vgs=-4.5V, Id=-300mA.  Looks like the drain-source voltage when on would be about 0.1V.  So it boils down to whether the BT2S can run on 3.2V.
* bipolar transistor - typically has a 0.3V voltage drop when fully on (2n3904 at 50mA), and 3.1V power for the bluetooth is iffy.  Could grab power from the 5V line though.



