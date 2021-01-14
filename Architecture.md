

![Architecture](https://raw.github.com/lz1asl/CaveSurvey/master/doc/CaveSurvey%20Architecture.png)


- Android phones or tablets
- Min supported version is 14; builds against 28
- Using the SQLLite database with [ORMLite](http://ormlite.com)
- [Apache POI](https://poi.apache.org) for the Excel [export](https://github.com/lz1asl/CaveSurvey/wiki/Data-Export)
- [OpensTopo](http://www.openspeleo.org/openspeleo/openstopo.html) is embedded to allow multiple export formats
- [Visual Topo](http://vtopo.free.fr/) export available
- Gradle build with GitHub Actions produce test versions on each commit
- [Android Studio](https://developer.android.com/studio) for development
- AppCompat library for having ActionBar available from SDK 2.1 and up
- Bluetooth SPP profile or LE required depending on the device