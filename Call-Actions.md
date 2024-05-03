Call actions represents capabilities that are enabled on the call UI.
To update or modify the call actions please refer to the following snippet:

```kotlin
KaleyraVideo.conference.callActions = CallUI.Action.default + CallUI.Action.FileShare + CallUI.Action.ScreenShare
```

Please follow the [CallUI.Action documentation](https://kaleyravideo.github.io/VideoAndroidSDK/video-common-ui/com.kaleyra.video_common_ui/-call-u-i/-action/index.html) to get all the available actions.

