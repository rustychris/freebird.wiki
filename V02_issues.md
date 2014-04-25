* Need a way to power down or at least go to sleep.  Currently once the batteries are connected, it's
  running the full power draw.
* a voltage divider or similar to allow reading the supply voltage would be helpful
* a right angle header with the pins for a BT2S (+5,GND,TX,RX)
* the DS3231 is not performing well.  Seems to have lost 3 seconds in 24 hours.  A short test over 20 minutes or so shows that it's lost 0.8ms, which is around 1ppm.  A longer test, about 24 hours, shows the DS3231 losing  1.25 seconds.
* pretty sure A-/A+ are swapped on the silkscreen.  Since the ADC can't handle negative voltages, this is
  more than an annoyance, though when I hooked it up backwards nothing released the magic smoke.

