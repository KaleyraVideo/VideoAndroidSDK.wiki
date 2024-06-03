**User logged-in on mobile sdk** *receives a call* from **Operator/User**

> The operator can create the call using 
- [restApi](https://developers.kaleyra.io/reference/video-make-a-video-call-with-rest-api)
- [android sdk](https://github.com/KaleyraVideo/VideoAndroidSDK)
- [iOS sdk](https://github.com/Bandyer/Bandyer-iOS-SDK)
- [web sdk](https://github.com/Bandyer/Bandyer-Chat-Widget)

## Add & Implement abstract service KaleyraVideoService

This service will be called every time the SDK requires to be configured or connected.

### onRequestKaleyraVideoConfigure()
This function will be called in the following scenarios:
- The SDK has not been yet configured. 
- The SDK requires to be configured to be able to connect to the right environment.
- The SDK has been configured but due to a system behaviour it needs to be renewed.

### onRequestKaleyraVideoConnect()
This function will be called in the following scenarios:
 - a kaleyra push notification has been received (with automatic handling strategy -[see here for more details](https://github.com/KaleyraVideo/VideoAndroidSDK/wiki/Handle-Push-Notifications) )
 - a call/chat has been created from the android client to another endpoint (related to [inbound calls use-case](https://github.com/KaleyraVideo/VideoAndroidSDK/wiki/Place-calls-(inbound-calls)))
 - the SDK has been connected and the app has come back to foreground from a background/lockscreen situation.

If correctly implemented the function will connect to Kaleyra services and fetch the calls or chats.

When you implement the connection you will be request to forward a jwt token via a callback **accessTokenProvider**. 

You must get this token from your server that can request it to our server with an authenticated rest see [here](https://developers.kaleyra.io/reference/video-v2-sdk-post)


**Add this service in the Manifest.xml and configure it knowing the behaviour described above.**

```xml
<!-- app manifest -->
<application>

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

</application>	
```

```kotlin
// KaleyraVideoService implementation

class DemoAppKaleyraVideoService : KaleyraVideoService() {
    
    override suspend fun onRequestKaleyraVideoConfigure(): Unit = configure()

    private fun configure() {
        if (KaleyraVideo.isConfigured) return
        val configuration = Configuration(
            "appId",
            Environment.Sandbox,
            Region.Europe // your registration region
        )
        KaleyraVideo.configure(configuration)
    }
    
    override fun onRequestKaleyraVideoConnect() = connect()

    private fun connect() {
        KaleyraVideo.connect("userId", accessTokenProvider = { requestDate: Date ->
             Result.success("token")
       })
    }
}
```

The KaleyraVideoSDK is now ready to receive and prompt outbound calls.

> [!TIP]
> [Handle Push Notifications](https://github.com/KaleyraVideo/VideoAndroidSDK/wiki/Handle-Push-Notifications)

> [!TIP]
> [Customize user details](https://github.com/KaleyraVideo/VideoAndroidSDK/wiki/Customize-user-details#user-details-provider)

> [!TIP]
> [Customize displayed call actions](https://github.com/KaleyraVideo/VideoAndroidSDK/wiki/Call-Flows#update-displayed-call-actions)


