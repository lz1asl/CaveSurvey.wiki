Introduction
============

CaveSurvey helps you collect surveying data underground in several ways. First, you work directly with the data sheet all the time - no need to enter the values back in Excel when you go home. This gives you also the ability to do some in-place checks and edit mistakes. Also, it tries to automate the measurements collection when compatible hardware is present.

Demo video available [here](https://vimeo.com/115570548) and a presentation [here] (https://prezi.com/4p4hlp_gylrm/cavesurvey/) and [here](https://github.com/lz1asl/CaveSurvey/blob/master/doc/CaveSurveyPoster.png).


Supported Hardware
==================

To use the basic functionalities you will need Android smartphone or tablet with version higher or equal to 2.1 (tested up to 4.4.2). Device's build-in compass can be used if present. In best case the device should be rugged and waterproof with reasonable battery life.
In order to use measurement devices SPP Bluetooth profile is required. Currently CEM iLDM-150, Tribmle LaserAce 1000, LTI TruPulse 360B and DistoX are known to work. You have to first pair and select the device from "Bluetooth Devices" menu. You will get status bar notifications for connected and disconnected device.
Before using the build-in sensors please first check them on the "Test Sensors" screen. If they are present and active (some devices need a "shake" to wake up) you can test their reported and actual accuracy. Based on this you can choose a sensor to be used. This is per-device setting.


Projects
========

Projects are the way to separate work on different caves. Use meaningful name avoiding special characters. During project creation data input options (for the current survey) are specified :
 - Measurement units. In case you enter values manually you may choose between degrees and grads (depending on your devices) for azimuth and inclination; distance is measured in meters. When using Bluetooth device please configure degrees and meters only.
 - Measurements input type. It depends on the available hardware and needs and can be changed later.
 
 ![New Project](https://raw.github.com/lz1asl/CaveSurvey/master/doc/screens/NewProject.png)

Old projects can be deleted by long pressing their name.
English and Bulgarian languages can be selected.

Measurements table
==============

This is summary of the measurements you have entered. You can tap on a row to see the details (see Measurement Station below). Note the stations notation A0->A1->A2 etc. Note also the marker of the current leg and the gallery colors. All legs in a gallery have same prefix (A, B, C ...) and color to be easily distinguished. 
Short letter codes stand for different extra types of information available for the station (e.g. photos, drawings, notes, vectors, gps locations ...).

![Table](https://raw.github.com/lz1asl/CaveSurvey/master/doc/screens/Table.png) = ![Table2](https://raw.github.com/lz1asl/CaveSurvey/master/doc/screens/Table2.png)

For the currently selected leg you can:
- Add new legs after the last existing leg in the same gallery.
- Create new gallery starting from the currently selected leg (e.g. A10->B1; option available after the first leg).
- Create middle points for the current leg.


Measurement station
===============

Entering values from a station is on a separate screen. You can add length to the next measure point, azimuth, inclination, up/down/left/right values. All these support numeric input and have some validations (like no azimuth like 365' for degrees).

When available and enabled in the project configuration you can read the compass or inclination with the build-in sensors. Just tap twice on the field and a pop-up will appear. Now point to the target and hold still. After 3 seconds the current measurement is populated in the cell. You can use laser pointer to aim better but have in mind it could introduce magnetic interference if too close.

Same with Bluetooth devices. When connected and enabled in project configuration communication with the device is initiated right after you select a field. Just trigger measurement with the device (currently for CEM you have to press the button twice) and the value will be populated in the selected cell. For LaserAce and TruPulse all 3 distance/angle/inclination should be populated with single shot. 
- For CEM when the device is in angle mode and inclination cell is active measures should be continuously populated in real time. Trigger measure with the distance meter to fix the value.

Free text note can be added for each station.

For consistency only the last measurement station can be deleted.

See below also drawing, taking photo, vectors and GPS coordinates.

Don't forget to save the station once you are done.


![Picture](https://raw.github.com/lz1asl/CaveSurvey/master/doc/screens/Point.png) - ![Picture](https://raw.github.com/lz1asl/CaveSurvey/master/doc/screens/Point2.png)


MAP
===

Simple 2D plan/section map is available underground. Middle points, left/right and vectors are visualized. Same station names and gallery colors are used as in the main table. The main function of the map is to get feeling of the proportions and relative location of the galleries making possible to catch big errors while still on place.
Grid steps are equal to the map scale (in meters).
Map can be zoomed and translated. Drawing over the current map view can be started at any time and saved together with the scale.

![Map](https://github.com/lz1asl/CaveSurvey/raw/master/doc/screens/Map.png)


GPS
===

GPS location can be added to each station. The main idea is to geo-reference any cave entrances thus this will work only entering/exiting a cave. Coordinates will be in WGS84 decimal degrees. You can also add one extra leg (save text note you have done so) to reach place with better sky visibility.



![GPS Location](https://github.com/lz1asl/CaveSurvey/raw/master/doc/screens/gps.png)

Photos
======

CaveSurvey allows you to take pictures of what you see underground. Pictures will be saved on the SD card under your projects folder named by the current measure station and exported in the Android Gallery. They are linked to the current station.


Drawings
========

If you don't have paper by hand you should be able to do a quick sketch of a gallery, profile, etc. Drawings are associated with a station or annotated over the current map. We are not rich in features but allow you to draw curves with different color, style and thickness and fill polygons with color. You are also allowed to undo something before you save. For something quick with muddy fingers this should be fine.

![AnotatedMap](https://raw.github.com/lz1asl/CaveSurvey/master/doc/screens/AnnotateMap.png)


Vectors
=======

The idea here is to be able to associate any measurement vectors to a station. They are set of distance, azimuth and inclination that can be managed separately from the main line and aid the later drawing. Also they are displayed on the map and exported. Bluetooth devices and build-in sensors can be used. Vectors can be deleted after long pressing.

Middle Points
=============

Allows up/down/right/left measurements to be entered (manually or from Bluetooth) at specified length on the current leg. Allow better profile of the gallery to be created for given leg.


Info/Export
===========

"Data" is information screen with some statistical information of what you currently have for the particular survey. Number of legs, total raw length etc. Here you can trigger .xls Excel export (See [[Data Export]]) of your measures. There is a shortcut to open the project folder on the SD card with the associated file manager. There you should find the .xls, photos and drawings for the project. This folder is all you need to draw your map when you go home.

 ![Project Info](https://raw.github.com/lz1asl/CaveSurvey/master/doc/screens/Info.png)
 
 The .xls can be directly used (just copy and paste) with [OpensTopo](http://www.openspeleo.org/openspeleo/openstopo.html) to further export to Therion, AutoCad etc. Furthermore for newer devices you can load embedded simplified version of OpensTopo to preview the 3D model and use direct offline export.