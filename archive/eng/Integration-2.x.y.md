
## Linking the library MFMSPushLite
The framework edna Android is based on the library MFMSPushLite responsible for the reception of the push-notifications. To enable the chat add dependencies:

```
allprojects {
    repositories {
        google()
        jcenter()
        maven {url 'https://maven-pub.mfms.ru/repository/maven-public/' }
    }
}
```
```
debugImplementation 'com.mfms.android:push-lite-debug:2.6.21'
releaseImplementation 'com.mfms.android:push-lite-release:2.6.21'
```

Libraries Debug and Release use different servers. To build applications for Google Play Market, use `push-lite-release`.

#### Adding google-services.json
 
* Use your Firebase account - make `google-services.json`.
To register in the system provide your `project_number` and `API_KEY` from the console Firebase (not from google-services.json).
* If you use our Firebase account - provide `applicationId` of your app, we will give you `google-services.json`. 

Add `google-services.json` to the project next to `AndroidManifest.xml`

#### Manifest configuration   
1. Add the extension:
``` 
<permission android:name="${applicationId}.permission.pushserver.RECEIVE" 
            android:protectionLevel="signature" />   
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="${applicationId}.permission.pushserver.RECEIVE" />
```

2. Add the receiver processing the library events:   
```
<receiver  
	android:name="im.threads.broadcastReceivers.MainPBReceiver"   
	android:exported="false"  
	android:permission="${applicationId}.permission.pushserver.RECEIVE">   
	<intent-filter>     
		<action android:name="com.pushserver.android.NEW_PUSH_MESSAGE_EVENT" />   
		<action android:name="com.pushserver.android.RECEIVER_CHANGED_EVENT" />   
		<action android:name="com.pushserver.android.DEVICE_ADDRESS_CHANGED_EVENT"/>   
		<action android:name="com.pushserver.android.HAS_SECURED_MESSAGE" />   
		<action android:name="com.pushserver.android.ERROR_EVENT" />   
	</intent-filter> 
</receiver>   
```

3. Add meta data:   
```
<meta-data   
	android:name="com.pushserver.android.providerUid"   
	android:value="YOUR_PROVIDER_UID" /> 

<meta-data  
	android:name="im.threads.getServerUrl"  
	android:value="YOUR_DATASTORE_URL" />  

<meta-data  
	android:name="com.pushserver.android.service"   
	android:value="im.threads.services.IncomingMessagesIntentService"/>
```
Parameters `YOUR_PROVIDER_UID`, `YOUR_DATASTORE_URL` will be provided to your upon the connection.

## initialization
To initialize the library you need to call the method `PushController.getInstance(this).init().` It is better to do so during app launch.

The full documentation of the push library: [MFMSPushLite.pdf](https://github.com/ThreadsMobileLib/threads-sdk-android/blob/master/push-lib/MFMSPushLite.pdf)  
See the code of the test project for better description of formats of parameters and files. Contact support@edna.ru if you have any questions.

## Linking the library edna Android
The library is provided as an aar file. The easiest way to include it into the project is to use the tools of Android Studio for importing aar module and configure the library dependency of the main project by adding the library to `build.gradle` :
```
implementation project(':threads')
```

The following dependencies are used by the library:
```
implementation 'com.google.firebase:firebase-messaging'
implementation 'com.android.support:appcompat-v7'
implementation 'com.android.support:recyclerview-v7'
implementation 'com.squareup.retrofit2:retrofit:2.4.0'
implementation 'com.squareup.retrofit2:converter-gson:2.4.0'
implementation 'com.squareup.okhttp3:logging-interceptor:3.10.0'
implementation 'com.google.code.gson:gson:2.8.2'
implementation 'com.jakewharton.rxbinding3:rxbinding:3.0.0-alpha2'
```
The version of android.support libraries: `27.1.1`  
`minSdkVersion` - `17`

To enable the library add dataBinding in `build.gradle`:
```
dataBinding {
    enabled = true
}
``` 
## Push-notifications
To receive messages not related to the chat in your application deploy listeners  `ChatController`:  
`static setShortPushListener(ShortPushListener shortPushListener)`  
`static setFullPushListener(FullPushListener fullPushListener)`  
Listener interfaces:
```
    public interface ShortPushListener {
        void onNewShortPushNotification(PushBroadcastReceiver pushBroadcastReceiver, Context context, String s, Bundle bundle);
    }
    public interface FullPushListener {
        void onNewFullPushNotification(PushServerIntentService pushServerIntentService, PushMessage pushMessage);
    }
```

#### Alternative option if you use Firebase
Inherit services:
```
public class CustomPushFcmIntentService extends PushFcmIntentService {

    @Override
    public void onMessageReceived(RemoteMessage message) {
        super.onMessageReceived(message);
        //Message processing
    }
}

public class CustomPushInstanceIDListenerService extends PushInstanceIDListenerService {

    @Override
    public void onTokenRefresh() {
        super.onTokenRefresh();
    }
}
```
Add to AndroidManifest.xml:
```
        <service android:name=".push.CustomPushFcmIntentService">
            <intent-filter>
                <action android:name="com.google.firebase.MESSAGING_EVENT" />
            </intent-filter>
        </service>

        <service android:name=".push.CustomPushInstanceIDListenerService">
            <intent-filter>
                <action android:name="com.google.firebase.INSTANCE_ID_EVENT" />
            </intent-filter>
        </service>
```

## Chat configuration and opening
Further configuration of the library is made via builder: 
`ChatStyle.ChatStyleBuilder.getBuilder(activity, clientId)`
* `clientId` - unique identifier of the client, madatory. If `clientId` is sent encrypted - insert `setIsClientIdEncrypted(true)`  

Chat appearance is set either by redefining library resource or via (the latter if preferable)  
Behavior is configured via`ChatStyleBuilder`  
The full list of settings: [[Behavior and appearance 2.x.y]] и [[edna Android API (eng) 2.x.y]]  
See example in the `ChatBuilderHelper` in the demo app


You can show the chat in two ways:
* In the activity - `startActivity(new Intent(this, ChatActivity.class))`
* In the fragment
  * Create `ChatFragment.newInstance()` and show in the appropriate container
  * Pass the pressing of button "back" and check whether chat must be closed:
```
    public void onBackPressed() {
        boolean needsCloseChat = chatFragment.onBackPressed();
        if (needsCloseChat) {
            //hide chatfragment
        }
    }
```

To log out the current client use the method:
`ChatController.logoutClient(Context ctx, String clientId);`

### Connecting several applications to one server

edna Android supports the connection of several applications to one server. To do so you need to configure the parameter `appMarker` on the server and applications. In the Android application: 
```
chatStyleBuilder.setAppMarker(appMarker);
```
The value of `appMarker` can be any unique string. `appMarker` must be the same for the related Android and iOS applications.

### Integration of several chats within one application:
To implement multichat set `clientId` and `appMarker` before the opening of the chat. The appearance settings can be the same or different. But `ChatStyle` must be built for every chat separately. For example, to launch the chat 1:
```
ChatStyle.ChatStyleBuilder
                .getBuilder(activity, clientId1)
                .setAppMarker(appMarker1)
                //Configure design & behavior for chat 1
```
To launch the chat 2:
```
ChatStyle.ChatStyleBuilder
                .getBuilder(activity, clientId2)
                .setAppMarker(appMarker2)
                //Configure design & behavior for chat 2
```
**IMPORTANT:** `clientId1` and `clientid2` must be different. At the moment the multichat with the same `clientId` is not supported out-of-the-box. But the implementation of the multichat with one client is possible – to find out more contact our connection manager.  
