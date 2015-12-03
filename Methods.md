# Methods
## Foster.cpp
* [Producers](https://github.com/mindaptiv/Foster/wiki/Methods#producers)
* [Builders](https://github.com/mindaptiv/Foster/wiki/Methods#builders)
* [Encoding](https://github.com/mindaptiv/Foster/wiki/Methods#encoding)
* [Kernel](https://github.com/mindaptiv/Foster/wiki/Methods#kernel)
* [Debugging](https://github.com/mindaptiv/Foster/wiki/Methods#debugging)
* [Tory Helper Class](https://github.com/mindaptiv/Foster/wiki/Methods#tory)
* [Updaters](https://github.com/mindaptiv/Foster/wiki/Methods#updaters)
* [Listeners](https://github.com/mindaptiv/Foster/wiki/Methods#listeners)

### Producers
Producer functions make calls to UWP and supported Win32 API's to get relevant system, user and hardware information.  After retrieving this information, these functions format and store the data in a given cylonStruct.
* **void produceUsername(struct cylonStruct& tf)**
 * This function calls the Windows UserInformation GetDisplayNameAsync() method to retrieve the username of the current logged in user.  To allow rapid refreshes of a cylonStruct, a blocking loop prevents the function from proceeding until the asynchronous response has replied with a result.  Finally, the function converts the result into a wstring and stores it in the provided cylonStruct.

* **void produceTimeZone(struct cyclonStruct& tory)**
 * This function calls the Windows method GetTimeZoneInformation, and stores the received bias and time zone names in the given cylonStruct.  Additionally, a conversion is done on the DWORD result of the GetTimeZoneInformation call, and the result is stored as the dst member variable of the cylonStruct.

* **void produceDateTime(struct cylonStruct& tory)**
 * This function calls the Windows method GetLocalTime, and stores the resulting responses for hours, minutes, seconds, milliseconds, day, date, month, and year in the provided cylonStruct.

* **void produceDeviceName(struct cylonStruct& tory)**
 * This function calls a Windows socket WSAStartup, and makes a request for the host's name via gethostname.  After receiving the host name, WSACleanup() is called.  The method then converts the host name to a wstring and stores it in the provided cylonStruct.

* **void produceProcessorInfo(struct cylonStruct& tf)**
 * This function calls the Windows GetNativeSystemInfo method and fills a local SYSTEM_INFO struct.  The cylonStruct's processor architecture variable is set via an if-else interpretation of that object's wProcessorArchitecture enum.  Additionally, the cylonStruct's pageSize, minAppAddress, maxAppAddress, processorCount, and allocationGranularity are all gleaned from the SYSTEM_INFO object.

* **void produceMemoryInfo(struct cylonStruct& tf)**
 * Due to constraints on UWP, this function checks for the presence of the IsWow64Process() function in the Kernel32.lib (traditionally unaccessible by WinRT apps).  If the Kernel function is not located, the given cylonStruct's architecture is set to 32-bit and a minimum RAM of 1GB.  If the function is located, a call is made using the current process.  If the value returned is true, the architecture is set to 64-bit, otherwise it defaults to 32-bit.  WARNING: the above calls use a workaround utilizing the GetKernelModule() method detailed further down in this page, use of this code may result in a rejected submission from the Windows Store for your app, use at your own discretion.  
 * The remaining code in this method IS safe to use though.
 * New additions for UWP/Windows 10 have the method grab an AppMemoryReport via GetAppMemoryReport() in the MemoryManager namespace.  While other flavors of Centurion (Saul, Ellen, etc.) use the memoryBytes field for how much RAM is installed, Foster has to compromise with the OS rules for UWP apps, and instead sets the memoryBytes field equal to the TotalCommitLimit (measured in bytes) from the report.  A lowMemory constant is hard coded (for example, 0.99, though you can change this line to fit your own needs), and then used with the memoryBytes field to calculate the threshold field of the provided cylonStruct.  The bytesAvails field of the cylonStruct is calculated using the difference between the TotalCommitLimit and the report's TotalCommitUsage fields.  Finally, the cylonStruct's lowMemory field is calculated using the bytesAvails and memoryBytes fields.

* **void produceAccountPicture(struct cylonStruct& tf)**
 * In UWP, retrieving account profile image data is an asynchronous process, to avoid busy waiting, the majority of the code has been relocated into a helper class.  For now, the only field of the provided cylonStruct that is changed by this method is setting the pictureType field to ".png"

* **void produceDeviceTypeInformation(struct cylonStruct& tf, std::string type)**
 * This function retrieves a DeviceInformationCollection^ object like the previous method, but can filter results based on type (video capture, audio capture, audio render, image scanner, location aware, portable storage device, or all, where all recreates the results of the previous method).  It then creates a deviceStruct object for each device in the collection and stores it in the master device list of the given cylonStruct.

* **void produceDeviceTypesInformation(struct cylonStruct& tf)**
 * This function calls produceDeviceTypeInformation for video capture, audio capture, audio render, location aware, portable storage, and image scanning devices.  Following this it calls the additional producers for display, mouse, keyboard, and controller devices before finally updating the cylonStruct's detectedDevices count to be the size of the master device's list.

* **void produceDisplayInformation(struct cylonStruct& tf)**
 * This function creates a new instance of a displayStruct (for storing the metadata of the primary display device) using the Windows DisplayInformation class, and creates an additional "parent" deviceStruct to represent the displayStruct within the master list of devices.  The deviceStruct's displayIndex value is set to the current size of the display devices list of the provided cylonStruct, and then both of the created structures are stored within the appropriately typed lists of the cylonStruct.

* **void produceMouseInformation(struct cylonStruct& tf)**
 * This function creates a new instance of a mouseStruct (for storing the metadata of all the available mice for the current machine) using the Windows MouseCapabilities class, and creates an additional "parent" deviceStruct to represent the mouseStruct in the master list of devices.  The deviceStruct is then inserted into the devices list for the provided cylonStruct.

* **void produceKeyboardInformation(struct cylonStruct& tf)**
 * This function creates a new deviceStruct and stores it in the master devices list, but only if a keyboard is found via the Windows KeyboardCapabilities class.

* **void produceControllerInformation(struct cylonStruct& tf)**
 * This function iterates over all possible values of userIndex for XInput, ranging from 0 to XUSER_MAX_COUNT.  For each index, XInputGetState() is called.  If the result is successful for that index, a controllerStruct is created and filled with the appropriate metadata from the provided XINPUT_STATE object, as well as a "parent" deviceStruct to represent the controller in the master devices list for the given cylonStruct.  The deviceStruct's controllerIndex is set to the size of the controllers list for the cylonStruct, and then both objects are inserted into the appropriate lists.  Warning: this XInput style has thrown exceptions in testing when controllers are disconnected in ascending order (i.e., player 1 disconnects before player 2).  For a safer approach, please use the produceGamepadInformation() method instead.

* **void produceGamepadInformation(struct cylonStruct& tf)**
 * This method begins by setting the gamepad tracking enum "gamepadState", declared in Foster.cpp, to STARTED, defaulting the presentGamepadsAdded int to 0, and lowering the controllersPurged flag.  New event handlers are added for when a Gamepad object is removed or added to the computer at runtime (see OnGamepadAdded/Removed for more info).  The method then iterates over the size of the Gaming::Gamepads field, and retrieves a reading for every value over the range of that value.  deviceStruct and controllerStruct objects are then built, and placed into their respective lists in the given cylonStruct.  Finally, the lists are synchronized with each other and the method returns.

* **void produceLog(struct cylonStruct& tf)**
 * This method prints out a detailed report of all of the metadata for a given cylonStruct, and its associated device lists.

* **void produceTory(struct cylonStruct& tf)**
 * This function calls all other producer functions on a given cylonStruct, excluding produceLog() (commented out but can be re-enabled for debugging purproses) and produceControllerInformation() (replaced by produceGamepadInformation() in produceDeviceTypes()).


### Builders
Builder functions are similar to constructors.  They call various producers to create an object, and then return the fully formed structure for consumption by another method.
* **struct cylonStruct buildTory()**
 * This function acts similar to a constructor for a cylonStruct.  The struct is initialized and then filled many of the above [producer methods](https://github.com/mindaptiv/Foster/wiki/Methods#producers), finally returning the new cylonStruct.

* **struct deviceStruct buildDevice(Windows::Devices::Enumeration::DeviceInformation^ deviceInfo, unsigned int deviceType)**
 * This function acts similar to a constructor for a deviceStruct.  If the provided type is for a display, mouse, keyboard, or controller, a short if clause creates a "default" definition for these device types, and then returns immediately.  Otherwise, the provided deviceInfo object is probed and any metadata retrieved is stored before returning the new struct.  Fields that are not used in the UWP context of the Centurion project (like vendorID) are set to a default.

* **struct deviceStruct buildDevice(uint32_t userIndex)**
 * This function also builds a deviceStruct, but only to act as a parent superDevice for a controllerStruct.  The name is hardcoded as `"XINPUT CONTROLLER #" + userIndex`, the device id fields are set to the value of usderIndex, and a check is run to determine if the controller belongs to player 1 to set the userIndex field.  All other fields are set to default values.

* **struct controllerStruct buildController(struct deviceStruct superDevice, XINPUT_STATE state, DWORD userIndex)**
 * This function acts similar to a constructor for a controllerStruct.  It initializes a new controllerStruct, and then populates that struct with acquired values for the provided userIndex, superDevice, and state objects (normalizing the state values to match the mappings and value ranges used in Cylon.h) before finally returning the new struct.  Warning: this builder is meant to be used with the outdated XINPUT-based produceControllerInformation(), for a safer builder method use the below builder-

* **struct controllerStruct buildController(struct deviceStruct superDevice, uint32_t userIndex, GamepadReading buttons)**
 * This function creates a controllerStruct, populates it with the trigger/axes values supplied in the buttons argument, as well as setting the id, userIndex, and superDevice fields from the remaining arguments.  The controllerStruct's buttons mask is zeroed out and then updateControllerState() is called on the controller and provided buttons argument to set the structs mask before returning the completed struct.

* **struct buildDisplay(struct deviceStruct superDevice, Windows::Graphics::Display::DisplayInformation^ displayInformation)**
 * This function acts similar to a constructor for a displayStruct.  It initializes a new displayStruct, and then populates that struct with acquired values for the provided superDevice and displayInformation objects before finally returning the new struct.

* **struct buildStorage(Windows::Devices::Enumeration::DeviceInformation^ deviceInfo, struct deviceStruct superDevice)**
 * This function acts similar to a constructor for a storageStruct.  It initializes a new storageStruct, and then populates that struct with acquired values from the provided superDevice and deviceInfo objects before finally returning the new struct.  Fields that are unavailable in a UWP context are set to a default value.

### Encoding
* **std::string utf8_encode(const std::wstring &wstr)**
 * This function converts a given wstring to a utf8 encoded std::string. [Via tfinniga at stackoverflow.](http://stackoverflow.com/a/3999597)

* **std::wstring utf8_decode(const std::string &str)**
 * This function converts a given string to a wstring. [Via tfinniga at stackoverflow.](http://stackoverflow.com/a/3999597)

### Kernel
* **HMODULE GetKernelModule()**
 * This function allows produceMemoryInformation() to access Kernel32.lib from the UWP context.  For more information, please see the [Ted's Blog](https://tedwvc.wordpress.com/2013/07/19/finding-the-kernel32-dll-module-handle-in-a-windows-store-app-using-approved-apis/) article on how this method works.  This method MAY not pass Windows Store submissions, so use at your own discretion.

### Debugging
* **void debug(wstring str)**
 * This function takes a wstring and prints it to the console utilizing a wostringstream and the MS OutputDebugStringW method.

### Tory
These methods reside in the Centurion::Tory namespace and are member methods of the Tory helper class used for getting some of the asynchronously returned data from certain UWP calls for use with a cylonStruct.  Tory also has basic constructor, getter and setter methods (for every property) that are defined in the Foster header.

* **void Centurion::Tory::grabUserInfo()**
 * This method starts by creating a task to call FindAllAsync() from the User namespace.  Upon completion, the returned value is stored in an IVectorView<User^>^ object.  A vector of type task<Object^> is created for the size of the IVectorView, and then transformed into an array of type User^.  A new task is created to retrieve the Display_Name property of the User^ object via its GetPropertyAsync() method.  When all tasks are completed, the display name is converted to a String^ using safe_cast from the results of the asynchronous operation.  If the display name is found to be empty, the CylonName, NonRoamableId, PictureStream and PictureLocation fields of the calling Tory object are all set to default values, and the InfoReady flag is raised.  Otherwise, the display name is stored in the Tory object's CylonName field, the NonRoamableId value is copied to the Tory's field of the same name, and an attempt is made to retrieve a User^ object from that nonroamable value.  If the User^ attempt does not result in a null pointer, a task is created to get the user's picture using GetPictureAsync for the size 64x64 (though this can be changed to your needs using the desired size given in the UserPictureSize enum in the Windows API).  The result is stored in an IRandomAccessStreamReference^.  If the stream reference is not null, a task is called to OpenReadAsync() on the stream.  Otherwise, a nullptr is created as the result of the stream reference task in place of an IRandomAccessStreamWithContentType^.  If the stream w/ content type object is not null, the calling Tory's PictureStream field is set to the value of the stream, the PictureLocation field is set to the address of the stream, and the InfoReady flag is raised.  Otherwise, the Picture fields of the calling Tory are set to default values and the InfoReady flag is also raised.  If the attempt to retrieve the User^ object from the NonRoamableId value resulted in a nullptr, the Picture values are also set to default values, and the InfoReady flag is raised.  

### Updaters
* **void syncTory(struct cylonStruct& tf, Centurion::Tory^ tory)**
 * This method checks if the InfoReady flag of the provided Tory argument is raised, and that the InfoCopied flag is still lowered.  If these conditions are both true, the cylonStruct copies data from the Tory argument to populate its pictureLocation and username fields.  The cylonStruct then has a custom path built for it using the newly retrieved username data for its picturePath field.  Finally, the Tory InfoCopied flag is raised.

* **void updateFoster(struct cylonStruct& tf, Centurion::Tory^ tory)**
 * This method can be called in a update loop for your main app to get newer information into the cylonStruct.  It will attempt to synchronize the cylonStruct and a helper Tory object to get user information (if it has not done so already), as well as get new information for the system memory, time, date, and gamepad states.

* **void updateControllerState(struct controllerStruct& controller, GamepadReading buttons)**
 * This method parses a GamepadReading object, and then updates the trigger, axis, and button fields of the provided controllerStruct to match the data found in the reading.

* **void updateController(struct cylonStruct& tf)**
 * This method attempts to grab an XINPUT_STATE for all possible attached gamepads.  If a gamepad is found in the provided cylonStruct's controllers lists with a matching userIndex value, a found flag is raised, and the state of the controllerStruct is updated to match the data for the axes, triggers, and buttons provided by the XINPUT_STATE object.  If no matching gamepad is found in the controllers list, a new deviceStruct and controllerStruct are created, placed in the appropriate lists of the cylonStruct, and the lists are synchronized.  If no state object is retrieved on a given user index value, the controllers list is iterated over to remove any controllers that may have disconnected since the last update.  If a match is found (based on the userIndex field), the method also iterates over the detectedDevices lists of the cylonStruct to find the matching superDevice, and both structs are erased from their respective lists.  Warning: this method uses the legacy XINPUT namespace, and can cause app-breaking exceptions.  For a safer updater for your controllerStructs, please use updateGamepadInformation().

* **void updateGamepadInformation(struct cylonStruct& tf)**
 * This method checks the status of the gamepadState enum declared in Foster.cpp to see if a controller was either removed or if all were removed. If either condition is true as well as the controllersPurged flag being false, the method raises that flag to true, clears the controllers list of the cylonStruct, and erases any deviceStructs in detectedDevices that are of CONTROLLER_TYPE.  If the method determines that the gamepadState enum is set to STARTED, it iterates over the size of the Gamepads value in the Gamepad namespace, and prepares a found flag.  A GamepadReading is also retrieved for each possible index value.  The code then iterates over the controllers list and, for matching userIndexes, raises the found flag, and updates the controllerStruct using the udpateControllerState() method.  If the found flag is never raised, a new deviceStruct and controllerStruct are created and inserted into the appropriate lists of the cylonStruct, and the lists are synchronized. 

### Listeners

* **void OnGamepadAdded(_In_ Object^ sender, _In_ Gamepad^ gamepad)**
 * This method fires whenever the Windows Gaming Input namespace detects a gamepad has been attached to the current machine.  The call increments the presentGamepadsAdded value declared in Foster.cpp, and checks the value and state of gamepadState.  If the total count is now 1, and the state was ALL_REMOVED, the state is changed to STARTED and the controllersPurged flag is lowered, signaling that the Windows API now recognizes that controllers are available.

* **void OnGamepadRemoved(_In_ Object^ sender, _In_ Gamepad^ gamepad)**
 * This method fires whenever the Windows Gaming Input namespace detects a gamepad has been removed from the current machine.  The call decrements the presentGamepadsAdded value declared in Foster.cpp, and checks the value to determine the next state.  If the value remains greater than zero, the gamepadState enum is set to REMOVED, since gamepads that are removed in certain orders become unresponsive (i.e., if you have 2 controllers attached, and player 1 disconnects, the code still detects 1 controller, but that controller becomes unresponsive, this is why an effort was made to shift away from XINPUT as cases like these would cause the code to throw an exception).  If the presentGamepadsAdded value is found to be 0, the gamepadState value is set to ALL_REMOVED.