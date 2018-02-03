## Adding our HMD
Arguably the most integral part to a VR setup is the HMD (Head Mounted Display), it is what you see the games with, and it tracks your head movement. These headsets can either show up as another monitor in 'Extended Mode', or be hidden from windows and accessed through 'Direct Mode' which makes it quicker and less taxing to draw to. We will be using extended mode just due to the fact that we cannot use direct mode without talking to the graphics card companies and having them write it into the graphics drivers.

To have a valid HMD, we need to create a class that implements *ITrackedDeviceServerDriver* and *IVRDisplayComponent* as below:

### DummyHMD.h
```cpp
#pragma once

#include <openvr_driver.h>
using namespace vr;

class DummyHMD : public ITrackedDeviceServerDriver, public IVRDisplayComponent
{
public:
	DummyHMD();
	DummyHMD(std::string serial, DriverPose_t initial_pose);
	~DummyHMD();
	virtual void updateHMDPose(DriverPose_t new_pose);
	virtual uint32_t getObjectID();

	// Inherited via ITrackedDeviceServerDriver
	virtual EVRInitError Activate(uint32_t unObjectId) override;
	virtual void Deactivate() override;
	virtual void EnterStandby() override;
	virtual void * GetComponent(const char * pchComponentNameAndVersion) override;
	virtual void DebugRequest(const char * pchRequest, char * pchResponseBuffer, uint32_t unResponseBufferSize) override;
	virtual DriverPose_t GetPose() override;

	// Inherited via IVRDisplayComponent
	virtual void GetWindowBounds(int32_t * pnX, int32_t * pnY, uint32_t * pnWidth, uint32_t * pnHeight) override;
	virtual bool IsDisplayOnDesktop() override;
	virtual bool IsDisplayRealDisplay() override;
	virtual void GetRecommendedRenderTargetSize(uint32_t * pnWidth, uint32_t * pnHeight) override;
	virtual void GetEyeOutputViewport(EVREye eEye, uint32_t * pnX, uint32_t * pnY, uint32_t * pnWidth, uint32_t * pnHeight) override;
	virtual void GetProjectionRaw(EVREye eEye, float * pfLeft, float * pfRight, float * pfTop, float * pfBottom) override;
	virtual DistortionCoordinates_t ComputeDistortion(EVREye eEye, float fU, float fV) override;

private:
	uint32_t object_id_;
	std::string serial_;

	int window_width_ = 1920;
	int window_height_ = 1080;
	int window_x_ = 1080;
	int window_y_ = 0;
	int separation_ = 75;

	DriverPose_t hmd_pose_;
};


```
### DummyHMD.cpp
```cpp
#include "DummyHMD.h"

DummyHMD::DummyHMD() 
{

}

DummyHMD::DummyHMD(std::string serial, DriverPose_t initial_pose):
	serial_(serial),
	hmd_pose_(initial_pose)
{
}

DummyHMD::~DummyHMD()
{
}

void DummyHMD::updateHMDPose(DriverPose_t new_pose)
{
	hmd_pose_ = new_pose;
}

uint32_t DummyHMD::getObjectID()
{
	return object_id_;
}

EVRInitError DummyHMD::Activate(uint32_t unObjectId)
{
	object_id_ = unObjectId;
	PropertyContainerHandle_t prop_handle = VRProperties()->TrackedDeviceToPropertyContainer(object_id_);
	VRProperties()->SetFloatProperty(prop_handle, Prop_UserIpdMeters_Float, 0.065f);
	VRProperties()->SetFloatProperty(prop_handle, Prop_UserHeadToEyeDepthMeters_Float, 0.f);
	VRProperties()->SetFloatProperty(prop_handle, Prop_DisplayFrequency_Float, 90.f);
	VRProperties()->SetFloatProperty(prop_handle, Prop_SecondsFromVsyncToPhotons_Float, 0.1f);
	VRProperties()->SetUint64Property(prop_handle, Prop_CurrentUniverseId_Uint64, 2);

	hmd_pose_.poseIsValid = true;
	hmd_pose_.result = TrackingResult_Running_OK;
	hmd_pose_.deviceIsConnected = true;

	hmd_pose_.qWorldFromDriverRotation = { 1, 0, 0, 0 };
	hmd_pose_.qDriverFromHeadRotation = { 1, 0, 0, 0 };

	return EVRInitError::VRInitError_None;
}

void DummyHMD::Deactivate()
{
}

void DummyHMD::EnterStandby()
{
}

void * DummyHMD::GetComponent(const char * pchComponentNameAndVersion)
{
	if (0 == strcmp(pchComponentNameAndVersion, vr::IVRDisplayComponent_Version))
	{
		return (vr::IVRDisplayComponent*)this;
	}

	return NULL;
}

void DummyHMD::DebugRequest(const char * pchRequest, char * pchResponseBuffer, uint32_t unResponseBufferSize)
{
	if (unResponseBufferSize >= 1)
		pchResponseBuffer[0] = 0;
}

DriverPose_t DummyHMD::GetPose()
{
	return hmd_pose_;
}

void DummyHMD::GetWindowBounds(int32_t * pnX, int32_t * pnY, uint32_t * pnWidth, uint32_t * pnHeight)
{
	*pnX = window_x_;
	*pnY = window_y_;
	*pnWidth = window_width_;
	*pnHeight = window_height_;
}

bool DummyHMD::IsDisplayOnDesktop()
{
	return true;
}

bool DummyHMD::IsDisplayRealDisplay()
{
	return false;
}

void DummyHMD::GetRecommendedRenderTargetSize(uint32_t * pnWidth, uint32_t * pnHeight)
{
	*pnWidth = window_width_;
	*pnHeight = window_height_;
}

void DummyHMD::GetEyeOutputViewport(EVREye eEye, uint32_t * pnX, uint32_t * pnY, uint32_t * pnWidth, uint32_t * pnHeight)
{
	*pnY = 0;
	*pnWidth = (window_width_ / 2) - separation_;
	*pnHeight = window_height_;

	if (eEye == Eye_Left)
	{
		*pnX = separation_;
	}
	else
	{
		*pnX = window_width_ / 2;
	}
}

void DummyHMD::GetProjectionRaw(EVREye eEye, float * pfLeft, float * pfRight, float * pfTop, float * pfBottom)
{
	*pfLeft = -1.0;
	*pfRight = 1.0;
	*pfTop = -1.0;
	*pfBottom = 1.0;
}

DistortionCoordinates_t DummyHMD::ComputeDistortion(EVREye eEye, float fU, float fV)
{
	vr::DistortionCoordinates_t oDistortion{};
	oDistortion.rfBlue[0] = fU;
	oDistortion.rfBlue[1] = fV;
	oDistortion.rfGreen[0] = fU;
	oDistortion.rfGreen[1] = fV;
	oDistortion.rfRed[0] = fU;
	oDistortion.rfRed[1] = fV;
	return oDistortion;
}
```

