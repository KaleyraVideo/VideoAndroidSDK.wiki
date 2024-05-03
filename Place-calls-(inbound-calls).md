**User logged-in on mobile sdk** *calls* another **user/operator**

## Implement abstract service KaleyraVideoService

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

2) Place the call

```kotlin
val callUI: Result<CallUI> = KaleyraVideo.conference.call(listOf("userB")) {
    preferredType = Call.PreferredType.audioVideo() // or audioUpgradable(), audioOnly() 
    // recordingType = Call.Recording.Type.manual() /* or Call.Recording.Type.automatic() */
    // maxDuration = 60L /* max duration in seconds >= 60 */
}.getOrNull()
```

> [!TIP]
> [Customize user details](https://github.com/KaleyraVideo/VideoAndroidSDK/wiki/Customize-user-details#user-details-provider)

> [!TIP]
> [Customize displayed call actions](https://github.com/KaleyraVideo/VideoAndroidSDK/wiki/Call-Flows#update-displayed-call-actions)