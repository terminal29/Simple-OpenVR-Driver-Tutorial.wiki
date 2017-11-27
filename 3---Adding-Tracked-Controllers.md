## Writing the DummyController class

Now we are going to add some controllers to our driver. In this tutorial we will be adding only two but you can expand this to include as many as you want fairly easily.

First we need to create a class for a Controller that implements  *ITrackedDeviceServerDriver* and *IVRControllerComponent*. I will be calling it *DummyController* but feel free to call it whatever you want. Write the following into your *DummyController* class:

### DummyController.h
```cpp
#pragma once

#include <openvr_driver.h>
using namespace vr;

class DummyController : public ITrackedDeviceServerDriver, public IVRControllerComponent
{
public:
	DummyController();

	DummyController(std::string serial, bool side, DriverPose_t initial_pose, VRControllerState_t initial_state);

	virtual ~DummyController();

	virtual void updateControllerState(VRControllerState_t new_state);

	virtual void updateControllerPose(DriverPose_t new_pose);

	virtual uint32_t getObjectID();

	/*
		Inherited from ITrackedDeviceServerDriver:
	*/

	EVRInitError Activate(uint32_t unObjectId) override;

	void Deactivate() override;

	void EnterStandby() override;

	void *GetComponent(const char* pchComponentNameAndVersion) override;

	void DebugRequest(const char* pchRequest, char* pchResponseBuffer, uint32_t unResponseBufferSize) override;

	DriverPose_t GetPose() override;

	/* 
		Inherited from IVRControllerComponent:
	*/

	VRControllerState_t GetControllerState() override;

	bool TriggerHapticPulse(uint32_t unAxisId, uint16_t usPulseDurationMicroseconds) override;

private:
	VRControllerState_t controller_state_;

	DriverPose_t controller_pose_;

	uint32_t object_id_;

	std::string serial_;

	bool side_;
};
```

### DummyController.cpp
```cpp
#include "DummyController.h"

DummyController::DummyController()
{
}

DummyController::DummyController(std::string serial, bool side, DriverPose_t initial_pose, VRControllerState_t initial_state) :
	serial_(serial),
	side_(side),
	controller_pose_(initial_pose),
	controller_state_(initial_state)
{
}

DummyController::~DummyController()
{
}

void DummyController::updateControllerState(VRControllerState_t new_state)
{
	controller_state_ = new_state;
}

void DummyController::updateControllerPose(DriverPose_t new_pose)
{
	controller_pose_ = new_pose;
}

uint32_t DummyController::getObjectID()
{
	return object_id_;
}

VRControllerState_t DummyController::GetControllerState()
{
	return controller_state_;
}

bool DummyController::TriggerHapticPulse(uint32_t unAxisId, uint16_t usPulseDurationMicroseconds)
{
	return false;
}

EVRInitError DummyController::Activate(uint32_t unObjectId)
{
	object_id_ = unObjectId;

	PropertyContainerHandle_t prop_handle = VRProperties()->TrackedDeviceToPropertyContainer(unObjectId);

	VRProperties()->SetBoolProperty(prop_handle, vr::Prop_WillDriftInYaw_Bool, false);
	VRProperties()->SetBoolProperty(prop_handle, vr::Prop_DeviceIsWireless_Bool, true);
	VRProperties()->SetBoolProperty(prop_handle, vr::Prop_HasControllerComponent_Bool, true);

	if (side_) {
		VRProperties()->SetInt32Property(prop_handle, vr::Prop_ControllerRoleHint_Int32, ETrackedControllerRole::TrackedControllerRole_RightHand);
	}else {
		VRProperties()->SetInt32Property(prop_handle, vr::Prop_ControllerRoleHint_Int32, ETrackedControllerRole::TrackedControllerRole_LeftHand);
	}

	VRProperties()->SetInt32Property(prop_handle, vr::Prop_Axis0Type_Int32, vr::k_eControllerAxis_TrackPad);
	VRProperties()->SetInt32Property(prop_handle, vr::Prop_Axis1Type_Int32, vr::k_eControllerAxis_Trigger);

	VRProperties()->SetStringProperty(prop_handle, Prop_SerialNumber_String, serial_.c_str());
	VRProperties()->SetStringProperty(prop_handle, Prop_ModelNumber_String, "Vive Controller MV");
	VRProperties()->SetStringProperty(prop_handle, Prop_RenderModelName_String, "vr_controller_vive_1_5");
	VRProperties()->SetStringProperty(prop_handle, Prop_ManufacturerName_String, "HTC");
	
	uint64_t available_buttons =	vr::ButtonMaskFromId(vr::k_EButton_ApplicationMenu) |
									vr::ButtonMaskFromId(vr::k_EButton_SteamVR_Touchpad) |
									vr::ButtonMaskFromId(vr::k_EButton_SteamVR_Trigger) |
									vr::ButtonMaskFromId(vr::k_EButton_System) |
									vr::ButtonMaskFromId(vr::k_EButton_Grip);

	vr::VRProperties()->SetUint64Property(prop_handle, Prop_SupportedButtons_Uint64, available_buttons);
	
	return EVRInitError::VRInitError_None;
}

void DummyController::Deactivate()
{
}

void DummyController::EnterStandby()
{
}

void * DummyController::GetComponent(const char * pchComponentNameAndVersion)
{
	if (0 == strcmp(IVRControllerComponent_Version, pchComponentNameAndVersion))
	{
		return (vr::IVRControllerComponent*)this;
	}

	return NULL;
}

void DummyController::DebugRequest(const char * pchRequest, char * pchResponseBuffer, uint32_t unResponseBufferSize)
{
	if (unResponseBufferSize >= 1)
		pchResponseBuffer[0] = 0;
}

DriverPose_t DummyController::GetPose()
{
	return controller_pose_;
}
```

