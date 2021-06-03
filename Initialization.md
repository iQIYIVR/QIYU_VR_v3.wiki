Prior to submitting your application to the QIYU Developer Platform, the QIYU SDK must be initialized according to the following：

# Unity

```C#
/// <summary>Initialize SDK</summary>;
/// <param name="app_id">APPID</param>;
/// <param name="developer_id">DeveloperID</param>;
/// <param name="app_secret">App SecureKey</param>;
/// <param name="sign_key">App API Signature Key</param>;
public static void InitQiyuSDK(string app_id, string developer_id, string app_secret, string sign_key)
{
    QVRSDKCorePlugins.QVR_InitQiyuSDK(app_id, developer_id, app_secret, sign_key);
}
```

**Parameters Description**

* `developer_id`、`app_secret`、`sign_key`：will be generated automatically after the QIYU team assigns your developer account, you can log in to the QIYU developer site, click on your "Developer Name" at the top right corner to view the above parameters.

* `app_id`: after logging in to the QIYU developer site and having uploaded your applications, the system will generate an `app_id` for every application. 

Sample:

```C#
///First, you need to monitor the SDK initialization result 
QVRMessageListener.AddListener(QVRMessageCode.QiyuSdkInit, ret => 
{ 
QVRPlugin.QVRMessageResult<QVRPlugin.SDKInit> msg = ret[0] as QVRPlugin.QVRMessageResult<QVRPlugin.SDKInit>; 
if (msg.IsSuccess()) 
{ 
}  
});
///Initialize SDK 
QVRPlugin.InitQiyuSDK( 
"70519169", 
"820903", 
"04c8f3a2d398a09debdb34902f278e2a", 
"bc85d655c3416d5abdd98d4f7184fa22");
```
 
After the app is initialized, the developer should first initialize the SDK to verify the identity of the developer. All platform interfaces need to be called after successful authentication. Otherwise, initialization failure will be returned in the following monitoring code.

Sample:

```C#
QVRMessageListener.AddListener(QVRMessageCode.QiyuSdkInit, ret => 
{ 
QVRPlugin.QVRMessageResult<QVRPlugin.SDKInit> msg = ret[0] as QVRPlugin.QVRMessageResult<QVRPlugin.SDKInit>; 
if (！msg.IsSuccess()) 
{ 
///Called when the initialization is not successful.
}  
});
```

# Platform Solution

- [IQIYI Account Linking](https://github.com/iQIYIVR/QIYU_VR_v3/wiki/IQIYI-Account-Linking)
- [App Deep Linking](https://github.com/iQIYIVR/QIYU_VR_v3/wiki/App-Deep-Linking)
- [Downloadable Content (DLC)](https://github.com/iQIYIVR/QIYU_VR_v3/wiki/Downloadable-Content-(DLC))

