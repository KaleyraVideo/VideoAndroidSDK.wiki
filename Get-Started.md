## Add Kaleyra Video SDK to your android application [![Download](https://badgen.net/maven/v/metadata-url/https/maven.bandyer.com/releases/com/kaleyra/video-sdk/maven-metadata.xml?label=maven.bandyer.com/releases)](https://maven.bandyer.com/index.html#releases/com/kaleyra/video-sdk/)
Once you have SDK credentials you may now want to add this library in your android project application.

### Step 1
Add it in your root build.gradle at the end of repositories:
```gradle
allprojects {
    repositories {
        ...
        maven { url 'https://maven.bandyer.com/releases' }
    }
}
```
### Step 2 
Add this line into **app/build.gradle** file:

```gradle
implementation(platform("com.kaleyra:video-sdk-bom:$kaleyraVideoSdkVersion"))
implementation 'com.kaleyra:video-sdk'
```

or use the sdk for smartglasses:

```gradle
implementation(platform("com.kaleyra:video-sdk-bom:$kaleyraVideoSdkVersion"))
implementation 'com.kaleyra:video-glasses-sdk'
```

> In case you are not experienced
> see [here](https://github.com/Bandyer/Bandyer-Android-SDK/blob/master/app/build.gradle#L156) to get a better idea on where it should be added

