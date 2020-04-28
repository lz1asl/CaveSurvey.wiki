Export
======

Once the data from CaveSurvey is collected (internally kept in SQL database) it should be exported to be used at home. Export process is described in the [User Guide](https://github.com/lz1asl/CaveSurvey/wiki/User-Guide#data-and-export) and the default output format is Microsoft Excel .xls.

Excel Data Format
=================

First row is a header with the following cells :

 - `From` and `To` are sequentially named by the gallery (like 'A0' and 'B1'), middle point ('A1-A2@3.2') or vector ('A2-A3-v1')
 - `Length`, `Compass` and `Clinometer` plus the measurement unit configured for the project (like 'Length - meters')   
 - `Left`, `Right`, `Up` and `Down` measurements with the same unit as the `Length` above
 - `Note` in case user text was entered
 - `Latitude`, `Longitude`, `Altitude` and `Accuracy` in case the point has GPS coordinate
 - `Drawing` and `Photo` if present. The value is the relative path to the image on the file system and represents a hyperlink for easier access

Rows are generated for each leg, middle point and vector.


Data Import in Desktop Tools
============================

Once in Excel format, data should be pretty easy to manipulate, and also import it in other tools.
 - For example, you can use [OpensTopo](http://www.openspeleo.org/opstopo/) to convert it to Google Earth kml, AutoCad dxf, svg or Therion from within CaveSurvey.

Data Import
===========
CaveSurvey .xls files created explicitly or from the backups can be manipulated and imported back again as part of the survey creation. 