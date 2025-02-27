# Upgrade to v4.+

This new version comes with general improvements, comes with APIs that have been simplified to let the SDK integration be easier for third part apps.

The new version of the SDK brings a lot of new features and simplifies the integration flow by a huge margin.
***

## Updated Requirements
- kotlin 1.9.0 or newer
- target api 33 ([lower apis are deprecated from play store since January 2023](https://developer.android.com/google/play/requirements/target-sdk))
- kotlinCompilerExtensionVersion 1.5.3 or newer
- JDK 17
- jvmTarget = "1.8"

## UI fully re-written in compose
 - For more details you can view the open-sourced code of this repo

##  APIs changes
 The APIs will no longer be made with Java-flavored. They will be fully developed in Kotlin and for it only. 
 > | N.B. The SDK will continue to work with Java projects, it just will not be beautiful when used in java.


## Configure the KaleyraVideo (previously BandyerSDK)
- The SDK configuration has been changed and must be now implemented using the new API on the BandyerSDK singleton that follows:

<table>
<tr><td>v4</td><td>v3</td></tr>	
<tr>
<td>

```kotlin
val configuration = Configuration(
	"mAppId_xxx",  
	Environment.Sandbox,
	Region.Europe, // or Region.India or Region.US
        // httpStack,  
        // logger
)
KaleyraVideo.configure(configuration)

```

</td>
<td>

```kotlin
val configuration = BandyerSDKConfiguration.Builder(
	"mAppId",
	Environment.Sandbox,
	Region.Eu) 
// .httpStack(okHttpClient)
// .logger(logger)
  .build()
BandyerSDK.getInstance().configure(configuration)
```
</td>
</tr>
</table>

## Connect 

<table>
<tr><td>v4</td><td>v3</td></tr>	
<tr>
<td>

```kotlin
KaleyraVideo.connect("userA",  { expiresAt ->
    Result.success("fetchedTokenFromYourServer") // or Result.fail()
}) // returns a Deferred<User>
 ```
</td>
<td>

 ```kotlin
val session = Session("userA",object :AccessTokenProvider{
	override fun provideAccessToken(userId: String, completion: Completion<String>) {
		completion.success("fetchedTokenFromYourServer") // completion.fail()
	}
})
BandyerSDK.getInstance().connect(session)
```
</td>
</tr>
</table>


## Connect Access Link

<table>
<tr><td>v4</td><td>v3</td></tr> 
<tr>
<td>

```kotlin
KaleyraVideo.connect("https://") // returns a Deferred<User>
 ```
</td>
<td>

 ```kotlin
var callIntent = BandyerIntent.Builder().startFromJoinCallUrl(currentActivity,"https://....").build()
startActivity(callIntent)
```
</td>
</tr>
</table>

## Disconnect

<table>
<tr><td>v4</td><td>v3</td></tr>	
<tr>
<td>

```kotlin
KaleyraVideo.disconnect(clearSavedData = false)
```
</td>
<td>

 ```kotlin
BandyerSDK.getInstance().disconnect(clearSavedData = true) // or BandyerSDK.getInstance().disconnect()
```
</td>
</tr>
</table>


## Reset

<table>
<tr><td>v4</td><td>v3</td></tr>	
<tr>
<td>

```kotlin
KaleyraVideo.reset()
```
</td>
<td>

 ```kotlin
BandyerSDK.getInstance().reset()
```
</td>
</tr>
</table>

## Handle push notifications
You no longer need to give any payload to the KaleyraVideo.
You are only required to configure & connect the KaleyraVideo.

Please follow the client side requirements as specified [here](https://github.com/KaleyraVideo/VideoAndroidSDK/wiki/Handle-Push-Notifications#client-side-steps-required).
> N.B. After the connect the KaleyraVideo will auto sync with the incoming calls and chat messages 

## Start a call

<table>
<tr><td>v4</td><td>v3</td></tr>	
<tr>
<td>

```kotlin
KaleyraVideo.conference.call(listOf("userB")) { // vararg
  callType = Call.Type.AudioOnly // Call.Type.AudioUpgradable, Call.Type.AudioVideo
    // recordingType = Call.Recording.Type.manual() // Call.Recording.Type.automatic()
    // maxDuration = 60L // in seconds >= 60
}: Result<Call>
```
</td>
<td>

 ```kotlin
var callIntent = BandyerIntent.Builder().startWithAudioCall(activity) //  startWithAudioUpgradableCall, startWithAudioVideoCall
      .with(arrayListOf("userB"))
      .build()

startActivity(callIntent)
```
</td>
</tr>
</table>


## Call properties
```kotlin
// call.id
// call.creationDate
// call.state
// call.type
// call.participants
// call.time.maxDuration, call.time.elapsed, call.time.remaining
// call.inputs
// call.effects
// call.recording.state, call.recording.type
// call.whiteboard
// call.sharedFolder
```


## Join a call

<table>
<tr><td>v4</td><td>v3</td></tr>	
<tr>
<td>

```kotlin
KaleyraVideo.conference.joinUrl("https://....") : Result<Call>
```
</td>
<td>

 ```kotlin
var callIntent = BandyerIntent.Builder().startFromJoinCallUrl(currentActivity,"https://....").build()
startActivity(callIntent)
```
</td>
</tr>
</table>

## Start a chat

<table>
<tr><td>v4</td><td>v3</td></tr>	
<tr>
<td>

```kotlin
// this will create the unique chat between logged user and "userB"
KaleyraVideo.conversation.chat(currentActivity, userId = "userB") : Result<Chat>

// this will create the unique chat between logged user, "userB" and "userC"
KaleyraVideo.conversation.chat(currentActivity, userIds = listOf("userB", "userC")): Result<ChatUI> 

// this will always create a new group chat between logged user, "userB" and "userC" with the 
// group chat friendly name set as "soccer team!"
KaleyraVideo.conversation.chat(currentActivity, userIds = listOf("userB", "userC"), friendlyName = "soccer team!"): Result<ChatUI> 
```
</td>
<td>

 ```kotlin
var chatIntent =  BandyerIntent.Builder().startWithChat(currentActivity).with("userB").build()
startActivity(chatIntent)
```
</td>
</tr>
</table>


# Advanced

##  Call UI tools/actions
SDK actions definition has been strongly simplified

<table>
<tr><td>v4</td><td>v3</td></tr>	
<tr>
<td>

```kotlin
KaleyraVideo.conference.call.onEach { ongoingCall ->
	ongoingCall.buttonsProvider { defaultButtons ->
		 defaultButtons + CallUI.Buttons.FileShare
	}
}.launchIn(MainScope()) 

```
</td>
<td>

 ```kotlin
val callOptions: CallOptions = CallOptions()
            .withRecordingEnabled(AUTOMATIC)
            .withBackCameraAsDefault()
            .withProximitySensorDisabled()
            .withFeedbackEnabled()

val callCapabilitySet = CustomCapabilitySet(
    CustomChatConfiguration(),
    CustomFileShareConfiguration(),
    CustomScreenShareConfiguration(),
    CustomWhiteboardConfiguration()
)

val customCallConfiguration = CustomCallConfiguration(callCapabilitySet, callOptions)

BandyerSDK.getInstance().configure(
    BandyerSDKConfiguration.Builder("mAppId", Environment.Sandbox, Region.Eu).tools {
        withCall {
            callConfiguration = customCallConfiguration
        }
    }.build()
)
```
</td>
</tr>
</table>

## Chat UI tools/actions

<table>
<tr><td>v4</td><td>v3</td></tr>	
<tr>
<td>

```kotlin
KaleyraVideo.conversation.chats.onEach { chats ->
	chats.forEach {
		it.buttonsProvider = { defaultButtons ->
			defaultButtons + ChatUI.Button.Call(Call.Type.audioVideo())
		}
	}
}.launchIn(MainScope())
```
</td>
<td>

 ```kotlin
val callOptions = CallOptions()
    .withRecordingEnabled(CallRecordingType.AUTOMATIC) 
    .withBackCameraAsDefault()
    .withProximitySensorDisabled()
    .withFeedbackEnabled();

val callConfiguration = CustomChatConfiguration.CustomCapabilitySet.CustomCallConfiguration(
    CustomChatConfiguration.CustomCapabilitySet.CustomCallConfiguration.CustomCapabilitySet(
        CustomFileShareConfiguration(),
        CustomScreenShareConfiguration(),
        CustomWhiteboardConfiguration()
    ),
    callOptions
);

val customChatConfiguration = CustomChatConfiguration(
    CustomChatConfiguration.CustomCapabilitySet(
        audioUpgradableCallConfiguration =   callConfiguration, 
        audioVideoCallConfiguration  = callConfiguration
    )
)


BandyerSDK.getInstance().configure(
    BandyerSDKConfiguration.Builder("mAppId", Environment.Sandbox, Region.Eu).tools {
        withChat {
            chatConfiguration = customChatConfiguration
        }
    }.build()
)
```
</td>
</tr>
</table>


## Call events
- **CallObserver, CallUIObserver & CallEventBroadcastReceiver** have been removed and replaced by **state** flow property

<table>
<tr><td>v4</td><td>v3</td></tr>	
<tr>
<td>

```kotlin
call.state.onEach { println("callState=$it") }.launchIn(MainScope())
```
</td>
<td>

 ```kotlin
val callObserver = object : CallObserver {
    override fun onCallCreated(call: Call) = println("onCallCreated")
    override fun onCallStarted(call: Call) = println("onCallStarted")
    override fun onCallEnded(call: Call) = println("onCallEnded")
    override fun onCallEndedWithError(call: Call, exception: CallException) = println("onCallEndedWithError")
}
BandyerSDK.getInstance().callModule?.addCallObserver(callObserver)
```
</td>
</tr>
</table>

- **CallRecordingObserver** has been removed and replaced by **extras.recording.state** flow property

<table>
<tr><td>v4</td><td>v3</td></tr>	
<tr>
<td>

```kotlin
call.recording
    .flatMapLatest { it.state }
    .onEach {  println("recordingState=$it") }
    .launchIn(MainScope())
```
</td>
<td>

 ```kotlin
val callRecordingObserver = object : CallRecordingObserver {
    override fun onCallRecordingStateChanged(call: Call, callRecordingState: CallRecordingState) = println("onCallRecordingStateChanged")
    override fun onCallRecordingFailed(call: Call, reason: String) = println("onCallRecordingFailed")
}
call.addCallRecordingObserver(callRecordingObserver)
```
</td>
</tr>
</table>


## Chat events
- **ChatObserver & ChatEventBroadcastReceiver** have been removed. You can now know the state of the chat by using the  **state** flow property

<table>
<tr><td>v4</td><td>v3</td></tr>	
<tr>
<td>

```kotlin
chat.state.onEach { println("chatState=$it") }.launchIn(MainScope())
```
</td>
<td>

 ```kotlin
val chatObserver = object : ChatObserver {}
BandyerSDK.getInstance().chatModule?.addChatObserver(chatObserver)
```
</td>
</tr>
</table>

## Module Observer
<table>
<tr><td>v4</td><td>v3</td></tr>	
<tr>
<td>

```kotlin
// for the call
BandyerSDK.conference.state.onEach { println("conferenceState=$it") }.launchIn(MainScope())
// for the chat
BandyerSDK.conversation.state.onEach { println("conversationState=$it") }.launchIn(MainScope())
```
</td>
<td>

 ```kotlin
val moduleObserver = object : BandyerModuleObserver {
    override fun onModuleReady(module: BandyerModule) = println("onModuleReady")
    override fun onModulePaused(module: BandyerModule)  = println("onModulePaused")
    override fun onModuleFailed(module: BandyerModule, throwable: Throwable) = println("onModuleFailed")
    override fun onModuleStatusChanged(module: BandyerModule, moduleStatus: BandyerModuleStatus) = println("onModuleStatusChanged")
}
BandyerSDK.getInstance().addModuleObserver(moduleObserver)
```
</td>
</tr>
</table>

## NotificationListeners
Have been removed as they are not needed.

## Extras

#### FeedbackUI
```kotlin
call.withFeedback = true // or false
```

#### DisableProximity
```kotlin
call.disableProximity = true // or false
```

#### BackCamera/RearCamera as Default

```kotlin
KaleyraVideo.conference.call.onEach {
  it.inputs.useBackCamera()
}.launchIn(MainScope())
```

####  User Identity Verification **Has been removed**

## KaleyraVideoInitializer

Please add and implement abstract class KaleyraVideoInitializer in order to handle edge cases when the connection token expires and the application has been killed from the user or from the system.
Add the following metadata to the **AndroidManifest.xml** inside the application tag. The metadata is needed in order to instantiate your KaleyraVideoInitializer class from within the SDK.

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

class AppAppKaleyraVideoInitializer : KaleyraVideoInitializer() {
    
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
    
}
```

## Client UserDetailsProvider

```kotlin
KaleyraVideo.userDetailsProvider = { userIds: List<String> ->
    Result.success(userIds.map { UserDetails(it,"Alice", Uri.EMPTY) })
}
```


## Theme customization

### Server Theme customization
Since every client had to provide a *Theme* implementation in order to customize the client call and chat UIs, has now been integrated a new convenient and centralized way to achieve the same result.
#### [Logo Customization](https://developers.kaleyra.io/reference/video-v2-companythemelogo-put)
#### [Theme Customization](https://developers.kaleyra.io/reference/video-v2-companytheme-put)

### Client Theme customization

```kotlin
val brandColorSeed = ColorResource(Color(0xFF2A638A).toArgb())
val brandLogoUri = getYourBrandLogoUri()
KaleyraVideo.theme = Theme(
  logo = Theme.Logo(URIResource(brandLogoUri, brandLogoUri)),
  palette = Theme.Palette(seed = brandColorSeed),
  typography = Theme.Typography(fontFamily = KaleyraFontFamily.default),
  config = Theme.Config(style = Theme.Config.Style.System) // or force light mode with Theme.Config.Style.Light and dark with Theme.Config.Style.Dark
)
```