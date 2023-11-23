## Configure KaleyraVideo SDK
In order to configure the KaleyraVideoSDK correctly the following is required:

- Setup a KaleyraVideo SDK configuration with [appId](https://github.com/KaleyraVideo/KaleyraVideoSDK/wiki/Get-Your-Credentials)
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

It is strongly recommended to implement the **abstract service <i>KaleyraVideoService</i>** in order to be notified whenever the KaleyraVideoSDk needs to be configured.

The implementation of the **abstract service <i>KaleyraVideoService</i>** is useful for some edge cases such as when the app has been killed from the operating system and then a notification (e.g. kaleyra video chat notifications) is triggering the app restart but the <i>KaleyraVideo.configure(configuration)</i> method is not called.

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
}
```

### Optional&Advanced settings

[Logging](https://github.com/KaleyraVideo/VideoAndroidSDK/wiki/Logging) If you want to debug an issue you can plug-in your logging system.

[Customize user details](https://github.com/KaleyraVideo/KaleyraVideoSDK/wiki/Customize-user-details) The userAliases cannot describe your users properly so if you would like to display in-chat or in-call users adequately for example name and surname, you must provide details for user alias with UserContactProvider interface.

[Customize user details](https://github.com/KaleyraVideo/KaleyraVideoSDK/wiki/Customize-user-details#user-details-formatter) display The user details formatter is the interface that defines how to format a user provided. For example while in chat you may want to display the users email and while in call you may want to use the nickname.