QIYU supports free DLC upload and download services to help reduce the APK size and download.

# DLC Upload

When the APK is too large and difficult to download, for example when screenshots and trailers need to be linked with app, QIYU offers an easy DLC file upload function (must be compressed files, 5 files max and each not exceeding 3.5G), you can define when these DLC files are downloaded to reduce APK size.

The DLC follows the APK version, so the DLC under this version can be updated at any time, and you can freely define which DLC file needs to be downloaded for this version of the APK, without needing to update the APK.

# DLC Download

1. After DLC file upload, you can get DLC info through below：

```C#
/// <summary>Acquire DLC Update Info</summary>;
/// <param name="app_id">;AppID</param>;
/// <param name="curVersion">;Current Application Version </param>;
/// <param name="callback">;callback </param>;
public static void GetAppUpdateInfo(string app_id, string curVersion, RequestCallback callback) 
{ 
QVRSDKCorePlugins.QVR_GetAppUpdateInfo(QVRMessageManager.AddRequest(callback), app_id, curVersion); 
}
```

Sample:

```C#
QVRPlugin.GetAppUpdateInfo( 
    "70519169", 
    "1", 
   RequestCallbackByJson<QVRPlugin.QVRMessageResult <QVRPlugin.AppUpdateInfo>>.Create((QVRPlugin.QVRMessageResult<QVRPlugin.AppUpdateInfo> msg1) => 
   { 
       if (msg1.IsSuccess()) 
       { 
      
       }  
   }));
```

2. After getting DLC info, the developer downloads asset files according to DLC info, and defines the download and update scenarios, and interaction. Then the user will get the complete functionality and experience after opening the app. 

