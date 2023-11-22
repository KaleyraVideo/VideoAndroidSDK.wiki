## Configure KaleyraVideo SDK
In order to configure the KaleyraVideoSDK correctly the following is required:

- Setup a KaleyraVideo SDK configuration with [appId](https://github.com/KaleyraVideo/KaleyraVideoSDK/wiki/Get-Your-Credentials)
- Specify an Environment (Production or Sandbox)
- Specify the connection Region
- Pass the configuration as a parameter to the configure method of KaleyraVideo instance.

```kotlin
val configuration = Configuration(
        appId = appConfiguration.appId,
        environment = Environment.create(appConfiguration.environment),
        region = Region.create(appConfiguration.region),
        logger = object : PriorityLogger() {

            override fun verbose(tag: String, message: String) {
                Log.v(tag, message)
            }

            override fun debug(tag: String, message: String) {
                Log.d(tag, message)
            }

            override fun info(tag: String, message: String) {
                Log.i(tag, message)
            }

            override fun warn(tag: String, message: String) {
                Log.w(tag, message)
            }

            override fun error(tag: String, message: String) {
                Log.e(tag, message)
            }
        }
    )
KaleyraVideo.configure(configuration)
```

### Optional&Advanced settings

[Logging](https://github.com/KaleyraVideo/KaleyraVideoSDK/wiki/Initialize-KaleyraVideoSDK/Logging) If you want to debug an issue you can plug-in your logging system.

[Customize user details](https://github.com/KaleyraVideo/KaleyraVideoSDK/wiki/Customize-user-details) The userAliases cannot describe your users properly so if you would like to display in-chat or in-call users adequately for example name and surname, you must provide details for user alias with UserContactProvider interface.

[Customize user details](https://github.com/KaleyraVideo/KaleyraVideoSDK/wiki/Customize-user-details#user-details-formatter) display The user details formatter is the interface that defines how to format a user provided. For example while in chat you may want to display the users email and while in call you may want to use the nickname.