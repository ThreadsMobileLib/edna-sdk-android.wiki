edna Chat Center `3.8.2` depends on `PushLib lite 3.3.0` (previous version depends on `PushLib lite 2.8.7`).

If you have PushLib Lite dependency in your build.gradle you need to update its version to `3.3.0`:
```
implementation 'com.edna.android:push-lite-release:3.3.0'
```

#### You only need to follow the next steps if you use PushLib Lite as a Chat Center transport.

Full `PushLib lite 3.3.0` docs:  
[edna-PushService-MobileSDK-Android-Lite_3.3.0.docx](https://github.com/ThreadsMobileLib/edna-sdk-android/blob/master/push-lib/edna-PushService-MobileSDK-Android-Lite_3.3.0.docx)  
[Android_SDK_autodraw_3.3.0.docx](https://github.com/ThreadsMobileLib/edna-sdk-android/blob/master/push-lib/Android_SDK_autodraw_3.3.0.docx) 

Relevant changes to `PushLib lite` include:
 - instead of IntentService's it uses WorkManager API (since IntentService was deprecated)
 - long push handling. Long push notifications are now delivered to the host app through PushBroadcastReceiver.

You need to add two new actions to `ThreadsPushBroadcastReceiver` intent-filters in AndroidManifest (or your custom BroadcastReceiver that inherits from this class). These actions are `com.pushserver.android.LONG_MESSAGES_RECEIVED` and `com.pushserver.android.MESSAGES_WERE_READ`. For example:
```
<receiver
    android:name="im.threads.android.broadcastReceivers.CustomPushBroadcastReceiver"
    android:exported="false"
    android:permission="${applicationId}.permission.pushserver.RECEIVE">
    <intent-filter>
        <action android:name="com.pushserver.android.NEW_PUSH_MESSAGE_EVENT" />
        <action android:name="com.pushserver.android.RECEIVER_CHANGED_EVENT" />
        <action android:name="com.pushserver.android.DEVICE_ADDRESS_CHANGED_EVENT" />
        <action android:name="com.pushserver.android.HAS_SECURED_MESSAGE" />
        <action android:name="com.pushserver.android.ERROR_EVENT" />
        <action android:name="com.pushserver.android.LONG_MESSAGES_RECEIVED" />
        <action android:name="com.pushserver.android.MESSAGES_WERE_READ" />
    </intent-filter>
</receiver>
```

If you have an inheritor of `ThreadsPushServerIntentService` than you need to move its `saveMessages(List<PushMessage> list)` code to `onLongPushReceived(Context context, List<PushMessage> pushMessages)` method of your `ThreadsPushBroadcastReceiver` inheritor (you might need to create this class first). After doing so you need to remove your `ThreadsPushServerIntentService` inheritor from your project.