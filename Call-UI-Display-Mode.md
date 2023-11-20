Since v1.5.0 it is provided a way to change how the call UI should be displayed while the Bandyer SDK has an ongoing call.

The call UI can be displayed in the following display modes:

- **FOREGROUND**: fullscreen call UI
- **BACKGROUND**: the call UI is active but running in the background and can be retrieved through recent apps' screen.
- **PICTURE IN PICTURE**: the call UI is active and shown in the default picture in picture window. No call controls can be triggered while shown in this display mode

The display mode can be updated every time is needed when the call activity is currently displayed.

```java
KaleyraVideo.conference.call
	.onEach {
		call.setDisplayMode(CallUI.DisplayMode.PictureInPicture)
		// or
		// call.setDisplayMode(CallUI.DisplayMode.Foreground)
		// or
		// call.setDisplayMode(CallUI.DisplayMode.Background)
	}
	.launchIn(lifecycleScope)
 )
```