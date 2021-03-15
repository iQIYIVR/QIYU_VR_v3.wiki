This guide describes advanced rendering features that can assist performance.

# Fixed Foveated Rendering(FFR)

> FFR can optimize the rendering of VR scenes. This technology achieves the purpose of optimizing rendering by providing full resolution (lossless) for the center of the field of view and reducing the resolution of the peripheral field of view (outside the focus area of the human eye).
FFR refers to fixing the focus of the field of view at the center of the viewport to achieve the effect of gradually reducing the sharpness from the center to the surroundings.

Turn on and configure the "Foveated Rendering" option as shown below `SvrManager.cs` component in SvrCamera object:

![](https://github.com/iQIYIVR/QIYU_VR_v3/blob/main/img/advanced.rendering.ffr.unity.png)

The higher the Foveation Level, the higher the efficiency, but the further away from the focus, the more pixels are lost. Med level is recommended.

* **Low Level**: Foveation Gain=(2,2), Foveation Area=0, Foveation Minimum=0.125

* **Med Level**: Foveation Gain=(3,3), Foveation Area=1, Foveation Minimum=0.125

* **High Level**: Foveation Gain=(4,4), Foveation Area=2, Foveation Minimum=0.125

# VR Compositor Layers

The compositor layer allows you to render certain forms of content, such as text, video, or texture, at a higher quality than traditional eye buffer rendering.

> Note: When using Overlay, observe nearby objects to block distant objects, otherwise it may cause discomfort or slight shaking.

"VR compositor layer" only needs to hang the `SvrOverlay.cs` script (Path: `Assets/QYVRSDK/SVR/Scripts/SvrOverlay.cs`) in the Hierarchy view of the Unity Editor to the created GameObject, and the related properties are set as follows:

![](https://github.com/iQIYIVR/QIYU_VR_v3/blob/main/img/advanced.rendering.overlay.unity.png)


# Vulkan API

Graphics APIs do not support Vulkan for the time being. For OpenGLES2 and OpenGLES3, the developers need to choose according to their needs.
Multi-thread rendering is supported, Refer to the Unity official document for details: (https://docs.unity3d.com/ScriptReference/SystemInfo-graphicsMultiThreaded.html)
