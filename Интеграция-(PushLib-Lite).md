**Начиная с версии 3.3.0 прекращена поддержка android support библиотек**

## Подключение необходимых репозиториев
Для сборки приложения с библиотекой edna Chat Center вам понадобится добавить в корневой build.gradle следуюшие репозитории:
```
allprojects {
    repositories {
        google()
        jcenter()
        maven {url 'https://maven-pub.edna.ru/repository/maven-public/' }
    }
}
```

## Подключение библиотеки PushLib Lite
Так как в качестве транспорта используется библиотека edna PushLib Lite, в build.gradle модуля app необходимо добавить зависимость:
```
implementation 'com.mfms.android:push-lite-release:2.8.7'
```

## Подключение библиотеки edna Chat Center
Для работы чата необходимо добавить зависимости:
```
    releaseImplementation "im.threads:threads-release:3.7.2"
    debugImplementation "im.threads:threads-debug:3.7.2"
```

Для корректной работы библиотеки также необходимо включить databinding:
```
android {
    ...
    dataBinding {
        enabled = true
    }
}
```

#### Добавление google-services.json

Возможны два варианта:

* Используя ваш аккаунт Firebase - cформируйте `google-services.json`. Для регистрации в системе сообщите ваш `Project number` и `Server key` из консоли Firebase (Project settings -> Cloud Messaging).
* Используя наш аккаунт Firebase - сообщите `applicationId` вашего приложения, мы пришлем `google-services.json`. 

`google-services.json` необходимо добавить к проекту рядом с `AndroidManifest.xml`

#### Настройка manifest

1. Разрешения:

``` 
<permission android:name="${applicationId}.permission.pushserver.RECEIVE" 
            android:protectionLevel="signature" />   
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="${applicationId}.permission.pushserver.RECEIVE" />
```

2. Обработка коротких edna-пушей

a) если используется дефолтный обработчик (обработка своих edna-пушей не требуется)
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
b) если используется кастомный обработчик (обработка своих edna-пушей требуется) (например, im.threads.android.broadcastReceivers.CustomPushBroadcastReceiver)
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
`CustomPushBroadcastReceiver` должен наследоваться от `ThreadsPushBroadcastReceiver`.

3. Обработка длинных edna-пушей

a) если используется дефолтный обработчик (обработка своих edna-пушей не требуется)
```
<meta-data
    android:name="com.pushserver.android.service"
    android:value="im.threads.push.ThreadsPushServerIntentService" />
```
b) если используется кастомный обработчик (обработка своих edna-пушей требуется) (например, im.threads.android.services.CustomPushServerIntentService)
```
<service
    android:name="im.threads.android.services.CustomPushServerIntentService"
    android:exported="false" />

<meta-data
    android:name="com.pushserver.android.service"
    android:value="im.threads.android.services.CustomPushServerIntentService" />
```
`CustomPushServerIntentService` должен наследоваться от `ThreadsPushServerIntentService`

4. Мета информация:

```
<meta-data  
	android:name="im.threads.getServerUrl"  
	android:value="YOUR_DATASTORE_URL" />  
```
Параметр `YOUR_DATASTORE_URL` будет выдан вам при подключении.

#### Дополнительно
* Включение дебаг-логирования пуш-библиотеки:
```
<meta-data   
    android:name="com.pushserver.android.logs"   
    android:value="true" />    
```

## Push-уведомления

- для работы с короткими edna-пушами нужно наследоваться от класса ThreadsPushBroadcastReceiver и переопределять метод
```
@Override
protected void onNewPushNotification(final Context context, final String alert, final Bundle bundle);
```
Для корректной работы чата нужно не забыть вызвать ```super.onNewPushNotification(context, alert, bundle);```
Родительский метод анализируют сигнатуру пришедших пуш-уведомлений и обрабатывает только те, в которых есть атрибут origin со значением "threads"

- для работы с длинными edna-пушами нужно наследоваться от класса ThreadsPushServerIntentService и переопределять метод
```
@Override
protected boolean saveMessages(List<PushMessage> list);
```
Для корректной работы чата нужно не забыть вызвать ```super.saveMessages(list);```
Родительский метод анализируют сигнатуру пришедших пуш-уведомлений и обрабатывает только те, в которых есть атрибут origin со значением "threads"

Полная документаци PushLib Lite: [MFMSPushLite.pdf](https://github.com/ThreadsMobileLib/threads-sdk-android/blob/master/push-lib/MFMSPushLite.pdf)  
Подробнее форматы параметров и файлов вы можете посмотреть в коде демо-приложения. При возникновении вопросов обращайтесь на support@edna.ru

#### Совместная работа с Firebase
Унаследовать сервис:
```
public class CustomPushFcmIntentService extends ThreadsPushFcmIntentService {

    @Override
    public void onNewToken(String token) {
        super.onNewToken(token);
        //ваша обработка получения нового токена
    }

    @Override
    public void onMessageReceived(RemoteMessage message) {
        super.onMessageReceived(message);
        //ваша обработка сообщения
    }
}
```
Добавить его в AndroidManifest.xml:
```
        <service android:name=".push.CustomPushFcmIntentService">
            <intent-filter>
                <action android:name="com.google.firebase.MESSAGING_EVENT" />
            </intent-filter>
        </service>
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
