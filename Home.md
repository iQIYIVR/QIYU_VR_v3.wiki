# Overview
This document introduces how to use Qiyu VR SDK to create VR applications running on the QIYU-3 in Unity.

# System Requirements
Supported Software
* Unity Editor : Recommend Unity 2018.4.6, 2019.4.12, 2019.4.16, 2019.4.18, 2019.4.20.
* Android SDK : Require API Level 26 (Android 8.0) and above.
* JDK: Require 1.8.0 and above.

Supported Device
* QIYU 3


# Download
[Unity SDK Package Download URL](https://github.com/iQIYIVR/QIYU_VR_v3/blob/34e8a13990c29cc5a7850d01ed1854c1f2bab881/XR64Bit20210303.unitypackage)

# Unity Package Directory Description
The SDK is provided in the UnityPackage, and the developer can see the following directories after importing:
- QYVRSample directory: Provide SDK Demo project
- QYVRSDK directory: each subdirectory in this directory corresponds to a function in the SDK
  - Controller directory:  controller related functions
  - KeyBoard directory: VR keyboard related functions
  - QVRMain directory: contains platform, system interaction and other functions and resources
  - SVR directory: sensor and rendering related functions