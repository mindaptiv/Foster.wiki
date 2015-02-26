# Structures
##Cylon.h
###struct cylonStruct
cylonStruct acts as a container for holding user profile information, system settings, and hardware specifications, and should be compatible with Foster, as well as any other libraries as part of [the Final Five project.](https://github.com/mindaptiv/Foster/wiki/About)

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
 * _standard abbreviation for time zone (EST, MST, etc.)_

####Processor
* **unsigned short architecture**
 * _architecture of the processor, 1 is x64, 2 is ARM, 3 is Itanium, 4 is x86, and 0 is an invalid/unknown value_
* **unsigned short processorLevel**
 * _placeholder for architecture-dependent processor level information provided by Windows, currently unused_
* **unsigned long pageSize**
 * _page size utilized by processor, measured in bytes_
* **unsigned long processorCount**
 * _number of processors detected on the current machine_
* **unsigned long allocationGranularity**
 * _granularity for starting address where virtual memory can be allocated_
* **void* minAppAddress**
 * _lowest address in memory that an application can access_
* **void* maxAppAaddress**
 * _highest address in memory that an application can access_

####Memory
* **uint64 memoryBytes**
 * _the minimum supported RAM size (in bytes) for WinRT_
* **unsigned int osArchitecture**
 * _operating system bit-level architecture, current supported values are 32 and 64 for 32-bit and 64-bit operating systems respectively_

####Account Picture
* **Windows::Storage::IStorageFile^ picture**
 * _container for the presently logged-in user's account picture_
* **std::wstring pictureType**
 * _gives the file extension of the picture variable, used for debugging purposes_

####Device Information
* **unsigned int installedDeviceCount**
 * _total number of installed devices detected_
* **unsigned int detectedDeviceCount**
 * _total number of currently detected devices_
* **unsigned int portableStorageCount**
 * _total number of currently attached portable storage devices_
* **unsigned int videoCount**
 * _total number of currently attached video capture devices_
* **unsigned int micCount**
 * _total number of currently attached audio capture devices_
* **unsigned int speakerCount**
 * _total number of currently attached audio rendering devices_
* **unsigned int locationCount**
 * _total number of currently attached location aware devices_
* **unsigned int scannerCount**
 * _total number of currently attached image scanning devices_
* **Windows::Devices::Enumeration::DeviceInformationCollection^ installedDevices**
 * _contains information on all currently installed devices_
* **Windows::Devices::Enumeration::DeviceInformationCollection^ portableStorageDevices**
 * _contains information on all currently attached portable storage devices_
* **Windows::Devices::Enumeration::DeviceInformationCollection^ audioCaptureDevices**
 * _contains information on all currently attached audio capture devices_
* **Windows::Devices::Enumeration::DeviceInformationCollection^ audioRenderDevices**
 * _contains information on all currently attached audio rendering devices_
* **Windows::Devices::Enumeration::DeviceInformationCollection^ videoCaptureDevices**
 * _contains information on all currently attached video capture devices_
* **Windows::Devices::Enumeration::DeviceInformationCollection^ imageScannerDevices**
 * _contains information on all currently attached image scanning devices_
* **Windows::Devices::Enumeration::DeviceInformationCollection^ locationAwareDevices**
 * _contains information on all currently attached location aware devices_

####Error
* **int32 error**
 * _placeholder for returning errors_