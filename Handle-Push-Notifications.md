We highly recommend to add push notification to your app in oder to receive incoming calls even when the app is killed. 

## Be Aware
- Doze mode requires highPriority in FCM (Android 6.0+) [for more info](https://developer.android.com/training/monitoring-device-state/doze-standby)
- In China FCM does not work (you can use [Pushy](https://pushy.me/), [Baidu](http://push.baidu.com/) or similar services)
- Chinese mobile phones(Huawei, Xiaomi, Oppo, Vivo, LeTV, IQOO, Asus, ...) have security settings that need to be handled by the end-user. You should show a dialog to tell the user that the application will need autoBoot, notifications shown, shown on lock-screen and power optimizations. This settings may not be required if your app is already in the white-list of the PlayStore and Chinese producers. You may find useful the following links
   - https://dontkillmyapp.com/
   - https://github.com/DoubleDotLabs/doki
   - https://github.com/judemanutd/AutoStarter
   - https://github.com/WanghongLin/CRomAppWhitelist

## Server side steps required:
- Listen server-side for webhook coming from Bandyer.
>(Discover how your backend can be notified with upcoming call events registering event hook *on_call_incoming* here: [https://docs.bandyer.com/Bandyer-RESTAPI/#webhooks](https://docs.bandyer.com/Bandyer-RESTAPI/#webhooks)).
- Forward the data you have received via the webhook to your Android Application with a push notification framework of your choice (FCM, OneSignal or others) 
> [Learn more about FCM](https://firebase.google.com/docs/cloud-messaging/)<br/>[Learn more about OneSignal](https://documentation.onesignal.com/docs)

## Client side steps required:
- Implement your client listener for notifications (FCM, OneSignal or any others) depends on the notification framework you have decided to use.
- Once received the notification you will need to give the payload of the notification to our SDK. In case your application handles different types of notifications be sure to forward only the payload meant for our SDK (the one you have received from the webhook)

## Client handle Payload 
Incoming calls and chat messages are automatically retrieved when connect api is invoked.
Be sure to connect the KaleyraVideo SDK when a push notification is received.

```kotlin
KaleyraVideo.connect("userId") {
	Result.Success("token")
}
```


## Example of the notification payload

The push notification payload received by your app is just a simple json containing the information your server sent to FCM.

```json
{
   "event":"on_call_incoming",
   "room_id":"room_f61b4d202472",
   "data":{
      "initiator":"usr_123",
      "users":[
         {
            "user":{
               "userAlias":"usr_123"
            },
            "status":"invited"
         },
         {
            "user":{
               "userAlias":"usr_999"
            },
            "status":"invited"
         }
      ],
      "roomAlias":"room_f61b4d202472",
      "options":{
         "duration":0,
         "record":true,
         "recordingType":"automatic",
         "recording":"automatic",
         "creationDate":"2022-05-26T09:04:38.097Z",
         "callType":"audio_upgradable",
         "live":true
      }
   }
}
```