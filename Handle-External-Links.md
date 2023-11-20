After *on_call_incoming* hook has been registered on your backend it is possible to parse the received payload and obtain http urls that can be used typically to send an incoming call email notification to your users.

**These urls can be used at anytime to connect to an existing call or re-create it.**

### Preconditions
- Add the following code in the `AndroidManifest.xml` under the activity that you want to be able to handle the link. You will be able to get the link from the intent during onCreate or newIntent of the activity. 
See our demo_app example or refer to android [official guide](https://developer.android.com/training/app-links/) for a more details on how to listen and handle an external link.

```xml
 <intent-filter android:autoVerify="true" tools:targetApi="m">
         <action android:name="android.intent.action.VIEW" />
         <category android:name="android.intent.category.DEFAULT" />
         <category android:name="android.intent.category.BROWSABLE" />

          	    <data
                    android:host="*.bandyer.com"
                    android:pathPattern="/..*/rest-call-handler/..*"
                    android:scheme="https" />
                <data
                    android:host="*.bandyer.com"
                    android:pathPattern="/..*/direct-rest-call-handler/..*"
                    android:scheme="https" />
</intent-filter>
```
- To handle the url the **KaleyraVideo must be initialized and connected**!

### Handle link

Once you have the preconditions you may connect the KaleyraVideo and then call the **joinUrl** api.

```java
KaleyraVideo.configure(configuration)
KaleyraVideo.connect("userId") {
	Result.Sucess("token")
}
KaleyraVideo.conference.joinUrl("https://callUrl")
```