You can set up account linking between a user’s account in your system and their iQIYI account. This gives your system access to their alias, which is their iQIYI username, and their org-scoped ID, which is their identity across iQIYI apps for your organization. How to set up account linking with iQIYI, and steps to retrieve an ID and alias are described in more detail in the following sections.

```C#
/// <summary>Acquire Qiyu Account Info</summary>;
/// <param name="callback">;</param>;
public static void GetQiyuAccountInfo(RequestCallback callback)
{
QVRSDKCorePlugins.QVR_GetQiyuAccountInfo(QVRMessageManager.AddRequest(callback), QVRMessageManager.CallBackPtr);
}
```

Sample:

```C#
// Get Qiyu Account information 
QVRPlugin.GetQiyuAccountInfo( 
RequestCallbackByJson<QVRPlugin.QVRMessageResult<QVRPlugin.QiyuAccountInfo>>.Create((QVRPlugin.QVRMessageResult<QVRPlugin.QiyuAccountInfo> msg) => 
{ 
    if (msg.IsSuccess()) 
    { 
        Debug.Log("GetQiyuAccountInfo= " +msg.data.icon +"  "+ msg.data.name +"  "+ msg.data.uid); 
    } 
}));
```

