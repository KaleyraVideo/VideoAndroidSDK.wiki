## Observe chat events
To observe a chat that has started, has ended or has ended with an error is it necessary to listen for the chat state flow.

```kotlin
chat.state
	.onEach { chatState ->
		Log.d("CHAT STATE", "$chatState")
	}
	.launchIn(MainScope())
```