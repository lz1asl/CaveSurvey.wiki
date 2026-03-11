User Guide
==========

* [About](#about)
* [Preparation](#preparation)
* [Installation](#installation)
* Data Collection
  * [Legs](#legs)
  * [Stations](#stations)
* [Map](#map)
* [Data and Export](#data-and-export)
* [Language](#language)
* [Get in Touch and Resolving Problems](#get-in-touch-and-resolving-problems)
 

About
=====

CaveSurvey helps you collect surveying data underground with your Android device. A demo video is available [here](https://vimeo.com/115570548) and presentations [here](https://prezi.com/4p4hlp_gylrm/cavesurvey/) and [here](https://github.com/lz1asl/CaveSurvey/blob/master/doc/CaveSurveyPoster.png).


Installation
============

The easiest way to get CaveSurvey will be from the project [Releases](https://github.com/lz1asl/CaveSurvey/releases) ~~[Google Play](https://play.google.com/store/apps/details?id=com.astoev.cave.survey)~~ or app like Obtainium that tracks the current repo. [Older builds](https://github.com/lz1asl/CaveSurvey/actions?query=is%3Asuccess%2C+branch%3Amaster) and [Releases history](https://github.com/lz1asl/CaveSurvey/wiki/Releases) are available at the project page.

If you have Android 2.1-4.0 device, please use .apk from one of the older releases like [1.43](https://github.com/lz1asl/CaveSurvey/releases/tag/Release_v1.43).

Note that since v2.0 [Android 11 scoped storage](https://developer.android.com/about/versions/11/privacy/storage) requires the user to manually select writable folder for CaveSurvey. If you are updating, you can select the existing CaveSurvey folder or move you data files to the new home.

Preparation
===========

CaveSurvey uses the classic survey approach with consecutive legs and measurement stations. All you need to do is to perform the measurements and fill them in. Depending on the measurement devices you can either:
 * Enter data manually with the keyboard
 * Leverage the build-in sensors
 * Leverage Bluetooth enabled [devices](https://github.com/lz1asl/CaveSurvey/wiki/Measurement-Devices)

For manual data entry there is nothing to prepare or configure. Take your tape and geological compass and just record the measurements with the keyboard (no need to use paper). All the data will be in sync, ready to preview and export.

![Manual data entry](https://raw.github.com/lz1asl/CaveSurvey/master/doc/screens/ManualDataInput.png)

Android sensors greatly vary from device to device but can be used to read azimuth and inclination. Please keep in mind possible low precision especially regarding orientation. You can select the orientation sensor, independent or simultaneous reading and targeting time. When the targeting time is over, the current or the averaged sensor value will be automatically populated. Averaging is based on a configurable number of readings within the 'same' direction and it is explained [here](https://github.com/lz1asl/CaveSurvey/wiki/Measurements-averaging).

Note that the sensor settings are global for the application:

![Sensors](https://raw.github.com/lz1asl/CaveSurvey/master/doc/screens/BuildInSensors.png)

Furthermore you can play with the sensors on your device and decide which of them works for you.
![Sensors test](https://raw.github.com/lz1asl/CaveSurvey/master/doc/screens/BuildInSensorsTest.jpg)

Once configured you can use them to read data simultaneously:

![Read Azimuth](https://raw.github.com/lz1asl/CaveSurvey/master/doc/screens/BuildInCompassClino.png)

or independently:

![Read Azimuth](https://raw.github.com/lz1asl/CaveSurvey/master/doc/screens/BuildInCompass.png) +
![Read Clino](https://raw.github.com/lz1asl/CaveSurvey/master/doc/screens/BuildInClino.png)

Measurements can be read from supported [devices](https://github.com/lz1asl/CaveSurvey/wiki/Measurement-Devices), configured to work in meters and degrees, and paired. Classic Bluetooth devices require a Bluetooth SPP profile (but will work with older devices) while Bluetooth LE devices require Android 4.3 or higher. You will see them in the list of all available compatible devices and a small system tray icon will notify you about the connection state. Note that some devices can measure only distance while others (like the DistoX, BRIC, LTI and Trimble) all three vector components needed.
You can manually enable Notifications permission if your device does not ask you about it. You will be notified on device connection state change.

![Pair](https://raw.github.com/lz1asl/CaveSurvey/master/doc/screens/BTDevicePair.png) |
![Device Input](https://raw.github.com/lz1asl/CaveSurvey/master/doc/screens/BTDeviceInput.jpg)

From the Measurements configuration screen an offset for Bluetoot received distances can be configured. It is intended to compensate the few extra centimeters caused by device protection case or distantioner. A warning is displayed upon connection with a Bluetooth device if an offset is configured.

Now you are ready to create a survey project. Note you can change the input devices later but changing the units is not yet supported.
Note about using [feets](https://github.com/lz1asl/CaveSurvey/issues/157).

Please use simple survey names to avoid later problems. Survey can also be imported from an existing Excel file (see below).

![New Project](https://raw.github.com/lz1asl/CaveSurvey/master/doc/screens/NewSurvey.png) |
![Update Input Devices](https://raw.github.com/lz1asl/CaveSurvey/master/doc/screens/Stats_UpdateInputSource.png)


Legs
====

Once a survey project is created, try adding data.

![Add](https://raw.github.com/lz1asl/CaveSurvey/master/doc/screens/Add.png)

Note each action is performed for the current leg, so there is an option to change it. Each leg can be followed by another one (A0->A1->A2), you can start another gallery (A, B, C ...) or you can split it adding intermediate stations.

![Add Middle](https://raw.github.com/lz1asl/CaveSurvey/master/doc/screens/AddMiddlePoint.png)

The legs are visualized in a table, the last column of which shows extra attributes of the leg (e.g. photos, drawings, notes, vectors, gps locations ...).

![Table](https://raw.github.com/lz1asl/CaveSurvey/master/doc/screens/Table.png)


Stations
========

The minimum station attributes are length and azimuth (for horizontal galleries). First, select a field and then, if present and configured, instead of manual typing you can use:
 * your Bluetooth device for all distance related fields
 * either Bluetooth device or build-in sensor for all angle related fields

If there is a value already present in the field, press twice to update it. Perform the measurement and the result will be populated in the selected field(s).

To use the build-in sensors point to the target and hold still for 3 seconds, keeping in mind the precision displayed.

There is much more that can be added:

![Point](https://raw.github.com/lz1asl/CaveSurvey/master/doc/screens/Point.png) |
![PointActions](https://raw.github.com/lz1asl/CaveSurvey/master/doc/screens/PointActions.png)

Beside the usual up/down/left/right distances for each station you can also:
 * Add a free text note
 * Take photos
 * Add simple sketches

  ![Drawing](https://raw.github.com/lz1asl/CaveSurvey/master/doc/screens/Drawing.png)

 * Add GPS location at any entrance station, stored WGS84 Lat/Lon decimal degrees with altitude and current accuracy
 * Add measurements in any direction (vectors). For easier collection of multiple vectors since v1.51 there are 3 modes:
   * Single
   * Save on receive (same as "Save + New" button when last component is received; can be used to load multiple shots for the station from DistoX)
   * Scan (turns the Bluetooth device into scanning mode if available(BRIC4))

  ![Vector](https://raw.github.com/lz1asl/CaveSurvey/master/doc/screens/AddVector.png)

 * Reverse a leg in case you measure back and forth from a station

  ![Reverse](https://raw.github.com/lz1asl/CaveSurvey/master/doc/screens/LegReverse.png)

 * Delete the last leg of a gallery


Once you are ready adding or editing a station you have to save it for the changes to take place.

Map
===

We have created simple 2D map in plan and section to let you do on-site error checking.

![Map Plan](https://raw.github.com/lz1asl/CaveSurvey/master/doc/screens/MapPlan.png) |
![Map Section](https://raw.github.com/lz1asl/CaveSurvey/master/doc/screens/MapSection.png)

It is simple but we have tried to:
 - visualize the legs, stations, side measurements and vectors
 - use the same gallery colors and station names as in the table
 - allow plan/section switch
 - allow zoom and translation
 - keep the grid in sync with the map scale

We keep the grid and the scale if you decide to add some annotations over the map:

![Annotate Map](https://raw.github.com/lz1asl/CaveSurvey/master/doc/screens/DrawingOnTheMap.png)


Data And Export
===============

Data processing starts with some statistics on the Data page:

![Stats](https://raw.github.com/lz1asl/CaveSurvey/master/doc/screens/DataStats.png)

From there you can [export](https://github.com/lz1asl/CaveSurvey/wiki/Data-Export):
 * to Microsoft Excel
 * with the embedded [OpensTopo](http://www.openspeleo.org/openspeleo/openstopo.html) to Therion, AutoCad, Google Earth and other formats. Note there are currently some unresolved [issues](https://github.com/lz1asl/CaveSurvey/issues?q=+label%3Aopenstopo+)
 * to [Visual Topo](http://vtopo.free.fr/) and later on a Desktop visualize, process and further export to AutoDesk, PCX5, GPX, KML, SHP and SVG.
 * ~~directly preview collected data in [CaveAR](https://play.google.com/store/apps/details?id=com.pawczak.cavear) in 3D~~

![Excel](https://raw.github.com/lz1asl/CaveSurvey/master/doc/screens/ExcelExport.png) |
![OpensTopo](https://raw.github.com/lz1asl/CaveSurvey/master/doc/screens/OpensTopo.png)

All exported files are located under your project's folder and there is also a handy shortcut to browse them if you have compatible files manager installed. 

Survey project files can be directly uploaded to [Grottocenter](https://grottocenter.org/) as one big archive. The user credentials and the cave identifier should be provided for that:
![Grottocenter](https://raw.github.com/lz1asl/CaveSurvey/master/doc/screens/GrottoCenter.png) |


The project files will be located on the SD card if you have one. There is bigger probability that your SD card might survive if you drop your device. To further minimize the risk of losing a lot of data, enable the automated backups from the Settings screen. It will export your active project to the SD card every five minutes if there are changes.

Language
======

CaveSurvey is has several [translations](https://github.com/lz1asl/CaveSurvey/wiki/Translations)

Get in Touch and Resolving Problems
===================================

We will be happy to get feedback and new ideas. Use our email cave.survey.project@gmail.com and project site https://github.com/lz1asl/CaveSurvey to contact us.


Good luck surveying!