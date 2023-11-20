Logging can be enabled via the Kaleyra Video Configuration object.

**It is not advised to log release configuration for security reasons**

```java
val configuration = Configuration(
        appId = "appId",
        environment = Environment.Production,
        region = Region.Europe,
        logger = object : PriorityLogger() {
            override fun debug(tag: String, message: String) {
                Log.d(tag, message)
            }

            override fun error(tag: String, message: String) {
                Log.e(tag, message)
            }

            override fun info(tag: String, message: String) {
                Log.i(tag, message)
            }

            override fun verbose(tag: String, message: String) {
                Log.v(tag, message)
            }

            override fun warn(tag: String, message: String) {
                Log.w(tag, message)
            }
        }
    )
    KaleyraVideo.configure(configuration)
```