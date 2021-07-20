Welcome to QIYU-3 Developer SDK.

<table><td bgcolor=yellow>
[IMPORTANT NOTICE]: The following SDK should only be paired with Devkits released from June 2021 onwards(QIYU OS v1.6.1 and above). June 2021 DevKits contains hardware upgrades and revisions standard on consumer headsets. For DevKit requests, please send an e-mail to iqvr@iq.com.
</td></table>

The new UnityXR SDK is based on the Unity XR Plug-in Framework, which is more universal and standard now, reducing the cost of cross-platform porting and providing more performance related features (such as SinglePass).
 
Moving forward, UnityXR is the focus of Qiyu VR Unity SDK product plan and development. More new features will be provided in UnityXR SDK in future. With this new SDK, you can get better experience and support. So, we strongly recommend you upgrade to the new SDK version.

# Release Note

### Qiyu Unity XR SDK v1.0.2

* **Key Features:**
1. Provide a Screen Fade function script to optimize the flash white of screen when switch scenes.
1. Provide UnityXR API XRDevice. RefreshRate to get refresh rate of the display.
1. The default recommended value of "Eye Resolution Scale Factor"is set to 0.7 to increase FPS.

* **Solved Issues:**
1. Fixed "Eye Resolution Scale Factor" void issue when App resume.
1. Fixed a"texture compressed" issue with Linear Color Space rendering.
1. Fixed the conflict with Unity2021 NewtonSoft JSON library.
1. Fixed an occasional "gray" rendering issue when screen off and on.
1. Added the exception protection for platform solution.
1. Fixed an occasional failure issue of recording screen.

* **Known Issues:**
1. The Vulkan API is currently an experimental feature that may cause performance decline in  some cases.
1. The Vulkan API does NOT support MutilView and Foveation Rendering right now.
1. FFR is invalid when Graphics HDR enabled.

### Qiyu Unity XR SDK v1.0.0
* **Key Features:**
1. Support Qiyu 3 device
1. Support Unity XR plug-in framework
1. Provide Qiyu 3 device boundary APIs
1. Foveation rendering
1. Single Pass
1. Vulkan graphics APIs
1. Provide VR input keyboard, including Chinese and English
1. Support floor level tracking origin mode
1. Platform solution (DLC, Deep linking, Account link）
1. Support 3-DOF mode

* **Known Issues:**
1. The Vulkan API is currently an experimental feature that may cause performance decline in  some cases.
1. The Vulkan API does NOT support Multiview and Foveation Rendering right now.

### Alpha-v0.4-20210517(Deprecated)

- Added ray for each controller
- Added automatic generation of AndroidManifast.xml and apk automatic addition of version number and launcher attributes
- Optimize the replacement logic of the controller model
- Fixed a bug that the controller and ray materials are abnormal after the URP rendering pipeline project is imported into SDK
- Fixed a bug that clicking on the screenshot after the Home button returns will cause a gray screen
- Fixed a bug of location confusion caused by scene switching
- Fixed a bug that may print error log in the initialization sequence at runtime  in the Unity editor.

### Alpha-v0.3-20210419

- Support HDR Pipeline
- Support `OnApplicationPause` to pause the game
- Support automatic configuration of Unity Project Setting when importing SDK Package
- Support saving the main hand
- Support Performance Tool with script:  `adb shell setprop persist.sys.qiyi.performance 1`, and reboot the device.
- Support sports data statistics, APP usage time statistics
- Fix the bug that the ray cannot move after the Controller model is hidden
- Improve Deep Linking functions

### Alpha-v0.2-20210326

- Support multi-scene camera placement;
- Support HUD lock;
- Added Tracked Pose Driver script;
- Support the Controller model can be replaced;


### Alpha-v0.1-20210309

- Quick Start Guide Of Unity.
- Controller QVR Input API.
- Advanced Rendering: FFR, Overlay.
- Plugin: Resonance Audio, Virtual Keyboard.
- Native SDK: Initialization, IQIYI Account Linking, App Deep Linking, DLC.


# SDK Architecture
QIYU-3 SDK architecture is shown in the following figure:
![](https://github.com/iQIYIVR/QIYU_VR_v3/blob/main/img/home.about.architecture.sdk.2.png)

# Documentation
1. [UnityXR](https://github.com/iQIYIVR/QIYU_VR_v3/wiki/Qiyu-Unity-XR-SDK-Documentation)
1. [Unity](https://github.com/iQIYIVR/QIYU_VR_v3/wiki/Getting-Started-with-Unity)
2. Unreal Engine (Later)
3. [Native](https://github.com/iQIYIVR/QIYU_VR_v3/wiki/SDK-Initialization)
4. [Developer Tools](https://github.com/iQIYIVR/QIYU_VR_v3/wiki/Performance-Testing-Tools)