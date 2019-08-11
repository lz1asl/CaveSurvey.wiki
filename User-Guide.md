User Guide
==========

* [About](#about)
* [Preparation](#preparation)
* Data Collection
 * [Legs](#legs)
 * [Stations](#stations)
* [Map](#map)
* [Data and Export](#data-and-export)
* [Get in Touch and Resolving Problems](#get-in-touch-and-resolving-problems)
 

About
=====

CaveSurvey helps you collect surveying data underground with your Android 2.1+ device. If you are lazy a demo video is available [here](https://vimeo.com/115570548) and a presentations [here](https://prezi.com/4p4hlp_gylrm/cavesurvey/) and [here](https://github.com/lz1asl/CaveSurvey/blob/master/doc/CaveSurveyPoster.png). If you are not - let's start.


Preparation
===========

CaveSurvey uses the classic survey approach with consecutive legs and measurement stations. All you need to do is to perform the measurements and fill them in. Depending of the measurement devices you have you can either:
 * Enter data manually with the keyboard
 * Leverage the build-in sensors
 * Leverage Bluetooth enabled [devices](https://github.com/lz1asl/CaveSurvey/wiki/Measurement-Devices)

For manual data entry there is nothing to prepare or configure. Take your tape and geological compass and just record the measurements with the keyboard instead on paper. All the data will be in sync, ready to preview and export.

![Manual data entry](https://raw.github.com/lz1asl/CaveSurvey/master/doc/screens/ManualDataInput.png)

Android sensors greatly vary from device to device but can be used to read azimuth and inclination with some precaution (especially orientation). With CaveSurvey one can select the orientation sensor, independent or simultaneous reading and targeting time. When the targeting time is over the current or averaged sensor value can be used. [Averaging](https://github.com/lz1asl/CaveSurvey/wiki/Measurements-averaging) is based on a configurable number of readings within the 'same' direction.

Note that the sensor settings are global for the application:

![Sensors](https://raw.github.com/lz1asl/CaveSurvey/master/doc/screens/BuildInSensors.png)

Furthermore you can play with the sensors on your device and decide which of them works for you.
![Sensors test](https://raw.github.com/lz1asl/CaveSurvey/master/doc/screens/BuildInSensorsTest.jpg)

Once configured you can use them to read data simultaneously:

![Read Azimuth](https://raw.github.com/lz1asl/CaveSurvey/master/doc/screens/BuildInCompassClino.png)

or independent:

![Read Azimuth](https://raw.github.com/lz1asl/CaveSurvey/master/doc/screens/BuildInCompass.png) +
![Read Clino](https://raw.github.com/lz1asl/CaveSurvey/master/doc/screens/BuildInClino.png)

Measurements can be read from supported (check our [list](https://github.com/lz1asl/CaveSurvey/wiki/Measurement-Devices)) devices, configured to work in meters and degrees and paired. Classic Bluetooth devices require a Bluetooth SPP profile (but will work with older devices) while Bluetooth LE devices require Android 4.3 or higher. You will see them in the list of all available compatible devices found and a small system tray icon will notify you about the connection state. Note that some devices can measure only distance and others (like the DistoX, LTI and Trimble) all three vector components needed.

![Pair](https://raw.github.com/lz1asl/CaveSurvey/master/doc/screens/BTDevicePair.jpg) |
![Device Input](https://raw.github.com/lz1asl/CaveSurvey/master/doc/screens/BTDeviceInput.jpg)

Now you are ready to create a survey project. Note you can change the input devices later but changing the units is not yet supported. Please use simple names to avoid later problems. Survey can also be created from existing Excel file (see below).

![New Project](https://raw.github.com/lz1asl/CaveSurvey/master/doc/screens/NewSurvey.png) |
![Update Input Devices](https://raw.github.com/lz1asl/CaveSurvey/master/doc/screens/Stats_UpdateInputSource.png)


Legs
====

Once withing a survey project let's start adding data.

![Add](https://raw.github.com/lz1asl/CaveSurvey/master/doc/screens/Add.png)

Note each action is performed for the current leg, so there is an option to change it. Each leg can be followed by another leg (A0->A1->A2), we can start another gallery (A, B, C ...) or we can split it adding intermediate stations.

![Add Middle](https://raw.github.com/lz1asl/CaveSurvey/master/doc/screens/AddMiddlePoint.png)

The legs are visualized in a table, last column presenting a hint about the extra attributes (e.g. photos, drawings, notes, vectors, gps locations ...).

![Table](https://raw.github.com/lz1asl/CaveSurvey/master/doc/screens/Table.png)


Stations
========

The required station attributes are length and azimuth. First select a field and then if configured and present you can use :
 * your Bluetooth device for all "distance" fields
 * either Bluetooth device or build-in sensor for all "angle" fields

If there is a value already present in the field press twice. The result will be populated in the selected field(s).

For the build-in sensors point to the target and hold still for 3 seconds, keep in mind the precision displayed.

There is much more that can be added:

![Point](https://raw.github.com/lz1asl/CaveSurvey/master/doc/screens/Point.png) |
![PointActions](https://raw.github.com/lz1asl/CaveSurvey/master/doc/screens/PointActions.png)

Beside the usual up/down/left/right you can also :
 * Add a free text note
 * Take photos, each photo is associated with the current station
 * Add simple sketch, also associated with the station
 * Add GPS location at any entrance station, stored in WGS84 decimal degrees with altitude and accuracy reported
 * Add measurements in any direction (vectors)
 * Reverse a leg in case you measure back and forth from a station
 * Delete the last leg of a gallery

![Drawing](https://raw.github.com/lz1asl/CaveSurvey/master/doc/screens/Drawing.png) |
![Vector](https://raw.github.com/lz1asl/CaveSurvey/master/doc/screens/AddVector.png) |
![Reverse](https://raw.github.com/lz1asl/CaveSurvey/master/doc/screens/LegReverse.png)

Once you are ready adding or editing a station you have to save it for the changes to take place.

Map
===

We have created simple 2D map to let you do on-site error checking.

![Map Plan](https://raw.github.com/lz1asl/CaveSurvey/master/doc/screens/MapPlan.png) |
![Map Section](https://raw.github.com/lz1asl/CaveSurvey/master/doc/screens/MapSection.png)

It is not perfect but we have tried to :
 - visualize the legs, stations, side measurements, vectors
 - use the same gallery colors and station names as in the table
 - allow plan/section switch
 - allow zoom and translation
 - keep the grid in sync with the map scale

We keep the grid and the scale if you decide to add some annotations over the map:

![Annotate Map](https://raw.github.com/lz1asl/CaveSurvey/master/doc/screens/DrawingOnTheMap.png)


Data And Export
===============

There are some statistics on the Data page:

![Stats](https://raw.github.com/lz1asl/CaveSurvey/master/doc/screens/DataStats.png)

From there you can either [export](https://github.com/lz1asl/CaveSurvey/wiki/Data-Export) directly in Microsoft Excel or use the embedded [OpensTopo](http://www.openspeleo.org/openspeleo/openstopo.html) for Therion, AutoCad, Google Earth and other formats.

![Excel](https://raw.github.com/lz1asl/CaveSurvey/master/doc/screens/ExcelExport.png) |
![OpensTopo](https://raw.github.com/lz1asl/CaveSurvey/master/doc/screens/OpensTopo.png)

All exported files are located under your project's folder and there is also a handy shortcut to browse them if you have compatible files manager installed. 

The project files will be located on the SD card if you have one. There is bigger probability that your SD card might survive if you drop your device. To further minimize the risk of losing a lot of data enable the automated backups from the Settings screen. It will export your active project to the SD card every five minutes if there are changes.


Get in Touch and Resolving Problems
===================================

We will be happy to get feedback and new ideas. Use our email cave.survey.project@gmail.com and project site https://github.com/lz1asl/CaveSurvey to contact us.

Furthermore if you experience any error please report it:
 * Go under Settings and switch the error reporting mode on
 * Repeat the action that failed
 * Go back to Settings and switch off the error reporting mode
 * Shortly describe what's wrong in the dialog
 * Logs from the error will be sent to us for analysis


Good luck surveying!