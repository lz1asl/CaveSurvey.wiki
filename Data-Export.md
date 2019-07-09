Export
======

Once collected data from CaveSurvey (internally kept in SQL database) should be exported to be used at home. Export process is described in [User Guide](https://github.com/lz1asl/CaveSurvey/wiki/User-Guide#data-and-export) and the output format is Microsoft Excel .xls.

Excel Data Format
=================

First row is header :

 - From and To named by the gallery and sequence number (like 'A0' and 'B1'), middle point ('A1-A2@3.2') or vector ('A2-A3-v1')
 - Length, Compass and Clinometer including the measure unit configured for the project (like 'Length - meters')   
 - Left, Right, Up and Down measures if present having the same unit as the Length above
 - Note in case user text was entered
 - Latitude, Longitude, Altitude and Accuracy in case the point has GPS coordinate
 - Drawing and Photo if present. The value is the relative path to the image on the file system and represents a hyperlink for easier access.

Rows are present for each leg including middle points and vectors as separate rows.


Data Import in Desktop Tools
============================

Once in Excel format data should be pretty easy to manipulate, also (in)directly import in other tools.
 - For example you can use [OpensTopo](http://www.openspeleo.org/opstopo/) to convert it to Google Earth kml, AutoCad dxf, svg or Therion by just selecting the cells and copy-paste them in OpensTopo. Same export can be run from within CaveSurvey.

Data Import
===========
CaveSurvey .xls files created explicitly or from the backups can be manipulated and imported back as part of a survey creation. 