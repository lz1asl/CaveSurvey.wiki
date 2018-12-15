Device
------

Laser distance meter with up to 30 meters range.

https://www.stanleytools.com/products/hand-tools/measuring-layout/laser-tape-measure/tlm99s-bluetoothenabled-laser-distance-measurer/stht77343

Protocol
--------

Distance is transmitted over Bluetooth LE. The message (10010002LLHHXX) contains header, little endian hex value (in mm) as ascii and probably checksum. The device doesn't seem to support characteristic indication or notification, so active pulling is implemented. As a result I will recomend extra batteries to be carried.

Usage
-----
 - Warning, pairing fails on some devices (tested to work on Lenovo on the second attempt, not working on Samsung)
 - The device uses meters by default.
 - Configure distance over bluetooth
 - New distance readings will appear in the active distance aware cells.