As you can see, a HMD is similar to our controller in the fact that they both implement *ITrackedDeviceServerDriver*, but that's where the similarities end. 

__GetWindowBounds__ passes in some pointers which we have to modify to tell SteamVR where and how big on the desktop the compositor window should be. In this class I've placed the variables into the private section and you can modify these to suit your monitor or HMD, or extend it with some OS specific functions to figure out where your HMD monitor is at runtime. The values I've set will place a 1920x1080 window to the right of your 1920x1080 main monitor. To work out the values for your setup, open the resolution settings and drag your HMD or 2nd monitor around and you should see a small box with an x and y value. These are the values you need to put in here. If you compile your driver and your screen flickers then the compositor window goes red, changing these values may be a fix for that.

__IsDisplayOnDesktop__ and __IsDisplayRealDisplay__ are parameters passed to the compositor. I'm not 100% sure what each actually mean, but if your compositor goes red and you are certain your x, y, width, and height values are correct, changing these around may fix that too.

__GetRecommendedRenderTargetSize__ is also used by the compositor to tell how big to render the output.

__GetEyeOutputViewport__ tells the compositor where to render the left and right eyes in the compositor window. I had some problems with my images not lining up and seeing double all the time when I was first building my headset, and changing the separation variable seemed to fix it.

__GetProjectionRaw__ and __ComputeDistorion__ I think is used for warping the image if you have some really thick lenses but I'm not sure.

And as always, compile your driver to make sure you have not made any errors.

## Exposing our DummyHMD to SteamVR

Similarly to our controllers, we need to tell SteamVR that we have a tracked HMD available to use. Start by adding the following to your *ServerDriver.h* file:
```cpp
#include "DummyHMD.h"

...
private:
	DummyHMD hmd;
```

and in our *ServerDriver*'s __init__ function, we need to tell SteamVR that we have a HMD, using the existing pose from our controllers as the initial pose for our HMD like so:
```
EVRInitError ServerDriver::Init(IVRDriverContext * pDriverContext)
{
...
DriverPose_t test_pose = {0}; // From our existing controller setup
...

	hmd = DummyHMD("dummy_hmd", test_pose);
	VRServerDriverHost()->TrackedDeviceAdded("dummy_hmd", vr::TrackedDeviceClass_HMD, &hmd);

...
}
```

And to give our headset some up and down motion, in the *ServerDriver*'s __RunFrame__ function, we will add the following just under the __right_pose__ section:
```cpp
void ServerDriver::RunFrame()
{
...
{
		DriverPose_t hmd_pose = hmd.GetPose();
		DriverPose_t hmd_previous = hmd_pose;
		hmd_pose.vecPosition[1] = 0.5 * -std::sin(angle);
		hmd_pose.vecVelocity[1] = (hmd_pose.vecPosition[1] - hmd_previous.vecPosition[1]) * 1000 / std::max((int)deltaTime.count(), 1);
		hmd.updateHMDPose(hmd_pose);
		VRServerDriverHost()->TrackedDevicePoseUpdated(hmd.getObjectID(), hmd.GetPose(), sizeof(DriverPose_t));
	}
}
```
Finally, now that you have a HMD in your driver, you can remove the Null Driver from the steamvr.vrsettings "forcedDriver" property, and the "driver_null" property list, and if everything worked correctly and your values were correct, you should see the vr monitor window with two controllers and one HMD and your secondary monitor should now be displaying either the gray void, or SteamVR Home depending on your settings.

That concludes the basic tutorial, I am planning to release some extra tutorials on adding dummy Vive trackers or how to render to your own window and bypass the compositor completely in the future, but if you have any other suggestions for things to add please make an issue and I'll take a look.