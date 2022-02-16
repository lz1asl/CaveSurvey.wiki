Device
------

Custom board developed by Kris Fausnight :
 - High precision: Inclination<0.1 deg, Azimuth<0.2 deg, Distance<3mm
 - Waterproof, shock-proof
 - Integrated calibration algorithm, procedure takes <10 minutes
 - Loop closure test
 - Bluetooth, SD storage, USB charging
 - Redundant sensors allow error checking. Detects magnetic gradients caused by glasses, watches, rings etc. and alerts user. Will catch sensor malfunctions and drift.

[OpenSource](https://github.com/kfausnight/BRIC4_v1)

[User Manual](https://github.com/lz1asl/CaveSurvey/raw/master/doc/devices/BRIC4/BRIC4_user_manual_revA.pdf)

[Web](https://www.bricsurvey.com/)


[Buy](https://www.caveexploration.org/gear/bric4)



Top:
![top](https://github.com/lz1asl/CaveSurvey/raw/master/doc/devices/BRIC4/img/top.jpg)

Back:
![back](https://github.com/lz1asl/CaveSurvey/raw/master/doc/devices/BRIC4/img/back.jpg)

Laser:
![laser](https://github.com/lz1asl/CaveSurvey/raw/master/doc/devices/BRIC4/img/laser.jpg)

List of readings:
![readings](https://github.com/lz1asl/CaveSurvey/raw/master/doc/devices/BRIC4/img/readings.jpg)

Main menu:
![menu](https://github.com/lz1asl/CaveSurvey/raw/master/doc/devices/BRIC4/img/menu.jpg)

Calibraiton menu:
![calibraiton](https://github.com/lz1asl/CaveSurvey/raw/master/doc/devices/BRIC4/img/calibraiton.jpg)



Protocol
--------

BLE [specification](https://github.com/lz1asl/CaveSurvey/blob/master/doc/devices/BRIC4/BRIC4%20Bluetooth%20Protocol%20revD.pdf).


Usage
-----

 - Configure distance, azimuth and inclination over Bluetooth
 - Select distance aware cell to turn the laser on (ready for measurement)
 - Press the BRIC button to measure and send to CaveSurvey in the current cell
 - Vectors reading mode 'Save on receive'(trigger manually) or 'Scan'(auto start/stop for the 'Add vectors' screen) saves each measurement as a vector from the current station
