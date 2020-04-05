## Подключение библиотеки Threads
Библиотека поставляется в виде aar-файла. В Android Studio импортируйте ее в качетстве aar-модуля в свой проект. Добавьте зависимость в `build.gradle` вашего проекта:
```
implementation project(':threads')
```
Версия `android.support` библиотек: `28.0.0`  
`minSdkVersion 17`  
`targetSdkVersion 28`

Для работы библиотеки требуется добавить dataBinding в `build.gradle`:
```
dataBinding {
    enabled = true
}
``` 

#### Настройка manifest

1. Разрешения:

``` 
<uses-permission android:name="android.permission.INTERNET" />
```

2. Мета переменные: 
```
<meta-data  
    android:name="im.threads.getServerUrl"  
    android:value="YOUR_DATASTORE_URL" />  
```
Параметр `YOUR_DATASTORE_URL` будет выдан вам при подключении.
```
<meta-data
    android:name="im.threads.threadsGateUrl"
    android:value="YOUR_GATE_URL"/>
```
Параметр `YOUR_GATE_URL` будет выдан вам при подключении.
```
<meta-data
    android:name="im.threads.threadsGateProviderUid"
    android:value="YOUR_PROVIDER_UID"/>
```
Параметр `YOUR_PROVIDER_UID` будет выдан вам при подключении.
```
<meta-data
    android:name="im.threads.threadsTransportType"
    tools:replace="android:value"
    android:value="TREADS_GATE"/>
```

### Push уведомления
Если в вашем приложении есть функционал пушей, то необходимо унаследовать обработчик пушей от `im.threads.push.ThreadsPushFcmIntentService` 
```
public class CustomPushService extends ThreadsPushFcmIntentService {

    @Override
    public void onNewToken(String token) {
        super.onNewToken(token);
    }

    @Override
    public void onMessageReceived(RemoteMessage message) {
        super.onMessageReceived(message);
    }
}
```

## Инициализация

1) В Application.onCreate() инициализировать библиотеку ThreadsLib.init(ConfigBuilder configBuilder)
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
Подробную информацию о параметрах данного класса см [[Настройка поведения и внешнего вида]]

Полная документаци пуш-библиотеки: [MFMSPushLite.pdf](https://github.com/ThreadsMobileLib/threads-sdk-android/blob/master/push-lib/MFMSPushLite.pdf)  
Подробнее форматы параметров и файлов вы можете посмотреть в коде тестового проекта. При возникновении вопросов обращайтесь на customer@threads.im

2) Перед работой с чатом нужно инициализировать пользователя `ThreadsLib.initUser(UserInfo userInfo)`
```
    public static final class UserInfo {
        @NonNull
        private String clientId;
        @Nullable
        private String clientIdSignature;
        @Nullable
        private String userName;
        @Nullable
        private String data;
        @Nullable
        private String appMarker;
        /**
         * true if client id is encrypted
         */
        private boolean clientIdEncrypted = false;

        public UserInfo(@NonNull String clientId) {
        ...
        }
        ...
    }
```
Обязательный параметр только `clientId`.

## Отображение чата

1) Отобразить чат можно двумя способами:
* В активности - `startActivity(new Intent(this, ChatActivity.class))`
* Во фрагменте
  * Создать `ChatFragment.newInstance()` и показать в нужном вам контейнере
  * Передавать нажатия кнопки "назад" и проверять нужно ли закрыть чат:
```
    public void onBackPressed() {
        boolean needsCloseChat = chatFragment.onBackPressed();
        if (needsCloseChat) {
            //hide chatfragment
        }
    }
```

2) Для кастомизации внешнего вида чата необходимо использовать ThreadsLib.applyChatStyle(ChatStyle chatStyle). Можно также переопределять ресурсы библиотеки, но `ChatStyle` приоритетнее.
Полный список настроек: [[Настройка поведения и внешнего вида]] и [[Threads API]]  
Пример см в `ChatStyleBuilderHelper` в демо-приложении
