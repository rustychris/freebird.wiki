The MicroSquid-C takes 0.5W at 4-32V (it has two internal DC-DC converters).

The Teensy is a constant 20mA at 5V, and with the external DC-DC converters I think that came
out to 16mA at 9V, or 0.14W.  While the SD card during writes can draw a lot more than this,
it's sufficiently short-lived that the average power is still around 0.14W.

Since CR123 (3V lithium camera batteries) are easy to find and also fit RBR loggers, they're
a good choice for powering the freebird.  A typical CR123 is rated for maybe 3.8 Wh at room temp, and 
something like 3Wh when cold but not freezing cold.

So total freebird power consumption 0.64W, running for at least 16 hours, 10.24 Wh, 3.4 batteries.  
Could get by with 4 CR123, but to be safe, I'm designing for 6.  Since the logger and the
microsquid-c are rated for a wide range of supply voltages, it could be run off of 4 cells with
shunts in the other two slots.
