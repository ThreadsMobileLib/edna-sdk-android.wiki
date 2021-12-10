## Internal deep links usage

The SDK allows you to use internal deep links. For example, a message contains text below:
```
earth://some.params?code={code}
```
If you create an Activity that will launch Аction.VIEW, when a client clicks on such a link, your specified activity will be launched. 
Specify filters for your activation in the manifest:
```
            <intent-filter>
                <action android:name="android.intent.action.VIEW" />
                <category android:name="android.intent.category.DEFAULT" />
                <category android:name="android.intent.category.BROWSABLE" />
                <data android:scheme="earth"
                    android:host="*" />
            </intent-filter>
```



## ThreadsLib.init(ConfigBuilder configBuilder)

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

#### Message history setting

`historyLoadingCount` - message page size used for history request (default value `50`)

#### Logging setting

`isDebugLoggingEnabled` - enables logcat logs (default value `false`)

#### Unread message count listener

`unreadMessagesCountListener` - unread message count listener

If you want to react to unread message counter changes you can set listener:
```
ConfigBuilder.setUnreadMessagesCountListener(new ThreadsLib.UnreadMessagesCountListener() {
        @Override
        public void onUnreadMessagesCountChanged(int count) {
            // custom handling
        }
    });
```

#### Push notification tap handling and multiple chat integration

`pendingIntentCreator` - creates PendingIntent that is used as a push notification tap action

By default, user is navigated to ChatActivity after push notification tap. If you want to override this behaviour you can set your own `pendingIntentCreator`. For example:

```
ConfigBuilder.setPendingIntentCreator(new ThreadsLib.PendingIntentCreator() {
            @Override
            public PendingIntent createPendingIntent(Context context, String appMarker) {
                if (!TextUtils.isEmpty(appMarker)) {
                    //Start the appropriate chat according to appMarker
                }
            });
```  

## ThreadsLib.initUser(UserInfoBuilderuserInfo)

```
  public final class UserInfoBuilder {
        @NonNull
        String clientId;
        @Nullable
        String authToken;
        @Nullable
        String authSchema;
        @Nullable
        String clientIdSignature;
        @Nullable
        String userName;
        @Nullable
        String data;
        @Nullable
        String appMarker;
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
* `clientId` - unique client identifier
* `authToken` - http Authorization header
* `authSchema` - http X-Auth-Schema header
* `clientIdSignature` - clientId authorization signature (signed and Base64-encoded clientId). Refer to backend docs for more information.
* `userName` - user name (can be empty)
* `data` - json-string that can be used to pass any extra data (can be empty)
For example:  
``` 
{
  "name": "Name Surname",
  "phone": "+7-999-999-99-99",
  "email": "e@mail.com",
  "customField":"customValue"
}
```
* `appMarker` - application unique id. edna Chat Center backend can work with multiple Android apps. You need to configure `appMarker` in mobile applications and backend. Any unique string can be used as `appMarker`. Android and iOS apps should use the same `appMarker`. For more information refer to [[Behavior and appearance customization]]
* `clientIdEncrypted` - should be true, if `clientId` is encrypted.

## ThreadsLib.applyChatStyle(ChatStyle chatStyle)

Used for chat customization. For more information refer to [[Behavior and appearance customization]]

## ThreadsLib.logoutClient(@NonNull final String clientId)

Used to log out user (backend stops sending messages to this user)
* `clientId` - client unique id

## ThreadsLib.reloadHistory()

Used to force history reload.

## ThreadsLib.sendMessage(@Nullable String message, @Nullable File file)

Used to send any outgoing message from outside of Chat screen (at least one param (either message or file) should not be null). Backend default configuration allows up to 30 mb files.
* `message` - message text
* `file` - file
