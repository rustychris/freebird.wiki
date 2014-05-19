### What you'll need

 * soldering iron & solder,
 * solder wick
 * diagonal cutters to trim leads after soldering
 * multimeter for testing along the way,
 * and a way to ground yourself to dissipate any static electricity.  So far I've had good enough luck just   touching a pipe or the ground terminal on my bench power supply.

### Prep the Teensy 3.1
![usb power trace](http://rustychris.github.io/freebird/images/build/teensy-usb_power_trace.jpg)
![cut power trace](http://rustychris.github.io/freebird/images/build/teensy-usb_power_trace_cut.jpg)

Cut the trace between the USB and external power.  Flip the Teensy over.
Next to the Vin through-hole, there are three rectangular pads, connected by
two very small traces.  The pads to separate are the one closest to Vin and the 
middle one (i.e. the two smaller pads).  Just for sanity checks, measure the resistance
between these pads before doing anything.  Using a sharp knife, cut through the trace between the 
pad closest to Vin and the middle pad.  Check the resistance and make sure that it has gone
from 0.1&Omega; to something more like 10M&Omega; (I measure 16M&Omega;)

![Ready to solder the side header pins](http://rustychris.github.io/freebird/images/build/teensy-pins-ready_to_solder.jpg)
![Teensy pins soldered](http://rustychris.github.io/freebird/images/build/teensy-pins-soldered.jpg)

Add the header pins all the way around.  It's nice to leave the extra length of the
header pins sticking out the top, so that later on you have access to those pins.  In
other words, the teensy should be soldered onto the long side, with the short side 
on the bottom of the teensy.  

Don't solder the teensy into the freebird board, yet.  Better to start with the 
surface mount and power components, and make sure that power is working first.

### SD Card

![SD card slot](http://rustychris.github.io/freebird/images/build/sdholder-bridged_pads.jpg)

Add the SD card slot - both to get warmed up with the solder wick and surface
mount soldering, and because it will get a bit cramped once the power components
are in place (from the picture you can see I did not follow this advice).
There are some small holes such that it should just fall into place.
Some of the pins are pretty close
to each other, and if you get a solder bridge (like I did), use some solder wick to get rid
of the extra.  Make sure an SD card cleanly goes in, locks, and when you push 
it again it comes out. 

### Install power components

![Barrel jack and DC2DC](http://rustychris.github.io/freebird/images/build/barreljack_and_dc2dc.jpg)
![Barrel jack pins](http://rustychris.github.io/freebird/images/build/barreljack_back.jpg)
![Capacitor markings](http://rustychris.github.io/freebird/images/build/poly_capacitor_markings.jpg)

First, the DC barrel jack.  Then solder in the DC-DC converter.  
Add the decoupling capacitors C3, C1.  Make sure they are oriented correctly.  C3
is a 100uF electrolytic and will have a clear marking on the case.  C1 is a tantalum 
capacitor, and there should be a small '+' printed on the capacitor indicating 
the polarity.

This is a good time to 
plug in the power and make sure the 5V net is active.  Supply power through the
barrel jack with 7-28V, but don't use a cheap switching suppy.  Batteries or a lab
bench supply are the way to go.  The DC-DC converter is itself a switching
supply, and it doesn't always play nice when it's drawing power from another switching
supply.  Measure voltage
on the expansion pads, between Gnd and 5V, and between Gnd and the Squid V+ pad.

![Power components](http://rustychris.github.io/freebird/images/build/power-components.jpg)

Add the MCP1700 - this looks like a little black transistor, and is in fact a 
low-dropout 3.3V regulator.  The Teensy has an onboard 3.3V regulator, but it
has a limited current output which can be exceeded by the SD card and even
the [[IMU]].   Break out the multimeter and check that the 3.3V signal on 
the expansion pads is now "hot" when power is applied to the board.

![RTC battery and resistors](http://rustychris.github.io/freebird/images/build/power_and_passives.jpg)

Now add the RTC backup battery holder.  I somehow missed the bizarre layout of
this battery holder.  Next revision I will definitely just use a surface mount 
clip like everyone else.  For now, well, do what you can.  I just pooled a bit
of extra solder on the pads, and tried to seat the part into the solder.  May
take a little extra oomph for the soldering iron.  

Resistors: 
 1 of 1M\Omega;: brown-black-green-X
 3 of 10k\Omega;: brown-black-orange-X
 2 of 100&Omega;: brown-black-brown-X

![ESD diodes](http://rustychris.github.io/freebird/images/build/esd_diodes.jpg)

Diodes: these are really just backup static discharge protection.  They are
probably under-spec'd, and if there were a static discharge I don't have that
much faith that the diodes would survive.  So they go on the bottom side of 
the PCB so they can be replaced if necessary.  Check your packaging, but
the cathode is generally denoted by a band, and corresponds to the side of the
symbol with a bar.  On the white silkscreen of the pcb one end of each diode
marker is slightly thicker - this should coincide with the band on the diode,
except the diode is on the opposite side.

![Soldered teensy](http://rustychris.github.io/freebird/images/build/teensy-soldered_in.jpg)
![Teensy with power](http://rustychris.github.io/freebird/images/build/teensy-powers-on.jpg)

Add the Teensy: it's easiest to pin two opposite corners, making sure the
black spacers on the header pin strips are flush against the PCB, then
come back for the rest of the pins. Once it's all soldered in, plug in the
power, and pray that it starts blinking.  Teensy's come shipped with a program
that will blink the LED, at something like 1Hz.

![Piezo speaker](http://rustychris.github.io/freebird/images/build/adc_and_piezo.jpg)

Add the piezo speaker.  It doesn't matter which direction it goes - there is
no polarity for this (note - this is not true for piezo buzzers which incorporate
the tone-producing circuitry, but for the freebird the tone is generated by
the Teensy).

Next, the one we've been working up to - the real time clock.  This is 
a surface mount device (SOIC-16).  There are some tutorial videos on
sparkfun.com which go into some detail on how to solder these things.
It basically boils down to 

1. tack down opposite corners to get the part lined up.
2. Solder all the pins with abandon, not worrying about any bridges between pins.
3. Come back with a well-heated piece of solder wick to suck away any solder
   not under a pin.

![RTC with solder bridges](http://rustychris.github.io/freebird/images/build/rtc_solder_bridge2.jpg)

Sounds good in theory, right?  For me this was a pain, and probably due to 
the extra cheap soldering iron (I just ordered a better one).  It's not
pretty, but visually I don't see any issues with it.

![ADS1115 breakout with pins](http://rustychris.github.io/freebird/images/build/ads1115-pins.jpg)

Add the header pins to the ADS1115 breakout.   Depending on the exact shape
of the 0.01&mu;F capacitor, you may be able to solder that in now and have it
sit under the ADS1115.  This might be helpful since it's a bit exposed on
the corner.  I forgot to try this, though.
It's a polyester
film capacitor, so no worries about which way it goes, it's not polarized.
Either way, go ahead and get the capacitor and the ADS1115 soldered on.

![ADS1115 and capacitor](http://rustychris.github.io/freebird/images/build/adc-and-afe-capacitor.jpg)

(this is when I installed the SD slot, but I think it will be much easier 
if you do it at the beginning.)

Install the CR1632 coin cell battery.  Because it's a weird battery holder
and is not that strongly attached, be careful not to pull on it, just wedge
the contacts open with the battery itself as you slide it in.

At this point I also soldered in the connector for the squid, visible in the photo 
of the installed IMU below.

### Testing

Everything but expansion peripherals are on the board, it's ready to
test.

First, plug the power in and just turn it on.  It should blink the 
LED at 1Hz just like before.

Now fire up Arduino.  You'll need to connect USB, power on the freebird,
and tell Arduino which serial port to use (on OSX this is something like
/dev/tty.usbmodemXXXXX, where XXXXX varies from one Teensy to the next).

Load the Shell01Teensy sketch, and try to compile/flash
it.  You'll need to insert an SD card for this to work.  It should at least give
a short two-toned beep to signal that the sketch is running.

Currently the code does not autodetect which peripherals are there.  So it
will probably try to talk to the IMU, which you may not have.  This will
eventually be autodetected, but for now, you'll have to comment out
the following in freebird_config.h:

* BT2S - unless you connect a bluetooth serial adapter.
* MPU9150_ENABLE and MPU9150_MAG_ENABLE - unless you connect an MPU9150 IMU.


### Peripherals

![IMU with pins and jumpers](http://rustychris.github.io/freebird/images/build/imu-pins-and-jumpers.jpg)
![IMU installed](http://rustychris.github.io/freebird/images/build/imu-soldered_to_pcb.jpg)

The SparkFun MPU9150 IMU can be mounted vertically along the expansion 
pads.  The default I2C address conflicts with the realtime clock, though, so 
you need to switch the solder bridge.  It's marked AD0.  Use some solder
wick to take off the existing jump (with the AD0 text oriented right-side
up, the original solder bridge is between the center pad and the right-hand
pad).  Then blob some solder on between the left and center pads.
Next, take a 2-pin header, and bend the long sides 90&deg;.  Solder that
into the breakout board, with the bend as flush as possible against the
board, into the SDA/SCL pair of pads.  You want the pins coming out the
"top" of the board, and with the 90&deg; bend, the pins should lead away
from the board.  Place the breakout onto the freebird and make a pair
of wire jumpers just long enough to connect Gnd to Gnd and Vcc to 3V.
Solder the jumpers to the breakout, and arrange the leads ready to solder
them into the expansion pads.  The jumper from ground will line up with
the CIN pad, and the jumper from Vcc will line up with AD0 pad.
Remove the black spacer on the header pins,
and solder into the freebird, making the edge of the breakout flush
to the freebird board. Solder in the jumpers.  If the board isn't quite
perpendicular, you can adjust it by alternately remelting the solder
around the jumpers.  Finally, try to push the jumpers down and against
the breakout board.  This will get them a little bit away from the compass
and also out of the way for other expansion pads.  

The imu_status command will stream the readings from the IMU.  Fire it up
and rotate the board while watching the readings to make sure the IMU is
working.

![BT2S header pins](http://rustychris.github.io/freebird/images/build/bt2s-headers-soldered.jpg)

A Bluetooth to serial adapter can be installed on the second row of expansion
pads.  The one I've used is an HC-06, available for about $15.  It has
3V signals, but can take 5V power. Since I want to be able to switch it
off using an optomos which may have a bit of resistance of its own, I
chose to power it off the 5V rail.  Solder header pins into 5V, ground,
RX, TX and A8.  Leave as much of the header pin sticking up as possible -
this will give the connectors the most area to hang onto.  

For the switching circuit, I ran out of room and had to solder it "freestyle."
With any luck the next revision of the board will include this circuit, but
for the initial deployment this approach worked out.  Once soldered together
and tested, I glopped a fair bit of hot glue onto this for eletrical insulation 
and physical protection.

![BT2S and switch](http://rustychris.github.io/freebird/images/build/bt2s-switch-side.jpg)
