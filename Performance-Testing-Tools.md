The performance check tool requires sdcard write permission, which is set in settings.

![](https://github.com/iQIYIVR/QIYU_VR_v3/blob/main/img/dev.tools.performance.testing.png)

Turn on performance check and print performance indicators in real time during operation.

- **Enable**: `adb shell setprop persist.sys.qiyi.performance 1`
- **Disable**: `adb shell setprop persist.sys.qiyi.performance 0`

> After opening, a file will be generated under the /sdcard/ path. File name: package name-performance.csv

# Performance analysis index

* `Time Stamp`: Time Stamp (mm)
* `FPS`: Frame Rate
* `averagePredictionMilliseconds`: Average Prediction Time
* `poseFetchTimeNs`: Pose Fetch Time Stamp (ns)
* `adjustedTimeNano`: Adjust Time (ns)
* `leftPredictionFrame.isBefore`: Whether the left eye prediction frame is early
* `leftPredictionFrame.timeSinceVrStart`: Current Start Time
* `leftPredictionFrame.frameIndex`: Frame No.
* `leftPredictionFrame.diffTimeMs`: Time Difference
* `rightPredictionFrame.isBefore`: Whether the right eye prediction frame is early
* `rightPredictionFrame.timeSinceVrStart`: Current Start Time
* `rightPredictionFrame.frameIndex`: Frame No.
* `rightPredictionFrame.diffTimeMs`: Time Difference
* `cpuPerfLevel`: CPU Level
* `gpuPerfLevel`: GPU Level
* `EyeBufferWidth`: EyeBufferWidth
* `EyeBufferHeight`: EyeBufferHeight
* `displayRefreshRateHz`: Display Refresh Rate
* `minVsyncs`: Minimal Vsyncs
* `invalidFrame`: Invalid frame within 1seconds
* `frameTimeNano`: 1 frame time
* `gpuRenderTimeNano`: GPU rendering time
* `cpuFrameTimeNano`: CPU rendering time
* `sleepTime`: The current delay time
