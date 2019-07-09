

![Architecture](https://raw.github.com/lz1asl/CaveSurvey/master/doc/CaveSurvey%20Architecture.png)


- Android phones or tablets
- Min supported version 2.1 (oldest Android phone I have, nothing specific in 2.1), builds against 6.0
- Using the SQLLite database with [ORMLite](http://ormlite.com)
- [Apache POI](https://poi.apache.org) for the Excel [export](https://github.com/lz1asl/CaveSurvey/wiki/Data-Export)
- [OpensTopo](http://www.openspeleo.org/openspeleo/openstopo.html) embedded for multiple export formats
- Gradle build <s>available for Jenkins CI integration (@CloudBees automated builds)</s>
- [Android Studio](https://developer.android.com/studio) for development
- AppCompat library for having ActionBar available from SDK 2.1 and up
- Bluetooth SPP profile or LE required depending on the device