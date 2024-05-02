## Receive calls on Kaleyra Video SDK (outbound calls)

**Operator/User** *calls* **user logged-in on mobile sdk**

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
        KaleyraVideo.connect("userId") { requestToken("userId") }
    }
}
```

The KaleyraVideoSDK is now ready to receive and prompt outbound calls.

---
## Place calls from Kaleyra Video SDK (inbound calls)

**User logged-in on mobile sdk** *calls* another **user/operator**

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
        KaleyraVideo.connect("userId") { requestToken("userId") }
    }
}
```

2) Place the call

```kotlin
KaleyraVideo.conference.call(listOf("user1"))
```

---

## Call links

The best way to work with **<i>call urls</i>** is to connect Kaleyra Video SDK using the **<i>call url</i>** without authenticating with an access token. This will connect the Kaleyra Video SDK in a temporary session that lasts as long as the call.


1) Configure KaleyraVideoSDK

```kotlin
val configuration = Configuration(
	"appId",
	Environment.Production,
	Region.Europe // your registration region
)
KaleyraVideo.configure(configuration)
```

2) Connect **Kaleyra Video SDK** via **<i>access link</i>**. The created session will lasts as long as the call is ongoing.

```kotlin
KaleyraVideo.connect("https://sandbox.bandyer.com/eu/direct-rest-call-handler/xxxxxxxxxxxxxxxxxxxx")

```