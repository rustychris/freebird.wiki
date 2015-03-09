The card slot accepts standard size SD and SDHC cards.  The SdFat library (used in the freebird) does not support SDXC.
All cards larger than 32GB are SDXC, and there are also small, high performance SDXC cards, none of which 
will work.

If you're only sampling conductivity, any card brand will be fine. If
you want to sample the IMU (heading/pitch/roll), the datastream is 10x bigger,
and it's worth it to buy a SanDisk brand card.
Compared to using SD cards in a computer or camera, the freebird logger has little RAM and relies on
the SD card itself to handle some buffering.  Higher quality cards will work better as they tend to
have more internal buffering and better write algorithms.
