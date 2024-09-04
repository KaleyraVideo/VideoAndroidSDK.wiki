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
### KaleyraVideoInitializer

It is **strongly recommended** to implement the **abstract class <i>KaleyraVideoInitializer</i>** in order to be notified whenever the KaleyraVideoSDk needs to be configured and connected.
The class will be instantiated from within the SDK when needed.

The implementation of the **abstract class <i>KaleyraVideoInitializer</i>** is useful for some edge cases such as when the app has been killed from the operating system and then a notification (e.g. kaleyra video or chat notifications) is triggering the app restart but the <i>KaleyraVideo.configure(configuration)</i> and <i>KaleyraVideo.connect(userId) { requestToken(loggedUserId) }</i> methods have not been called.

To implement the **abstract class <i>KaleyraVideoInitializer</i>** please refer to the following snippet:

```xml

<!-- app manifest -->

<application>

	[...]

	<meta-data
		android:name="kaleyra_video_initializer"
		android:value="com.example.app.AppKaleyraVideoInitializer" /> <!-- path to your KaleyraVideInitializer implementation -->

</application>
```

Implement the App Initializer as follows:

```kotlin
package com.example.app

// KaleyraVideoInitializer implementation

class AppKaleyraVideoInitializer : KaleyraVideoInitializer() {
    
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

### Optional&Advanced settings

[Logging](https://github.com/KaleyraVideo/VideoAndroidSDK/wiki/Logging) If you want to debug an issue you can plug-in your logging system.

[Customize user details](https://github.com/KaleyraVideo/VideoAndroidSDK/wiki/Customize-user-details#user-details-provider) The userId cannot describe your users properly so if you would like to display in-chat or in-call users adequately for example name and surname or avatar, you must provide details for user them with UserDetailsProvider interface.