App deep linking allows you to launch users directly into an app event or gameplay mode.

# Scenario 1

When you have quality content that needs to be featured in the QIYU AIO device, please upload the images and deep link in "QIYU Developer Platform - App Management - Media Info", below are the steps.

**Log in to QIYU Developer platform, fill in key in "App Management - Media Info", and submit for review**

1. Key is in String form, represents the event to be opened and must be filled in Please make sure the parameters uploaded can be received by your app
2. If your Deep Link's event requires addtional criteria to start, for example open the "Search" page and search "QIYU Developer Platform", then key=search，value=QIYU Developer Platform, the value can be defined by you and does not require to be recorded in the QIYU Developer Platform

**After the review, our team will configure your featured images in the headset**

After the review is passed, the featured content will be configured in the All-in-One device. If the user has the application installed, clicking on the featured content will directly launch the application and jump to a specific page. If the application is not installed, clicking on the featured content will jump to the application introduction page within the store, and guide the user to download.

# Scenario 2

When you have 2 independent apps, e.g. one single player game and one multiplayer game, Deep Link can be established between the 2 apps. The user can join the multiplayer game from the single player game.

Deep Link need to integrate in the app sending the request and the target app:

**API**

```C#
    /// <summary>Open Other app</summary>;
    /// <param name="packageName">;Package Name</param>;
    /// <param name="deepLink">;Deep Link</param>;
 public static void LaunchOtherApp(string app_id, string key, string value) 
    { 
            QVRSDKCorePlugins.QVR_LaunchOtherApp(app_id, key, value); 
    }

/// <summary> 
/// Get deep connection information 
/// </summary> 
/// <param name="callback">Callback</param> 
public static void GetDeepLink(RequestCallback callback) 
{ 
        QVRSDKCorePlugins.QVR_GetDeepLink(QVRMessageManager.AddRequest(callback)); 
}
```

# Sample

- Developer's A app opens B app, calls LaunchOtherApp and transfer Deep Link parameters
- B app, after initialization, callsGetDeepLink to get the Deep Link parameters

```C#
QVRPlugin.LaunchOtherApp("70519169", "show", "1"); 
QVRPlugin.GetDeepLink(   RequestCallbackByJson<QVRPlugin.QVRMessageResult<QVRPlugin.DeepLinkParam>>.Create((QVRPlugin.QVRMessageResult<QVRPlugin.DeepLinkParam> ret) => 
{ 

}));
```
