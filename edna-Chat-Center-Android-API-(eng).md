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
Для интеграции нескольких чатов в одном приложении - в метод `createPendingIntent` добавлен appMarker, по которому  можно определять какой чат нужно открыть.

Для реализации мультичата нужно задавать `clientId` и `appMarker` перед открытием соответсвующего чата.
Например для запуска чата 1:
```
ThreadsLib.initUser(
    new UserInfoBuilder(clientId1)
        .setAppMarker(appMarker1)
)
//Configure design & behavior for chat 1
```
Для запуска чата 2:
```
ThreadsLib.initUser(
    new UserInfoBuilder(clientId2)
        .setAppMarker(appMarker2)
)
//Configure design & behavior for chat 2
```
**Важно:** `clientId1` и `clientid2` должны быть различными. На данный момент из коробки не поддерживается мультичат с одним и тем же `clientId`. Но реализация мультичата с одним клиентом при этом возможна - для этого свяжитесь с вашим менеджером подключения.  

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
Обязательный параметр только clientId.
* `clientId` - уникальный идентификатор клиента, обязательный параметр.
* `authToken` - строка, которая будет передаваться в http-заголовке Authorization.
* `authSchema` - строка, которая будет передаваться в http-заголовке X-Auth-Schema
* `clientIdSignature` - авторизационная подпись clientId, должна генерироваться на вашем сервере на основе clientId с помощью приватного ключа RSA, затем зашифрована в Base64. По общей схеме работы с подписью см. документацию по бэкенду  
* `userName` - имя клиента (может быть пустым)
* `data` - кастомные данные приложения, в виде json строки (может быть пустым)  
Параметры которые будут отображены в общей информации о клиенте: `name`, `phone`, `email`. Пример:  
``` 
{
  "name": "Name Surname",
  "phone": "+7-999-999-99-99",
  "email": "e@mail.com",
  "customField":"customValue"
}
```
* `appMarker` - идентификатор приложения. edna Android поддерживает подключение нескольких приложений к одному серверу (подробнее см [[Настройка поведения и внешнего вида]]). Для этого нужно настроить идентификатор на сервере и в приложениях. В качестве `appMarker` может быть любая уникальная строка. `appMarker` должен быть одинаковым у соответствующих Android и iOS приложений.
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
