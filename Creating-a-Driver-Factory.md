We need a driver factory which is a function exported from our dll (able to be run from the outside) which returns pointers to the different interfaces our driver offers. Some drivers may only offer controller support (ie. razer hydra driver), some may be only a video output for a hmd (ie. null driver), and others maybe something completely different. In this example we are going to implement two tracked controllers with some buttons on each, and a tracked HMD with a simple window output. 

Start by making *driverFactory.cpp* and *driverFactory.h* files with the following code:

### driverFactory.h
```cpp
#pragma once

/*
	We wont be using any cryptography, DDE, RPC, etc.. so exclude these from the build process, not necessary but speeds up the build a bit
*/
#define WIN32_LEAN_AND_MEAN
#include <windows.h>

/*
	Obviously we need to include the openvr_driver.h file so we can do the stuff
*/
#include <openvr_driver.h>
#define HMD_DLL_EXPORT extern "C" __declspec(dllexport) 
using namespace vr;

/*
	Other helpful includes
*/
#include <vector>
#include <thread>
#include <chrono>

// Our driver factory function
HMD_DLL_EXPORT void* HmdDriverFactory(const char* pInterfaceName, int* pReturnCode);
```

### driverFactory.cpp
```cpp
#include "driverFactory.h"

HMD_DLL_EXPORT void *HmdDriverFactory(const char *pInterfaceName, int *pReturnCode)
{
	/*if (0 == strcmp(IServerTrackedDeviceProvider_Version, pInterfaceName))
	{
		return &server_driver;
	}
	if (0 == strcmp(IVRWatchdogProvider_Version, pInterfaceName))
	{
		return &watchdog_driver;
	}*/

	if (pReturnCode)
		*pReturnCode = VRInitError_Init_InterfaceNotFound;

	return NULL;
}
```

Now as per spec every driver must implement an *IServerTrackedDeviceProvider* and a *IVRWatchdogProvider* (which have been commented out above) so we will start with writing these. If you compile and run your driver now, you will be able to see in vrserver.txt:

```
Could not create interface in driver example from C:\Program Files (x86)\Steam\steamapps\common\SteamVR\drivers\example\bin\win64\driver_example.dll.
...
Unable to load driver example because of error VRInitError_Init_InterfaceNotFound(105). Skipping.
```

This is good! SteamVR is running our __HmdDriverFactory__ function and getting a return code.

As an aside, the name __HmdDriverFactory__ doesn't actually imply that a driver must implement a HMD, I think that it is just a remnant of naming before controllers were really a thing in VR and they keep it like that for backwards compatibility.

So, back to implementing those interfaces, an *IServerTrackedDeviceProvider* is the crux of our driver and is what will handle all of our passing data from our devices to SteamVR. Because it is an interface we must make a class and override all the functions it provides, start by making a *ServerDriver* class and extending *IServerTrackedDeviceProvider* as below:

### ServerDriver.h
```cpp
#pragma once

#include <openvr_driver.h>
using namespace vr;

class ServerDriver : public IServerTrackedDeviceProvider
{
public:
	ServerDriver();

	~ServerDriver();

	EVRInitError Init(IVRDriverContext *pDriverContext) override;

	void Cleanup() override;

	const char * const *GetInterfaceVersions() override;

	void RunFrame() override;

	bool ShouldBlockStandbyMode() override;
    
	void EnterStandby() override;

	void LeaveStandby() override;
	
private:
	static const char* const interfaces_[];
};
```
### ServerDriver.cpp
```cpp
#include "ServerDriver.h"

const char* const ServerDriver::interfaces_[] = {
	IServerTrackedDeviceProvider_Version,
	IVRWatchdogProvider_Version
};

ServerDriver::ServerDriver()
{
}

ServerDriver::~ServerDriver()
{
}

EVRInitError ServerDriver::Init(IVRDriverContext * pDriverContext)
{
	return EVRInitError::VRInitError_None;
}

void ServerDriver::Cleanup()
{
	// TODO
}

const char * const * ServerDriver::GetInterfaceVersions()
{
	return interfaces_;
}

void ServerDriver::RunFrame()
{
	// TODO
}

bool ServerDriver::ShouldBlockStandbyMode()
{
	return false;
}

void ServerDriver::EnterStandby()
{
}

void ServerDriver::LeaveStandby()
{
}
```

Now back in *driverFactory.h* we can add
```cpp
#include "ServerDriver.h"
...
static ServerDriver server_driver;
```
and from *driverFactory.cpp* uncomment the 
```cpp
if (0 == strcmp(IServerTrackedDeviceProvider_Version, pInterfaceName))
{
	return &server_driver;
}
```
part of our __HmdDriverFactory__ function, we can now return our server driver class. Compile and run this and see what the output from vrserver.txt is now.

If you get:
```
Loaded server driver example (IServerTrackedDeviceProvider_004) from C:\Program Files (x86)\Steam\steamapps\common\SteamVR\drivers\example\bin\win64\driver_example.dll
```
Then SteamVR is loading our server driver. As you can see SteamVR has picked up that we have only implemented a ServerTrackedDeviceProvider.

Next is setting up a watchdog driver. A watchdog driver is used to invoke steamvr when an event happens, say you plug your headset in, usually you'd only do that when you want to play a vr game, so a watchdog driver tells Steam to open SteamVR when it sees something happens. In our case we won't be using it for anything but it needs to be implemented as per spec so we will anyway. 

Create a *WatchdogDriver* class and extend *IVRWatchdogProvider* like so:
### WatchdogDriver.h
```cpp
#pragma once

#include <openvr_driver.h>
using namespace vr;

class WatchdogDriver : public IVRWatchdogProvider
{
public:
	WatchdogDriver();

	~WatchdogDriver();

	EVRInitError Init(IVRDriverContext *pDriverContext) override;

	void Cleanup() override;
};
```
### WatchdogDriver.cpp
```cpp
#include "WatchdogDriver.h"

WatchdogDriver::WatchdogDriver()
{
}

WatchdogDriver::~WatchdogDriver()
{
}

EVRInitError WatchdogDriver::Init(IVRDriverContext * pDriverContext)
{
	return EVRInitError::VRInitError_None;
}

void WatchdogDriver::Cleanup()
{
}
```

Add into *driverFactory*:
```cpp
#include "WatchdogDriver.h"
...
static WatchdogDriver watchdog_driver;
```
and uncomment the rest of __HmdDriverFactory__ so we return our watchdog driver.

Run SteamVR now and you should get the following output from vrserver.txt:
```
driver example implements interfaces IServerTrackedDeviceProvider_004 IVRWatchdogProvider_001 
...
Loaded server driver example (IServerTrackedDeviceProvider_004) from C:\Program Files (x86)\Steam\steamapps\common\SteamVR\drivers\example\bin\win64\driver_example.dll
```

Ok so we have the base of our driver being loaded into SteamVR now. You can remove the __MessageBoxA__ from *dllmain.cpp* if you want as we have made sure our driver works, but if at any point you want to debug some stuff, you can use that function again. Just bear in mind that it does block the main thread while the window is open so if possible open the box on another thread and delete the thread when the box closes manually or by using a smart pointer.

### ~~[Tutorial 3 - Adding configuration to our driver](404)~~