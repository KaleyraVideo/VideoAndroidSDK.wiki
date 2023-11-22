The KaleyraVideo represents the main facade of the SDK.

### Before Initialization

To initialize the KaleyraVideo you will need first to create an user via KaleyraVideo REST-API

https://docs.bandyer.com/Bandyer-RESTAPI/#create-user

### Connect KaleyraVideo SDK

KaleyraVideo SDK can be connected in two ways:

- via *<b>access token</b>*
- via *<b>access link</b>*

### Connecting with an access token

The connect API <b>must be called after</b> that the configure API has been invoked.
The token should be provided to the lambda function passed to the *connect* api as a Result<String> object.

```java 
lifecycleScope.launch {
	val deferredUser: Deferred<User> = KaleyraVideo.connect("userId") {
		// retrieve asynchronously the user token and then return it as a Result<String>
		Result.success("token")
	}
	deferredUser.await()
}
```

Note that if KaleyraVideo is already connected via access link, connecting via access token with the same user or with another user is not allowed. The current access token session must be ended before connecting again.

### Connecting with an access link

KaleyraVideo can optionally be connected using a call url link.
The session that will be created using the call url link as access link will last only for the duration of the joined call. 

<b>All the sdk feature will be restricted on the call represented by the call link url.</b>

In addition the only chat accessibile will be the chat related to the current call specified by the call link url.

Remember to configure the KaleyraVideoSDK as described [here](https://github.com/KaleyraVideo/VideoAndroidSDK/wiki/Initialize-KalveyraVideoSDK#configure-kaleyravideosdk).

To connect via a call url please refer to the following code:

```kotlin
lifecycleScope.launch {
	val deferredUser: Deferred<User> = KaleyraVideo.connect("accessLink")
	deferredUser.await()
}
```

At the end of the call the KaleyraVideoSDK will be automatically disconnected and all persisted data will be cleared as well.


Note that if KaleyraVideoSDK is already connected via access token, connecting via access link with the same user or with another user is not allowed. The current access link session must be ended before connecting again.


### Disconnect KaleyraVideo SDK
To disconnect KaleyraVideo invoke the following method:

```java
KaleyraVideo().disconnect();
```

### Reset KaleyraVideo SDK
To reset the configuration and will also disconnect the KaleyraVideo invoke the following method:

```java
KaleyraVideo.reset();
```

### Clear all user data
Call disconnect API with optional boolean parameter set to _true_ to delete all the local data saved for the userAlias used for the KaleyraVideo initialization.

```java
KaleyraVideo.disconnect(true);
```
