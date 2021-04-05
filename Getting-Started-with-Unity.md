Learn how to import QIYU Unity VR SDK Package and do basic testing for your environment.

> Prerequisites:
> We assume that you have an understanding of what virtual reality is and the terms it uses. If not, check the [Unity Glossary](https://unity3d.com/what-is-xr-glossary).
> Before using the QIYU VR SDK, we highly recommend that you to read [Unity XR Document](https://docs.unity3d.com/Manual/XR.html), then correctly install the Unity Editor and ADB debugging tools.

# Supported Devices
QIYU 3

# Software Requirements
Development Software:
* **Unity Editor** (Recommend version 2018.4.6, 2019.4.12, 2019.4.16, 2019.4.18, 2019.4.20)
* **Android SDK** API level 26 and above.
* **JDK** 1.8.0 and above.

# Create New Project 
**Step 1**: Open Unity Hub, and create a New 3D Project.

**Step 2**: Modify the platform to the Android platform.

> :warning: Build > Player Settings > XR Settings > Virtual Reality Supported Option not selected.

![](https://github.com/iQIYIVR/QIYU_VR_v3/blob/main/img/getting.started.switch.platform.unity.png)

**Step 3**: Import QIYU Unity SDK Package.

The SDK is provided in the UnityPackage, and the developer can see the following directories after importing:

> Prior to submitting your application to the QIYU Developer Platform, the QIYU SDK must be initialized according to :point_right: [SDK Initialization](https://github.com/iQIYIVR/QIYU_VR_v3/wiki/SDK-Initialization)

![](https://github.com/iQIYIVR/QIYU_VR_v3/blob/main/img/introduction.unity.package.directory.png)

- **QYVRSample** directory: Provide SDK Demo project
- **QYVRSDK** directory: each subdirectory in this directory corresponds to a function in the SDK
  - **Controller** directory:  controller related functions
  - **KeyBoard** directory: VR keyboard related functions
  - **QVRMain** directory: contains platform, system interaction and other functions and resources
  - **SVR** directory: sensor and rendering related functions

**Step 4**: Drag the QVRMain prefab into the scene.

![](https://github.com/iQIYIVR/QIYU_VR_v3/blob/main/img/getting.started.qvrmain.unity.png)

**Step 5**: Delete the Main Camera, and create an object.

> :warning: In the UI system, set the value of the Canvas EventCamer property to the EventCamera object of QVRMain.

**Step 6**: Simulation Run.
Click the Run button in the Unity editor.

**Step 7**: Built Package
Modify the configuration as follows:
Open Unity Editor > Edit > Project Settings, Set according to the following parameters.

> :warning: Scripting Backend > `IL2CPP`

> :warning: Player > Other Settings > Graphics APIs, remove Vulkan API.

> :warning: Minimum API Level = Android 8.0

> :warning: Scripting Backend = IL2CPP

> :warning: Api Compatibility Level = .NET 4.x

> :warning: Target Architectures = ARM64

![](https://github.com/iQIYIVR/QIYU_VR_v3/blob/main/img/FAQ.Bug.Solution.Gray.Display.1.png)

# **Note**

When you  build the project, you need to check whether the `mainfest.xml` has the following attributes: 
`<category android:name="android.intent.category.LAUNCHER" />`
Be sure to add this attribute, APKs without LAUNCHER attribute will not be displayed on the Qiyu Home.

# FAQ

## 1. The APK is running on Qiyu 3, and a gray screen appears abnormally.
Reply: 
Please check _**Project Settings > Other Settings > Rendering**_ to see if Vulkan is checked. Vulkan is not supported in the current version. Please remove vulkan and repackage it.

![](https://github.com/iQIYIVR/QIYU_VR_v3/blob/main/img/Unity.Get.Started.FAQ.1.jpg)

## 2. `Android.permission.WRITE_EXTERNAL_STORAGE` permission problem occurred during packaging, which failed to package.

Reply:
If you are compiling and packaging, there is a problem similar to uses-permission `android.permission.WRITE_EXTERNAL_STORAGE permission`, it may be that your configuration environment conflicts with the performance tool that comes with the SDK, we will provide you with the SDK without performance tools Software package.

## 3. After the APK is successfully installed, the application is not displayed on the Qiyu 3 Launcher
Reply:
When your project contains SDKs from multiple manufacturers, you need to check whether the **mainfest.xml** has the following attributes: 
`<category android:name="android.intent.category.LAUNCHER" />`
Be sure to add this attribute, APKs without LAUNCHER attribute will not be displayed on the Qiyu Launcher.

## 4. How to exit the app
Reply:
After adapting the SDK application, click the Home button on the right controller to exit the current application, check the Disabled Home Button Quit property of the _**QVR Main**_ component to remove this function, and it is not checked by default.

![](https://github.com/iQIYIVR/QIYU_VR_v3/blob/main/img/Unity.Get.Started.FAQ.4.jpg)

## 5. After importing the scene, it is found that the scene is reversed

Reply:
You need to rotate the scene, adjust the direction of the scene, do not modify the sdk preset, otherwise it will affect the overall effect

## 6. Do you need to add _**QVRMain**_ for each scene

Reply:
No, _**QVRMain**_ is global and will not be destroyed