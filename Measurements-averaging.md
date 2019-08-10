CaveSurvey allows different combinations of [devices](https://github.com/lz1asl/CaveSurvey/wiki/Measurement-Devices) to be used for measurements collection. While the laser distance meters are proven to be accurate within millimeters and the strong gravity allows good inclination readings, this is not the case with the magnetic sensors. Depending on the device and its configuration their performance varies a lot and is never stated by the manufacturer. 
In CaveSurvey we try to mitigate this with:
 - Configurable orientation sensor
 - Visual sensor accuracy (as reported by the Android platform)
 - Sensors tests screen where one can play and compare
 - Measurements averaging (both orientation and inclination)

The latter has the following logic:
 - One is given a configurable amount of time to steady point to the target. The current value(s) and accuracy are displayed.
 - Once the time is over either the last or averaged value can be used. Usually the value is 'jumping' a bit and the last measurement might not be the best one.
 - One can enable averaging and configurable number of measurements. At the end of the heading time there are already measurements collected. The average value and standard deviation are computed and displayed (e.g. 123.45 ±0.05 out of 10 values). Next measurements are allowed only if the deviation value is getting smaller (more values in the 'same' direction) and are replacing oldest ones.
 - Once the deviation becomes steady or starts growing the set of measurements is fixed. Next step is noise filtering. Up to 20% of the values having biggest distance from the average are removed.
 - The average over the measurements left is calculated again and used as a final value


**Under development and testing**, please comment on the approach.