This class may seem a little complex but really it isn't all that compicated.

In the __constructor__ we store some values but in particular the serial is a string that SteamVR looks for when linking a controller to your driver. You will see in the next section why we need to store it. The side is only used in some games, but as far as I know most games assume the controller to the left of the HMD's forward vector is the left hand and vice versa for the right. Poses and states would usually be worked out by the controller itself but obvously we have no real controller handling this so we just pass it in manually.

__TriggerHapticPulse__ would be where you tell your controller to vibrate if it has that ability, and return true, otherwise return false. As our controller doesn't vibrate we just return false.

__Activate__ is what SteamVR calls when you tell it the controller has connected. In here is where we are assigned an object id which is used as a reference when we want to update things in SteamVR. Say a button was pressed on your controller, you tell SteamVR that a button was pressed on a controller with the controller's object id. If it sounds complicated it really isn't. Further down we set some properties of our device, like whether it is wireless, if it will drift, what side it is, the buttons and axes it supports, and the model to use when rendering it in the VR world. As we are trying to emulate a Vive Wand, everything is set up to be the same as a Vive Wand. In here you would also set up any external connections to controllers and store a connection which you can access when you need to update the controller pose and state.

__GetComponent__ is similar to our driver factory function where it returns the capabilities of this device. As it is only a controller, we simply return a pointer to itself if SteamVR is asking for a controller component and NULL otherwise.

That's it, pretty simple right. Now if you were writing a real controller class you would likely make it handle its own updating of buttons and trackers but for this tutorial we are going to do it manually in the *ServerDriver*'s __RunFrame__ function.

Compile and test your driver again, making sure that nothing is broken. It is a good habit to test often so that you pick up on bugs as soon as you write them instead of days later.

## Exposing our DummyController to SteamVR

Now that we have a controller class, we need to allow SteamVR to see it. We do this by adding some lines to our *ServerDriver* class. First we need to include some more things and add our two controllers as private members in *ServerDriver.h*:

```cpp
#include <algorithm>
#include <chrono>
using namespace std::chrono;

#include "DummyController.h"
...

private:
	DummyController controller_left;
	
	DummyController controller_right;
```

