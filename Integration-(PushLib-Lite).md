## Required dependencies

You need to add edna maven repository to your project root build.gradle:

```
allprojects {
    repositories {
        google()
        jcenter()
        maven { url 'https://maven-pub.edna.ru/repository/maven-public/' }
    }
}
```

You need to add dependencies to your app module build.gradle:

```
dependencies {
    releaseImplementation 'im.threads:threads-release:3.8.0'
    debugImplementation 'im.threads:threads-debug:3.8.0'
    implementation 'com.mfms.android:push-lite-release:2.8.7'
    ...
}
```

In order for library to work correctly you also need to enable databinding:
```
android {
    ...
    dataBinding {
        enabled = true
    }
}
```

#### google-services.json

There are two options available:

* If you want to use your own Firebase account then you need to generate `google-services.json`. In order for your application to be registered you need to send us `Project number` and `Server key` from Firebase console (Project settings -> Cloud Messaging).
* If you want to use our Firebase account then you need to send us your `applicationId`. And we will send you `google-services.json`. 

You need to put `google-services.json` to your project codebase next to `AndroidManifest.xml`

#### AndroidManifest changes

1. Permissions:

``` 
<permission android:name="${applicationId}.permission.pushserver.RECEIVE" 
            android:protectionLevel="signature" />   
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="${applicationId}.permission.pushserver.RECEIVE" />
```

2. Handling short edna push notifications

a) If you don't need custom short edna push notification handling you need to add ThreadsPushBroadcastReceiver to AndroidManifest:
```
<receiver
    android:name="im.threads.push.ThreadsPushBroadcastReceiver"
    android:exported="false"
    android:permission="${applicationId}.permission.pushserver.RECEIVE">
    <intent-filter>
        <action android:name="com.pushserver.android.NEW_PUSH_MESSAGE_EVENT" />
        <action android:name="com.pushserver.android.RECEIVER_CHANGED_EVENT" />
        <action android:name="com.pushserver.android.DEVICE_ADDRESS_CHANGED_EVENT" />
        <action android:name="com.pushserver.android.HAS_SECURED_MESSAGE" />
        <action android:name="com.pushserver.android.ERROR_EVENT" />
    </intent-filter>
</receiver>
```
b) If you need custom short edna push notification handling you need to add your own BroadcastReceiver to AndroidManifest: (i.e. `im.threads.android.broadcastReceivers.CustomPushBroadcastReceiver`)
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
    </intent-filter>
</receiver>
```
Your BroadcastReciever should inherit from `ThreadsPushBroadcastReceiver`.

3.  Handling long edna push notifications

a) If you don't need custom long edna push notification handling you need to add this meta-data to AndroidManifest:
```
<meta-data
    android:name="com.pushserver.android.service"
    android:value="im.threads.push.ThreadsPushServerIntentService" />
```
b) If you need custom long edna push notification handling you need to add your own IntentService to AndroidManifest: (i.e. `im.threads.android.services.CustomPushServerIntentService`)
```
<service
    android:name="im.threads.android.services.CustomPushServerIntentService"
    android:exported="false" />

<meta-data
    android:name="com.pushserver.android.service"
    android:value="im.threads.android.services.CustomPushServerIntentService" />
```
Your IntentService should inherit from `ThreadsPushServerIntentService`

4. Other meta-data:

```
<meta-data  
	android:name="im.threads.getServerUrl"  
	android:value="YOUR_DATASTORE_URL" />  
```
`YOUR_DATASTORE_URL` - backend server url (will be provided by our team)

#### Extra
* You can enable edna PushLib lite logging using this meta:
```
<meta-data   
    android:name="com.pushserver.android.logs"   
    android:value="true" />    
