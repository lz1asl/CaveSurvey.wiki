Bosch [devices](Measurement-Devices) have complex Bluetooth communication protocol including battery level, temperature, message check-sum etc. Most devices support both Bluetooth COM and LE.

Bosch Power Tools provide Android and iOS communication libraries for all devices free of charge. One should contact them at `app.support@bosch.com`, explain the use case and sign NDA. While the libraries are not open source (yet) one is not allowed to redistribute them.

CaveSurvey has implemented tiny wrapper on top of the library's serial communication in order to allow work with older Android devices. The library itself is not included with the source code and one should apply the 
`no_bosch_library.patch` to compile the project as is (removing the library and the support for Bosch devices).