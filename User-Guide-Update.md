User Guide
==========

* [About](#about)
* [Preparation](#preparation)
* [Data Collection](#data-collection)
 * [Measurements Table](#table)
 * [Stations](#station)
   * [Measurements Input](#input)
   * [Measurements Input](#input)
   * [Measurements Input](#input)
   * [Measurements Input](#input)
   * [Measurements Input](#input)
   * [Measurements Input](#input)
 * [Legs](#leg)
 * [Galleries](#gallery)
* [Map](#map)
* [Data and Export](#data-export)
  * [Excel](#excel)
  * [OpensTopo](#openstopo)
 

About
=====

CaveSurvey helps you collect surveying data underground with your Android device. The guide below is divided into few main sections :
 * Evaluate the options
 * Learn how and collect the data
 * Export it

Let's start.


Preparation
===========

CaveSurvey uses the classic survey approach with consecutive legs and measurement stations. All you need to do is to perform the measurements and fill them in. Depending of the measurement devices you have you can either:
 * Enter data manually with the keyboard
 * Leverage the build-in sensors
 * Leverage Bluetooth enabled devices

For manual data entry there is nothing to prepare or configure. Take your tape and geological compass and just record the measurements with the keyboard instead on paper. All the data will be in sync, ready to preview and export.

![Manual data entry](https://raw.github.com/lz1asl/CaveSurvey/master/doc/screens/ManualDataInput.png)

Most Android devices have some sensors that can be used to read azimuth and inclination. We have prepared a screen so you can play with them on your device and decide whether to use them and which of them works for you. Once configured you can use them to read data. Note the sensor setting is global for the application.

![Sensors](https://raw.github.com/lz1asl/CaveSurvey/master/doc/screens/BuildInSensors.png) - >
![Read Azimuth](https://raw.github.com/lz1asl/CaveSurvey/master/doc/screens/BuildInCompass.png) +
![Read Clino](https://raw.github.com/lz1asl/CaveSurvey/master/doc/screens/BuildInClino.png)

For the latest option your device should be supported (check our [list](https://github.com/lz1asl/CaveSurvey/wiki/Measurement-Devices) and help us make it longer) and paired. You will see small system tray icon to notify you about the connection state. Note that some devices can measure only distance and others (like the DistoX) all three vector components needed.

![Pair](https://raw.github.com/lz1asl/CaveSurvey/master/doc/screens/BTDevicePair.png) |
![Device Input](https://raw.github.com/lz1asl/CaveSurvey/master/doc/screens/BTDeviceInput.png)

Now you are ready to create a survey project. Note you can change the input devices later but changing the units is not yet supported.

![New Project](https://raw.github.com/lz1asl/CaveSurvey/master/doc/screens/NewSurvey.png) |
![Update Input Devices](https://raw.github.com/lz1asl/CaveSurvey/master/doc/screens/Stats_UpdateInputSource.png)


Data Collection
===============