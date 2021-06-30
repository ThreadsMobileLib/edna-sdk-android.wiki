## Getting started with edna Chat Center Android SDK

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

#### AndroidManifest changes

You need to add these meta-data elements to AndroidManifest:

        <meta-data
            android:name="im.threads.getServerUrl"
            android:value="@string/datastore_url"/>

        <meta-data
            android:name="im.threads.threadsGateUrl"
            android:value="@string/threadsGateUrl"/>

        <meta-data
            android:name="im.threads.threadsGateProviderUid"
            android:value="@string/threadsGateProviderUid"/>

        <meta-data
            android:name="im.threads.threadsTransportType"
            tools:replace="android:value"
            android:value="@string/transport_type"/>

* im.threads.getServerUrl - backend server url (will be provided by our team)
* im.threads.threadsGateUrl - Threads Gate server url (will be provided by our team)
* im.threads.threadsGateProviderUid - application id in Threads Gate database (will be provided by our team)
* im.threads.threadsTransportType - transport type (THREADS_GATE|MFMS_PUSH)
 
For example:
```
<string name="datastore_url" translatable="false">https://polarbearstore.threads.im/</string>
<string name="threadsGateUrl" translatable="false">https://polarbear.threads.im/socket</string>
<string name="threadsGateProviderUid" translatable="false">3a3c6a5f-06d3-4251-a12a-e69062ab14ff</string>
<string name="transport_type" translatable="false">THREADS_GATE</string>
```

#### Push notifications
In order for push notification to work you need to add Firebase to your project https://firebase.google.com/docs/android/setup

You also need to make sure that your application was added to applications table in Threads Gate database.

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