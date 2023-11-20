To start a chat please refer to the following snippet

```kotlin 
KaleyraVideo.conversation.chat(currentActivity, listOf("userB")): Result<ChatUI> 
```

## Update displayed chat actions

Chat actions represents capabilities that are enabled on the chat UI.
To update or modify the call actions please refer to the following snippet:

```kotlin
KaleyraVideo.conversation.chatActions = ChatUI.Action.default
```

Please follow the ChatUI.Action documentation to get all the available actions.