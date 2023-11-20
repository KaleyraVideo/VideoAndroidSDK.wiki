### Module Observers

KaleyraVideo SDK state can be observed as follows:

```kotlin
KaleyraVideo.state
	.onEach { state ->
		Log.d("KALEYRA VIDEO", "state changed to: $state")
	}
	.launchIn(MainScope())
```

Additionally synchronization state can be observed as follows:


```kotlin
KaleyraVideo.synchronization
	.onEach { synchronizationState ->
		Log.d("KALEYRA VIDEO", "state changed to: $synchronizationState")
	}
	.launchIn(MainScope())
```