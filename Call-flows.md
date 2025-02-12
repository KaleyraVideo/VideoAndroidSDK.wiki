## Get current call 

The current call can be intercepted by adding the following code:

```kotlin
KaleyraVideo.conference.call.onEach { call -> 
     
}.launchIn(MainScope())
```

## Update displayed call buttons

Call buttons represents capabilities that are enabled on the call UI.
To update or modify the call actions please refer to the following snippet:

```kotlin
KaleyraVideo.conference.call.onEach { ongoingCall ->
                
	ongoingCall.buttonsProvider = { defaultButtons ->
		defaultButtons + CallUI.Button.FileShare
	}
                
}.launchIn(MainScope())
```

Please follow the [CallUI.Action documentation](https://kaleyravideo.github.io/VideoAndroidSDK/video-common-ui/com.kaleyra.video_common_ui/-call-u-i/-Button/index.html) to get all the available button.

## Observe call events

To observe the call state it is necessary to observe the state flow exposed.

```kotlin
call.state.onEach { callState -> 
    Log.d("CALL STATE", "$callState")
}.launchIn(MainScope())
```

### Observe call recording

Whenever a call is recorded, the call recording type can be either *<b>manual</b>* (recording is started by admin callee) or *<b>automatic</b>* (recording starts when the call is connected).

*<b>Call.Recording.Type</b>* can be retrieved from call info as show below.

```kotlin
call.recording.onEach { callRecordingType ->
   Log.d("CALL RECORDING TYPE", "$callRecordingType")
}.launchIn(MainScope())
```

Call recording state can be observed as shown below:

```kotlin
call.recording.flatMapLatest { it.state }.onEach { callRecordingState ->
   Log.d("CALL RECORDING STATE", "$callRecordingState")
}.launchIn(MainScope())
```

## Call UI Presentation mode Mode

It's possible to change how the call UI should be presented while the Bandyer SDK has an ongoing call.

The call UI can be presented in the following display modes:

- **Foreground**: fullscreen call UI
- **Background**: the call UI is active but running in the background and can be retrieved through recent apps' screen.
- **PictureInPictureE**: the call UI is active and shown in the default picture in picture window. No call controls can be triggered while shown in this display mode

The display mode can be updated every time is needed when the call activity is currently displayed.

```java
KaleyraVideo.conference.call.onEach {
   call.change(CallUI.PresentationMode.PictureInPicture) // CallUI.PresentationMode.Foreground, CallUI.PresentationMode.Background
}.launchIn(lifecycleScope)
```