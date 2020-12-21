## Подключение библиотеки edna Android
Для работы чата необходимо добавить зависимости

В корневой build.gradle

```
allprojects {
    repositories {
        google()
        jcenter()
        maven {url 'https://maven-pub.mfms.ru/repository/maven-public/' }
    }
}
```

В build.gradle основого модуля

```
dependencies {
    releaseImplementation "im.threads:threads-release:3.3.0"
    debugImplementation "im.threads:threads-debug:3.3.0"
    ...
}
```

Для корректной работы библиотеки также необходимо включить databinding:
```
android {
    ...
    buildFeatures {
        dataBinding true
    }
}
```

#### Настройка manifest

Добавьте в манифест следующие meta-data:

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

* im.threads.getServerUrl - путь до сервера с историей (будет выдан вам при подключении)
* im.threads.threadsGateUrl - путь до сервера Threads gate (будет выдан вам при подключении)
* im.threads.threadsGateProviderUid - идентификатор приложения в Threads gate (будет выдан вам при подключении)
* im.threads.threadsTransportType - тип транспорта.
 
Пример:
```
<string name="datastore_url" translatable="false">https://polarbearstore.threads.im/</string>
<string name="threadsGateUrl" translatable="false">https://polarbear.threads.im/socket</string>
<string name="threadsGateProviderUid" translatable="false">3a3c6a5f-06d3-4251-a12a-e69062ab14ff</string>
<string name="transport_type" translatable="false">THREADS_GATE</string>
```

#### Подключение пушей 
Добавьте google-services.json в проект

Для обработки входящих пушей необходимо отнаследоваться от ThreadsPushFcmIntentService и прописать его в манифесте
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

#### Дополнительно
* Включение дебаг-логирования пуш-библиотеки:
```
<meta-data   
    android:name="com.pushserver.android.logs"   
    android:value="true" />    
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
Полный список настроек: [[Настройка поведения и внешнего вида]] и [[edna Android API (рус)]]  
Пример см в `ChatStyleBuilderHelper` в демо-приложении
