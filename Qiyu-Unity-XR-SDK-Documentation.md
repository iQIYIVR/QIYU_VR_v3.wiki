# 1. Unity XR SDK
## 1.1 Overview
This document introduces how to use Qiyu Unity XR SDK to create VR applications running on the QIYU all-in-one device, in Unity.
## 1.2 Key Features
- Provide VR application development SDK which based on UnityXR Plug-in Framework.
- The QIYU tracking system is an advanced inside-out tracking system, with mm level precision.
- The QIYU Controller is 6-DOF controller, realizing intuitive and natural hand simulation.
- Advanced Rendering Features such as Singlepass, Foveated Rendering, Vulkan increase performance.
- High-quality 3D audio, providing plug-ins for digital audio workstations.
- DLC upload and download service free of charge, to minimize APK sizes for developers.
## 1.3 System Requirements
| Supported Software|                                      | 
| :--------------   | :----------------------------------- | 
| Unity Editor      | Unity 2019.4.22f1 and above          | 
| Android SDK       | API Level 26 (Android 8.0) and above | 
| JDK               | 1.8.0 and above                      | 
| Supported Devices |                                      | 
| QIYU-3            | **QIYU OS Version 1.6.1 and above**  | 

## 1.4 SDK Package directory description
The SDK is provided in the zip, and the developer can see the following directories after importing:

