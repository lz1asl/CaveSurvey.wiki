
## Download

* Official release at [Google Play](https://play.google.com/store/apps/details?id=com.astoev.cave.survey)
* ~~[Latest](https://razhodki.ci.cloudbees.com/job/CaveSurvey/lastSuccessfulBuild/artifact/build/outputs/apk/CaveSurvey-defaultFlavor-release.apk) beta build~~



## Release History

_**Page left for historical reasons only. Newer releases are available at the [Releases](https://github.com/lz1asl/CaveSurvey/releases) section.**_



**1.39** 09.02.2019
- OpensTopo side measurements shift fix
- Improved loading screen and browsing survey files
- Added internal sensors test fields
- Sensor reading timeout now configurable
- Allow simultaneously read of inclination and azimuth
- Excel import fix

**1.38** 27.01.2019 Bugfix release
- Suaoki/Mileseey P7 devices were missing
- Fix Excel export issue on some devices
- Probably fix app freezing on settings screen on some devices
- Back to public storage or warn about private files

**1.37** 16.12.2018
- Stanley TLM99s support added
- Updated Devices and Statistics screens 
- Missing device notifications fixed
- Small fixes

**1.36** 20.11.2018
- Chinese translation added (credit to floverow)

**1.35** 18.11.2018
- Fixes storage issues from v1.34, now files in Documents/CaveSurvey on internal storage
- Newer devices: dynamic permissions and no error reporter
- Prefer installation on external storage

**1.34** 03.10.2018
- Support for Mileseey P7 and Suaoki P7 added (full credit to f3sty)
- Point pictures links added
- Library updates

**1.33** 15.05.2018
- Support for LTI TruPulse 360R added
- Remove anoying popup

**1.32** 24.01.2018
- Support for 5 Bosch PLR and GLM devices added
- Multiple UI improvements and menu optimizations
- Library updates

**1.31** 29.08.2017
- Improved BLE devices support

**1.30** 26.08.2017
- Support for Mileseey T7 added
- Device communication fixes

**1.29** 27.07.2017
- Support for Mileseey d5t added

**1.28** 28.12.2016
- Auto scroll to the active leg
- Map scale adjustment
- Better map crop for the drawing screen
- Better version info (link to releases added)

**1.27** 14.08.2016
- Can now import surveys from another device (xls format)
- Map should look better on big screens
- More gallery colors
- Better version description in About dialog

**1.26** 20.07.2016
- Can easily add multiple vectors
- Can move the app between the SD card and internal memory
- Can manually assign GPS coordinates
- Vector names removed in export in order to distinguish them from the main line
- Fix save photo after screen is rotated
- Fix error drawing the section

**1.25** 10.04.2016
- Fix Therion export with middle points
- Fix OpensTopo integration with vector without slope
- Fallback to internal storage if external storage is unavailable

**1.24** 10.04.2016
- Up and down measurements now visible on the section map
- Fix "Bluetooth not enabled" message for older devices
- Fix bug reversing leg with azimuth in grads

**1.23** 04.02.2016
- May create automated backups

**1.22** 23.01.2016
- Added missing precision for build-in inclination dialog
- Can get measurements from Leica Disto D810 Touch for Android devices with Bluetooth LE. Probably more Leica Disto devices will also work.

**1.21** 08.12.2015
- added validations of the project name causing failed excel or OpensTopo export
- OpensTopo kml export now possible
- OpensTopo Therion export fixed
- less temp files generated
- user message is now required to report error

**1.20** 23.11.2015
- Upgrades and stability fixes
- Integrated with OpensTopo to allow offline export to AutoCad, Therion and others (might not work for older devices)

**1.19** 12.11.2015
- Introduced Settings screen
- Added ability to submit bug reports

**1.18** 31.10.2015
- Dialog resource leaks fixed
- Color picker was too small on high resolution

**1.17** 17.09.2015
- Drawing path not visible fix
- Small UI improvements

**1.16** 13.09.2015
- Drawing refactoring

**1.15** 9.09.2015
- Resource leaks fixed
- Improved sensors screen

**1.14** 27.07.2015
- Experimental support for DistoX is added (no calibration, last shot is readed)

**1.13** 15.07.201
- New device support added : LTI TruPulse 360B
- Fixed bug with empty sketch screen
- Info screen improved

**1.12** 5.07.2015
- Different status bar icon for connected and disconnected device
- Leg direction can be reversed
- Fixed bug in map section view

**1.11** 6.06.2015
- Bluetooth layer is updated, now there is a status bar notification for connected device
- CEM devices should not turn off due to inactivity while connected
- Bluetooth devices now can be used in the vector creation dialog
- Probably fixed crash on Samsung devices with Android 4.2.2

**1.10** 20.03.2015
- Map drawings can be saved with the grid scale
- You can change the input devices for an existing survey

**1.9** 16.01.2015
- Better map : grid now with scale, hide some details when too far away
- Smaller APK

**1.8** 30.12.2014
- Support Android 5.x
- Allow manual build-in sensor selection

**1.6** 20.11.2014
- Introduce map vertical profile (no up/down yet)
- Improve map speed
- Update menu names
- Prepare other export options and input devices

**1.5** 24.06.2014
- Fix bug for adding note
- Excel export improved for middle points, easier to import later
- Improve internal data representation

**1.4** 8.05.2014
- Fix bug for bulgarian decimal input
- Allow swipe trough legs in a gallery for quick preview

**1.3** 23.04.2014
Still beta version:
 - Middle points support
 - Trimble LaserAce 1000 support
 - Bluetooth layer refactored
 - Allow projects to be deleted
 - Important, due to known bug it might not be possible to enter measures with decimal values while in Bulgarian language. Please temporary switch to English until resolved.

**1.2** 10.03.2014
Second beta version :
 - Bulgarian translation
 - Any vector support
 - Help link added
 - Bug fixes and small improvements

**1.1** 6.02.2014
Initial public release