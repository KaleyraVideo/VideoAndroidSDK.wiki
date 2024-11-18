## Get active chats
You can get the active chats with the following code

```kotlin
KaleyraVideo.conversation.chats.onEach {  }.launchIn(MainScope())
```

## Place a chat
To start a chat please refer to the following snippet

```kotlin 
KaleyraVideo.conversation.chat(currentActivity, listOf("userB")): Result<ChatUI> 
```
## Listen for chat events/errors
To observe a chat that has started, has ended or has ended with an error is it necessary to listen for the chat state flow.

```kotlin
chat.state.onEach { chatState ->
   Log.d("CHAT STATE", "$chatState")
}.launchIn(MainScope())
```

## Update displayed chat actions

Chat actions represents the call buttons that are enabled on the chat UI top app bar.
To update or modify the call actions please refer to the following snippet:

```kotlin
KaleyraVideo.conversation.chatActions = ChatUI.Action.default
```

Please follow the [ChatUI.Action documentation](https://kaleyravideo.github.io/VideoAndroidSDK/video-common-ui/com.kaleyra.video_common_ui/-chat-u-i/-action/index.html) to get all the available actions.