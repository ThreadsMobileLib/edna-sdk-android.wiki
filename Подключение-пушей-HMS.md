#### Подключение пушей 
Добавьте HMS в проект https://developer.huawei.com/consumer/en/doc/development/HMSCore-Guides/android-app-quickstart-0000001071490422

В Threads Gate в таблицу applications должны добавить ваше приложение (если в проекте используются firebase-пуши, то в таблице будет две записи - для каждого вида пушей)

#### Настройка AndroidManifest

Добавьте в манифест следующую meta-data:

        <meta-data
            android:name="im.threads.threadsGateHCMProviderUid"
            android:value="YOUR_THREADS_GATE_HCM_PROVIDER_UID"/>

* im.threads.threadsGateHCMProviderUid - идентификатор приложения в Threads gate (из таблицы applications)

Высока вероятность, что ваше приложение уже передаёт пользователю пуш-уведомления через HCM. Для обработки входящих пушей необходимо создать наследника класса `ThreadsPushHcmIntentService` (не забудьте прописать свой сервис в манифесте). `ThreadsPushHcmIntentService` (является наследником `HcmPushService` и получает события com.huawei.push.action.MESSAGING_EVENT) сохраняет HCM-токен в SharedPreferences библиотеки, чтобы передать его при необходимости в соответствующий транспорт (в нашем случае при регистрации в Threads Gate). Threads Gate будет присылать HCM-уведомления, если у клиента нет активного сокет-соединения (оно существует только пока пользователь видит экран чата).
```
public class CustomPushHcmIntentService extends ThreadsPushHcmIntentService {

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