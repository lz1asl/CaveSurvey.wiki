Device
------

Custom board developed by Kris Fausnight featuring redundant azimuth and inclination sensors, easy calibration, continuous measurements and more, packed in a tough case. 
8GB internal memory for millions of measurements that can be accessed as USB device.

![top](https://github.com/lz1asl/CaveSurvey/raw/master/doc/devices/BRIC4/img/top.jpg)
![back](https://github.com/lz1asl/CaveSurvey/raw/master/doc/devices/BRIC4/img/back.jpg)
![laser](https://github.com/lz1asl/CaveSurvey/raw/master/doc/devices/BRIC4/img/laser.jpg)
![readings](https://github.com/lz1asl/CaveSurvey/raw/master/doc/devices/BRIC4/img/readings.jpg)
![menu](https://github.com/lz1asl/CaveSurvey/raw/master/doc/devices/BRIC4/img/menu.jpg)
![calibraiton](https://github.com/lz1asl/CaveSurvey/raw/master/doc/devices/BRIC4/img/calibraiton.jpg)

[OpenSource](https://github.com/kfausnight/BRIC4_v1)

TODO: more device details.





Protocol
--------

BLE [specification](https://github.com/lz1asl/CaveSurvey/blob/master/doc/devices/BRIC4/BRIC4%20Bluetooth%20Protocol%20revD.pdf).


Usage
-----

 - Configure distance, azimuth and inclination over Bluetooth
 - Select distance aware cell to turn the laser on (ready for measurement)
 - Press the BRIC button to measure and send to CaveSurvey in the current cell
 - Vectors reading mode 'Save on receive'(trigger manually) or 'Scan'(auto start/stop for the 'Add vectors' screen) saves each measurement as a vector from the current station
