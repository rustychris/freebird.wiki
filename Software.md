##Development environment

Development utilizes the Arduino programming environment, based on
* the broad user base means there are many libraries already on the internet
* programming the device is easily accessible to anyone, without needing to know how to install a 
cross-compilation environment.

However, there are some issues with the Arduino environment:
* there is some behind-the-scenes voodoo before compilation, notably the include path is inferred from 
which files are included in the primary source file (the .ino file)
* many libaries make assumptions, like using the stock Wire library instead of a platform specific version. This means multiple copies of libraries, or lots of #ifdef cruft.

##User "Reference"

The most direct way to interact with the logger is over serial, whether using the USB cable which appears as a serial port, or the bluetooth link.  Commands are all one line, and so far either single words or *key*=*value*.  Keys never have a space, but values can have a space in some cases (like setting the time).  There is a help command which has more or less up-to-date listings of the available commands.

On startup, if there is a file named "STARTUP.CMD" in the root directory of the SD card it will be read and interpreted as if the commands were typed directly in the serial terminal.  The simplest config file is one line:

>  sample

which would enter directly into sampling mode, writing out to the next available data file in sequence.

To exit sampling mode, hit escape or type the '!' character.  Note that Arduino serial monitor can't send escape.

For programmatic access, all output lines during sample mode either start with '#' for text information, or '$' for hex-coded binary data.  Sending a character other then ESC or '!' will trigger a short response, but it will stay in sampling mode.
 


