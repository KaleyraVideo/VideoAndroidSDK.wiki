## Android Studio Project Setup

KaleyraVideo requires AndroidX.

> Migration process to AndroidX is quite simple with the Android Studio migration support.
If your app needs to be updated to AndroidX please refer to: [https://developer.android.com/jetpack/androidx/migrate](https://developer.android.com/jetpack/androidx/migrate).

If your app is built using Kotlin language, please consider that the minimum supported language version for KaleyraVideo SDK is v1.9.0.

KaleyraVideo SDK requires API 33, JDK 17, Java version 1.8 and has a minumin sdk version set on API 21.

```groovy
android {
    compileSdkVersion 33
    buildToolsVersion 33.0.0
    
    defaultConfig {
        applicationId "com.example.demo_app"
        minSdkVersion 21
        targetSdkVersion 33
        
        [...]
   }
   
    compileOptions {
        sourceCompatibility JavaVersion.VERSION_1_8
        targetCompatibility JavaVersion.VERSION_1_8
    }
    
    [...]
}
```