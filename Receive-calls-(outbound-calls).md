**User logged-in on mobile sdk** *receives a call* from **Operator/User**

> The operator can create the call using 
- [restApi](https://developers.kaleyra.io/reference/video-make-a-video-call-with-rest-api)
- [android sdk](https://github.com/KaleyraVideo/VideoAndroidSDK)
- [iOS sdk](https://github.com/Bandyer/Bandyer-iOS-SDK)
- [web sdk](https://github.com/Bandyer/Bandyer-Chat-Widget)

## Add & Implement abstract service KaleyraVideoInitializer

This App Initializer will be called every time the SDK requires to be configured or connected.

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


**Add this App Initializer in the Manifest.xml and configure it knowing the behaviour described above.**

```xml
<!-- app manifest -->

<application>
[...]
  <provider
    android:name="androidx.startup.InitializationProvider"
    android:authorities="${applicationId}.androidx-startup"
    android:exported="false"
    tools:node="merge">
      <meta-data
        android:name="com.kaleyra.demo_video_sdk.DemoAppKaleyraVideoInitializer"
        android:value="androidx.startup" />
  </provider>
</application>
```

Implement the App Initializer as follows:

```kotlin
// KaleyraVideoInitializer implementation

class DemoAppKaleyraVideoInitializer : KaleyraVideoInitializer() {
    
    override fun onRequestKaleyraVideoConfigure() {
        if (KaleyraVideo.isConfigured) return
        val configuration = Configuration(
            "appId",
            Environment.Production,
            Region.Europe
        )
        KaleyraVideo.configure(configuration)
    }
    
    override fun onRequestKaleyraVideoConnect() {
        KaleyraVideo.connect("userId") { requestToken("userId") }
    }
    
    override fun dependencies(): List<Class<out Initializer<*>>> = super.dependencies()
}
```

The KaleyraVideoSDK is now ready to receive and prompt outbound calls.

> [!TIP]
> [Handle Push Notifications](https://github.com/KaleyraVideo/VideoAndroidSDK/wiki/Handle-Push-Notifications)

> [!TIP]
> [Customize user details](https://github.com/KaleyraVideo/VideoAndroidSDK/wiki/Customize-user-details#user-details-provider)

> [!TIP]
> [Customize displayed call actions](https://github.com/KaleyraVideo/VideoAndroidSDK/wiki/Call-Flows#update-displayed-call-actions)


