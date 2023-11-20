## Observe call events

To observe the call state it is necessary to observe the state flow exposed.

```kotlin
call.state
	.onEach { callState -> 
		Log.d("CALL STATE", "$callState")
	}
	.launchIn(MainScope())
```

### Observe call recording

Whenever a call is recorded, the call recording type can be either *<b>manual</b>* (recording is started by admin callee) or *<b>automatic</b>* (recording starts when the call is connected).

*<b>Call.Recording.Type</b>* can be retrieved from call info as show below.

```kotlin
call.recording
	.onEach { callRecordingType ->
		Log.d("CALL RECORDING TYPE", "$callRecordingType") // Call.Recording.Type.OnConnect or Call.Recording.Type.OnDemand or Call.Recording.Type.Never
	}
	.launchIn(MainScope())
```

Call recording state can be observed as shown below:

```kotlin
call.recording.flatMapLatest { it.state }
	.onEach { callRecordingState ->
		Log.d("CALL RECORDING STATE", "$callRecordingState") // Call.Recording.Type.OnConnect or Call.Recording.Type.OnDemand or Call.Recording.Type.Never
	}
	.launchIn(MainScope())

```