```

## Push notifications

- If you need custom short edna push notification handling you need to add your own BroadcastReceiver that inherits from ThreadsPushBroadcastReceiver. You need to override `onNewPushNotification(...)` method:
```
@Override
protected void onNewPushNotification(final Context context, final String alert, final Bundle bundle);
```
In order for chat to work properly you need to call ```super.onNewPushNotification(context, alert, bundle);```
Parent class method analyzes push notification structure and only handles one that contains "origin" attribute with value "threads"

- If you need custom long edna push notification handling you need to add your own IntentService that inherits from ThreadsPushServerIntentService. You need to override `saveMessages(...)` method:
```
@Override
protected boolean saveMessages(List<PushMessage> list);
```
In order for chat to work properly you need to call ```super.saveMessages(list);```
Parent class method analyzes push notification structure and only handles one that contains "origin" attribute with value "threads"

Detailed information PushLib Lite: [MFMSPushLite.pdf](https://github.com/ThreadsMobileLib/threads-sdk-android/blob/master/push-lib/MFMSPushLite.pdf)  
You can also take a look at demo application for more examples. In case you have any questions feel free to reach us on support@edna.ru

#### Firebase
It is very likely that your application already uses Firebase. In order to handle push notifications, your Service should inherit from `ThreadsPushFcmIntentService` (don't forget to add your Service to AndroidManifest). `ThreadsPushFcmIntentService` inherits from `FirebaseMessagingService` and receives com.google.firebase.MESSAGING_EVENT. It saves firebase token to library's SharedPreferences in order to pass it to transport service when needed (in our case during registration process on Threads Gate). Threads Gate uses firebase notifications to notify user about new messages when there is no available socket connection (it is available only when ChatFragment is in a started state).

Inherited service example:
```
public class CustomPushFcmIntentService extends ThreadsPushFcmIntentService {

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

```
## Library initialization

1) In order to initialize edna Chat Center Android SDK you need to call `ThreadsLib.init(ConfigBuilder configBuilder)` in your `Application.onCreate()` method.
```
public static final class ConfigBuilder {
    @NonNull
    private Context context;
    @NonNull
    private PendingIntentCreator pendingIntentCreator = (context1, appMarker) -> {
        ...
    };
    @Nullable
    private UnreadMessagesCountListener unreadMessagesCountListener = null;

    private boolean isDebugLoggingEnabled = false;

    private int historyLoadingCount = 50;

    public ConfigBuilder(@NonNull Context context) {
        ...
    }
    ...
}
```
Only `context` is required.
More information about `ConfigBuilder` is available at [[edna Chat Center Android API (eng)]]

2) You also need to provide user data using `ThreadsLib.initUser(UserInfoBuilder userInfoBuilder)`
```
    public static final class UserInfoBuilder {
        @NonNull
        String clientId;
        @Nullable
        String clientData = null;
        @Nullable
        String clientIdSignature = null;
        @Nullable
        String userName = null;
        @Nullable
        String appMarker = null;
        /**
         * true if client id is encrypted
         */
        boolean clientIdEncrypted = false;

        public UserInfoBuilder(@NonNull String clientId) {
        ...
        }
        ...
    }
```
Only `clientId` is required.
More information about `UserInfoBuilder` is available at [[edna Chat Center Android API (eng)]]

## Showing chat

1) You can show chat by using Activity or Fragment:
* Activity - `startActivity(new Intent(this, ChatActivity.class))`
* Fragment
  * Create fragment with `ChatFragment.newInstance()` method and add it to your container
  * In order to notify ChatFragment about Back button being pressed you can use `ChatFragment.onBackPressed()`. This method returns false if ChatFragment consumed the event otherwise it returns true (in this case your app needs to process the event (for example, by removing ChatFragment or finishing the activity)).

For example:
```
    @Override
    public void onBackPressed() {
        boolean needToCloseChat = chatFragment.onBackPressed();
        if (needToCloseChat) {
            //remove chatFragment or finish
        }
    }
```

2) In order to customize chat appearance you might want to use ThreadsLib.applyChatStyle(ChatStyle chatStyle). As an alternative you can also override library resources. But keep in mind that `ChatStyle` has higher priority. 

You can also take a look at `ChatStyleBuilderHelper` available in demo

More information about customization is available at: [[Behavior and appearance customization]] и [[edna Chat Center Android API (eng)]] 
