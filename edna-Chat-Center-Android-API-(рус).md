## Использование внутренних диплинков

Библиотека позволяет использовать внутренние диплинки.
Например, если в сообщении встречается текст вида:
```
earth://some.params?code={code}
```
И если вы создадите Activity, который будет запускаться Аction.VIEW. Для этого в манифесте указать для вашего активити фильтры:
```
            <intent-filter>
                <action android:name="android.intent.action.VIEW" />
                <category android:name="android.intent.category.DEFAULT" />
                <category android:name="android.intent.category.BROWSABLE" />
                <data android:scheme="earth"
                    android:host="*" />
            </intent-filter>
```
То при клике на подобную ссылку, запуститься ваш указанный активити.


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

Обязательный параметр только `context`.

#### Настройка загрузки истории сообщений

`historyLoadingCount` - количество сообщений, загружаемых при запросе истории (по умолчанию - 50)

#### Настройка логирования

`isDebugLoggingEnabled` - писать ли дебаг сообщения в лог (по умолчанию - false)

#### Отслеживание количества непрочитанных сообщений

`unreadMessagesCountListener` - слушатель количества непрочитанных сообщений

Чтобы подписаться на изменение количества непрочитанных сообщений, можно задать слушатель:
```
ConfigBuilder.setUnreadMessagesCountListener(new ThreadsLib.UnreadMessagesCountListener() {
        @Override
        public void onUnreadMessagesCountChanged(int count) {
            // Сделать необходимые действия
        }
    });
```

#### Переход по Push-уведомлению и интеграция нескольких чатов в одном приложении

`pendingIntentCreator` - создатель интента-обработчика перехода по пушу

В случае, если пользователь нажал на пуш уведомление библиотеки в области системных уведомлений, будет открыт основной экран библиотеки - ChatActivity.
Чтобы изменить данное поведение, можно настроить создание собственного PendingIntent.

Для этого воспользуйтесь методом `ConfigBuilder.setPendingIntentCreator(ThreadsLib.PendingIntentCreator pendingIntentCreator)` в application вашего приложения.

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
