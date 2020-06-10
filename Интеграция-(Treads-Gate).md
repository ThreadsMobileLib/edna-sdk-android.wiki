## Подключение библиотеки Threads
Для работы чата необходимо добавить зависимости:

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
    releaseImplementation "im.threads:threads-release:3.3.0"
    debugImplementation "im.threads:threads-debug:3.3.0"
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

* im.threads.getServerUrl - путь до сервера с историей
* im.threads.threadsGateUrl - путь до сервера Threads gate 
* im.threads.threadsGateProviderUid - идентификатор приложения в Threads gate 
* im.threads.threadsTransportType - тип транспорта.
 
Пример:
```
<string name="threadsGateUrl" translatable="false">https://polarbear.threads.im/socket</string>
<string name="threadsGateProviderUid" translatable="false">3a3c6a5f-06d3-4251-a12a-e69062ab14ff</string>
<string name="transport_type" translatable="false">THREADS_GATE</string>
```

#### Подключение пушей 
1) Добавьте google-services.json в проект



b) если используется кастомный обработчик (обработка своих mfms-пушей требуется) (например, im.threads.android.broadcastReceivers.CustomPushBroadcastReceiver)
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

3. Обработка длинных mfms-пушей

a) если используется дефолтный обработчик (обработка своих mfms-пушей не требуется)
```
<meta-data
    android:name="com.pushserver.android.service"
    android:value="im.threads.push.ThreadsPushServerIntentService" />
```
b) если используется кастомный обработчик (обработка своих mfms-пушей требуется) (например, im.threads.android.services.CustomPushServerIntentService)
```
<service
    android:name="im.threads.android.services.CustomPushServerIntentService"
    android:exported="false" />

<meta-data
    android:name="com.pushserver.android.service"
    android:value="im.threads.android.services.CustomPushServerIntentService" />
```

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

- для работы с короткими mfms-пушами нужно наследоваться от класса ThreadsPushBroadcastReceiver и переопределять метод
```
@Override
protected void onNewPushNotification(final Context context, final String alert, final Bundle bundle);
```
Для корректной работы чата нужно не забыть вызвать ```super.onNewPushNotification(context, alert, bundle);```
Родительский метод анализируют сигнатуру пришедших пуш-уведомлений и обрабатывает только те, в которых есть атрибут origin со значением "threads"

- для работы с длинными mfms-пушами нужно наследоваться от класса ThreadsPushServerIntentService и переопределять метод
```
@Override
protected boolean saveMessages(List<PushMessage> list);
```
Для корректной работы чата нужно не забыть вызвать ```super.saveMessages(list);```
Родительский метод анализируют сигнатуру пришедших пуш-уведомлений и обрабатывает только те, в которых есть атрибут origin со значением "threads"

#### Альтернативный вариант если вы используете Firebase
Унаследовать сервисы:
```
public class CustomPushFcmIntentService extends PushFcmIntentService {

    @Override
    public void onMessageReceived(RemoteMessage message) {
        super.onMessageReceived(message);
        //Обработка сообщений как вам необходимо
    }
}

public class CustomPushInstanceIDListenerService extends PushInstanceIDListenerService {

    @Override
    public void onTokenRefresh() {
        super.onTokenRefresh();
    }
}
```
Добавить их в AndroidManifest.xml:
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
