##Development environment

Development utilizes the Arduino programming environment, based on
* the broad user base means there are many libraries already on the internet
* programming the device is easily accessible to anyone, without needing to know how to install a 
cross-compilation environment.

However, there are some issues with the Arduino environment:
* there is some behind-the-scenes voodoo before compilation, notably the include path is inferred from 
which files are included in the primary source file (the .ino file)
* many libaries make assumptions, like using the stock Wire library instead of a platform specific version. This means multiple copies of libraries, or lots of #ifdef cruft.

##Architecture

Not a lot of complexity here, but the idea is to follow, roughly, the model of an RDI ADCP.   That is to say, when connected over serial, there is an interactive prompt, configuration parameters can be altered, storage can be formatted, and sampling can be initiated.

One vital but missing feature is the command file, where a file, say "startup.cmd" on the SD card would be read when the freebird starts up.  Commands in here are identical to commands typed at the prompt.  The
simplest file could be

>  sample

which would enter directly into sampling mode, writing out to the next available data file in sequence.

 


