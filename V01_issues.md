Notes while building the v0.1 boards:

* The DC-DC on the logger board partially obscures the mounting hole. *footprint updated, pcb fixed*
* The holes for the DC barrel jack are at least twice the diameter they need to be.*fixed*
* The holes for the squid connector are too snug.  Were 0.813mm with 1.38 shape. *changed try 0.95, and 
  a 1.5 shape.*
* should physically support the SD card somehow - probably just switch to putting the SD socket
  directly on the PCB.  SparkFun used 4UCON Technology 19646, but that's on digikey or mouser.  Go
  with Digikey part HR845DKR-ND (DM1AA-SF-PEJ(21)) *fixed in schematic and pcb*
* the ESD protection circuit should probably have the resistors after the diode stack, so it would
  go squid-diodes-resistors-ADC *fixed in schematic and pcb*
* put something in the front silkscreen to indicate orientation of the RTC -- *switched to just mounting
  the DS3231 directly*
* the filtering 0.01uF capacitor footprint is awkward for a ceramic.  Decide on a specific part and
  edit the footprint to match. how about a C2 footprint.  *fixed in pcb*
* SCL and SDA are switched in the schematic and PCB where they connect to the ADC board.  The part is  
  labeled correctly, the nets are labeled correctly, but just connected to the wrong pins on the part. 
  *fixed in schematic and pcb*
* 3.3V power is too weak.  Formatting the SD tends to dip the supply too much.  The solution is to cut the
  3.3V trace from the teensy, short the charging resistor R1 (100ohms), and on the expansion strips solder
  in a linear regulator and 5V-side 1uF capacitor. *fixed in schematic and pcb*

Not yet resolved, or more general concerns:
* Most resistors are missing their values on the silkscreen (except the 1M for the piezo) *actually the
  piezo resistor was mislabeled.  maybe there is an option to change how they get labeled on the PCB
  globally.*
* the diodes (Vishay EGP50D) are physically too big for the PCB layout.  Need to look into the details
  to see if a smaller diode would still get the job done.
* Things are still a bit flaky when running of the wall wart.  Better to avoid low quality switching
  supplies.  This also means there's no particular value in having the barrel connector.
* As noted before, the silk screen on the battery board is on the wrong side.
* seems like the solder pads are a bit small.
