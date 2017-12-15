Device
------

The famous DistoX designed for cave surveying. Combines Leica device and extension board to provide distance, clino, azimuth and Bluetooth communication. Should work with both DistoX v1 and v2. No calibration is available.

http://paperless.bheeb.ch/


Protocol
-------
Binary serial protocol documented [here](https://github.com/lz1asl/CaveSurvey/blob/master/doc/devices/DistoX/DistoXAdvancedInformation.pdf) and [here](https://github.com/lz1asl/CaveSurvey/blob/master/doc/devices/DistoX/InsideDistoX2.pdf).

Credits to [SexyTopo](https://github.com/richsmith/sexytopo) for the implementation used in CaveSurvey.

Usage
-----
 - Select all measurements to come from Bluetooth
 - First select what are you measuring (the leg/up/right.../vector etc) then operate the device 
 - Each measurement is read and deleted from the device