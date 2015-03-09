# Structures
##Cylon.h
* [struct cylonStruct](https://github.com/mindaptiv/Foster/wiki/Structures#struct-cylonstruct)
 * [Time](https://github.com/mindaptiv/Foster/wiki/Structures#time)
 * [Date](https://github.com/mindaptiv/Foster/wiki/Structures#date)
 * [Time Zone](https://github.com/mindaptiv/Foster/wiki/Structures#time-zone)
 * [Processor](https://github.com/mindaptiv/Foster/wiki/Structures#processor)
 * [Memory](https://github.com/mindaptiv/Foster/wiki/Structures#memory)
 * [Account Picture](https://github.com/mindaptiv/Foster/wiki/Structures#account-picture)
 * [Device Information](https://github.com/mindaptiv/Foster/wiki/Structures#device-information)
 * [Error](https://github.com/mindaptiv/Foster/wiki/Structures#error)
* [struct deviceStruct](https://github.com/mindaptiv/Foster/wiki/Structures#struct-devicestruct)
 * [Type](https://github.com/mindaptiv/Foster/wiki/Structures#type)
 * [Location](https://github.com/mindaptiv/Foster/wiki/Structures#location)
 * [Names](https://github.com/mindaptiv/Foster/wiki/Structures#names)
 * [Usability](https://github.com/mindaptiv/Foster/wiki/Structures#usability)
* [struct displayStruct](https://github.com/mindaptiv/Foster/wiki/Structures#struct-displaystruct)
 * [Resolution](https://github.com/mindaptiv/Foster/wiki/Structures#resolution)
 * [Parent](https://github.com/mindaptiv/Foster/wiki/Structures#parent)
 * [Rotation](https://github.com/mindaptiv/Foster/wiki/Structures#rotation)
 * [3D](https://github.com/mindaptiv/Foster/wiki/Structures#3d)
* [struct controllerStruct](https://github.com/mindaptiv/Foster/wiki/Structures#struct-controllerstruct)
 * [Parent](https://github.com/mindaptiv/Foster/wiki/Structures#parent-1)
 * [Player](https://github.com/mindaptiv/Foster/wiki/Structures#player)
 * [Buttons](https://github.com/mindaptiv/Foster/wiki/Structures#buttons)
* [struct mouseStruct](https://github.com/mindaptiv/Foster/wiki/Structures#struct-mousestruct)
 * [Parent](https://github.com/mindaptiv/Foster/wiki/Structures#parent-2)
 * [Properties](https://github.com/mindaptiv/Foster/wiki/Structures#properties)


###struct cylonStruct
cylonStruct acts as a container for holding user profile information, system settings, and hardware specifications, and should be compatible with Foster, as well as any other libraries as part of [the Final Five project.](https://github.com/mindaptiv/Foster/wiki/About)

####Variables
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
 * _day of the week, supported values are:_
   * _0 = Sunday_
    * _1 = Monday_
    * _2 = Tuesday_
    * _3 = Wednesday_
    * _4 = Thursday_
    * _5 = Friday_
    * _6 = Saturday_
* **unsigned int date**
 * _today's date, 1-31_
* **unsigned int month**
 * _the current month, supported values are:
   * _1 = January_
    * _2 = February_
    * _3 = March_
    * _4 = April_
    * _5 = May_
    * _6 = June_
    * _7 = July_
    * _8 = August_
    * _9 = September_
    * _10 = October_
    * _11 = November_
    * _12 = December_
* **unsigned int year**
 * _the current year, valid responses are 1601 until the cows come home_

####Time Zone
* **unsigned int dst**
 * _denotes if time is current in DST mode, supported values are:_
   * _0 = standard time_
    * _1 = daylight time_ 
    * _otherwise = invalid_
* **long timeZone**
 * _time zone bias expressed in minutes +/- UTC_
* **std::wstring wTimeZoneName**
 * _standard abbreviation for time zone (EST, MST, etc.)_

####Processor
* **unsigned short architecture**
 * _architecture of the processor, supported values are:_
   * _0 = error/unknown/invalid_
    * _1 = x64_
    * _2 = ARM_
    * _3 = Itanium_ 
    * _4 = x86_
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
* **uint64 hertz**
 * _minimum supported value for processor speed measured in hertz_  

####Memory
* **uint64 memoryBytes**
 * _the minimum supported RAM size (in bytes) for WinRT_
* **unsigned int osArchitecture**
 * _operating system bit-level architecture, current supported values are:_
   * _32 = 32-bit OS_
    * _64 = 64-bit OS_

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
* **std::list<struct deviceStruct> detectedDevices**
 * _doubly linked list filled with nodes of type [deviceStruct](https://github.com/mindaptiv/Foster/wiki/Structures#struct-devicestruct), for holding all detected devices' metadata_
* **std::list<struct displayStruct> displayDevices**
 * _doubly linked list filled with nodes of type [displayStruct](https://github.com/mindaptiv/Foster/wiki/Structures#struct-displaystruct), for holding all detected displays' metadata_
* **std::list<struct controllerStruct> controllers**
 * _doubly linked list filled with nodes of type [controllerStruct](https://github.com/mindaptiv/Foster/wiki/Structures#struct-controllerstruct), for holding all detected controller's metadata_
* **struct mouseStruct mice**
 * _holds pooled metadata for all detected mice in a singular container_

####Error
* **int32 error**
 * _placeholder for returning errors_

###struct deviceStruct
deviceStruct acts as a container for holding specific information for a detected device in a singular location.

####Variables
####Type
* **unsigned int deviceType**
 * _denotes the type of device described in the deviceStruct.  Additionally used for polymorphic structs for more specific deviceTypes that "inherit" from deviceStruct.  Valid values include:_
   * _0 = erroneous type_
    * _1 = generic type_
    * _2 = audio capture_
    * _3 = audio render_
    * _4 = portable storage_
    * _5 = video capture_
    * _6 = image scanner_
    * _7 = location aware_
    * _8 = display_
    * _9 = mouse_
    * _10 = keyboard_
    * _11 = controller_
* **unsigned int displayIndex**
 * _denotes the index of this deviceStruct's corresponding displayStruct IFF its type is equal to 8, otherwise the value is defaulted to zero_
* **unsigned int controllerIndex**
 * _denotes the index of this deviceStruct's corresponding controllerStruct IFF its type is equal to 11, otherwise the value is defaulted to zero_

####Location
* **unsigned int panelLocation**
 * _for built in devices, such as laptop webcams, this value denotes the location of the device on the computer, supported values are:_
   * _0 = error/invalid/unknown_
    * _1 = front_
    * _2 = back_
    * _3 = top_
    * _4 = bottom_
    * _5 = left_
    * _6 = right_
* **bool inLid**
 * _true if device is located in the lid of the computer, false otherwise_
* **bool inDock**
 * _true if device is located in the dock of the computer, false otherwise_

####Usability
* **bool isEnabled**
 * _true if the device is presently enabled, false otherwise_
* **bool isDefault**
 * _true if the device is the default option for its device type, false otherwise_

####Names
* **std::wstring wName**
 * _name of the device, a string of "0" denotes a device with no valid name found_
* **std::wstring wID**
 * _unique ID of the device, a string of "0" denotes a device with no valid ID found_
* **std::wstring wIcon**
 * _path of the icon image of a device, a string of "0" denotes a device with no valid icon path found, currently unused_

###struct displayStruct
displayStruct holds additional information for a display device not normally found in a deviceStruct, but contains a pointer to a deviceStruct so that its location may be used for the list of deviceStructs found in [cylonStruct.](https://github.com/mindaptiv/Foster/wiki/Structures#struct-cylonstruct)

####Variables
####Parent
* **struct deviceStruct superDevice**
 * _The displayStruct's parent deviceStruct container_

####Rotation
* **unsigned int rotationPreference**
 * _the preferred rotation of the current app, supported values are:_
    * _0 = none_
     * _1 = landscape_
     * _2 = portrait_
     * _4 = flipped landscape_
     * _8 = flipped portrait_
* **unsigned int currentRotation**
 * _the current rotation of the primary monitor, supported values are:_
    * _0 = none_
     * _1 = landscape_
     * _2 = portrait_
     * _4 = flipped landscape_
     * _8 = flipped portrait_
* **unsigned int nativeRotation**
 * _the native rotation of the primary monitor, supported values are:_
    * _0 = none_
     * _1 = landscape_
     * _2 = portrait_
     * _4 = flipped landscape_
     * _8 = flipped portrait_

####Resolution
* **unsigned int resolutionScale**
 * _the current scale of the resolution in reference to the size of the primary monitor, supported values are:_
    * _0 = invalid/unknown/error_
     * _100 = 100%_
     * _120 = 120%_
     * _140 = 140%_
     * _150 = 150%_
     * _160 = 160%_
     * _180 = 180%_
     * _225 = presently unused but still a possible return value from Microsoft's API_
* **float32 logicalDPI**
 * _the logical dots per inch of the primary monitor_
* **float32 rawDPIX**
 * _the raw dots per inch across the width of the primary monitor_
* **float32 rawDPIY**
 * _the raw dots per inch across the height of the primary monitor_

####3D
* **bool isStereoscopicEnabled**
 * _true of stereoscopic 3D is enabled on the primary monitor, false otherwise_

###struct controllerStruct
controllerStruct acts as a container for holding specific information for a detected controller in a singular location.

####Variables
####Parent
* **struct deviceStruct superDevice**
 * _The corresponding deviceStruct for this controllerStruct_

####Player
* **unsigned in userIndex**
 * _The player number of the controller_

####Buttons
* **DWORD packetNumber**
 * _Used to track if changes to the controller have occurred between requests_
* **WORD buttons**
 * _Bit mask based on [Windows documentation](https://msdn.microsoft.com/en-us/library/windows/desktop/microsoft.directx_sdk.reference.xinput_gamepad(v=vs.85).aspx) that defines which buttons are currently being pressed_
* **BYTE leftTrigger**
 * _Value between 0 & 255 representing how far the left trigger is depressed_
* **BYTE rightTrigger**
 * _Value between 0 & 255 representing how far the right trigger is depressed_
* **SHORT thumbLeftX**
 * _Left thumbstick x-axis value between -32768 and 32767, a value of 0 is centered, negative values signify left, positive values signify right_
* **SHORT thumbRightX**
 * _Right thumbstick x-axis value between -32768 and 32767, a value of 0 is centered, negative values signify left, positive values signify right_
* **SHORT thumbLeftY**
 * _Left thumbstick y-axis value between 32768 and 32767, a value of 0 is centered, negative values signify down, positive values signify up_
* **SHORT thumbRightY**
 * _Right thumbstick y-axis value between 32768 and 32767, a value of 0 is centered, negative values signify down, positive values signify up_

###struct mouseStruct
mouseStruct stores a pooled set of data on the capabilities of all attached/detected mice.

####Variables
####Parent
* **struct deviceStruct superDevice**
 * _The corresponding "parent" deviceStruct for the mouseStruct_

####Properties
* **bool anyRightLeftSwapped**
 * _True if any of the attached mice have their left/right click buttons swapped, false otherwise_
* **bool anyVerticalWheelPresent**
 * _True if any of the attached mice have a vertical wheel, false otherwise_
* **bool anyHorizontalWheelPresent**
 * _True if any of the attached mice have a horizontal wheel, false otherwise_
* **unsigned int maxNumberOfButtons**
 * _The number of buttons found on the detected/attached mouse with the most buttons_