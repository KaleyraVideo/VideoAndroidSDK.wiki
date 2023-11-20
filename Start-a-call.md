```kotlin 
KaleyraVideo.conference.call(listOf("userB")) { 
	// vararg preferredType = Call.PreferredType.audioOnly() 
	// audioUpgradable(), audioVideo() 
	// recordingType = Call.Recording.Type.manual() /* or Call.Recording.Type.automatic() */
	// maxDuration = 60L /* max duration in seconds >= 60 */
}: Result<CallUI>
```

## Listen for call events/errors

Register as an observer as shown 
[here](https://github.com/Bandyer/Bandyer-Android-SDK/wiki/Observe-call-events)