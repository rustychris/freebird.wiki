The card slot accepts standard size SD cards.  The SdFat library is supposed to support SD and SDHC cards, 
which should include any card up to 16GB, and most 32GB cards.  Cards larger than that are SDXC, and probably won't work.

Compared to using SD cards in a computer or camera, the freebird logger has little RAM and relies on
the SD card itself to handle some buffering.  This means that higher quality cards will work better,
allowing higher sample rates.  If you're only sampling conductivity, this is probably a non-issue.  If
you want to sample the IMU (heading/pitch/roll), then it's worth it to buy a SanDisk brand card.

