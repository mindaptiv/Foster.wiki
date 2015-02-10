# Structures
##Foster.h
###struct cylonStruct
cylonStruct acts as a container for holding user profile information, system settings, and hardware specifications, and should be compatible with Foster, as well as any other libraries as part of the Final Five project.

###Variables
####Time
* **unsigned int milliseconds**
 * _current milliseconds for local time_
* **unsigned int seconds**
 * _current seconds for local time_
* **unsigned int minutes**
 * _current minutes for local time_
* **unsigned int hours**
 * _current hours for local time, represented in 24 hour clock format_

####Date
* **unsigned int day**
 * _day of the week, 0-6 for Sun-Sat_
* **unsigned int date**
 * _today's date, 1-31_
* **unsigned int month**
 * _the current month, 1-12_
* **unsigned int year**
 * _the current year, valid responses are 1601 until the cows come home_

####Time Zone
* **unsigned int dst**
 * _0 is standard time, 1 is daylight time, otherwise is invalid_
* **long timeZone**
 * _time zone bias expressed in minutes +/- UTC_
* **std::wstring wTimeZoneName**
 * _standard abbreviation for time zone (EST, MST, etc.)

####Error
* **int32 error**
 * _placeholder for returning errors_