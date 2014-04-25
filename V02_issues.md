* Need a way to power down or at least go to sleep.  Currently once the batteries are connected, it's
  running the full power draw.
* a voltage divider or similar to allow reading the supply voltage would be helpful
* a right angle header with the pins for a BT2S (+5,GND,TX,RX)
* the DS3231 is not performing well.  Seems to have lost 3 seconds in 24 hours.  A short test over 20 minutes or so shows that it's lost 0.8ms, which is around 1ppm.  It's possible that with all the handling, the coin cell has been shorted, or that when the clock was sync'd yesterday, the laptop was not sync'd.  But as of now, the laptop is sync'd to time.gov, and the freebird is sync'd to the laptop, with a lag of 7ms.
* pretty sure A-/A+ are swapped on the silkscreen.  Since the ADC can't handle negative voltages, this is
  more than an annoyance, though when I hooked it up backwards nothing released the magic smoke.

