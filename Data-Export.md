# Export

Once the data from CaveSurvey is collected (internally kept in SQL database) it should be exported to be used at home. The export process is mentioned in the [User Guide](https://github.com/lz1asl/CaveSurvey/wiki/User-Guide#data-and-export) and the default output format is Microsoft Excel .xls.

## Microsoft Excel

Survey data can be exported to .xls files either explicitly or from the automated backups. Such data can be also manipulated and imported back as new survey.
 
### Excel Data Format

The data format shape:
- First row is a header with the following cells :

  - `From` and `To` are sequentially named by the gallery (like 'A0' and 'B1'), middle point ('A1-A2@3.2') or vector ('A2-A3-v1')
  - `Length`, `Compass` and `Clinometer` plus the measurement unit configured for the project (like 'Length - meters')   
  - `Left`, `Right`, `Up` and `Down` measurements with the same unit as the `Length` above
  - `Note` in case user text was entered
  - `Latitude`, `Longitude`, `Altitude` and `Accuracy` in case the point has GPS coordinate
  - `Drawing` and `Photo` if present. The value is the relative path to the image on the file system and represents a hyperlink for easier access
 - Rows are generated for each leg, middle point and vector. Legs with middle points are split into smaller legs.


## Data Import in Desktop Tools

Once in Excel format, measurements should be pretty easy to manipulate, and also to import it in other tools. The other options are the integrations with OpensTopo and Visual Topo that support further formats

### OpensTopo
[OpensTopo](http://www.openspeleo.org/opstopo/) is a web application that allows easy data entry, visualization and export to Google Earth kml, AutoCad dxf, svg or Therion from within CaveSurvey. For convenience it is simplified and embedded into CaveSurvey so all these exports can be performed offline.
Note that the project seems to be unmaintained and there are some existing [bugs](https://github.com/lz1asl/CaveSurvey/labels/openstopo).

### Visual Topo
[Visual Topo](http://vtopo.free.fr/) is Windows application (also runs under Wine on Linux) with many calculation, visualization and export options. CaveSurvey can export to .tro file and Visual Topo can further produce DXF, PCX5, GPX, KML, SHP and SVG.
It is worth to mention that:
* the automatic magnetic inclination calculation is enabled for the generated .tro files
* in order to import the entrance UTM coordinates the zone need to be present under `HKEY_CURRENT_USER\Software\ConversApi\Convers\Coordonnées`, for example for zone 34 will look like this: ![Visual Topo Registry](https://raw.github.com/lz1asl/CaveSurvey/master/doc/resources/vtopo_zone_registry.png)