We also need to tell SteamVR that we have these controllers, so in *ServerDriver*'s __Init__ function we need to add the following:
```cpp
EVRInitError ServerDriver::Init(IVRDriverContext * pDriverContext)
{
	VR_INIT_SERVER_DRIVER_CONTEXT(pDriverContext);

	DriverPose_t test_pose = {0};
	test_pose.deviceIsConnected = true;
	test_pose.poseIsValid = true;
	test_pose.willDriftInYaw = false;
	test_pose.shouldApplyHeadModel = false;
	test_pose.poseTimeOffset = 0;
	test_pose.result = ETrackingResult::TrackingResult_Running_OK;
	test_pose.qDriverFromHeadRotation = { 1,0,0,0 };
	test_pose.qWorldFromDriverRotation = { 1,0,0,0 };	

	VRControllerState_t test_state;
	test_state.ulButtonPressed = test_state.ulButtonTouched = 0;

	controller_left = DummyController("example_con1", false, test_pose, test_state);
	controller_right = DummyController("example_con2", true, test_pose, test_state);

	VRServerDriverHost()->TrackedDeviceAdded("example_con1", vr::TrackedDeviceClass_Controller, &controller_left);
	VRServerDriverHost()->TrackedDeviceAdded("example_con2", vr::TrackedDeviceClass_Controller, &controller_right);

	return EVRInitError::VRInitError_None;
}
```
In here we set up an initial pose and state with some values and tell SteamVR that we have two new tracked devices that have been connected. SteamVR then handles passing those two devices to whatever game or app is running. It is not crucial that you understand what everything does, and some of these may not be needed anyway so experiment with them.

We also need to add some stuff to *ServerDriver's* __RunFrame__ function to make our controllers move.

```cpp
void ServerDriver::RunFrame()
{
	static double angle = 0;
	angle += 0.01;

	static milliseconds lastMillis = duration_cast<milliseconds>(system_clock::now().time_since_epoch());
	milliseconds deltaTime = duration_cast<milliseconds>(system_clock::now().time_since_epoch()) - lastMillis;
	lastMillis = duration_cast<milliseconds>(system_clock::now().time_since_epoch());
	{
		DriverPose_t left_pose = controller_left.GetPose();
		DriverPose_t left_previous = left_pose;

		left_pose.vecPosition[0] = 0.5 * std::sin(angle);
		left_pose.vecPosition[2] = 0.5 * -std::abs(std::cos(angle));
		left_pose.vecVelocity[0] = (left_pose.vecPosition[0] - left_previous.vecPosition[0]) * 1000 / std::max((int)deltaTime.count(), 1);
		left_pose.vecVelocity[2] = (left_pose.vecPosition[2] - left_previous.vecPosition[2]) * 1000 / std::max((int)deltaTime.count(), 1);
	
		controller_left.updateControllerPose(left_pose);
		VRServerDriverHost()->TrackedDevicePoseUpdated(controller_left.getObjectID(), controller_left.GetPose(), sizeof(DriverPose_t));
	}
	{
		DriverPose_t right_pose = controller_right.GetPose();
		DriverPose_t right_previous = right_pose;

		right_pose.vecPosition[0] = 0.5 * -std::sin(angle);
		right_pose.vecPosition[2] = 0.5 * -std::abs(std::cos(angle));
		right_pose.vecVelocity[0] = (right_pose.vecPosition[0] - right_previous.vecPosition[0]) * 1000 / std::max((int)deltaTime.count(), 1);
		right_pose.vecVelocity[2] = (right_pose.vecPosition[2] - right_previous.vecPosition[2]) * 1000 / std::max((int)deltaTime.count(), 1);
		controller_right.updateControllerPose(right_pose);
		VRServerDriverHost()->TrackedDevicePoseUpdated(controller_right.getObjectID(), controller_right.GetPose(), sizeof(DriverPose_t));
	}
}
```

First we create a static *angle* variable that we will be using to move our controllers in a semicircle around the player, then we calculate how many milliseconds have passed since the last __RunFrame__ so we can calculate the velocity of the controllers. Some games (VRChat in particular) will not allow you to use the controllers unless you explicitly supply at least a linear velocity, so we work it out based on the distance and time between frames and pass that in. Next we tell SteamVR to update the Pose for each controller and that's it. If you wanted to update a Button or Axis (Trigger/Touchpad) you would use __VRServerDriverHost()->TrackedButton[Touched/Pressed/Unpressed/Untouched]\(...)__ and __VRServerDriverHost()->TrackedDeviceAxisUpdated(...)__ respectively.

Now compile your driver and test it with SteamVR. You should see two Vive controllers moving in opposite sweeping motions.

~~[[Tutorial 4 - Adding a HMD|Tutorial 4 - Adding a HMD]]~~