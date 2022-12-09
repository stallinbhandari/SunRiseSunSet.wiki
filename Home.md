Welcome to the SunRiseSunSet wiki!
This program was written to solve for sunrise and sunset time for stations at five airports in Nepal.
It requires two files viz. 
1) sun-rise-pac.txt -> a manually formatted dataset with month, day, hour and minute of sunrise at 20 degree latitude and 30 degree latitudes
2) sun-set-pac.txt -> a manually formatted dataset with month, day, hour and minute of sunrise at 20 degree latitude and 30 degree latitudes

Note: The values for 20 degrees and 30 degrees are taken to interpolate the intermediate values for the latitudes of stations. (In my case, All stations inside Nepal lie inside this interval)

The values for sunrise and sunset at GMT can be found at Positional Astronomy Centre. link-> http://www.packolkata.gov.in/

These two files should be formatted accordingly and supplied to the program.

The program then yields CSV files for each stations with filename "SunriseSunset_2023_<station name>". 

The header look likes following:


Month | Day | htFrom | mtFrom | hrise | mrise | hset | mset | htTo | mtTo
where,
htFrom-> hour value of time for starting of twilight
mtFrom-> minute value of time for starting of twilight
hrise-> hour value of time for sunrise
mrise-> minute value of time for sunrise
hset-> hour value of time for sunset
mset-> minute value of time for sunset
htTo-> hour value of time for ending of twilight
mtTo-> minute value of time for ending of twilight



