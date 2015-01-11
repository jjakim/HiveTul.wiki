This is a quick outline of the procedures I used while seeking calibration values for a set of strain gages pulled from an Ikea bathroom scale.
First thing was to get the code on the Pi to read both temperature off a TEMPerHum and raw HX7111 weight data. I dumped this off to a log file. One reading each half hour (cron job). This gave me a chunk to determine temperature calibration values. I did this with a 5lb. 1oz. weight on the gages (I also had the Pi and a frame on it - so that calibration value may be bogus.).
The log file entries looked like this:
2014/12/27 16:24:03 /dev/hidraw1 0: temperature 12.05 Â°C
/dev/hidraw1 1: temperature 12.69 Â°C
/dev/hidraw3 0: temperature 13.91 Â°C, relative humidity 47.9%, dew point 3.0 Â°C
2014/12/27 16:24:06 raw 430907
Since I used the 'show me all readings' from the TEMPerHum software, There are three entries for temperature (This let me check the consistency of the values too.).
I imported into word (yes, I could have done this with regedit, but I'm faster in word). From there I :  
replace '/dev/hidraw1 0:' with nothing. (this fixes the first line)
replace '^p/dev/hidraw^n^w^n:^wtemperature' with nothing (this concatenates the temperatures)
replace 'Â°C' with nothing (don't need to have these)
replace '^p201^n/^n^n/^n^n ^n:^n^n:^n^n raw' with nothing (this pulls the weight into line.)
replace '


 