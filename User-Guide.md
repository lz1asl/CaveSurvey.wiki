Introduction
============

CaveSurvey helps you collect surveying data underground in several ways. First, you work directly with the current sheet all the time - no need to enter the values back in Excel when you go home. This gives you also the ability to do some in-place checks and edit mistakes. And second, it tries to automate the measures collection when compatible hardware is present.

Demo video available [here](https://vimeo.com/115570548) and a presentation [here] (https://prezi.com/4p4hlp_gylrm/cavesurvey/) and [here](https://github.com/lz1asl/CaveSurvey/blob/master/doc/CaveSurveyPoster.png).

Supported Hardware
==================

To use the basic functionalities you will need Android smartphone or tablet with version higher or equal to 2.1 (tested up to 4.4.2). Device's build-in compass can be used if present. In best case it should be rugged and waterproof with reasonable battery life.
CEM iLDM-150 laser distance meter is proved to work with devices having SPP Bluetooth profile.
Tribmle LaserAce 1000 NMEA format over SPP Bluetooth is also supported.
In order to use any of the above Bluetooth devices you have to first select the current one from "Bluetooth Devices" (menu in Projects screen).


Projects
========

Projects are the way to separate work on different caves. Use meaningful name avoiding special characters. During project creation some settings are specified that cannot be changed later (yet):
 - Measure units. In case you enter values manually you may choose between degrees and grads (depending on your devices) for azimuth and inclination; distance is measured in meters.
 - Measure input type. Here you specify witch sensors you can use. Distance, azimuth(LaserAce only) and inclination can be read from Bluetooth; azimuth can be read from the build-in compass.
 
 ![New Project](https://raw.github.com/lz1asl/CaveSurvey/master/doc/screens/NewProject.png)

Old projects can be deleted by long pressing their name after confirmation.

On the first screen with the list of projects the current language can be selected. There is also a screen to get information about the build-in sensors. Here you can access the Bluetooth devices screen. You have to pair and select device before it can be used to read any measures.

Measures table
==============

This is summary of the measures you have entered. You can tap on a row to see details. Note the stations notation A0->A1->A2 etc. Note also the marker of the current leg and the gallery colors. All measures in a gallery have separate prefix (A, B, C ...) and color to be easily distinguished. 
Short letter codes stand for different extra types of information available for the station (e.g. photos, drawings, notes, vectors, gps locations ...).

![Table](https://raw.github.com/lz1asl/CaveSurvey/master/doc/screens/Table.png) = ![Table2](https://raw.github.com/lz1asl/CaveSurvey/master/doc/screens/Table2.png)

For the currently selected leg:
- New legs are added after the last existing leg in the same gallery.
- New galleries start from the currently selected leg (e.g. A10->B1) but are not supported for the first leg.
- New middle points are placed on the current leg.


Measure station
===============

Entering values from measure a station is on separate screen. You can add length to the next measure point, azimuth, inclination, up/down/left/right values. All these support numeric input and have some validations (like no azimuth like 365' for degrees).

When available and enabled in the project configuration you can read the compass or inclination with the build-in sensors. Just tap twice on the field and a pop-up will appear. Now point to the target and hold still. You have 3 seconds, then the current value is read and populated in the cell. You can use the laser pointer to aim better but have in mind it will introduce magnetic interference and will lead to undesired mistake in measurement.

When paired(see Bluetooth paragraph below) and enabled in project configuration you can read measures from the laser distance meter. Communication with the device is triggered right after you select a field (distance/left/right/up/down only). Just trigger measure with the distance meter (currently you have to measure twice because of the current protocol implementation but this should be fixed soon) and the value will be populated in the selected cell. Currently device should be configured to use meters. 
- For CEM iLDM when the device is in angle mode and inclination cell is active measures should be continuously populated in real time. Trigger measure with the distance meter to fix the value.
- For Trimble LaserAce all 3 distance/angle/inclination should be populated with single shot. Currently only distance for up/down/left/right, assuming they are measured in the right direction.

Free text note can be added for each station.

For consistency only the last measure station can be deleted.

See below also drawing, taking photo, vectors and GPS coordinates.

Don't forget to save the station once you are done.


![Picture](https://raw.github.com/lz1asl/CaveSurvey/master/doc/screens/Point.png) - ![Picture](https://raw.github.com/lz1asl/CaveSurvey/master/doc/screens/Point2.png)


MAP
===

Simple 2D plan/section map is available underground. Because of the 2D only the measure stations, middle points, left/right measures and vectors are visualized. Same station names and gallery colors are used as in the main table. The main function of the map is to be able to get feeling of the proportions and relative location of the galleries making possible to catch big errors on place, note map has not fixed scale.
Grid steps are equal to the map scale (in meters). Plan/Section toggle is available.
Map can be zoomed and translated. Drawing over current map view can be started at any time.

![Map](https://github.com/lz1asl/CaveSurvey/raw/master/doc/screens/Map.png)


GPS
===

GPS location can be added to each station. The main idea is to geo-reference any cave entrances thus this will work only entering/exiting a cave. Coordinates will be WGS84 decimal degrees. You can also add one extra leg (save text note you have done so) to reach place with better sky visibility.



![GPS Location](https://github.com/lz1asl/CaveSurvey/raw/master/doc/screens/gps.png)

Photos
======

CaveSurvey allows you to take pictures of what you see underground. Pictures will be saved on the SD card under your projects folder named by the current measure station and exported in the Android Gallery.


Drawings
========

If you don't have paper by hand you should be able to do a quick sketch of a gallery, profile, etc. Drawings can be associated with a measure station or annotated over the current map. We are not rich in features but allow you to draw curves with different color, style and thickness and fill polygons with color. You are also allowed to undo something before you save. For something quick with muddy fingers should be fine.

![AnotatedMap](https://raw.github.com/lz1asl/CaveSurvey/master/doc/screens/AnnotateMap.png)


Vectors
=======

The idea here is to be able to associate any measure vectors to measure station. They are set of distance, azimuth and inclination that can be managed separately from the main line to aid the precision. Displayed differently on the map and exported together with the other measures. Values can be entered manually or with Bluetooth device. Vectors can be deleted after long pressing on a vector and confirmation.

Middle Points
=============

Allows up/down/right/left measures to be entered (manually or from Bluetooth) at specified length on the current leg. Allow better profile of the gallery to be created for given leg.


Info/Export
===========

"Project Info" is and information screen with some statistical information of what you currently have for the particular project. Number of legs, total raw length etc. Here you can trigger .xls Excel export (See [[Data Export]]) of your measures. There is shortcut to open the project folder on the SD card with the associated file manager. There you should find the .xls, photos and drawings for the project. This folder is all you need to draw your map when you go home.

 ![Project Info](https://raw.github.com/lz1asl/CaveSurvey/master/doc/screens/Info.png)
 
 