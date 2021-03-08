Learn how to import QIYU Unity VR SDK Package and do basic testing for your environment.

> Prerequisites:
> We assume that you have an understanding of what virtual reality is and the terms it uses. If not, check the [Unity Glossary](https://unity3d.com/what-is-xr-glossary).
> Before using the QIYU VR SDK, we highly recommend that you to read [Unity XR Document](https://docs.unity3d.com/Manual/XR.html), then correctly install the Unity Editor and ADB debugging tools.

# Supported Devices
QIYU 3

# Software Requirements
Development Software:
* Unity Editor (Recommend version 2018.4.6, 2019.4.12, 2019.4.16, 2019.4.18, 2019.4.20)
* Android SDK API level 26 and above.
* JDK 1.8.0 and above.

# Quick Start 
* Step 1: Open Unity Editor, and create a New 3D Project
* Step 2: Modify the platform to the Android platform
* Step 3: Import SDK Package
* Step 4: Drag the QVRMain prefab into the scene
* Step 5: Delete the Main Camera, and create an object
* Step 6: Simulation Run
Click the Run button, and use the single camera mode in the editor.
* Step 7: Built Package
Modify the configuration as follows:
* Step 8: Installed into the QIYU-3 to run

# Important Notes

In the UI system, set the value of the Canvas EventCamer property to the EventCamera object of QVRMain

PlayerSetings  XRSettings