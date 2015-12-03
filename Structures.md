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
* [struct sensorStruct](github.com/mindaptiv/Foster/wiki/Structures#struct-sensorstruct)
* [struct storageStruct](github.com/mindaptiv/Foster/wiki/Structures#struct-storageStruct)


###struct cylonStruct
cylonStruct acts as a container for holding user profile information, system settings, and hardware specifications, and should be compatible with Foster, as well as any other libraries as part of [the Centurion project.](https://github.com/mindaptiv/Foster/wiki/About)

####Variables
####Time
* **uint32_t milliseconds**
 * _current milliseconds for local time_
* **uint32_t seconds**
 * _current seconds for local time_
* **uint32_t minutes**
 * _current minutes for local time_
* **uint32_t hours**
 * _current hours for local time, represented in 24 hour clock format_

####Date
* **uint32_t day**
 * _day of the week, supported values are:_
   * _1 = Sunday_
    * _2 = Monday_
    * _3 = Tuesday_
    * _4 = Wednesday_
    * _5 = Thursday_
    * _6 = Friday_
    * _7 = Saturday_
    * _0 = error/invalid/missing_
* **uint32_t date**
 * _today's date, 1-31_
* **uint32_t month**
 * _the current month, supported values are:
   * _0 = error/invalid/missing_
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
* **uint32_t year**
 * _the current year, valid responses are 1601 until the cows come home_

####Time Zone
* **uint32_t dst**
 * _denotes if time is current in DST mode, supported values are:_
   * _0 = standard time_
    * _1 = daylight time_ 
    * _otherwise = invalid_
* **int32 timeZone**
 * _time zone bias expressed in minutes +/- UTC_
* **std::string timeZoneName**
 * _standard abbreviation for time zone (EST, MST, etc.)_

####Processor
* **std::string architecture**
 * _architecture of the processor_
* **uint16_t processorLevel**
 * _placeholder for architecture-dependent processor level information provided by Windows_
* **uint32_t pageSize**
 * _page size utilized by processor, measured in bytes_
* **uint32_t processorCount**
 * _number of processors detected on the current machine_
* **uint32_t allocationGranularity**
 * _granularity for starting address where virtual memory can be allocated_
* **uintptr_t minAppAddress**
 * _lowest address in memory that an application can access_
* **uintptr_t maxAppAaddress**
 * _highest address in memory that an application can access_
* **uint64_t hertz**
 * _minimum supported value for processor speed measured in hertz_  

####Memory
* **uint64_t memoryBytes**
 * _the total amount of space in memory (measured in bytes) that the current app has access to_
* **uint32_t osArchitecture**
 * _operating system bit-level architecture, current supported values are:_
   * _32 = 32-bit OS_
    * _64 = 64-bit OS_
* **uint32_t lowMemory**
 * _denotes if the machine is running low on memory_
* **uint32_t threshold**
 * _the threshold, measured in bytes, that determines when the machine is running low on memory_
* **uint32_t bytesAvails**
 * _denotes the amount of memory that is currently available to use by the app_

####Account Picture
* **uintptr_t pictureLocation**
 * _address value of pointer to a container for the presently logged-in user's account picture_
* **std::string pictureType**
 * _gives the file extension of the picture variable, used for debugging purposes_
* **std::string picturePath**
 * _denotes the file path to user profile picture_

####Device Information
* **uint32_t installedDeviceCount**
 * _total number of installed devices detected_
* **uint32_t detectedDeviceCount**
 * _total number of currently detected devices_
* **uint32_t portableStorageCount**
 * _total number of currently attached portable storage devices_
* **uint32_t videoCount**
 * _total number of currently attached video capture devices_
* **uint32_t micCount**
 * _total number of currently attached audio capture devices_
* **uint32_t speakerCount**
 * _total number of currently attached audio rendering devices_
* **uint32_t locationCount**
 * _total number of currently attached location aware devices_
* **uint32_t scannerCount**
 * _total number of currently attached image scanning devices_
* **std::list<struct deviceStruct> detectedDevices**
 * _doubly linked list filled with nodes of type [deviceStruct](https://github.com/mindaptiv/Foster/wiki/Structures#struct-devicestruct), for holding all detected devices' metadata_
* **std::list<struct displayStruct> displayDevices**
 * _doubly linked list filled with nodes of type [displayStruct](https://github.com/mindaptiv/Foster/wiki/Structures#struct-displaystruct), for holding all detected displays' metadata_
* **std::list<struct controllerStruct> controllers**
 * _doubly linked list filled with nodes of type [controllerStruct](https://github.com/mindaptiv/Foster/wiki/Structures#struct-controllerstruct), for holding all detected controller's metadata_
* **std::list<struct sensorStruct> sensors**
 * _doubly linked list filled with nodes of type [sensorStruct](github.com/mindaptiv/foster/wiki/structures#struct-sensorstruct), for holding all detected sensor's metadata_
* **std::list<struct storageStruct> storages**
 * _doubly linked list filled with nodes of type [storageStruct](github.com/mindaptiv/foster/wiki/structures#struct-storagestruct), for holding all detected storage device metadata_
* **struct mouseStruct mice**
 * _holds pooled metadata for all detected mice in a singular container_

####Error
* **int32 error**
 * _bit mask for holding error-state flags_
 * _potential values incldue:_
  * _1 = failed to correctly synchronize data between the controllers and detectedDevices lists_
  * _2 = failed to correctly get the ID of a controllerStruct device_

###struct deviceStruct
deviceStruct acts as a container for holding specific information for a detected device in a singular location.

####Variables
####Type
* **uint32_t deviceType**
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
    * _12 = touchscreen_
    * _13 = touch pad_
    * _14 = trackball_
    * _15 = stylus_
    * _16 = position_
    * _17 = HID_
    * _18 = rumble_
    * _19 = sensor_
    * _20 = bluetooth radio_
    * _21 = physical_
    * _22 = printer_
    * _23 = hub_
    * _24 = communications data_
    * _25 = smart card_
    * _26 = content security_
    * _27 = personal healthcare_
    * _28 = billboard_
    * _29 = wireless phone_
* **uint32_t displayIndex**
 * _denotes the index of this deviceStruct's corresponding displayStruct IFF its type is equal to 8, otherwise the value is defaulted to zero_
* **uint32_t controllerIndex**
 * _denotes the index of this deviceStruct's corresponding controllerStruct IFF its type is equal to 11, otherwise the value is defaulted to zero_
* **uint32_t storageIndex**
 * _denotes the index of this deviceStruct's corresponding storageStruct IFF its type is equal to 4. otherwise the value is defaulted to zero_
* **uint32_t sensorIndex**
 * _denotes the index of this deviceStruct's corresponding sensorStruct IFF its type is equal to 19, otherwise the value is defaulted to zero_


####Location
* **uint32_t panelLocation**
 * _for built in devices, such as laptop webcams, this value denotes the location of the device on the computer, supported values are:_
   * _0 = error/invalid/unknown_
    * _1 = front_
    * _2 = back_
    * _3 = top_
    * _4 = bottom_
    * _5 = left_
    * _6 = right_
* **uint32_t inLid**
 * _true if device is located in the lid of the computer, false otherwise_
* **uint32_t inDock**
 * _true if device is located in the dock of the computer, false otherwise_
* **uint32_t orientation**
 * _the current rotation of the device, supported values are:_
  * _0 = no rotation_
  * _1 = landscape_
  * _2 = portrait_
  * _4 = flipped landscape_
  * _8 = flipped portrait_

####Usability
* **uint32_t isEnabled**
 * _true if the device is presently enabled, false otherwise_
* **uint32_t isDefault**
 * _true if the device is the default option for its device type, false otherwise_

####Names
* **std::string name**
 * _name of the device, a string of "0" denotes a device with no valid name found_
* **std::string id_string**
 * _unique ID of the device, a string of "0" denotes a device with no valid ID found_
* **uint32_t id_int**
 * _unique ID of the device in integer format_
* **uint32_t usb_bus**
 * _number of the USB bus the device is attached to_
* **uint32_t udev_deviceNumber**
 * _the udev number of the device_

###struct displayStruct
displayStruct holds additional information for a display device not normally found in a deviceStruct, but contains a pointer to a deviceStruct so that its location may be used for the list of deviceStructs found in [cylonStruct.](https://github.com/mindaptiv/Foster/wiki/Structures#struct-cylonstruct)

####Variables
####Parent
* **struct deviceStruct superDevice**
 * _The displayStruct's parent deviceStruct container_

####Rotation
* **uint32_t rotationPreference**
 * _the preferred rotation of the current app, supported values are:_
    * _0 = none_
     * _1 = landscape_
     * _2 = portrait_
     * _4 = flipped landscape_
     * _8 = flipped portrait_
* **uint32_t currentRotation**
 * _the current rotation of the primary monitor, supported values are:_
    * _0 = none_
     * _1 = landscape_
     * _2 = portrait_
     * _4 = flipped landscape_
     * _8 = flipped portrait_
* **uint32_t nativeRotation**
 * _the native rotation of the primary monitor, supported values are:_
    * _0 = none_
     * _1 = landscape_
     * _2 = portrait_
     * _4 = flipped landscape_
     * _8 = flipped portrait_

####Resolution
* **float resolutionScale**
 * _the current scale of the resolution in reference to the size of the primary monitor as a decimal multiplier_
* **float logicalDPI**
 * _the logical dots per inch of the primary monitor_
* **float rawDPIX**
 * _the raw dots per inch across the width of the primary monitor_
* **float rawDPIY**
 * _the raw dots per inch across the height of the primary monitor_
* **uint32_t horizontalResolution**
 * _the pixel count on the x-axis_
* **uint32_t verticalResolution**
 * _the pixel count on the y-axis_
* **uint32_t upperLeftX**
 * _the pixel value of the screen canvas created by combining all of the screens for the upper left x coordinate of the display_
* **uint32_t upperLeftY**
 * _the pixel value of the screen canvas created by combining all of the screens for the upper left y coordinate of the display_
* **float refreshRate**
 * _the refresh rate of the display measured in hertz_
* **void* driverData**
 * _driver data for the given display_
* **unsigned char* colorData**
 * _a buffer containing data on the color profile of the display_
* **unsigned int colorLength**
 * _the length of the buffer containing the colorData_

####3D
* **uint32_t isStereoscopicEnabled**
 * _true of stereoscopic 3D is enabled on the primary monitor, false otherwise_

###struct controllerStruct
controllerStruct acts as a container for holding specific information for a detected controller in a singular location.

####Variables
####Parent
* **struct deviceStruct superDevice**
 * _The corresponding deviceStruct for this controllerStruct_

####Player
* **uint32_t userIndex**
 * _The player number of the controller, numbered 0-3_
* **uint32_t id**
 * _The id number of the controller, identical to userIndex in a UWP context_

####Buttons
* **uint32_t packetNumber**
 * _Used to track if changes to the controller have occurred between requests_
* **uint16_t buttons**
 * _Bit mask based on [Windows documentation](https://msdn.microsoft.com/en-us/library/windows/desktop/microsoft.directx_sdk.reference.xinput_gamepad(v=vs.85).aspx) that defines which buttons are currently being pressed_
* **float leftTrigger**
 * _Value between 0 & 1.0 representing how far the left trigger is depressed_
* **float rightTrigger**
 * _Value between 0 & 1.0 representing how far the right trigger is depressed_
* **float thumbLeftX**
 * _Left thumbstick x-axis value between -1.0 and 1.0, a value of 0 is centered, negative values signify left, positive values signify right_
* **float thumbRightX**
 * _Right thumbstick x-axis value between -1.0 and 1.0, a value of 0 is centered, negative values signify left, positive values signify right_
* **float thumbLeftY**
 * _Left thumbstick y-axis value between -1.0 and 1.0, a value of 0 is centered, negative values signify down, positive values signify up_
* **float thumbRightY**
 * _Right thumbstick y-axis value between -1.0 and 1.0, a value of 0 is centered, negative values signify down, positive values signify up_

###struct mouseStruct
mouseStruct stores a pooled set of data on the capabilities of all attached/detected mice.

####Variables
####Parent
* **struct deviceStruct superDevice**
 * _The corresponding "parent" deviceStruct for the mouseStruct_

####Properties
* **uint32_t anyRightLeftSwapped**
 * _True if any of the attached mice have their left/right click buttons swapped, false otherwise_
* **uint32_t anyVerticalWheelPresent**
 * _True if any of the attached mice have a vertical wheel, false otherwise_
* **uint32_t anyHorizontalWheelPresent**
 * _True if any of the attached mice have a horizontal wheel, false otherwise_
* **uint32_t maxNumberOfButtons**
 * _The number of buttons found on the detected/attached mouse with the most buttons_

###struct storageStruct
storageStruct stores data specific to certain devices that are used for storage capabilities.

####Variables
####Parent
* **struct deviceStruct superDevice**
 * _The corresponding "parent" device for the storageStruct_

####Properties
* **std::string path**
 * _The path in the OS file system to the storage drive location._
* **uint64_t bytesAvails**
 * _The space free in the storage drive measured in bytes_
* **uint64_t totalBytes**
 * _The total size in bytes of the storage drive_
* **uint32_t isEmulated**
 * _If the storage drive is emulated, 0 for no/unknown, 1 for yes_

###struct sensorStruct

####Variables
####Parent
* **struct deviceStruct superDevice**
 * _The corresponding "parent" device for the sensorStruct_

####Properties
* **uint32_t minDelay**
 * _The minimum delay allowed between two events, measured in microseconds. This value may also be 0 if the sensor only returns new data when actively observing a change in its readings._
* **uint32_t type**
 * _The specific type of sensor this object holds data for, based on the Android mapping found [here](http://developer.android.com/reference/android/hardware/Sensor.html)._
* **uint32_t version**
 * _The release number of the given sensor._
* **std::string vendor**
 * _The name of the vendor for the given sensor._
* **std::string name**
 * _The name of the given sensor._
* **float power**
 * _The power drawn by the sensor, measured in mA_
* **float resolution**
 * _The resolution the scanner uses for scans_
* **uint32_t fifoMaxEventCount**
 * _The max number of events the sensor can have batched, a value of 0 indicates batch mode is not supported, this value is not guaranteed as other sensors may share the same batch space at run time_
* **uint32_t fifoReservedEventCount**
 * _Guaranteed minimum number of FIFO events for the sensor that can be batch_
* **std::string stringType**
 * _A string representation of the sensor's type_
* **uint32_t maxDelay**
 * _The delay between two sensor events measured in microseconds for the lowest frequency the given sensor cna operate with.  Used only for continuous and on-change sensors, and invalid when less than 1.
* **uint32_t reportingMode**
 * _The reporting mode for the given sensor, based on the Android mapping found [here](http://developer.android.com/reference/android/hardware/Sensor.html#getFifoMaxEventCount())_
* **uint32_t isWakeUpSensor**
 * _Denotes if the given sensor is a wake up sensor, 1 for yes, 0 for no/unknown_

##Foster.h
###Centurion::Tory
Centurion::Tory is a helper reference class designed to make asynchronous calls to UWP API and pass the returned values back to a cylonStruct later on in run time when the async jobs have concluded.  This prevents busy waiting on a bunch of tasks when populating the rest of a cylonStruct's fields. 

####Properties
* **property Platform::String^ CylonName**
 * _Forward facing, managed String object for holding the username of the current user_
* **property Platform::String^ NonRoamableId**
 * _Forward facing, managed String object for holding the non-roam-able id of the current user_
* **property Platform::Boolean InfoReady**
 * _Forward facing Boolean flag for denoting if the Tory object is ready to copy its info to a receiving cylonStruct_
* **property Platform::Boolean InfoCopied**
 * _Forward facing Boolean flag for denoting if the Tory object has already copied its info to a receiving cylonStruct_
* **property IRandomAccessStreamWithContentType^ PictureStream**
 * _Forward facing, managed stream object that contains the stream of the user's profile picture_
* **property uintptr_t PictureLocation**
 * _Forward facing address of the current user's profile picture in memory_

####Private
* **int nextUserNumber**
 * _Used for traversing the users retrieved in an asynchronous call_
* **Platform::String^ cylonName**
 * _private version of the CylonName property_
* **Platform::String^ nonRoamableId**
 * _private version of the NonRoamableId property_
* **Platform::Boolean infoReady**
 * _private version of the InfoReady property_
* **Platform::Boolean infoCopied**
 * _private version of the InfoCopied property_
* **IRandomAccessStreamWithContentType^ pictureStream_
 * _private version of the pictureStream property_
* **uintptr_t pictureLocation**
 * _private version of the PictureLocation property_

##Foster.cpp
###Gamepad State Tracking
####enum gamepadUpdatingState
* **STARTED**
 * _the code is ready to start tracking updates for controllerStructs_
* **REMOVED**
 * _a controllerStruct has been removed, but at least one (possibly unresponsive) remains attached_
* **ALL_REMOVED**
 * _all controllerStructs have been removed_

####Tracking Properties
* **bool controllersPurged**
 * _flag raised when the controllers list and all associated superDevice structs in the detectedDevices list have been erased_
* **uint32_t presentGamepadsAdded**
 * _the total amount of gamepads currently attached according to the Windows Gaming code, NOT The size of the controllers list_
* **gamepadUpdatingState gamepadState**
 * _an instance of the above enum used to track the current state of controller tracking_