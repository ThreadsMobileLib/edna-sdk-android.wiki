#### Push notifications
In order for push notification to work you need to add HMS to your project https://developer.huawei.com/consumer/en/doc/development/HMSCore-Guides/android-app-quickstart-0000001071490422

You also need to make sure that your application was added to applications table in Threads Gate database.

#### AndroidManifest changes

You need to add these meta-data element to AndroidManifest:

        <meta-data
            android:name="im.threads.threadsGateHCMProviderUid"
            android:value="YOUR_THREADS_GATE_HCM_PROVIDER_UID"/>

* im.threads.threadsGateHCMProviderUid - application id in Threads Gate database (applications table)

It is very likely that your application already uses HCM. In order to handle push notifications, your Service should inherit from `ThreadsPushHcmIntentService` (don't forget to add your Service to AndroidManifest). `ThreadsPushHcmIntentService` inherits from `HcmPushService` and receives com.huawei.push.action.MESSAGING_EVENT. It saves HCM token to library's SharedPreferences in order to pass it to transport service when needed (in our case during registration process on Threads Gate). Threads Gate uses HCM notifications to notify user about new messages when there is no available socket connection (it is only available when ChatFragment is in a started state).

Inherited service example:
```
public class CustomPushFcmIntentService extends ThreadsPushHcmIntentService {

    @Override
    public void onNewToken(String token) {
        super.onNewToken(token);
        ...
    }

    @Override
    public void onMessageReceived(RemoteMessage message) {
        super.onMessageReceived(message);
        ...
    }
}