QVR_ Input encapsulates all the device input API, currently includes the input API of controllers.

# QVR Event

In the VR program, you can monitor events to process the corresponding logic.

The enumeration of events is as follows:

- **Device input event**: `QVREventType.DEVICE_INPUT_EVENT`
- **Device input event (with value)**: `QVREventType.DEVICE_INPUT_EVENT_VALUE`

Sample:

- **Listening Events**: `QVREvent.AddListener (string message, EventCallBack callback)`
- **Remove Listening Events**: `QVREvent.RemoveListener (string message, EventCallBack callback)`

# Controller Input Enumerations
These sets of controls are exposed through enumerations defined by QVRInput as follows:

### Device Enumeration

* Left Hand: `QVRInput.Controller.LTouch`
* Right Hand: `QVRInput.Controller.RTouch`
* The main hand with rays is used by default: `QVRInput.Controller.Default`

### Physical Key Enumeration

> Default Controller Input Mapping

![](https://github.com/iQIYIVR/QIYU_VR_v3/blob/main/img/img.qiyu3.controllers.frame.png)

* Trigger Button: `QVRInput.VirtualButton.Trigger`
* Grap Button: `QVRInput.VirtualButton.Grip`
* Home Button: `QVRInput.VirtualButton.Home`
* A Button in Right Hand: `QVRInput.VirtualButton.A`
* B Button in Right Hand: `QVRInput.VirtualButton.B`
* ThumbStick: `QVRInput.VirtualButton.JoyStick`
* X Button in Left Hand: `QVRInput.VirtualButton.X`
* Y Button in Left Hand: `QVRInput.VirtualButton.Y`

### Button State
* Button up: `QVRInput.ButtonAction.Up`
* Button down: `QVRInput.ButtonAction.Down`
* Long press: `QVRInput.ButtonAction.LongDown`
* Short press: `QVRInput.ButtonAction.ShortDown`
* Keystroke (Trigger and Grip): `QVRInput.ButtonAction.Force`
* Thumb-stick position: `QVRInput.ButtonAction.Pos`
* Move the Thumb-stick left: `QVRInput.ButtonAction.SwipeLeft`
* Move the Thumb-stick right: `QVRInput.ButtonAction.SwipeRight`
* Move the Thumb-stick forward: `QVRInput.ButtonAction.SwipeUp`
* Move the Thumb-stick backward: `QVRInput.ButtonAction.SwipeDown`
* Button touched: `QVRInput.ButtonAction.Touch`
* Button not touched: `QVRInput.ButtonAction.UnTouch`

# Button, Touch, Strength

In addition to traditional gamepad buttons, the QIYU-3 controllers feature capacitive-sensitive control surfaces which detect when the user’s fingers or thumbs make physical contact (Touch), and the strength of the keys (Strength). 

> If you hold to push the button, the event will always be triggered.

Sample:
```C#
/// <summary> Get the Controller Button Event Down Event</summary>
/// <param name="buttonMask">Virtual Key</param>
/// <param name="controllerMask">Controller</param>
/// <returns>Status value (valid in the current frame)</returns>
public static bool GetDown(VirtualButton virtualButton, Controller controllerMask = Controller.Default)
{
    return InputAlgoManager.Instance.GetTriggerEvent(QVRInputUtil.GetControllerFromDefault(controllerMask), virtualButton, ButtonAction.Down);
}

/// <summary>Get the Controller Button Up Event</summary>
/// <param name="buttonMask">Virtual Key</param>
/// <param name="controllerMask">Controller</param>
/// <returns>Status value (valid in the current frame)</returns>
public static bool GetUp(VirtualButton virtualButton, Controller controllerMask = Controller.Default)
{
    return InputAlgoManager.Instance.GetTriggerEvent(QVRInputUtil.GetControllerFromDefault(controllerMask), virtualButton, ButtonAction.Up);
}

/// <summary>Get the controller button event</summary>
/// <param name="buttonMask">Virtual Key</param>
/// <param name="controllerMask">Controller</param>
/// <returns>Original button state</returns>
public static bool GetRawDown(VirtualButton virtualButton, Controller controllerMask = Controller.Default)
{
return InputAlgoManager.Instance.GetVirtualButtonRawData<bool>;(QVRInputUtil.GetControllerFromDefault(controllerMask), virtualButton, ButtonAction.Down);
}

/// <summary>Get the Controller Button Trigger Event</summary>
/// <param name="buttonMask">Virtual Key</param>
/// <param name="buttonAction">Button trigger action</param>
/// <param name="controllerMask">Controller</param>
/// <returns>Status value (valid in the current frame)</returns>
public static bool Get(VirtualButton virtualButton, ButtonAction buttonAction, Controller controllerMask = Controller.Default)
{
    return InputAlgoManager.Instance.GetTriggerEvent(QVRInputUtil.GetControllerFromDefault(controllerMask), virtualButton, buttonAction);
}

/// <summary>Get controller button touch State</summary>
/// <param name="virtualButton">;Virtual Key</param>;
/// <param name="controllerMask">Controller</param>;
/// <returns>Button touch staus</returns>;
public static bool GetRawTouch(VirtualButton virtualButton, Controller controllerMask = Controller.Default)
{
return InputAlgoManager.Instance.GetVirtualButtonRawData<bool>;(QVRInputUtil.GetControllerFromDefault(controllerMask), virtualButton, ButtonAction.Touch);
}

/// <summary>Get controller press time</summary>
/// <param name="buttonMask">Virtual Key</param>;
/// <param name="controllerMask">Controller</param>;
/// <returns>Buttton Press Time</returns>;
public static float GetPressTime(VirtualButton virtualButton, Controller controllerMask = Controller.Default)
{
    return InputAlgoManager.Instance.GetDurationTime(QVRInputUtil.GetControllerFromDefault(controllerMask), virtualButton, ButtonAction.Down);
}

/// <summary>Get the Controller Trigger button Strength</summary>
/// <param name="controllerMask">Controller</param>
/// <returns>Trigger key strength[0,10]</returns>
public static int GetTriggerForce(Controller controllerMask = Controller.Default)
{
return InputAlgoManager.Instance.GetVirtualButtonRawData<int>;(QVRInputUtil.GetControllerFromDefault(controllerMask), VirtualButton.Trigger, ButtonAction.Force);
}

/// <summary>Get the Controller Grip button Strength</summary>
/// <param name="controllerMask">Controller</param>
/// <returns>Grip key strength[0,10]</returns>
public static int GetGripForce(Controller controllerMask = Controller.Default)
{
return InputAlgoManager.Instance.GetVirtualButtonRawData<int>;(QVRInputUtil.GetControllerFromDefault(controllerMask), VirtualButton.Grip, ButtonAction.Force);
}

/// <summary>Get the position of the Controller ThumbStick</summary>
/// <param name="controllerMask">Controller</param>
/// <returns> Vector2 x[-1, 1], y[-1,1]</returns>
public static Vector2 GetJoyStickPosition(Controller controllerMask = Controller.Default)
{
    return InputAlgoManager.Instance.GetVirtualButtonRawData<Vector2>;(QVRInputUtil.GetControllerFromDefault(controllerMask), VirtualButton.JoyStick, ButtonAction.Pos);
}

/// <summaryGet the Controller ThumbStick toggle events</summary>
/// <param name="buttonAction">Action</param>
/// <param name="controllerMask">Controller</param>
/// <returns>ThumbStick toggle event (valid for current frame)</returns>
public static bool GetJoyStickSwipeEvent(ButtonAction buttonAction, Controller controllerMask = Controller.Default)
{
    return InputAlgoManager.Instance.GetTriggerEvent(QVRInputUtil.GetControllerFromDefault(controllerMask), VirtualButton.JoyStick, buttonAction);
}

```


# Position, Rotation, Acceleration
Get the Position, Rotation, Linear Speed, Angular Velocity, Angular Acceleration of Controller.

Sample:
```C#
/// <summary>Get the position of Controllers</summary>
/// <param name="controllerMask">Controller</param>
/// <returns> Vector3 Controller World Coordinates </returns>
public static Vector3 GetLocalControllerPosition(Controller controllerMask = Controller.Default)
{
    DEVICE_ID deviceId = QVRInputUtil.Ctrl2DeviceId(controllerMask);
    return InputControllerData.GetRawPosition(deviceId);
}

/// <summary>Get the rotation of Controllers</summary>
/// <param name="controllerMask">Controller</param>
/// <returns>Controller Quaternion</returns>
public static Quaternion GetLocalControllerRotation(Controller controllerMask = Controller.Default)
{
    DEVICE_ID deviceId = QVRInputUtil.Ctrl2DeviceId(controllerMask);
    return InputControllerData.GetRawRotation(deviceId);
}

/// <summary>Get the Linear Speed of Controllers</summary>
/// <param name="controllerMask">Controller</param>
/// <returns>Vector3 Controller Linear Speed</returns>
public static Vector3 GetLocalControllerVelocity(Controller controllerMask = Controller.Default)
{
    DEVICE_ID deviceId = QVRInputUtil.Ctrl2DeviceId(controllerMask);
    return InputControllerData.GetRawVelocity(deviceId);
}

/// <summary>Get the Angular Velocity of Controllers</summary>
/// <param name="controllerMask">Controller</param>
/// <returns>Vector3 Controller Angular Velocity</returns>
public static Vector3 GetLocalControllerAngularVelocity(Controller controllerMask = Controller.Default)
{
    DEVICE_ID deviceId = QVRInputUtil.Ctrl2DeviceId(controllerMask);
    return InputControllerData.GetRawAngVelocity(deviceId);
}

/// <summary>Get the Angular Acceleration of Controllers</summary>
/// <param name="controllerMask">Controller</param>
/// <returns>Vector3 Controller Angular Acceleration</returns>
public static Vector3 GetLocalControllerAngularAcceleration(Controller controllerMask = Controller.Default)
{
    DEVICE_ID deviceId = QVRInputUtil.Ctrl2DeviceId(controllerMask);
    return InputControllerData.GetRawAngAcc(deviceId);
}
```


# Haptics
Start and stop haptics for a controller. 

* Vibration amplitude, Range from 1 to 15. 
* Vibration duration time, The unit is milliseconds, Range from 1 to 4095.

Sample:
```C#
public static void StartVibration(float amplitude, float duration, Controller controllerMask = Controller.Default)
{
   DEVICE_ID deviceId = QVRInputUtil.Ctrl2DeviceId(controllerMask); 
   QVRPlugin.QVRSDKCorePlugins.QVR_ControllerStartVibration((int)deviceId, amplitude, duration);
}
```

# Connection, Battery

Get the connection status and remaining battery of Controllers.

Sample:
```C#
/// <summary>Get the connection status</summary>
/// <param name="controllerMask">Controller</param>
/// <returns>Connection Status</returns>
public static bool IsControllerConnected(Controller controllerMask = Controller.Default)
{
    DEVICE_ID deviceId = QVRInputUtil.Ctrl2DeviceId(controllerMask);
    return InputControllerData.GetIsConnected(deviceId);
}

/// <summary>Get the remaining battery</summary>
/// <param name="controllerMask">Controller</param>
/// <returns>Battery Percentage</returns>
public static int GetLocalControllerBatteryPercent(Controller controllerMask = Controller.Default)
{
    DEVICE_ID deviceId = QVRInputUtil.Ctrl2DeviceId(controllerMask);
    return InputControllerData.GetRawBatteryLevel(deviceId);
}
```



