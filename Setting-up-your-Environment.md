## Project Setup

Clone the [OpenVR SDK](https://github.com/ValveSoftware/openvr/) into a folder that you will be using for libraries, my folder structure goes like:

ExampleDriver
- source
- lib
- build
- project


Copy the *driver_sample.vcxproj* project file from *openvr/samples/driver_sample/* into your project folder, we will be using it as a base and just modifying a few things. Open it with VS and delete all of the .h and .cpp files because we will be adding our own. Right click the project and select *Properties* and with *All Configurations* and *x64* selected:

- Change the *Output Directory* to your chosen build directory
- Under *VC++ Directories* add the openvr *include* folder to the *Include Directories* box and the openvr *lib/win64/* to the *Library Directories* box
- Under *Linker->Input* add *openvr_api.lib* to the *Additional Dependencies* box. 

You can also add whatever other libraries/apis you will be using now as well.


## Debug Setup

Now we need to be able to test our driver and make sure it loads properly, check for any bugs, etc... SteamVR is very sensitive and will not start up without some sort of HMD connected so if you don't have a vive or a rift or some other compatible HMD we will need to use the supplied null driver.

Install SteamVR if you haven't already, navigate to *C:/Program Files (x86)/Steam/config/* and open or create a file called *steamvr.vrsettings* with your choice of text editor and paste the following in:

```json
{
   "driver_null" : {
      "enable" : true,
      "id" : "Null Driver",
      "renderHeight" : 1512,
      "renderWidth" : 1344,
      "secondsFromVsyncToPhotons" : 0.10000000149011612,
      "serialNumber" : "Null 4711",
      "windowHeight" : 480,
      "windowWidth" : 640,
      "windowX" : 100,
      "windowY" : 100
   },
   "steamvr" : {
      "forcedDriver" : "null",
      "mirrorViewGeometry" : "0 0 320 240"
   }
}
```
Now when you open SteamVR you should see a window on your screen with two side by side images of the vr world.

Next we need to create a folder hierarchy so that SteamVR can load our driver, navigate to *C:/Program Files (x86)/Steam/steamapps/common/SteamVR/drivers/* and create a new folder called *example* or whatever your dll file is called (mine is called driver_example.dll). 

Inside that folder create a *bin* folder and a *driver.vrdrivermanifest* file. Open said file and paste the following:
```json
{
	"alwaysActivate": true,
	"name" : "example",
	"directory" : "",
	"resourceOnly" : false
}
```
This is a file telling SteamVR some things about our driver, make sure the change "name" to be the name of your driver.

Inside the *bin* folder create a new folder(s) for the platform(s) you are targeting, *win32* for Windows x86, *win64* for Windows x64, and *osx32*, *linux32*, and *linux64* for their respective platforms. As this tutorial is specifically for windows x64, I will be using *win64* but it should be similar on the other platforms. 

Inside the *win64* folder we will put our compiled .dll file and any other accompanying .dlls that your project uses. Your driver .dll file must be named *driver_XXX.dll* where the X's are the same as the root folder we created just before, without the *driver_* part, SteamVR will not load your driver.

Our folder structure should look like this
- drivers
    - \<other driver folders\>
    - example
        - driver.vrdrivermanifest
        - bin
            - win64
                - driver_example.dll (which will be created next)


Now back in the VS project, create a cpp file called *dllmain.cpp* and open it, this will contain some code so we can tell if SteamVR is actually trying to load our driver, this is essentially the same as a *main()* function would be in a normal c or c++ program, but this gets run a few times not just at the start of the program. Paste or type the following into *dllmain.cpp*
```cpp
#include <windows.h>

BOOL APIENTRY DllMain(HMODULE hinstDLL, DWORD fdwReason, LPVOID lpvReserved)
{
	switch (fdwReason)
	{
	case DLL_PROCESS_ATTACH:
		MessageBoxA(NULL, "It works!", "Example Driver", MB_OK);
	case DLL_THREAD_ATTACH:
	case DLL_THREAD_DETACH:
	case DLL_PROCESS_DETACH:
		break;
	};
	return TRUE;
}
```
This will create a popup box when SteamVR attempts to load our driver. Compile and copy this file into our driver directory and open SteamVR. If you see the popup then you are ready to start making the actual driver. 

If you didn't it is probably something to do with the folder structure or otherwise, sometimes the error can be found by opening *C:\Program Files (x86)\Steam\logs\vrserver.txt* or *C:\Program Files (x86)\Steam\logs\vrmonitor.txt*

...
TODO: Starting SteamVR with VS Debugger

### ~~[[Tutorial 2 - Creating a Driver Factory|Creating a Driver Factory]]~~