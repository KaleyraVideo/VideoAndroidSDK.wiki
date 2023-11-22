To start a call please refer to the following snippet:

```kotlin 
val callUI: Result<CallUI> = KaleyraVideo.conference.call(listOf("userB")) {
    preferredType = Call.PreferredType.audioVideo() // or audioUpgradable(), audioOnly() 
    // recordingType = Call.Recording.Type.manual() /* or Call.Recording.Type.automatic() */
    // maxDuration = 60L /* max duration in seconds >= 60 */
}.getOrNull()
```


## Listen for call events/errors
See the documentation [here](https://github.com/KaleyraVideo/VideoAndroidSDK/wiki/Observe-call-events)

## Update displayed call actions

Call actions represents capabilities that are enabled on the call UI.
To update or modify the call actions please refer to the following snippet:

```kotlin
KaleyraVideo.conference.callActions = CallUI.Action.default + CallUI.Action.FileShare + CallUI.Action.ScreenShare
```

Please follow the CallUI.Action documentation to get all the available actions.