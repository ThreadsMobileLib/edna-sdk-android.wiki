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
* `appMarker` - application unique id. edna Chat Center Android SDK поддерживает подключение нескольких приложений к одному серверу (подробнее см [[Настройка поведения и внешнего вида]]). Для этого нужно настроить идентификатор на сервере и в приложениях. В качестве `appMarker` может быть любая уникальная строка. `appMarker` должен быть одинаковым у соответствующих Android и iOS приложений.
* `clientIdEncrypted` - данный параметр должен быть true, если `clientId` передается в зашифрованном виде.

## ThreadsLib.applyChatStyle(ChatStyle chatStyle)

Необходимо использовать для кастомизации внешнего вида чата. Подробнее см [[Настройка поведения и внешнего вида]]

## ThreadsLib.logoutClient(@NonNull final String clientId)

Необходимо использовать для логаута юзера (бэкенд перестаёт пытаться доставить сообщения для данного пользователя на устройство)
* `clientId` - уникальный идентификатор клиента

## ThreadsLib.reloadHistory()

Необходимо использовать для принудительной загрузки истории чата.

## ThreadsLib.sendMessage(@Nullable String message, @Nullable File file)

Необходимо использовать для отправки произвольного сообщения от лица клиента (необходимо, чтобы хотя бы один из двух параметров (message или file) был не равен null). Настройки сервера по умолчанию позволяют отправлять файлы размером до 30 мб.
* `message` - текст сообщения
* `file` - файл
