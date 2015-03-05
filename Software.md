##Development environment

Development utilizes the Arduino programming environment, based on
* the broad user base means there are many libraries already on the internet
* programming the device is easily accessible to anyone, without needing to know how to install a 
cross-compilation environment.

However, there are some issues with the Arduino environment:
* there is some behind-the-scenes voodoo before compilation, notably the include path is inferred from 
which files are included in the primary source file (the .ino file)
* many libaries make assumptions, like using the stock Wire library instead of a platform specific version. This means multiple copies of libraries, or lots of #ifdef cruft.

##Event loops, timing
A key challenge for the freebird is running the various peripherals at reasonably fast speeds and
low latencies.  The latency for writing to the SD card is often minimal, but the whole system
must be robust against an occasionaly slow write.  The solution has been to divide the work load
into two categories - synchronous and asynchronous.  The synchronous tasks use blocking functions,
and include

 1. Reading commands from the user
 2. Writing status/info messages back to the user
 3. Writing data to the SD card

While asynchronous tasks are triggered by [RTC] pulses, and include

 1. Incrementing the integer clock
 2. Starting A/D conversions
 3. Starting IMU conversions
 4. Reading A/D conversions
 5. Reading IMU conversions

Simple testing shows that reading the A/D, reading the IMU, reading the magnetometer, and finally
triggering new conversions for each of those peripherals, all takes about 1.2ms.  There's not a lot of
extra time, but so far this has been robust at 512Hz operation, showing no signs of errors over
runs of up to 14 hours.

##User "Reference"

There are three ways to interact with the freebird:
 1. direct [[serial communication|SerialCommunication]] using a terminal application
 2. serial communication using the freebird [[graphical interface|GraphicalInterface]]
 3. Write setup to SD card, sample, pull data off SD card

The most direct way to interact with the logger is over serial, whether using the USB cable which appears as a serial port, or the bluetooth link.  Commands are all one line, and so far either single words or *key*=*value*.  Keys never have a space, but values can have a space in some cases (like setting the time).  There is a `help` command which gives a one-line summary of the available commands.

On startup, if there is a file named "STARTUP.CMD" in the root directory of the SD card it will be read and interpreted as if the commands were typed directly in the serial terminal.  The simplest config file is one line:

>  sample

which would enter directly into sampling mode, writing out to the next available data file in sequence.

To exit sampling mode, hit escape or type the '!' character.  Note that Arduino serial monitor can't send escape.

For programmatic access, all output lines during sample mode either start with '#' for text information, or '$' for hex-coded binary data.  Sending a character other than escape or '!' will trigger a short response, but it will stay in sampling mode.
 


