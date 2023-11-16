Device
------

A board, created by Siwei Tian, targeted to replace the [DistoX v2](https://github.com/lz1asl/CaveSurvey/wiki/DistoX/) after it was out of stock. Board redesigned and components replaced. Fits Leica X310 as donor device as described in the [Assembly guide](https://github.com/lz1asl/CaveSurvey/blob/master/doc/devices/DistoXBLE/DistoXBLE-assembly-guide.pdf).

Added after v2.6.

Only handling of expected data messages is implemented, no calibration is available.


Protocol
-------

Almost the same [protocol](https://github.com/lz1asl/CaveSurvey/blob/master/doc/devices/DistoXBLE/Disto%20xble%20comm%20protocol.pdf) as DistoX, where Bluetooth low energy is used as carier. The device name starts with `DistoXBLE-`. Optimizations are performed in order to use less packages for data transmission.


Usage
-----

Same as [DistoX v1/v2](https://github.com/lz1asl/CaveSurvey/wiki/DistoX#usage).

When active cell is selected in CaveSurvey, the laser of DistoXBLE is turned on.