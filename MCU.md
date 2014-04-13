I've gone through several iterations on choice of microprocessor, settling on the Teensy 3.1.  

### Arduino Uno

It might be possible to get the Uno to work, but it's a stretch because of
* very limited RAM means buffers have to be small
* 10-bit ADC is not particularly fast, and averaging is unlikely to help get more bits.
* 16MHz clock puts an upper limit on bit-banged approaches to SPI and I2C.
* baseline power consumption is a bit high (around 40mA), and if sleep modes result in
any significant delays there's not a lot of spare compute power to catch up.

### Arduino Due

Arduino Due has plenty of processing power (82MHz ARM cortex m3?) and RAM (96kB?), plus
the onboard ADC is 12-bit and very fast (potentially 1Msps).
The thinking was that even with noisy 12-bit ADC inputs, it could oversample enough to 
get a 12-bit precise sample.  The chip also has many more peripherals built-in for future
expansion.

The downside of the Due is the power performance.  Easily hits 100mA at 5V.  Sleep 
modes and slowing down the clock helped significantly, but then the opportunities to
oversample are limited.  Even with the processor shutdown, the extra stuff on board
takes about 13mA, so there's no option to do something like "sleep until 8:00am then 
start sampling).  A secondary issue is size - the Due is the same width as an Uno and
a bit longer.  It still needs an SD card slot and an RTC.

### Teensy 3.1

The teensy is also an ARM-based chip, but compared to the Due it's a little less
powerful.  The major advantages of the Teensy are 
* small
* low power - basic mode without any attempts to save power is 20mA or so, and people
report sleeping at well below 1mA.
* many peripherals made available - hardware SPI, I2C, serial ports are all lead out to headers.
* cheap - $20

An extra enticement of the Teensy was that its ADC is 16-bit and reasonably fast,
though they are careful to point out ENOB of more like 12 bits.  After a lot of 
headaches, I found that even when the ADC results are averaged enough to get an
effective 12 bits of precision, the noise is not Gaussian and there can still be
occasional outliers much worse than 12-bits precision.  This is exactly the sort 
of noise that could destroy spectral analysis of the data.  After a number of 
approaches for reducing the noise failed (various arrangements of capacitors,
buffering op-amps, differential inputs), I can only conclude that the onboard ADC
is not going to be useful.

Still, the Teensy seems like the best option, assuming that an external ADC can
be utilized.  Details on that in the [[ADC]] section. 

A software-readable serial number is created by connecting digital pins
on the underside of the Teensy to GND or 3V.  This might need some
extra research, though it seems fairly safe to short them to ground,
since the Teensy should power up with those pins as digital inputs.
The bits are digital pins 24-28, with pin 24 being the LSB of the serial.
The first board is serial 0.

