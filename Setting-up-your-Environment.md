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

...
