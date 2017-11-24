# Setting up your Environment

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
