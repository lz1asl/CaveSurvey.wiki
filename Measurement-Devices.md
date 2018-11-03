## Measurements Input

One of the goals of CaveSurvey is to let you collect data with with the devices you have. Currently the following data input options are available:

 - Any device with manual data input (keyboard typing)
 - Build-in android sensors
 - Devices that emulate Bluetooth keyboard
 - One of the integrated Bluetooth enabled devices

## Devices
The following 15+ devices should be able to send data to CaveSurvey:

| Brand | Model | Note |
| ---- | ------ | ---------- |
| Bosch | [GLM 100 C](https://github.com/lz1asl/CaveSurvey/wiki/BoschGLM100C), [GLM 50 C](https://github.com/lz1asl/CaveSurvey/wiki/BoschGLM50C), [PLR 30 C](https://github.com/lz1asl/CaveSurvey/wiki/BoschPLR30C), [PLR 40 C](https://github.com/lz1asl/CaveSurvey/wiki/BoschPLR40C), [PLR 50 C](https://github.com/lz1asl/CaveSurvey/wiki/BoschPLR50C) | Bosch GLM and PLR laser distance meters |
| CEM | [iLDM-150](https://github.com/lz1asl/CaveSurvey/wiki/iLDM-150) | Distance meter with built-in clinometer |
| DistoX | [DistoX and DistoX2](https://github.com/lz1asl/CaveSurvey/wiki/DistoX) | The most popular cave mapping device |
| Leica | [Disto D810 Touch](https://github.com/lz1asl/CaveSurvey/wiki/Leica-Disto-D810-Touch), [Disto D110](https://github.com/lz1asl/CaveSurvey/wiki/Leica-Disto-D110) and probably [others](https://precision.leica-geosystems.com/disto/) | Leica Disto's with Bluetooth LE |
| LTI | TruPulse [360B](https://github.com/lz1asl/CaveSurvey/wiki/LTI-TruPulse-360B) and [360R](https://github.com/lz1asl/CaveSurvey/wiki/LTI-TruPulse-360R) | Rangefinders with compass, clinometer and very long range|
| Mileseey | [dTape 5t](https://github.com/lz1asl/CaveSurvey/wiki/Mileseey-dTape-5), [P7](https://github.com/lz1asl/CaveSurvey/wiki/Mileseey-P7) and [T7](https://github.com/lz1asl/CaveSurvey/wiki/Mileseey-T7) | Distance meters with offline clino |
| Suaoki | [P7](https://github.com/lz1asl/CaveSurvey/wiki/Suaoki-P7) | Laser distance meter with offline clino |
| Trimble | [LaserAce 1000](https://github.com/lz1asl/CaveSurvey/wiki/Laser-Ace-100) | GIS rangefinder with compass and clinometer|

The list is probably longer. Please contact us if you have another device and you would like to help with the integration.

## General usage
 - Older devices use COM, newer LE (Android 4.3+) profile Bluetooth connection
 - Beside distance, some devices can read inclination and just few of them also azimuth. Most of them need to be configured to work in single measurement mode, meters and degrees
 - The survey should be configured accordingly which measurements and units to use
 - There could be many paired but single active Bluetooth measurement device
 - Each measurement (one at a time) is automatically read in the current active positon (e.g. select "up" and then measure with the device)
 - Multiple values for the active leg/vector are accepted from devices that provide them (e.g. distance + clino or distance + clino + azimuth). Rest of the measurement components can be populated manually or with the build-in sensors.