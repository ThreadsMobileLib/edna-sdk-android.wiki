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

You need to add dependencies in your app module build.gradle:

```
dependencies {
    releaseImplementation 'im.threads:threads-release:3.7.2'
    debugImplementation 'im.threads:threads-debug:3.7.2'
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

You need to add these meta-data to AndroidManifest:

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
 
Example:
```
<string name="datastore_url" translatable="false">https://polarbearstore.threads.im/</string>
<string name="threadsGateUrl" translatable="false">https://polarbear.threads.im/socket</string>
<string name="threadsGateProviderUid" translatable="false">3a3c6a5f-06d3-4251-a12a-e69062ab14ff</string>
<string name="transport_type" translatable="false">THREADS_GATE</string>
```

#### Подключение пушей 
Добавьте Firebase в проект https://firebase.google.com/docs/android/setup

В Threads Gate в таблицу applications должны добавить ваше приложение. 

Высока вероятность, что ваше приложение уже передаёт пользователю пуш-уведомления через Firebase. Для обработки входящих пушей необходимо создать наследника класса `ThreadsPushFcmIntentService` (не забудьте прописать свой сервис в манифесте). `ThreadsPushFcmIntentService` (является наследником `FirebaseMessagingService` и получает события com.google.firebase.MESSAGING_EVENT) сохраняет firebase-токен в SharedPreferences библиотеки, чтобы передать его при необходимости в соответствующий транспорт (в нашем случае при регистрации в Threads Gate). Threads Gate будет присылать firebase-уведомления, если у клиента нет активного сокет-соединения (оно существует только пока пользователь видит экран чата).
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
Подробную информацию о параметрах данного класса см [[edna Android API (рус)]]  

2) Перед работой с чатом нужно инициализировать пользователя `ThreadsLib.initUser(UserInfoBuilder userInfoBuilder)`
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
Обязательный параметр только `clientId`.
Подробную информацию о параметрах данного класса см [[edna Android API (рус)]]  

## Отображение чата

1) Отобразить чат можно двумя способами:
* В активити - `startActivity(new Intent(this, ChatActivity.class))`
* Во фрагменте
  * Создать `ChatFragment.newInstance()` и показать в нужном вам контейнере
  * Для того, чтобы передать событие "нажатие кнопки Назад", можно использовать метод `ChatFragment.onBackPressed()`, который возвращает false, если ChatFragment обработал/поглотил событие, или true иначе (в данном случае, нужна обработка со стороны приложения (например, закрыть фрагмент с чатом)).
Пример кода в Activity, которая содержит ChatFragment:
```
    @Override
    public void onBackPressed() {
        boolean needsCloseChat = chatFragment.onBackPressed();
        if (needsCloseChat) {
            //hide chatFragment
        }
    }
```

2) Для кастомизации внешнего вида чата необходимо использовать ThreadsLib.applyChatStyle(ChatStyle chatStyle). Можно также переопределять ресурсы библиотеки. При этом нужно учесть, что заданные стили в `ChatStyle` приоритетнее.
Полный список настроек: [[Настройка поведения и внешнего вида]] и [[edna Android API (рус)]]  
Пример см в `ChatStyleBuilderHelper` в демо-приложении
