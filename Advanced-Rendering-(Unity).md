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


# Vulkan Graphic API

Vulkan is a modern graphics API, similar to OpenGL ES in many respects (OpenGL ES is the main graphics API used in the development of Qiyu 3 applications), which can bring better CPU rendering performance, but it cannot improve GPU performance.

The specific steps to open Vulkan settings are as follows:

1. Open Unity Editor> Build Settings> Player Settings> Settings for Android
2. Find Other Settings, tick off the Auto Graphic API option, and add Vulkan under Graphic API.
3. Arrange Vulkan on top of OpenGLES under Graphic API.

![](https://github.com/iQIYIVR/QIYU_VR_v3/blob/main/img/advanced.rendering.vulkan.unity.png)

> Known issues
> - In our performance test, it was found that the Vulkan API is roughly equivalent to OpenGL ES performance. There may be some improvements in the performance of some games. If your application uses Vulkan but the performance is reduced compared to OpenGL ES, please submit it as an error to our team, we will evaluate and fix accordingly.
> - Vulkan API is currently an experimental function, which may cause interruption or crash of the application. This will be solved before the official release. If your application has no issues after using Vulkan, we encourage you to upgrade your project to Vulkan.