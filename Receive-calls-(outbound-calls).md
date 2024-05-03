**User logged-in on mobile sdk** *receives a call* from **Operator/User**

1) implement abstract service KaleyraVideoService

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
            Environment.Production,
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
> Check this guide to learn how to handle push notifications. [Handle Push Notifications](https://github.com/KaleyraVideo/VideoAndroidSDK/wiki/Handle-Push-Notifications)

> [!TIP]
> Check this guide to learn how to customize the displayed images and names of the participants. [Customize user details](https://github.com/KaleyraVideo/VideoAndroidSDK/wiki/Customize-user-details#user-details-provider)

> [!TIP]
> Check this guide to learn how to customize the displayed actions in a call. [Customize displayed call actions](https://github.com/KaleyraVideo/VideoAndroidSDK/wiki/Call-Flows#update-displayed-call-actions)