![](https://github.com/iQIYIVR/QIYU_VR_v3/blob/main/img/1.1SDK%20Package%20directory.png)
- Assets folder: Models, Materials, Shaders of SDK
- Editor folder: Editor Tools of SDK
- Rumtime folder: Scripts of SDK
- Samples folder: Samples of SDK
- package.json: SDK package manifest file. Entry to import the SDK

# 2. Qiyu 3 VR Headset
Qiyu 3 is our second independent all-in-one 6-DOF VR headset, which can be used with two 6-DOF controllers named Qiyu Controller. Device Specs are as below:
|Display             |2160 x 2160 x 2 pixels, 90 FPS.                     |
| :--------------    | :--------------------------------------------------| 
|SoC                 |Qualcomm XR2                                        |
|RAM                 |8GB                                                 |
|Storage             |64GB/128GB                                          |
|WiFi                |6                                                   |
|Bluetooth           |5.1                                                 |
|Mic                 |x2                                                  |
|Speaker             |x2                                                  |
|Camera              |Fish-Eye-Camera For All Tracking x 4                |
|Battery             |5500mAh                                             |
|Interface           |USB Type-C, 3.5mm Headset Jack.                     |
|Tracking            |Inside-Out, 6 DOF.                                  |
|                     |Field Of Tracking: Horizental=140°, Vertical= 140°.|
|Input               |6DOF Controller x 2.                                |
|FOV                 |95°                                                 |

# 3. Getting Started
Learn how to import SDK Package and do basic testing for your environment.
Prerequisites
- We assume that you have an understanding of what virtual reality is and the terms it uses. If not, check the Unity glossary.
- Before using the QIYU VR SDK, we highly recommend that you to read Unity’s XR document, then correctly install the Unity Editor and ADB debugging tools.
### Step 1: 
Open Unity Editor, and create a new 3D project

![](https://github.com/iQIYIVR/QIYU_VR_v3/blob/main/img/3.1Create%20a%20project.png)

Fig 3.1 Create a project
### Step 2: 
Modify the platform to the Android platform

![](https://github.com/iQIYIVR/QIYU_VR_v3/blob/main/img/3.2Switch%20Platform.png)

Fig 3.2  Switch Platform
### Step 3: 
Import SDK: Menu -> Window -> PackageManager, Click Add -> Add package from disk,Select package.json, and import SDK.

![](https://github.com/iQIYIVR/QIYU_VR_v3/blob/main/img/3.3.1Import%20SDK-1.png)
![](https://github.com/iQIYIVR/QIYU_VR_v3/blob/main/img/3.3.2Import%20SDK-2.png)

Fig 3.3 Import SDK
### Step 4: 
Click "Yes" after import SDK, and Enable "Unity new input System". Then, Unity Editor will restart. Please just wait a moment. 

![](https://github.com/iQIYIVR/QIYU_VR_v3/blob/main/img/3.4Enable%20Unity%20new%20input%20System.png)

Fig 3.4 Enable Unity new input System
### Step 5：
After Import, "Qiyu XR Plugin" will be displayed in packageManager. If necessary, click "Import Into Project" to import our Sample Project.

![](https://github.com/iQIYIVR/QIYU_VR_v3/blob/main/img/3.5Import%20Samples.png)

Fig 3.5 Import Samples
### Step 6：
Create a new scene, and create a XRRig gameobject. Please refer to the 4.1UnityXR.

![](https://github.com/iQIYIVR/QIYU_VR_v3/blob/main/img/3.6Create%20XR%20Rig.png)

Fig 3.6 Create XR Rig

### Step 7：
(Required) Drag the QiyuManager prefab into the scene, which located in Packages/Qiyu XR Plugin/Assets directory.Please refer to the 4.3 QiyuManager.

![](https://raw.githubusercontent.com/iQIYIVR/QIYU_VR_v3/main/img/3.7%20Drag%20QiyuManager.prefab%20into%20the%20scene.png)

Fig 3.7 Drag "QiyuManager.prefab" into the scene
### Step 8：
Enable "Qiyu" in ProjectSettings—>XRPlug-in Management is required.

![](https://github.com/iQIYIVR/QIYU_VR_v3/blob/main/img/3.7Enable%20Qiyu.png)

Fig 3.8 Enable Qiyu
### Step 9：
Click "Menu/Qiyu/Modify Player Settings", and it can be set to the recommended configuration automatically.

![](https://github.com/iQIYIVR/QIYU_VR_v3/blob/main/img/3.8Menu%20Functions.png)

Fig 3.9 Menu Functions

|Configuration            |Recommended Value               |
| :--------------         | :------------------------------| 
|GraphicsAPIs             |OpenGLES3                       |
|ApiCompatibilityLevel    |.NET 4.x                        |
|minSdkVersion            |AndroidApiLevel26               |
|Scripting Backend        |IL2CPP                          |
|Target Architectures     |ARM64                           |
|Default Orientation      |LandscapeLeft                   |
|vSyncCount               |Every V Blank                   |


 Table 3.1 Recommended Configuration
### Step 10：
If you need a custom AndroidManifast.xml file, click "Qiyu->Tools->Create AndroidManifast" to create a default xml file and modifies it.When not needed, you can click the Delete button to Delete the file.

![](https://github.com/iQIYIVR/QIYU_VR_v3/blob/main/img/3.9%20Create%20AndroidManifast.png)

Fig 3.10 Create AndroidManifast
### Step 11：
Build and Run on Qiyu 3 Device.
# 4. Function Introduction
## 4.1 UnityXR
Based on UnityXR Plug-in Framework (https://docs.unity3d.com/Manual/XR.html)，
Qiyu UnityXR SDK supports the subsystems and APIs as below:

| XRDisplaySubsystem  |https://docs.unity3d.com/Manual/xrsdk-display.html               | 
| :--------------     | :-----------------------------------                            |  
| XRInputSubsystem    | https://docs.unity3d.com/Manual/xrsdk-input.html                | 
| XRNodeState         | https://docs.unity3d.com/ScriptReference/XR.XRNodeState.html    |        
| XRSettings          | https://docs.unity3d.com/ScriptReference/XR.XRSettings.html     |          

## 4.2 XRRig
This guide introduces the Unity XR Rig Prefab and its features.

![](https://github.com/iQIYIVR/QIYU_VR_v3/blob/main/img/4.1%20XR%20Rig%20Inspector.png)

Fig 4.1 XR Rig Inspector 
### 4.2.1 Tracking Origin Mode
Sets the tracking origin type.

Device: tracks the position and orientation relative to the device’s position.

Floor: tracks the position and orientation relative to the floor, based on the user’s standing height as specified in Device.

Note: For use of XR Rig in multi-scenes app, refer to 7.1 XRRig Notes
## 4.3 QiyuManager
This guide introduces some common features that Qiyu provides for developers. 
Drag the QiyuManager Prefab into the scene if you need.

![](https://github.com/iQIYIVR/QIYU_VR_v3/blob/main/img/4.2QiyuManager%20Prefab.png)

Fig 4.2 QiyuManager Prefab

![](https://raw.githubusercontent.com/iQIYIVR/QIYU_VR_v3/main/img/4.3QiyuManager%20Inspector.png)

Fig 4.3 QiyuManager Inspector
### 4.3.1 Foveation Level
Refer to 4.6.1 Foveation Rendering for more details.
### 4.3.2 Eye Resolution Scale Factor
A value of 0.7(recommended) will use the default eye texture resolution specified by the XR device. The lower scale value, the lower resolution eye textures, which can improve performance at the expense of a less sharp image. The higher scale value, the higher resolution eye textures, resulting in a potentially sharper image at a cost to performance and increased memory usage. Please not exceed 1.0.
### 4.3.3 Switch to 3Dof Mode
- HMD 3Dof：Select "MainCamera" under XRRig, and set "Rotation Only" in "Tracking Type".
- Controller 3Dof：Call the API Utils.SetTrackingPosition(false).

![](https://github.com/iQIYIVR/QIYU_VR_v3/blob/main/img/4.4.1Switch%20to%20HMD%203Dof%20Mode.png)
![](https://github.com/iQIYIVR/QIYU_VR_v3/blob/main/img/4.4.2Switch%20to%20HMD%203Dof%20Mode.png)

Fig 4.4 Switch to HMD 3Dof Mode 

## 4.4 Input
This guide introduces the input interaction capabilities supported by the SDK.
### 4.4.1 UnityXR Input
UnityEngine.XR.InputDevices provide Cross-platform XR controller input. The XR Interaction Toolkit package(https://docs.unity3d.com/Packages/com.unity.xr.interaction.toolkit@0.9/manual/index.html)  is a high-level, component-based, interaction system. It provides a framework that makes 3D and UI interactions available from Unity input events.
### 4.4.2 Qiyu 3 Controller
If you want to use the Qiyu 3 Controller models in the scene, please drag QIYI3_Handle to specify location of XRcontroller.

![](https://github.com/iQIYIVR/QIYU_VR_v3/blob/main/img/4.5Qiyu%203%20Controller.png)

Fig 4.5 Qiyu 3 Controller

![](https://github.com/iQIYIVR/QIYU_VR_v3/blob/main/img/4.6Qiyu%203%20Controller%20Config.png)

Fig 4.6 Qiyu 3 Controller Config

### 4.4.3 VR Input Keyboard
SDK provides a VR input keyboard, which helps developers to place virtual keyboards in their applications.
1. Drag the VrinputField Prefab into the UI.
2. Click the component to pop up the virtual keyboard.
3. Please refer to the "SGKeyboard.Unity" sample scene.

![](https://github.com/iQIYIVR/QIYU_VR_v3/blob/main/img/4.7VR%20Input%20Keyboard.png)

Fig 4.7 VR Input Keyboard

4. You can adjust the sensitivity parameters if needed. In order to improve the keyboard operation experience, it is recommended that the gamepad button threshold should be 0.5 in Device-based mode.

![](https://github.com/iQIYIVR/QIYU_VR_v3/blob/main/img/4.8XR%20Controller%20Inspector.png)

Fig 4.8 XR Controller Inspector

5. Set the left and right hand input. If you only need to use one, you can set the other value to NULL.

![](https://github.com/iQIYIVR/QIYU_VR_v3/blob/main/img/4.9Keyboard%20Script.png)

Fig 4.9 Keyboard Script

6. (Required)"Active Input Handling" in "ProjectSettings" must be set to "Both".

![](https://github.com/iQIYIVR/QIYU_VR_v3/blob/main/img/4.10Active%20Input%20Handling%20Settings.png)

Fig 4.10 Active Input Handling Settings

## 4.5 Audio
This guide introduces VR audio experiences in Unity.
### 4.5.1 Unity AudioSource
- Add "AudioSource" component, and set Spatial Audio.

![](https://github.com/iQIYIVR/QIYU_VR_v3/blob/main/img/4.11.1Spatializer%20Plugin%20settings.png)

- You can configure third-party audio plug-ins in ProjectSettings. You can download "ResonanceAudio" and import it into the project.

![](https://github.com/iQIYIVR/QIYU_VR_v3/blob/main/img/4.11.2Spatializer%20Plugin%20settings.png)

### 4.5.2 Resonance Audio
Resonance Audio is a multi-platform spatial Audio SDK that provides high-fidelity, powerful spatial Audio technology. It is a great help for real-life VR gaming and video experiences.
 The download link is https://resonance-audio.github.io/resonance-audio/develop/unity/getting-started

![](https://github.com/iQIYIVR/QIYU_VR_v3/blob/main/img/4.11.3Spatializer%20Plugin%20settings.png)

Fig 4.11 Spatializer Plugin settings

## 4.6 Advanced Rendering
This guide introduces advanced rendering features that can help improve app performance.
### 4.6.1 Foveation Rendering
Foveated rendering can optimize the ability to render scenes by providing high resolution for the center of the field of view, and greatly reducing peripheral views the details of the scene. This reduces the GPU load as a result of the reduction in pixel shading requirements. FR can dramatically increase performance, improving the image show in the headset. 

![](https://github.com/iQIYIVR/QIYU_VR_v3/blob/main/img/4.12Foveation%20Rendering%20Model%20and%20Parameters.png)

Fig 4.12 Foveation Rendering Model and Parameters

"Foveated Rendering" option as shown in the image below. Choose a Foveation Level other than “None” and then foveated rendering is enabled.

![](https://github.com/iQIYIVR/QIYU_VR_v3/blob/main/img/4.13Foveation%20Rendering%20Settings.png)

Fig 4.13 Foveation Rendering Settings

The higher the Foveation Level, the higher the FPS, but the more the pixel loss, which will affect the clarity of the edge area, please choose the appropriate Level according to the rendering needs. Developers can also set the fixation rendering level and parameters through the APIs provided in 5.1 FR APIs.

Known Issues
- FFR is invalid when Graphics HDR enabled.

### 4.6.2 Multi View (Single Pass)
With Single Pass Stereo rendering (https://docs.unity3d.com/Manual/SinglePassStereoRendering.html), objects are rendered once to the left eye buffer, then duplicated to the right buffer automatically with appropriate modifications for vertex position and view-dependent variables such as reflection. It primarily reduces CPU usage, and the GPU performance is unchanged largely. If your application is CPU-bound or draw call bound, we strongly recommend using Single Pass Stereo rendering to improve performance. 
You can select "MultiView" in Project Settings->XR Plug-in Management ->Qiyu. MultiView takes effect globally.

![](https://github.com/iQIYIVR/QIYU_VR_v3/blob/main/img/4.14MultiView%20Option.png)

Fig 4.14 MultiView Option
### 4.6.3 Vulkan 
Vulkan is a modern graphics API, in many ways the successor to OpenGL ES. It has numerous benefits, both from an API design perspective, as well as possible performance improvements. Any performance benefits that you might derive from Vulkan will only be of rendering CPU performance, not of GPU performance.
You can enable "Vulkan" as follow: 
1. Open Unity Editor -> Build Settings -> Player Settings -> Settings for Android.
2. Open Other Settings，and disable Auto Graphic API. Add Vulkan in Graphic APIs List.
3. Place Vulkan on top of OpenGLES.

![](https://github.com/iQIYIVR/QIYU_VR_v3/blob/main/img/4.15%20Enable%20Vulkan.png)

Fig 4.15 Enable Vulkan

Known Issues
- In our performance tests, we found that the Vulkan API is roughly equivalent to OpenGL ES performance. There may be some performance improvements for some games. If your application has a performance drop when using Vulkan compared to OpenGL ES, please submit an error to us and we will evaluate a fix.
- The Vulkan API is currently an experimental feature that can may cause an application to break or crash. If your application does not experience problems using Vulkan, we encourage you to upgrade your project to Vulkan.
- The Vulkan API does NOT support MultiView and Foveation Rendering right now.
## 4.7 Menu features
This guide introduces some functions provided in Menu-Qiyu which can simplify some developer 's work.

![](https://github.com/iQIYIVR/QIYU_VR_v3/blob/main/img/4.16Menu%20Functions.png)

Fig 4.16 Menu Functions
### 4.7.1 Modify Player Setting
One-click to modify project configuration to the recommended configuration. Refer to Step 8 of Quick Start for details.
### 4.7.2 Create/Delete Manifest
If you need to add additional content (such as permissions) to the Manifest file, click "Menu-Qiyu-tools-Create Manifest" to generate the Manifest file. Refer to Step 9 of Quick Start for details.
# 5. Reference
## 5.1 Foveation Rendering
- Set Foveation Level

```C#
Utils.SetFoveationLevel((int)FoveationLevel.High);
```

- Set Foveation Parameters 

```C#
Utils.SetFoveationParamets(30,30,30,30);
```

## 5.2 Boundary APIs
### 5.2.1 UnityXR
UnityXR provides the following APIs:
- Gets the list of 3D position values that represents the SDK-set boundary.

```C#
UnityEngine.XR.InputDevices.GetDeviceAtXRNode(UnityEngine.XR.XRNode.Head).subsystem.TryGetBoundaryPoints(List<Vector3> boundaryPoints)
```

- An event that takes the delegate instance that the XRInputSubsystem calls when it changes its tracking boundary.

```C#
UnityEngine.XR.InputDevices.GetDeviceAtXRNode(UnityEngine.XR.XRNode.Head).subsystem.boundaryChanged
```

### 5.2.2 Qiyu
QiyuBoundary class provide more boundary APIs for developers to use.
- Get whether the boundary is a custom type

```C#
public bool GetConfigured()
```

- Return testing results of nodes relative to the boundary

```C#
public BoundaryTestResult TestNode(Node node)
```

- Return testing results of arbitrary points relative to the boundary

```C#
public QiyuBoundary.BoundaryTestResult TestPoint(Vector3 point)
```

- Gets an array of 3D position values of boundary

```C#
public Vector3[] GetGeometry()
```

- Get the dimensions of boundary

```C#
public Vector3 GetDimensions()
```

- Get whether the boundary is visible or not

```C#
public bool GetVisible()
```

- Set weather the boundary is always visible
 (Note: User configuration of boundary in system settings will overwrite this interface’s action)

```C#
public void SetVisible(bool value)
```

# 6. Platform Solution
6.1 Initialization
Initialization is required when you use platform features.

API：
```C#
/// <summary> 
/// Init SDK 
/// </summary> 
/// <param name="app_id">APPID</param> 
/// <param name="developer_id">DeveloperID</param> 
/// <param name="app_secret">App Secret</param> 
/// <param name="sign_key">App sign Key</param> 
public static void InitQiyuSDK(string app_id, string developer_id, string app_secret, string sign_key) 
{ 
    QiyuSDKCorePlugins.QVR_InitQiyuSDK(app_id, developer_id, app_secret, sign_key); 
}
```
Parameter:
- developer_id, app_secret, sign_key
Generated automatically after the business department assigns you the developer account. Click the developer name to check the infomation after login developer platform.
- app_id
Generated automatically after you create a app. The system will generate an unique app_id for each application.

Tips: InitQiyuSDK API must be called in the Start() function or later. Called in the Awake() may cause crash.

Demo：
```C#
      //First, you need to monitor the SDK initialization result 
        QiyuMessageListener.AddListener(QiyuMessageCode.QiyuSdkInit, ret => 
        { 
            QiyuPlugin.MessageResult<QiyuPlugin.SDKInit> msg = ret[0] as QiyuPlugin.MessageResult<QiyuPlugin.SDKInit>; 
            if (msg.IsSuccess()) 
            { 
      
            }  
        });
        
        //Initialize SDK 
        QiyuPlugin.InitQiyuSDK( 
            "70519169", 
            "820903", 
            "04c8f3a2d398a09debdb34902f278e2a", 
            "bc85d655c3416d5abdd98d4f7184fa22");
```
You should initialize SDK firstly to verify identity which is required when you use platform features. All platform APIs need to be called upon successful initialization. Otherwise it will return initialization failure in the following listener code.
```C#
   QiyuMessageListener.AddListener(MessageCode.QiyuSdkInit, ret => 
    { 
        QiyuPlugin.MessageResult<QiyuPlugin.SDKInit> msg = ret[0] as QiyuPlugin.MessageResult<QiyuPlugin.SDKInit>; 
        if (！msg.IsSuccess()) 
        { 
            ///Called when initialization failure.
        }  
    });
```
## 6.2 Account Linking
Get the account status and information of the Qiyu user in the application.

API：
```C#
/// <summary> 
/// Get whether the Qiyu user account is logged in
/// </summary 
public static bool IsQiyuAccountLogin() 
{ 
    return QVRSDKCorePlugins.QVR_IsAccountLogin() == (int)Bool.True; 
}

/// <summary> 
/// Get info of Qiyu user account
/// </summary> 
/// <param name="callback">callback</param> 
public static void GetQiyuAccountInfo(RequestCallback callback) 
{ 
   QiyuSDKCorePlugins.QVR_GetQiyuAccountInfo(QiyuMessageManager.AddRequest(callback)); 
}
```
Demo：
```C#
// Get Qiyu Account information 
QiyuPlugin.GetQiyuAccountInfo( 
RequestCallbackByJson<QiyuPlugin.MessageResult<QiyuPlugin.QiyuAccountInfo>>.Create((QiyuPlugin.MessageResult<QiyuPlugin.QiyuAccountInfo> msg) => 
{ 
    if (msg.IsSuccess()) 
    { 
        Debug.Log("GetQiyuAccountInfo= " +msg.data.icon +"  "+ msg.data.name +"  "+ msg.data.uid); 
    } 
}));
```
The account information will only be obtained when the login is successful. So before accessing the Qiyu account information, the developer should first check the login status. 
```C#
    if (QiyuPlugin.IsQiyuAccountLogin()) 
    { 
        QiyuPlugin.GetQiyuAccountInfo( 
       RequestCallbackByJson<QiyuPlugin.MessageResult<QiyuPlugin.QiyuAccountInfo>>.Create((QVRPlugin.QVRMessageResult<QVRPlugin.QiyuAccountInfo> msg) => 
       { 
           if (msg.IsSuccess()) 
           { 
               uid.text = msg.data.uid; 
               name.text = msg.data.name; 
               pic.text = msg.data.icon; 
           } 
       })); 
    } 
    else { 
        //Go to log in
        QiyuPlugin.LaunchHome("show", "login"); 
    }
```
## 6.3 Deep Linking
When you have two separate applications, for example, a single-player game and a multi-player game. If these two apps have deep linking, users can join the multiplayer app from the single-player app.
Deep linking requires integration between the requesting application and the target application.The following sections describe the implementation required for both applications.

API：
```C#
/// <summary> 
/// Open another App
/// </summary> 
/// <param name="app_id">app_id</param> 
/// <param name="key">Deep linking Key</param> 
/// <param name="value">deep linking value</param>
    public static void LaunchOtherApp(string app_id, string key, string value) 
    { 
            QiyuSDKCorePlugins.QVR_LaunchOtherApp(app_id, key, value); 
    }

/// <summary> 
/// Get deep linking info 
/// </summary> 
/// <param name="callback">callback</param> 
public static void GetDeepLink(RequestCallback callback) 
{ 
        QiyuSDKCorePlugins.QVR_GetDeepLink(QiyuMessageManager.AddRequest(callback)); 
}
```
Demo：
- open B app in A app, call LaunchOtherApp with deep linking parameter.
- After Initialization in B app, call GetDeepLink to get deep linking parameter.
```C#
QiyuPlugin.LaunchOtherApp("70519169", "show", "1"); 

QiyuPlugin.GetDeepLink( 
    RequestCallbackByJson<QiyuPlugin.QiyuMessageResult<QiyuPlugin.DeepLinkParam>>.Create((QiyuPlugin.MessageResult<QiyuPlugin.DeepLinkParam> ret) => 
{ 

}));
```
## 6.4 DLC
We offer free DLC upload and download services to help developers reduce APK package size and users' download and update costs. 
- Upload DLC
When your Apk is too large and the download cost for users is too high, for example, some pictures, videos and so on need to be associated with the application, Qiyu provide you with simpler DLC resource files uploading (DLC files must be compressed files, uploaded up to 5 files. Each file is up to 3.5G), and you can define which scene need download DLC files to reduce the APK size.
At the same time, the DLC is associated with the Apk version, so the DLC under the Apk version can be updated at any time without updating the Apk. It's very helpful to reduce the user's download and update cost.
- Query DLC
1. After uploaded DLC，you can call GetAppUpdateInfo query DLC info.

API：
```C#
/// <summary> 
/// Query DLC info
/// </summary> 
/// <param name="app_id">AppID</param> 
/// <param name="curVersion">current app version</param> 
/// <param name="callback">callback</param> 
public static void GetAppUpdateInfo(string app_id, string curVersion, RequestCallback callback) 
{ 
        QiyuSDKCorePlugins.QVR_GetAppUpdateInfo(QiyuMessageManager.AddRequest(callback), app_id, curVersion); 
}
```
Demo：
```C#
QiyuPlugin.GetAppUpdateInfo( 
    "70519169", 
    "1", 
   RequestCallbackByJson<QiyuPlugin.MessageResult <QiyuPlugin.AppUpdateInfo>>.Create((QiyuPlugin.MessageResult<QiyuPlugin.AppUpdateInfo> msg1) => 
   { 
       if (msg1.IsSuccess()) 
       { 
      
       }  
   }));
```
2. After query DLC info，you can download the DLC resource.

## 6.5 PlayerPrefs
The games and apps on Qiyu Store are required PlayerPrefs to prevent users from losing archived data after the version upgrade.The Unity engine provides PlayerPrefs class for application data persistence. Please refer to https://docs.unity3d.com/ScriptReference/PlayerPrefs.html

# 7. FAQs
## 7.1 XR Rig
1. If you have multiple scenes with XR Rig in each scene, the Position and Rotation will be automatically reset when you change to a new scene, and the TrackingOriginMode will be recalcated.
2. If you want to keep a single XRRig in the app, you can make a startup scene with XRRig, and keep XRRig from destroyed via GameObject.DontDestroyOnLoad. Don’t place the XRRig in other scenes. This ensures that the Position and Rotation will not be reset and the TrackingOriginMode will not be recalculated when the scene is changed.
3. If you keep a single XR Rig, please make sure that the XR Interaction Manager and QiyuManager are not destroyed at the same time.
4. If the app keep a single XR Rig and there is no raycast interaction when switch to another scene, event Camera should be set on the Canvas through coding. In addition, XRRayInterActor need reinitialization(possibly it's Unity Issue). Hide and show XRRay is useful. A sample script attached to UI Canvas is as follow:
```C#
using System.Collections;
using System.Collections.Generic;
using UnityEngine;
using UnityEngine.XR.Interaction.Toolkit;

public class QiyuCanvasController : MonoBehaviour
{
    Canvas canvas;
    private void Awake()
    {
        canvas = GetComponent<Canvas>();
        canvas.renderMode = RenderMode.WorldSpace;
        canvas.worldCamera = Camera.main;
    }
    // Start is called before the first frame update
    IEnumerator Start()
    {
        XRRayInteractor[] xRRayInteractor = FindObjectsOfType<XRRayInteractor>();
        foreach (XRRayInteractor xrRay in xRRayInteractor)
        {
            xrRay.gameObject.SetActive(false);
            yield return new  WaitForEndOfFrame();
            xrRay.gameObject.SetActive(true);
        }
    }

    // Update is called once per frame
    void Update()
    {
        
    }
}
```
## 7.2 Old Version Porting
### 7.2.1 From versions prior to 1.0.0
1. When porting to UnityXR SDK v1.0.0 from v0.X, you must delete all the files of the old SDK (delete the QYVRSDK folder, QYVR Sample folder), and then import the new XR plug-in in PackageManager.

1. The APIs are unified in UnityXR Framework. Unity Editor Console may report error when the v1.0.0 package is imported, you should replace the corresponding APIs according to the documentation.

1. The scripts and components hanging on the original "QVR Camera" prefab and its children should be moved to the "XR Rig" prefab as needed.

### 7.2.2 From version 1.0.0 and above
Unzip the SDK ZIP, then click "package PackageManager->Add package from disk...", and import the new package.json.

## 7.3 Multilingual AppName Configuration
If you need to display different App names in different system languages, you need to import the Android multilingual configuration file when build and configure different app_name fields in each language string.xml. Samples of multilingual packages can be downloaded here:

[Multi Language Configuration](https://github.com/iQIYIVR/QIYU_VR_v3/blob/main/Downloads/Multi%20Language%20Configuration.unitypackage)

## 7.4 How to switch the system language in QIYU VR
1. On the main interface，choose the “设置” button（the blue icon）

1. Find the first menu “通用”

1. The 6th column is setting language. Choose English

![](https://github.com/iQIYIVR/QIYU_VR_v3/blob/main/img/7.1%20How%20to%20set%20language.png)
Fig 7.1 switch system language

## 7.5 Newtonsoft JSON Conflict
NewtonSoft in SDK v1.0.0. and NewtonSoft plugin is built-in PackageManager above Unity2020 are in conflict, which has been fixed in SDK1.0.2. If there is an error in the project as follows:

![](https://raw.githubusercontent.com/iQIYIVR/QIYU_VR_v3/main/img/7.2Newtonsoft%20conflict.png)

Fig 7.2 Newtonsoft conflict

You can remove the JsonDotNet directory under the SDK directory, as shown below:

![](https://raw.githubusercontent.com/iQIYIVR/QIYU_VR_v3/main/img/7.3Delete%20JsonDotNet%20directory.png)

Fig 7.3 Delete JsonDotNet Folder

# 8. Samples
## 8.1 Import Samples

![](https://raw.githubusercontent.com/iQIYIVR/QIYU_VR_v3/main/img/8.1ImportSamples.png)

Fig 8.1 Import Samples

## 8.2 Sample Scenes

SDK Samples package provides sample scenes for developers for common VR-specific features such as XR ActionBased, XR DeviceBased, character controller, the acquisition of user account of Qiyu device, Deep linking ,VR input method keyboard, and so on.
## 8.3 Sample Scripts
- QiyuScreenFade.cs

Sometimes the screen may flash white due to a sudden change in the camera rendering during the on-off screen or scene switching.This script provides the FadeIn effect to solve this issue. Please hang the script on the Main Camera if needed.

![](https://raw.githubusercontent.com/iQIYIVR/QIYU_VR_v3/main/img/8.2QiyuScreenFadeScript.png)

Fig 8.2 ScreenFade.cs