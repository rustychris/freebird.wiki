The use case for the freebird dictates at least 12 bits of effective resolution, at at least 300 Hz sample rate.  Luckily, this is very close to the built-in capabilities of the both the Arduino Due and the Teensy 3.1.   Additionally we can leverage high sample rates and mediocre resolution to get higher resolution at a lower rate by oversampling.  My understanding is that if you oversample by a factor of <math>N</math>, 
you get <math>\log_2(N)/2</math> extra bits of information.

The Due has a single 12-bit ADC which can theoretically run up to 1MSps.  Using the vanilla Arduino analogRead() function, the upper limit is more like 300kSps, and even at that the processor is
spending most of its time waiting for conversions to complete (it's likely that there is a way to
leverage from interrupt-driven code to get faster conversions and decrease CPU load). 
Some rough tests on the Due show about 3 bits of noise, so any one sample is only good to 9 bits.  But 
if I sample at 100kHz, lowpass, and decimate at 1kHz, then I'm oversampling by a factor of 100.  That means
over 3 bits of information, and we're back to a real 12 bit signal.  But the Due is a power hog.

The Teensy has two ADCs, which can return 16 bit values but nominally only 13 bits of useful info.  They are nearly as fast as the Due, and depending on the specific mode can sample somewhere in the range of 500-800 kSps.  The actual resolution that they support is a little hard to pin down, as there are a bunch of modes and the specific tradeoffs are not clear to me.  One nice feature on the Teensy, though, is hardware oversampling.  In fact it's easily accessible in Teensyduino, by analogReadAveraging(num).  The maximum factor is 32.  A very rough test here showed that, sampling what should be a reasonably constant signal but probably isn't (the 3.3V bus), the standard deviation over 254 samples went from 12 counts to 4 counts.  This is with the readResolution at 16 bits.  It may not be the most kosher way of looking at the numbers, but to my mind, this roughly means that it went from 12.4 bits to 14 bits.  So we'd have expected a 2.5 bit improvement, but only got 1.6 bits.  Further investigation, though, shows that the noise is far from
a Gaussian distribution.  Looking at samples at 500Hz, there was a significant spike in the reading every
second or so, and a recurring pattern of noise, maybe every 1.1s and lasting for 50ms.  These weird
noise sources make the onboard ADC questionable for the freebird, especially given the need to
preserve spectra in the signal.

###The ADS1115

Most high performance ADC chips are surface mount, but luckily one of these, ADS1115, is available
on a breakout board from Adafruit.  It's a 16-bit, 860SPS, I2C ADC.  A quick test of the ADS1115
reading a 2.5V precision shunt reference confirms that it is spot on.  Another nice feature is
that it has an internal precision reference.

The downside of the external ADC is the communication, which begins to be significant on I2C.  So
far, leveraging a teensy-3 specific I2C library, and adding the ability to chain asynchronous
calls, the I2C latency can be hidden from the calling code.  Initial tests reading from the
ADC simultaneously with the logging to the SD card show no issues at all.  It ran for 30 minutes
logging at 500Hz, didn't appear to drop any samples.  The spectrum (of course it's a DC signal...)
shows the DC peak at 120dB and everything else around -1.5dB/Hz.  There are minor blips in the noise 
floor at 100Hz and 200Hz, but very small (-1.1dB and -0.5dB).  In non-spectral terms, the range of
codes was 5 over the 30 minute period, so even taking the peak-peak variation it's plenty good.

A slightly minor issue is that we also need the I2C bus for communicating with the [[RTC]].


