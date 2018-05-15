

![Architecture](https://raw.github.com/lz1asl/CaveSurvey/master/doc/CaveSurvey%20Architecture.png)


- Android phones or tablets
- Min supported version 2.1 (oldest Android phone I have, nothing specific in 2.1), build agains 6.0
- Using the SQLLite database with ORMLite
- Apache POI for the Excel export
- OpensTopo embedded for multiple export formats
- Gradle build available for Jenkins CI integration (@CloudBees automated builds)
- Android Studio for development
- AppCompat library for having ActionBar available from SDK 2.1 and up
- Bluetooth SPP profile or LE required depending on the device