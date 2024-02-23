The KaleyraVideo represents the main facade of the SDK.

### Before Connection




### Connect KaleyraVideo SDK

KaleyraVideo SDK can be connected in two ways:

- via *<b>access token</b>*
- via *<b>access link</b>*

> [!IMPORTANT]
> - The *userID* should already exists in our service. Your backend needs to create it by invoking this api [create_user](https://developers.kaleyra.io/reference/video-v2-user-post)
> - The *accessToken* should be generated from your backend by invoking this api [get_credentials](https://developers.kaleyra.io/reference/video-v2-sdk-post). Be aware that it expires. The callback will be called multiple times every time a new token is needed to refresh the user session.
> - The *accessLink* should be generated from your backend by invoking this api [create_room](https://developers.kaleyra.io/reference/video-v2-room-post). Be aware that it can only be used to enter in a room and when that room is closed/deleted it will automatically expire. 

### Connecting with an access token

The connect API <b>must be called after</b> that the configure API has been invoked.
The token should be provided to the lambda function passed to the *connect* api as a Result<String> object.

```kotlin 
KaleyraVideo.connect("userId") {
    // retrieve asynchronously the user token and then return it as a Result
    Result.success("token")
}
```

Note that if KaleyraVideo is already connected via access link, connecting via access token with the same user or with another user is not allowed. The current access token session must be ended before connecting again.

### Connecting with an access link

KaleyraVideo can optionally be connected using a call url link.
The session that will be created using the call url link as access link will last only for the duration of the joined call. 

<b>All the sdk feature will be restricted on the call represented by the call link url.</b>

In addition the only chat accessibile will be the chat related to the current call specified by the call link url.

Remember to configure the KaleyraVideoSDK as described [here](https://github.com/KaleyraVideo/VideoAndroidSDK/wiki/Configure-KaleyraVideoSDK#configure-kaleyravideo-sdk).

To connect via a call url please refer to the following code:

```kotlin
KaleyraVideo.connect("accessLink")
```

At the end of the call the KaleyraVideoSDK will be automatically disconnected and all persisted data will be cleared as well.


Note that if KaleyraVideoSDK is already connected via access token, connecting via access link with the same user or with another user is not allowed. The current access link session must be ended before connecting again.


### Disconnect KaleyraVideo SDK
To disconnect KaleyraVideo invoke the following method:

```kotlin
KaleyraVideo().disconnect();
```

### Reset KaleyraVideo SDK
To reset the configuration and will also disconnect the KaleyraVideo invoke the following method:

```kotlin
KaleyraVideo.reset();
```

### Clear all user data
Call disconnect API with optional boolean parameter set to _true_ to delete all the local data saved for the userAlias used for the KaleyraVideo initialization.

```kotlin
KaleyraVideo.disconnect(clearSavedData = true);
```
