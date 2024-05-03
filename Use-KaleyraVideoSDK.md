The KaleyraVideo represents the main facade of the SDK.

## Configure KaleyraVideo SDK
In order to configure the KaleyraVideoSDK correctly the following is required:

- Setup a KaleyraVideo SDK configuration with [appId](https://github.com/KaleyraVideo/VideoAndroidSDK/wiki/Get-Your-Credentials)
- Specify an Environment (Production or Sandbox)
- Specify the connection Region
- Pass the configuration as a parameter to the configure method of KaleyraVideo instance.

```kotlin
val configuration = Configuration(
        appId = "mAppId_xxx",
        environment = Environment.Sandbox // Production
        region = Region.Europe // India, US
    )
KaleyraVideo.configure(configuration)
```
### KaleyraVideoService

It is **strongly recommended** to implement the **abstract service <i>KaleyraVideoService</i>** in order to be notified whenever the KaleyraVideoSDk needs to be configured and connected.

The implementation of the **abstract service <i>KaleyraVideoService</i>** is useful for some edge cases such as when the app has been killed from the operating system and then a notification (e.g. kaleyra video or chat notifications) is triggering the app restart but the <i>KaleyraVideo.configure(configuration)</i> and <i>KaleyraVideo.connect(userId) { requestToken(loggedUserId) }</i> methods have not been called.

To implement the **abstract service <i>KaleyraVideoService</i>** please refer to the following snippet:

```xml

<!-- app manifest -->

<service
    android:name=".DemoAppKaleyraVideoService"
    android:exported="false">
        <intent-filter>
            <!-- 
              Do not modify this, the action must be set with value "kaleyra_video_sdk_configure" 
              to let this service be started from the KaleyraVideoSDK
            -->
            <action android:name="kaleyra_video_sdk_configure" />
        </intent-filter>
</service>
```

```kotlin
// KaleyraVideoService implementation

class DemoAppKaleyraVideoService : KaleyraVideoService() {
    
    override suspend fun onRequestKaleyraVideoConfigure(): Unit = configure()

    private fun configure() {
        if (KaleyraVideo.isConfigured) return
        val configuration = Configuration(
            "appId",
            Environment.Production,
            Region.Europe
        )
        KaleyraVideo.configure(configuration)
    }
    
    override fun onRequestKaleyraVideoConnect() = connect()

    private fun connect() {
        KaleyraVideo.connect("userId") { requestToken("userId") }
    }
}
```

### Before Connection
A *userID* should already exists in our service. Your backend needs to create it by invoking this api [create_user](https://developers.kaleyra.io/reference/video-v2-user-post)

### Connect KaleyraVideo SDK

KaleyraVideo SDK can be connected in two ways:

- via *<b>access token</b>*
- via *<b>access link</b>*

> [!IMPORTANT]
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
